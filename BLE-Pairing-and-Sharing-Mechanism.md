# BLE Pairing, Visibility and Sharing Mechanism

This page documents how the KeyMod firmware handles BLE pairing, bond
management, advertising visibility, the one-time invite code and multi-phone
sharing. It reflects the code state as of 2026-12-02.

## 1. Terms and scope

| Term | Meaning |
| --- | --- |
| Central | The device that initiates the connection — usually a phone or PC |
| Peripheral | This firmware's BLE role, the KVM controller |
| Bond | The long-term keys (LTK/IRK …) saved to flash after successful pairing |
| max_bonds | Configured bond-slot limit, range 1..4, default **2** |
| White list | Link-layer filter table; only listed addresses may scan/connect, depending on the filter policy |
| Resolving list | Stores peer IRKs so rotating private addresses (iOS/Android RPA) can be recognised |
| advData | Advertising payload, visible to passive scanning |
| scanRspData | Scan response payload, returned only after an active scan request |
| Connection slots | Simultaneous peripheral links supported by the stack: currently **2** |
| Handover window | Short open-advertising period (10..60 s) opened by `0x22 0x0D` — or automatically by issuing an invite code — during which a second phone can join |

Key source locations:

- `APP/ble_pair_config.c/.h` — flash-persisted pairing configuration
- `APP/peripheral.c` — GAP role, advertising policy, pairing callbacks, CH9329 security commands
- `APP/include/peripheral.h` — TMOS event definitions
- `HAL/include/config.h` — `PERIPHERAL_MAX_CONNECTION` build setting

## 2. Overall state machine

```mermaid
flowchart TD
    A[Boot / advertising] --> B{Central connects}
    B -- rejected --> A
    B -- accepted --> C[Link established, connHandle recorded]
    C --> D[Security request after 4 ms]
    D --> E{bondCount < max_bonds?}
    E -- no --> H[pairMode = NO_PAIRING; bonded phones reconnect with stored LTK]
    E -- yes --> I[pairMode = WAIT_FOR_REQ]
    I --> K[New device triggers pairing]
    K --> L[PasscodeCB returns invite code or fixed PIN]
    L --> M[Pairing succeeds, bond written]
    M --> N[Connected]
    N --> O[Disconnected]
    O --> P[Advertising rebuilt per visibility policy]
    P --> A
```

Notes:

1. The firmware requests encryption immediately after the link is created; a
   bonded phone encrypts within one connection event, an unpaired phone gets
   its PIN prompt right away.
2. CH9329 security commands over BLE are only accepted on an encrypted link;
   USB is always available as the management path.
3. `NO_PAIRING` only blocks *new* pairing requests. Already bonded phones
   reconnect with their stored LTK and are never affected.

## 3. Pairing configuration and flash record

### 3.1 PIN and slots

- Factory PIN: `666666`.
- `0x22 0x04` sets an override PIN, 0..999999, exactly six ASCII digits.
- `GetEffectivePin()` returns the override if set, otherwise the factory PIN.
- `max_bonds` is set with `0x22 0x05` (USB only), range 1..4; **default 2**,
  matching `PERIPHERAL_MAX_CONNECTION=2` so two phones can share the device
  without any configuration.
- `0x22 0x03` reports the current bond count and slot limit.

### 3.2 Flash record layout

One 4 KB page at `0x0806A000`, one record per page; writes are
operator-triggered, so there is no wear levelling.

| Offset | Field | Notes |
| --- | --- | --- |
| 0x00 | magic | `0x50454C42`, ASCII `BLEP` |
| 0x04 | record_version | fixed 1 |
| 0x05 | max_bonds | 1..4, default 2 |
| 0x06 | has_pin_override | 0 or 1 |
| 0x07 | visibility | 0 = always visible, 1 = bonded devices only |
| 0x08 | pin_override | 0..999999, 0 when no override |
| 0x0C | sequence | incremented on every write |
| 0x10 | crc | FNV-1a over all bytes except the CRC itself |

