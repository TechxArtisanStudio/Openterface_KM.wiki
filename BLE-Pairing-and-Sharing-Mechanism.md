# BLE 配对、可见性与设备分享机制说明

本文说明 Openterface KM 固件中 BLE 配对、bond 管理、广播可见性、一次性邀请码和设备分享（自动交接）的完整机制。内容基于 2026-12-02 的代码状态，与实现保持一致。

## 1. 术语与边界

| 术语 | 含义 |
| --- | --- |
| Central | 主动发起连接的设备，通常是手机或电脑 |
| Peripheral | 本固件所在的 BLE 从设备，即 KVM 控制器 |
| bond | 配对成功后保存在 NV/Flash 中的长期密钥（LTK/IRK 等）记录 |
| max_bonds | 允许保存的最大 bond 数，范围 1..4，默认 1 |
| 白名单（White List） | 链路层过滤表，只有表内地址可扫描/连接，取决于过滤策略 |
| 解析列表（Resolving List） | 保存对端 IRK，用于识别手机轮换的随机私有地址 |
| advData | 广播包数据，被动扫描即可看到 |
| scanRspData | 扫描响应数据，只有主动扫描请求后才会返回 |
| 连接槽位 | 协议栈可同时维持的外设连接数，当前为 1 |

关键代码位置：

- `APP/ble_pair_config.c/.h`：Flash 中持久化的配对配置
- `APP/peripheral.c`：GAP 角色、广播策略、配对回调、CH9329 安全命令
- `APP/include/peripheral.h`：TMOS 事件定义
- `HAL/include/config.h`：`PERIPHERAL_MAX_CONNECTION` 编译期配置

## 2. 整体状态机

```mermaid
flowchart TD
    A[开机 / 广播中] --> B{Central 发起连接}
    B -- 拒绝 --> A
    B -- 接受 --> C[链路建立, 记录 connHandle]
    C --> D[4 ms 后主动请求加密]
    D --> E{链路已加密?}
    E -- 否 --> F[CH9329 / BLE 安全命令不可用]
    E -- 是 --> G{GAPBOND_BOND_COUNT < max_bonds?}
    G -- 否 --> H[pairMode = NO_PAIRING]
    G -- 是 --> I[pairMode = WAIT_FOR_REQ]
    H --> J[已绑定设备用 LTK 重连]
    I --> K[新设备触发配对]
    K --> L[PasscodeCB 返回 PIN 或邀请码]
    L --> M[配对成功, 写入 bond]
    M --> N[连接中]
    N --> O[断开连接]
    O --> P[按当前可见性策略重建广播]
    P --> A
```

要点：

1. 链路建立后固件主动请求加密，避免手机在 CCCD 写入时因未加密而收到 ATT 0x0F 后放弃订阅。
2. 只有加密链路上的 BLE 安全命令才被接受；USB 是始终可用的管理通道。
3. `NO_PAIRING` 只阻止新的配对请求，已绑定手机用存储的 LTK 重连不受影响。

## 3. 配对配置与 Flash 记录

### 3.1 PIN 与槽位

- 出厂 PIN：`666666`。
- 可通过 `0x22 0x04` 设置覆盖 PIN，范围 0..999999，必须是 6 位 ASCII 数字。
- `GetEffectivePin()` 返回覆盖 PIN（若设置）或出厂 PIN。
- `max_bonds` 可通过 `0x22 0x05` 设置，范围 1..4，仅 USB 允许。
- `0x22 0x03` 读取当前 bond 数量和配置的槽位数。

### 3.2 Flash 记录布局

单页 `0x0806A000`，一页只保存一条记录，写操作均为人工触发，不做磨损均衡。

| 偏移 | 字段 | 说明 |
| --- | --- | --- |
| 0x00 | magic | `0x50454C42`，即 ASCII "BLEP" |
| 0x04 | record_version | 固定为 1 |
| 0x05 | max_bonds | 1..4，默认 1 |
| 0x06 | has_pin_override | 0 或 1 |
| 0x07 | visibility | 0=始终可见，1=仅已绑定可连 |
| 0x08 | pin_override | 0..999999，无覆盖时为 0 |
| 0x0C | sequence | 写序号，每次写递增 |
| 0x10 | crc | FNV-1a，覆盖除 crc 自身外的全部字节 |

