# Guest Authority Gating

**Applies to:** KeyMod (KeyMod Plus and KeyMod Mini) with Bluetooth enabled,
running firmware dated 2026-12-09 or later. Other Openterface KVM models with
Bluetooth LE may adopt it in a future release; KVM-GO builds ship without
Bluetooth.

This page explains what a phone that joined with a **one-time invite code** (a
guest) is allowed to do, and why the restriction works the way it does.

## At a glance

| Item | Value |
| --- | --- |
| Guest | A phone bonded with a one-time invite code |
| Guest can do | Control the KVM: keyboard/mouse, BLE-ETH tunnel, read-only queries |
| Guest cannot do | Re-share, change/reset/read the pairing PIN, erase the device, rename it, change the network IP settings, reboot it |
| Enforced over | Bluetooth LE; USB is always allowed |
| Status returned on refusal | `0xE7` (CH9329 commands), `0xEA` (BLE-ETH commands) |

## The rule

```
authority over BLE  <=>  exactly one bond exists
```

- With **one bond**, the only phone that can hold an encrypted link is the
  owner, so management commands are accepted.
- With **two or more bonds**, at least one of them is a guest, and the firmware
  refuses management commands over Bluetooth.
- **USB always passes.** Plugging in a cable is proof of possession and is the
  recovery path.

Issuing an invite happens *before* the guest bonds, so the owner can still start
sharing from the phone. The device becomes "shared" only after the guest pairs.

## Why it is not based on which phone is which

The Bluetooth stack on this chip exposes no way to enumerate bonds or resolve a
phone's identity, and modern phones rotate their Bluetooth addresses. The
firmware therefore cannot reliably tell the owner's link from the guest's link.
Instead of guessing, it uses a state that is always knowable — whether a guest
bond exists — and fails closed (deny) when it cannot prove the sender is the
owner.

## Commands a guest cannot use over Bluetooth

| Command | Purpose |
| --- | --- |
| `0x22 0x02` | Factory reset (erase all phones, clear the custom PIN, reboot) |
| `0x22 0x04` | Set the pairing PIN |
| `0x22 0x07` | Read the current pairing PIN |
| `0x22 0x0A` | Issue a new one-time invite code |
| `0x22 0x0B` | Cancel an invite / handover window |
| `0x22 0x0D` | Open the handover window |
| `0x23` | Rename the device |
| `0x26` | Change the ECM network IP configuration |
| `0x31` | Reboot; payload `0x00` also resets the device name |
| BLE-ETH `SET_ECM_IP` | Change the ECM network IP configuration |
| BLE-ETH `SET_DEFAULT` | Change the default target IP/port |

Still available to a guest: keyboard and mouse reports, the BLE-ETH tunnel,
and read-only queries (`0x22 0x03/0x06/0x09/0x0C`, `0x27`, `GET_ECM_IP`,
`GET_DEFAULT`).

## For the owner

While a guest is paired, the owner's own Bluetooth link is also limited: the
same commands are refused, because the device cannot tell the two links apart.
To manage a shared device:

1. Connect the KVM by USB and use the existing commands (always allowed), or
2. Hold the BOOT button for about 5 seconds to perform a factory reset, which
   removes every pairing and restores `666666`.

**Change the PIN away from `666666` before sharing.** The factory code is
public; a guest who knows it could otherwise pair as a full owner once a bond
slot is free.

## FAQ

**Why does my own phone suddenly report "not permitted"?**
A guest is paired, so the device is in the shared state. Use USB or the BOOT
reset to change security, name or network settings.

**Does this weaken the guest's control?**
No. The guest keeps full keyboard/mouse and tunnel access; it only loses the
ability to change the device's credentials and configuration.

**Can I add a third phone later?**
Not over Bluetooth while the device is shared. Use USB, or remove the guest
first with a factory reset.

**Is this different from the fixed PIN?**
Yes. A phone that pairs with the fixed PIN (no invite window active) is a full
owner. Only invite-paired phones are guests.

## See also

- [BLE Pairing, Visibility and Sharing Mechanism](BLE-Pairing-and-Sharing-Mechanism)
  — firmware internals, command matrix and the handover flow (section 7.6).
- [Sharing & Invite Codes](One-Time-Invite-Code) — issuing and using invite
  codes.
- [BLE Pairing Code Security](BLE-Pairing-Code-Security) — the pairing code
  and factory reset for end users.