Compatibility: the visibility byte occupies what used to be padding. Magic,
version, offsets and CRC coverage are unchanged, so older firmware can read
records written by this build, and blank/corrupt pages fall back to factory
defaults without any migration step.

### 3.3 Pairing-mode refresh

`Peripheral_RefreshPairingMode()` runs at boot, after a successful pairing
and on factory reset:

```c
pairMode = (bondCount >= BLE_PairConfig_GetMaxBonds())
             ? GAPBOND_PAIRING_MODE_NO_PAIRING
             : GAPBOND_PAIRING_MODE_WAIT_FOR_REQ;
```

Pairing is accepted exactly while a bond slot is free. With the default two
slots, the first two phones can both pair; from the third on, the limit must
be raised first (`0x22 0x05`) or an old device removed.

## 4. Advertising and visibility

### 4.1 Advertising data

`Peripheral_RebuildAdvertData()` builds both payloads from the current name:

- The first 7 bytes are Flags + 16-bit service UUID.
- With `visibility=0` the device name is included in advData; with
  `visibility=1` and at least one bond the name is removed from advData and
  kept only in scanRspData (whitelisted phones still see it).
- scanRspData always carries the name and the connection-interval range.
- Legacy advertising/scan-response is capped at 31 bytes. A 20-byte name uses
  22 bytes and the interval range 7 — the optional TX-power structure no
  longer fits, so it is dropped instead of truncating the name. The name
  limit stays at 20.

### 4.2 Visibility policy

`Peripheral_ApplyAdvVisibility()` is the single policy enforcement point and
must run with no active connection. Fixed sequence:

1. Stop advertising;
2. read bond count and configuration;
3. set `GAPROLE_ADV_FILTER_POLICY`;
4. rebuild advData / scanRspData;
5. restart advertising (deferred — see below).

| visibility | bondCount | Filter policy | Name in advData | Effect |
| --- | --- | --- | --- | --- |
| 0 (default) | any | `GAP_FILTER_POLICY_ALL` | yes | Anyone may scan and connect |
| 1 | 0 | `GAP_FILTER_POLICY_ALL` | yes | Fully open until the first bond exists |
| 1 | >0 | `GAP_FILTER_POLICY_WHITE` | no | Only whitelisted devices may scan/connect |

A live invite or an open handover window always forces the open policy: the
invited phone is not bonded yet, so a whitelist would block its scan and
connection requests.

`GAPBOND_AUTO_SYNC_WL` rebuilds the white list from the bond records on every
policy refresh; `GAPBOND_AUTO_SYNC_RL` keeps the resolving list in sync so
rotating private addresses still match.

**Restarting advertising must be deferred.** Stopping is asynchronous in the
role layer: `GAP_END_DISCOVERABLE_DONE_EVENT` clears the enable bit when
`AdvertOffTime == 0`. A synchronous stop→set→start would have that event
arrive afterwards and wipe the enable bit, leaving the device permanently
silent. The restart therefore runs ~200 ms later via `SBP_ADV_RESTART_EVT`;
if a link came up meanwhile the restart is skipped and the disconnect path
re-applies the policy.

## 5. Connection management

- `PERIPHERAL_MAX_CONNECTION=2` (`HAL/include/config.h`), with
  `BLE_MEMHEAP_SIZE=10240` (build/makefile).
- The app tracks two links: the **primary** (`peripheralConnList`, owning the
  BLE-Eth tunnel, parameter updates, RSSI polling and MTU state) and the
  **shared-control peer** (`g_second_conn_handle`, handle only).
- USB→BLE serial notifications go to **both** links: the primary send drives
  the retry path, the shared-control copy is best-effort. The BLE-Eth tunnel
  itself uses only the primary link.
- When the primary link dies and the shared-control peer survives, the peer
  is **promoted**: it becomes primary, MTU/parameter caches reset, and the
  dead tunnel state is dropped (`BLE_Eth_OnLinkLost()`).
