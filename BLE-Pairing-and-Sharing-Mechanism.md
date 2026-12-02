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

- `HAL/include/config.h` 中 `PERIPHERAL_MAX_CONNECTION=2`，配套 `BLE_MEMHEAP_SIZE=10240`（build/makefile）。第二个连接槽位是分享交接的基础：**受邀手机随时可以连接，不受旧机是否在线影响**。
- 应用层仍以 `peripheralConnList` 跟踪“当前主连接”；分享接管（`Peripheral_LinkEstablished()` 的 takeover 分支）在新机连接那一刻采纳新 handle 并断开旧 handle，通知与应答随之切换到新链路。BLE-Eth 隧道层本就按 `BLE_ETH_MAX_CONNECTIONS=2` 设计。
- 非分享状态下，第二个连接建立时会被立即断开（保持单租户语义）。
- 曾实测 `PERIPHERAL_MAX_CONNECTION=2` 配 8 KB 堆：链接期 bss 几乎不变（开销在运行时堆），因此把堆提升到 10 KB（bss +2 KB，RAM 约 84.3%）。**待台架确认**：双链路并存时堆是否充足、WCH ROM 在连接中发起的广播是否为可连接广播（这决定新机能否在旧机在线时扫到并连上）。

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

### 7.1 当前实现：邀请码 + 双连接热接管（事件驱动，无时序假设）

`0x22 0x0A` 把控制权交出去。生成邀请码（RAM 中的 6 位随机码，TTL 钳位 30..600 秒）的同时：

1. 把配对模式刷回 `WAIT_FOR_REQ`（邀请有效期内强制兜底）；
2. **旧机保持连接不动**，在活链路上重开广播：`Peripheral_OpenShareAdvertising()` 先写 `GAP_FILTER_POLICY_ALL` 和带全名的广播载荷，再做一次 `ADVERT_ENABLED` 的 FALSE→TRUE 切换进入 `CONNECTED_ADV`。角色层只在下次 `MakeDiscoverable` 时套用这些参数，全部同步完成，没有任何“等 X 毫秒”；
3. 受邀手机在 TTL 内随时扫描、随时连接——协议栈为它保留了第二个连接槽位；
4. **新机连接那一刻**（`Peripheral_LinkEstablished` takeover 分支）：采纳新链路 → 擦除旧 bond（对端地址与缓存的旧机地址不匹配时）→ 断开旧链路。三步由同一个连接事件驱动，事件顺序即执行顺序；
5. 随后的配对由固件主动发起，`PasscodeCB()` 返回邀请码；`BONDED` 成功后邀请码被消费、分享广播关闭，可见性策略按配置恢复（连接中延后到断连执行）。

为什么这样没有时序竞争：旧机断开不是定时器驱动的，而是“新机连接”这一个事件触发的。手机快慢只影响新机何时到来，不影响交接的正确性；旧机在窗口期内掉线（用户手动断开、App 退出）也没关系——新机走空闲路径连接，擦 bond、配对，结果相同。

取消与过期：

- **旧机在线时随时可以取消**（`0x0B`）——链路还在，App 直接可发；取消会关闭分享广播并恢复原策略，bond 完好（新机尚未连接时）。
- TTL 到期由周期任务检测：关闭分享广播、清除邀请码、恢复策略。
- 新机一旦连接（擦 bond 发生在这一刻），交接进入不可逆阶段。
- 出厂重置同样清除邀请码并关闭分享广播。

身份判定：每次连接建立时缓存对端地址（`g_owner_addr`）。邀请有效期内，新连接若不匹配旧机地址则擦 bond；匹配（旧机重连）则不动 bond。iOS 地址轮换后旧机重连可能被判为受邀手机——其 bond 被擦，需在邀请过期后用固定 PIN 重新配对。

历史方案（已废弃）：①“连接中重开广播 + 接管”（单连接槽位 + `NO_PAIRING` + 白名单三道闸门，不可用）；②“发码后定时断开旧机”（400 ms 定时器 + 断链/重连竞速，不同手机快慢不一导致不可靠）。现行方案以第二个连接槽位 + 事件驱动接管取代两者。

### 7.2 行为时序

```mermaid
sequenceDiagram
    participant Host as USB/旧机
    participant FW as 固件
    participant Old as 旧手机
    participant New as 新手机

    Host->>FW: 0x22 0x0A + TTL
    FW->>FW: 生成邀请码, 刷 WAIT_FOR_REQ
    FW->>FW: 活链路上重开广播 (ALL + 全名, CONNECTED_ADV)
    FW-->>Host: status + 邀请码 + TTL
    Note over Old,FW: 旧机保持连接, 无定时断开
    New->>FW: 扫描并连接 (第二连接槽位)
    FW->>FW: takeover: 采纳新链路, 擦除旧 bond, 断开旧链路
    FW->>New: 要求配对, PasscodeCB 返回邀请码
    New->>FW: 提交邀请码
    FW->>FW: 配对成功, 消费邀请码, 关闭分享广播
    FW->>New: 正常控制链路
```

实现要点：

1. `Peripheral_BeginShareHandover()` 只做两件事：刷配对模式 + 在活链路上重开广播；**没有断链定时器**。
2. `Peripheral_OpenShareAdvertising()` 先写策略/载荷再做 `ADVERT_ENABLED` 的 FALSE→TRUE 切换；角色层在下次 `MakeDiscoverable` 时套用，同步无竞态。需要 `PERIPHERAL_MAX_CONNECTION>=2`。
3. `Peripheral_LinkEstablished()` 在 `AdoptConnection()` **之前**快照对端地址（否则缓存已被新机覆盖）；非旧机对端连接时擦除 bond，早于 SMP 启动。
4. 旧链路的断开只发生在 takeover 分支里，由新机连接这一个事件触发。
5. `PairStateCB` 的 `STARTED` 分支仅在 `bondCount >= max_bonds` 时兜底擦除（正常路径为 no-op）。
6. 邀请有效期内 `PasscodeCB()` 始终返回邀请码；`RefreshPairingMode()`/`ApplyAdvVisibility()` 强制开放策略。
7. 取消（`0x0B`，旧机在线时 App 可直接发）、TTL 到期、出厂重置都会走 `Peripheral_CloseShareAdvertising()` + 策略刷新。
8. 无链路时的广播重启仍走 `SBP_ADV_RESTART_EVT` 延迟执行（见第 4.2 节）；活链路上的分享广播不经过该路径。

台架待验证项：

- WCH ROM 在连接中发起的广播是否为**可连接**广播（若为 NONCONN，新机能扫到但连不上——那样就要退回“发码即断链”的方案并接受一次时序假设）；
- 双链路并存期间 10 KB 堆是否充足（两台各挂 GATT 订阅 + BLE-Eth 隧道时）。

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