兼容性：`visibility` 占用了原来的 padding 字节，magic/version/字段偏移/CRC 覆盖范围均未改变。旧记录全 0 或新值越界都会回落到默认 `0=始终可见`，因此不需要固件版本迁移。

### 3.3 配对模式刷新

`Peripheral_RefreshPairingMode()` 在开机、配对成功和出厂重置时调用：

```c
pairMode = (bondCount >= BLE_PairConfig_GetMaxBonds())
             ? GAPBOND_PAIRING_MODE_NO_PAIRING
             : GAPBOND_PAIRING_MODE_WAIT_FOR_REQ;
```

这是分享机制的关键约束：默认 `max_bonds=1` 时，第一台手机配对后立刻进入 `NO_PAIRING`。

## 4. 广播与可见性

### 4.1 广播数据结构

`Peripheral_RebuildAdvertData()` 统一生成广播数据：

- 前 7 字节是 Flags + 16-bit Service UUID。
- `visibility=0` 时，设备名放在 advData 中；`visibility=1` 且有 bond 时，设备名从 advData 移除，仅保留在 scanRspData。
- scanRspData 始终包含设备名和连接间隔范围。
- 传统广播/扫描响应上限 31 字节。20 字节名字占 22 字节，连接间隔占 7 字节，共 29 字节；TX Power Level 这个 AD structure 至少 3 字节，放不下时省略。名字上限保持 20，不做截断。

### 4.2 可见性策略

`Peripheral_ApplyAdvVisibility()` 是唯一的策略执行点，必须在无连接状态下调用。流程固定为：

1. 停广播；
2. 读取 bond 数和配置；
3. 设置 `GAPROLE_ADV_FILTER_POLICY`；
4. 重建 advData / scanRspData；
5. 开广播。

| visibility | bondCount | 过滤策略 | advData 中的名字 | 效果 |
| --- | --- | --- | --- | --- |
| 0（默认） | 任意 | `GAP_FILTER_POLICY_ALL` | 有 | 任何设备可扫描、可连接 |
| 1 | 0 | `GAP_FILTER_POLICY_ALL` | 有 | 无 bond 时完全开放，便于首次配对 |
| 1 | >0 | `GAP_FILTER_POLICY_WHITE` | 无 | 只有白名单设备可扫描/连接；白名单手机仍可从 scanRsp 读到名字 |

`GAPBOND_AUTO_SYNC_WL` 会在每次策略刷新时从 bond 记录重建白名单；`GAPBOND_AUTO_SYNC_RL` 同步解析列表，用于识别 iOS/Android 轮换的随机私有地址。

WCH 栈支持的过滤策略：

| 值 | 名称 | 扫描请求 | 连接请求 |
| --- | --- | --- | --- |
| 0x00 | `GAP_FILTER_POLICY_ALL` | 任意设备 | 任意设备 |
| 0x01 | `GAP_FILTER_POLICY_WHITE_SCAN` | 仅白名单 | 任意设备 |
| 0x02 | `GAP_FILTER_POLICY_WHITE_CON` | 任意设备 | 仅白名单 |
| 0x03 | `GAP_FILTER_POLICY_WHITE` | 仅白名单 | 仅白名单 |

连接中更改 advData 和过滤策略可能被 ROM 拒绝，因此连接中发生的配置变更只设置 `g_adv_visibility_pending`，等链路断开后再执行。开机、配对成功、断连、出厂重置、改可见性、改名字、切信道、测试模式结束都已收口到这个 helper。

**重启广播必须延迟执行**：角色层停止广播是异步的，`GAP_END_DISCOVERABLE_DONE_EVENT` 会在收尾时把使能位清零（`AdvertOffTime == 0` 时角色层强制 `gapRole_AdvEnabled = FALSE`）。如果在同一次调用里同步做“停→改参数→开”，随该事件到达的清零动作会覆盖刚刚置位的使能位，设备停在 WAITING 状态、不再广播。因此 `Peripheral_ApplyAdvVisibility()` 现在只做停止和参数设置，真正的重启通过 `SBP_ADV_RESTART_EVT` 延迟约 200 ms 执行；期间若建立了新链路则跳过本次重启，由该链路的断开路径重新应用策略。