- A third simultaneous connection (slots full) is terminated immediately.

### 5.1 ROM hard constraint — why connected advertising never works

Verified against the TI-derived role layer source and confirmed on hardware:

> While a link exists, the role's `START_ADVERTISING_EVT` forces the
> advertising type to `GAP_ADTYPE_ADV_NONCONN_IND` — non-connectable,
> undirected. Scanners may see the payload, but no central can connect
> through it, and phones that filter on connectability (iOS settings, most
> apps) do not show it at all.

Consequence: **"the old phone stays connected while the new phone connects"
is physically impossible on this chip.** Any second phone can only join
while the device is fully idle. That is exactly what the handover window
automates.

## 6. CH9329 security commands `0x22`

| Sub-cmd | Function | Request payload | Response | Allowed origin |
| --- | --- | --- | --- | --- |
| `0x01` | Open pairing window (deprecated) | — | `E2` parameter error | — |
| `0x02` | Factory reset security | none | status, then reboot | USB or encrypted BLE |
| `0x03` | Bond status | none | status, count, max_bonds | USB / BLE |
| `0x04` | Set pairing PIN | 6 ASCII digits | status | USB or encrypted BLE |
| `0x05` | Set bond limit | 1 byte, 1..4 | status | USB only |
| `0x06` | Read bond limit | none | status, max_bonds | USB / BLE |
| `0x07` | Read effective PIN | none | status + 6 ASCII digits | USB or encrypted BLE |
| `0x08` | Set post-pairing visibility | 1 byte, 0/1 | status | USB only |
| `0x09` | Read post-pairing visibility | none | status, visibility | USB / BLE |
| `0x0A` | Issue one-time invite **and open the handover window** | 2-byte TTL (30..600 s) | status + 6 digits + TTL | USB or encrypted BLE |
| `0x0B` | Cancel invite / handover window | none | status | USB or encrypted BLE |
| `0x0C` | Invite status | none | status, active, TTL left, window open (u8) | USB / BLE |
| `0x0D` | Open the handover window | 1 byte, seconds (10..60, clamped) | status, effective seconds | USB or encrypted BLE |

Disambiguation: `0x22` is also used by the BLE-Eth ECM IP commands (payloads
of 1/9/13/21 bytes). The sub-commands above use 1, 2 or 3 bytes and do not
collide with those shapes.

## 7. Multi-phone sharing (invite code / fixed PIN + handover window)

### 7.1 Design constraint

The goal: every phone can pair with either the fixed PIN or a one-time
invite code; several phones can be bonded and connected; control is shared.
One ROM fact drives the whole design (section 5.1): a second phone can only
connect while the device is idle. So adding a phone is necessarily
"disconnect the old link → advertise openly → new phone connects and pairs →
old phone reconnects (second slot)".

### 7.2 Pairing credentials: fixed PIN or one-time invite

- **Fixed PIN** — always available. `PasscodeCB()` returns the preset PIN
  whenever no invite is live.
- **One-time invite** — `0x22 0x0A` generates a 6-digit random code plus TTL
  (30..600 s). It is **consumed by the first successful pairing** (`BONDED`
  clears it); wrong entries do not consume it and it stays retryable within
  the TTL. While an invite is live, advertising is forced open and the
  pairing mode is forced to `WAIT_FOR_REQ`, with the device name back in the
  advertising payload. **Issuing the code automatically opens the handover
  window** (section 7.3).

Both credentials mix freely: pair with the code when one was issued, or with
the fixed PIN otherwise. The only gate is the bond-slot rule.

### 7.3 The handover window

Opening the window (invite command with default 30 s, or `0x22 0x0D` with an
app-supplied 10..60 s):

1. The expiry time is recorded; **no bond is ever erased**.
2. With a link up, the old link is dropped ~400 ms after the command response
   has left (`SBP_SHARE_DISCONNECT_EVT`; 400 ms is the transport bound for
   letting the answer escape, not a timing guess — the old phone sees a normal
   disconnect). **Keeping the old link while a second phone connects is not
   possible on this ROM**: legacy advertising during a connection is forced to
   non-connectable (phones do not show or connect to it), and the BLE 5.0
   extended-connectable experiment also failed on hardware (Android could not
   connect either, same as iOS). The reference manual confirms the BLE 5.3
   block is ROM-only (reserved memory region, no link-layer register
   documentation), so there is no way around the role layer.
3. With no link, advertising refreshes immediately — forced open (full name +
   `GAP_FILTER_POLICY_ALL` + connectable) and at the spec-minimum 20 ms
   advertising cadence (`HANDOVER_ADV_INTERVAL`; the normal policy runs at
   50 ms) so phones find the device in one or two scan sweeps. A unified
   `Peripheral_CloseHandoverWindow()` restores the cadence and pairing mode.
4. **The last 3 seconds of the window fast-blink the LED** (`SBP_WINDOW_WARN_EVT`):
   blue on the RGB ring, rapid blink on KeyMod's PWM LED, so both people see
   the deadline approaching.
5. **The previous owner's reconnects are refused during the window:**
   `LinkEstablished()` recognises the peer from the cached owner address and
   disconnects it immediately — the only reliable rejection the ROM offers,
   with no timing dependency. Any other peer (the invited phone) is accepted.
6. **Window expiry** (checked by the periodic task, which stays armed while
   idle during the window): the window closes and the normal visibility
   policy resumes. The old phone's app auto-reconnects and everything is back
   to normal. The invite survives until its TTL, so the window can be opened
   again with `0x0D`.
7. **The invited phone pairs successfully** (`BONDED`): the invite is
   consumed and the window closes immediately — the owner's reconnect is no
   longer refused, and both phones now sit on the two slots in shared-control
   mode.