## 5. 连接管理

- `HAL/include/config.h` 中 `PERIPHERAL_MAX_CONNECTION=1`，应用只维护一个 `peripheralConnList`。
- 所有通知和 CH9329 响应都发往 `peripheralConnList.connHandle`。
- 非分享窗口下，第二个连接建立时 `Peripheral_LinkEstablished()` 会立即调用 `GAPRole_TerminateLink()` 拒绝新连接。
- WCH 栈有 `GAPROLE_CONNECTED_ADV` 状态，但“连接中还能广播”不等于“能稳定接第二台”。

曾实测把 `PERIPHERAL_MAX_CONNECTION` 改为 2，编译通过且静态内存几乎不变（链接期 bss 不变，开销在 `BLE_MEMHEAP_SIZE=8192` 的运行时堆里）。但没有解决以下问题，故未采用：

1. 应用层单连接状态需要改成连接表；
2. 两台同时连上会争抢 HID 上报通道，需要 owner 仲裁；
3. 白名单和 `NO_PAIRING` 两道闸门仍然存在；
4. 3 连接下运行时堆是否够用必须上板验证。

## 6. CH9329 安全命令 `0x22`

| 子命令 | 功能 | 请求载荷 | 应答 | 权限 |
| --- | --- | --- | --- | --- |
| `0x01` | 打开配对窗口（已废弃） | — | `E2` | — |
| `0x02` | 出厂重置安全参数 | 无 | status，随后重启 | USB 或加密 BLE |
| `0x03` | 读取 bond 状态 | 无 | status, count, max_bonds | USB / BLE |
| `0x04` | 设置配对 PIN | 6 字节 ASCII | status | USB 或加密 BLE |
| `0x05` | 设置 bond 上限 | 1 字节 1..4 | status | 仅 USB |
| `0x06` | 读取 bond 上限 | 无 | status, max_bonds | USB / BLE |
| `0x07` | 读取有效 PIN | 无 | status + 6 字节 ASCII | USB 或加密 BLE |
| `0x08` | 设置配对后可见性 | 1 字节 0/1 | status | 仅 USB |
| `0x09` | 读取配对后可见性 | 无 | status, visibility | USB / BLE |
| `0x0A` | 生成一次性邀请码 | 2 字节 TTL（30..600 s） | status + 6 字节 ASCII + TTL | USB 或加密 BLE |
| `0x0B` | 取消邀请码 | 无 | status | USB 或加密 BLE |
| `0x0C` | 查询邀请码状态 | 无 | status, active, TTL 余量 | USB 或加密 BLE |

消歧规则：`0x22` 也用于 BLE-Eth ECM IP 命令，其载荷形状为 1/9/13/21 字节。上述新子命令的请求长度为 1、2 或 3 字节，不与已知形状冲突。

## 7. 设备分享机制

### 7.1 当前实现：邀请码 + 自动交接（延迟换绑）

`0x22 0x0A` 把控制权一次性交出去。生成邀请码（RAM 中的 6 位随机码，TTL 钳位 30..600 秒）的同时：

1. 把配对模式刷回 `WAIT_FOR_REQ`，可见性按“邀请有效期内强制开放”执行（`GAP_FILTER_POLICY_ALL` + advData 带全名）；
2. 约 400 ms 后（保证 `0x0A` 应答先离开旧链路）断开当前链路；
3. 新手机在 TTL 内连接。**连接建立时**（`Peripheral_LinkEstablished`）通过缓存的对端地址区分身份：旧机重连会被直接拒绝（窗口期内不能抢回唯一连接槽位）；其他对端视为受邀手机，**立即擦除旧 bond**——此时配对尚未开始（安全请求在数个 tick 后才触发），因此不会有 NV 操作落在 SMP 进行中；
4. 配对开始（`GAPBOND_PAIRING_STATE_STARTED`）时仅在 `bondCount >= max_bonds` 时兜底擦除（正常路径下此时表已空，不会执行）；
5. 配对成功（`BONDED`）后邀请码被消费，按原配置恢复可见性策略（连接中延后到断连执行）。

**窗口期内的行为**：旧机重连会被拒绝，直到邀请被取消（仅 USB 可用——旧链路已断，BLE 通道发不了 `0x0B`）或 TTL 到期。**取消与过期都可逆**：新机尚未连接时 bond 一直保留，旧机随后可直接重连；新机一旦连接，旧 bond 即被擦除，从那一刻起不可逆。

兜底逻辑：

- 邀请码有效期内，`Peripheral_RefreshPairingMode()` 和 `Peripheral_ApplyAdvVisibility()` 强制开放策略，`PasscodeCB()` 也只认邀请码，旧机无法用固定 PIN 抢占窗口。
- 身份判定：每次连接建立时缓存对端地址（`g_owner_addr`）；邀请有效期内，匹配该地址的重连视为旧机抢回（拒绝），不匹配的视为受邀手机（擦 bond 并放行）。iOS 地址轮换后旧机的重连可能被判为受邀手机——此时其 bond 已被擦除，需等 TTL 到期后用固定 PIN 重新配对。
- 竞态：新机在旧链路断开前就连上（第二个连接），走 takeover 分支采纳新链路、断开旧链路，同样先擦 bond。
- TTL 到期（周期任务检测）清除邀请码并恢复正常策略；`0x0B` 取消会同时撤销已排定的断链事件。
- 出厂重置同样清除邀请码。

历史方案（已废弃）：早期实现只在“连接中”尝试重开广播（CONNECTED_ADV），让第二台手机扫描并接管。该方案因单连接槽位、`NO_PAIRING` 和白名单三道闸门实际不可用，已由上述自动交接取代。中间版本曾在生成邀请码时立即擦除全部 bond，导致“取消分享后旧机连不上”，已改为延迟换绑。

### 7.2 行为时序

```mermaid
sequenceDiagram
    participant Host as USB/旧机
    participant FW as 固件
    participant Old as 旧手机
    participant New as 新手机

    Host->>FW: 0x22 0x0A + TTL
    FW->>FW: 生成邀请码（保留旧 bond）, 刷开放策略
    FW-->>Host: status + 邀请码 + TTL
    Note over FW: 延迟约 400 ms, 保证回包先发出
    FW->>Old: 断开链路
    New->>FW: 扫描并连接
    FW->>FW: 识别为新机（非旧机地址）, 擦除旧 bond
    FW->>New: 要求配对, PasscodeCB 返回邀请码
    New->>FW: 提交邀请码
    FW->>FW: 配对成功, 消费邀请码, 应用配置的可见性
    FW->>New: 正常控制链路
```

实现要点：

1. `Peripheral_BeginShareHandover()` 刷新配对模式后，有链路则调度 `SBP_SHARE_DISCONNECT_EVT`（约 400 ms，`GAPRole_TerminateLink`，不复位系统），无链路则立即刷新可见性。**不在此时擦除 bond**。
2. 每次连接建立时在 `AdoptConnection` 缓存对端地址；邀请有效期内，旧机地址的重连被拒绝（窗口期内不能抢回），其他对端在 `LinkEstablished` 里**连接时擦除 bond**——早于 SMP 启动，配对过程中不再有 NV 操作。
3. `PairStateCB` 的 `STARTED` 分支仅在 `bondCount >= max_bonds` 时兜底擦除（正常路径为 no-op）。
4. 邀请有效期内 `PasscodeCB()` 始终返回邀请码，旧机无法用固定 PIN 抢占窗口。
5. `0x0B` 取消同时撤销已排定的断链；取消或 TTL 到期（周期任务检测）清除邀请码并恢复策略，旧机随后可重连（bond 未被擦时）。
6. 新机 `BONDED` 成功后才清除邀请码并刷新可见性；连接中的刷新照旧延后到断连执行。
7. 广播重启统一走 `SBP_ADV_RESTART_EVT` 延迟执行（见第 4.2 节），避免停止广播的异步清零把使能位覆盖掉。