8. **Cancel** (`0x0B`: clears the invite, closes the window and revokes a
   scheduled disconnect. Note that once the window has dropped the old link,
   BLE can no longer deliver `0x0B` — cancellation then requires USB or
   simply waiting out the window.

No step guesses timing. The only constant delay (400 ms) is the transport
bound for letting the response leave. Everything else is event-driven
(connect, pairing complete, window expiry); phone speed changes *when* events
happen, never *whether* the mechanism works. The owner can never be locked
out for long: the window is ≤60 s, user-triggered, and self-restoring.

Time base: the TMOS system clock counts 0.625 ms ticks (1600/s). Window and
invite TTL conversions go through `TMOS_TICKS_PER_SEC` — an earlier `×1000`
unit bug made a 30 s window last only 18.75 s, fixed 2026-12-03.

### 7.4 Sequence

```mermaid
sequenceDiagram
    participant Host as USB / host
    participant FW as Firmware
    participant Old as Previous phone
    participant New as New phone

    Host->>FW: 0x22 0x0A + TTL
    FW-->>Host: status + 6-digit invite + TTL
    FW->>FW: handover window opens (default 30 s)
    FW->>FW: old link dropped ~400 ms later (connected advertising is not possible)
    Old->>FW: link disconnected
    FW->>FW: idle legacy advertising (full name, open policy, connectable)
    New->>FW: scans, connects; pairing with invite or fixed PIN
    FW->>FW: BONDED → invite consumed, window closed
    Old->>FW: old phone reconnects (second slot)
    Note over Old,New: both phones online, shared control
```

Degraded path when the new phone never shows up: the window expires → normal
advertising policy resumes → the old phone reconnects → back to the initial
state, at the cost of the window duration only.

### 7.5 Two links at once

With both phones connected, the primary link owns the BLE-Eth tunnel and all
link-level state; USB→BLE notifications fan out to both links (best-effort on
the shared-control peer). When the primary dies, the shared-control peer is
promoted automatically. Security requests (`SBP_SECURITY_REQ_EVT`) cover both
links, so a bonded shared-control peer encrypts immediately and an unpaired
one gets its PIN prompt.

## 8. Troubleshooting

| Symptom | Most likely cause | How to check |
| --- | --- | --- |
| Phone cannot see the device at all | Advertising off; or `visibility=1` with bonds and the name hidden from advData | `0x22 0x09` for visibility; look for the FFF0 UUID with nRF Connect |
| Visible but connection refused | `GAP_FILTER_POLICY_WHITE` and the device is not whitelisted | Disable the visibility restriction or issue an invite |
| Connected but pairing fails | `pairMode=NO_PAIRING` — bond slots full | `0x22 0x03`; raise `max_bonds` temporarily |
| Wrong pairing code | Invite expired or already consumed; or the fixed PIN was changed | `0x22 0x0C`; `0x22 0x07` |
| New phone cannot see the device during sharing | Window not open or already expired — a connected device can only send non-connectable advertising | Issuing `0x22 0x0A` opens the window automatically (the old phone disconnects first); `0x0C` shows the window state, `0x0D` re-opens it |
| Previous phone cannot reconnect during sharing | Owner reconnects are refused by design while the window is open | Wait for expiry (≤60 s) or cancel via USB `0x0B` |
| A third phone cannot connect | Bond slots and/or connection slots full (2 by default each) | `0x22 0x03` and `0x22 0x05`; connection slots are fixed |
| Device never advertises after a disconnect | The enable bit was cleared by `GAP_END_DISCOVERABLE_DONE_EVENT` between stop and restart (fixed 2026-12-02: restart deferred to `SBP_ADV_RESTART_EVT`) | Update firmware; observe whether the LED freezes on the disconnected colour |

LED states: 0 = uninitialised, 1 = advertising, 2 = connected, 3 = disconnected,
4 = error, 5 = pairing succeeded (flash), 6 = pairing failed (flash).

## 9. Test matrix

| # | Scenario | Expected |
| --- | --- | --- |
| T1 | Unpaired: any phone may scan and pair | Factory PIN 666666 works |
| T2 | `visibility=1`, bond exists, bonded phone reconnects | Automatic reconnection |
| T3 | `visibility=1`, bond exists, stranger scans | advData has no name; whitelist enforced |
| T4 | `0x22 0x05` raises the limit to 4 | New pairings accepted up to the fourth phone |
| T5 | PIN set with `0x22 0x04`, then power cycle | New PIN effective |
| T6 | Visibility changed, then device renamed | Name policy still applied, no leak into advData |
| T7 | `0x22 0x0A` with the old phone connected | Response first; window opens; old phone drops ~400 ms later |
| T8 | `0x22 0x0D` re-opens the window within the TTL | Device advertises openly again |
| T9 | New phone pairs with the invite inside the window | Pairing succeeds, window closes, invite consumed |
| T10 | New phone pairs with the fixed PIN (no invite issued) | Also succeeds — credentials mix |
| T11 | Previous phone reconnects inside the window | Immediately disconnected (by design) |
| T12 | Window expires with no new phone | Normal policy resumes; old phone auto-reconnects |
| T13 | After successful pairing the old phone reconnects | Both phones online, one slot each, both notified |
| T14 | Wrong code entry, then retry | Invite still valid within TTL; wrong entries do not consume it |
| T15 | `0x0B` cancel with the window open and the old link gone | Advertising back to normal; old phone reconnects; bonds intact |
| T16 | `visibility=1`, new phone paired, then disconnects | Whitelist + hidden name restored; unbonded phones rejected |
| T17 | Both phones online; primary link drops | Shared-control peer promoted; device keeps working |
| T18 | Factory reset | Bonds, PIN override, slot limit, visibility, invite, window all default |

## 10. References

- `docs/ble-pairing-design.md` — design decisions and the original test matrix
- `docs/ch9329-communication-protocol.md` — command protocol and byte formats
- `docs/pairing-code-guide.md` — pairing-code usage guide
- `docs/ble-pairing-security-user-guide.md` — end-user operation guide