取舍说明：

- 换绑不可逆：邀请码一旦生成，旧 bond 即被擦除；若新机始终不出现，`0x0B` 只能关闭窗口，不能恢复旧 bond。
- 延迟 400 ms 是经验值；若 BLE 通知有积压，需调到 800 ms。
- `GAPBOND_ERASE_ALLBONDS` 是否异步需要上板确认，必须确保 `GAPBOND_BOND_COUNT` 读到 0 后再应用可见性策略。

## 8. 故障排查

| 现象 | 最可能原因 | 检查方式 |
| --- | --- | --- |
| 手机完全扫不到设备 | 广播未开启；或 `visibility=1` 且已有 bond 时 advData 隐藏了名字 | `0x22 0x09` 读可见性；用 nRF Connect 看是否有 FFF0 UUID |
| 能扫到但连接被拒 | `GAP_FILTER_POLICY_WHITE` 且设备不在白名单 | 关闭可见性限制或生成邀请码 |
| 连上但无法配对 | `pairMode=NO_PAIRING`（bond 槽位已满） | `0x22 0x03` 看 bond 数；临时把 `max_bonds` 调大 |
| 配对码错误 | 邀请码已过期或已被消费；或固定 PIN 被改过 | `0x22 0x0C` 查邀请码；`0x22 0x07` 读有效 PIN |
| 分享时新机始终扫不到 | 固件过旧，仍在走已废弃的“连接中重开广播”方案 | 升级到自动交接固件：生成邀请码后旧机应自动断开，设备以全名广播 |
| 改名或切信道后名字策略失效 | 绕过统一广播刷新函数 | 确认所有路径都调用 `Peripheral_RefreshAdvVisibility()` |
| 断开后设备彻底不再广播 | 停止广播与重启广播之间被 `GAP_END_DISCOVERABLE_DONE_EVENT` 清掉了使能位（已在 2026-12-02 修复：重启延迟到 `SBP_ADV_RESTART_EVT`） | 升级固件；复现时观察 LED 是否停在断开色 |

LED 状态约定：0=未初始化，1=广播，2=已连接，3=断开，4=错误，5=配对成功瞬间，6=配对失败瞬间。

## 9. 测试矩阵

| 编号 | 场景 | 预期 |
| --- | --- | --- |
| T1 | 未配对时任何手机可扫描、可配对 | 默认 PIN 666666 可用 |
| T2 | `visibility=1`，bond 已存在，已绑定手机重连 | 自动重连成功 |
| T3 | `visibility=1`，bond 已存在，陌生手机扫描 | advData 无名字；白名单策略生效 |
| T4 | `0x22 0x05` 把上限设为 4 | 第四台之后才拒绝新配对 |
| T5 | `0x22 0x04` 设置 PIN 后掉电重启 | 新 PIN 生效 |
| T6 | `0x22 0x08` 设置可见性后改名 | 名字策略仍生效，不泄漏到 advData |
| T7 | `0x22 0x0A` 生成邀请码，旧机在线 | 回包先返回，旧机随后自动断开 |
| T8 | 新机在 TTL 内用邀请码配对 | 配对成功，旧 bond 已清除 |
| T9 | 新机输错码后重试 | TTL 内仍可用同一邀请码 |
| T10 | `0x0B` 或 TTL 到期 | 邀请码失效；旧 bond 保留，旧机可直接重连 |
| T11 | `visibility=1`，新机配对后断开 | 白名单 + 隐藏名字恢复，第三台被拒 |
| T12 | 出厂重置 | bond、PIN 覆盖、槽位、可见性、邀请码全部回默认 |

## 10. 参考

- `docs/ble-pairing-design.md`：设计决策与原始测试矩阵
- `docs/ch9329-communication-protocol.md`：命令协议与字节格式
- `docs/pairing_code_guide.md`：配对码使用指南
- `docs/ble-pairing-security-user-guide.md`：面向用户的操作指南
