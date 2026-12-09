# Sharing Your KVM: Invite Codes and Multi-Phone Pairing

**Applies to:** KeyMod (KeyMod Plus and KeyMod Mini) running firmware that
supports the invite code and the handover window. Other Openterface KVM models
with Bluetooth LE may support it in a future release. KVM-GO builds ship
without Bluetooth, so this guide does not apply to them.

This guide explains how to let another phone use your KVM **without giving
away your permanent pairing code**, and how several phones can share the same
KVM. It is written for end users.

## At a glance

| Item | Value | Notes |
| --- | --- | --- |
| Invite code format | 6 digits, `000000`–`999999` | Shown once when issued; not stored anywhere |
| Code lifetime | 30–600 seconds (default 300) | Set when the code is issued; expires automatically |
| Code uses | Once | Consumed as soon as a phone pairs successfully with it |
| Fixed PIN | Always available | Pairing always accepts the preset PIN (factory `666666`) too |
| Bond slots | 2 by default | Two phones can be paired and connected at the same time |
| Handover window | 30 s when issuing an invite; 10–60 s on demand | Short period when the device advertises openly for the new phone |
| Effect on existing pairing | **Never erased** | Sharing never removes the previous phone's pairing |

## 1. What you can do

- **Shared control:** two phones can each be paired and connected at the same
  time. Both stay bonded; the second phone is added with the fixed PIN or a
  one-time invite code.
- **No permanent handover risk.** Sharing used to erase the previous phone's
  pairing. It does not anymore: adding a phone never touches existing
  pairings.

## 2. Why the old phone disconnects briefly

A Bluetooth peripheral that is already connected can only send a
**non-connectable** advertisement on this chip — phones either cannot see it
at all (iOS filters on connectability) or cannot connect to it. So letting a
new phone in always requires a short moment with **no connection active**.
The firmware automates exactly that, in a window you control:

1. **Issuing an invite code opens the window automatically** (30 seconds):
   the KVM answers the command, drops your link ~0.4 s later, and advertises
   openly and connectably.
2. The new phone scans, connects, and pairs with the invite code or the fixed
   PIN.
3. Pairing done: the window closes, the invited phone keeps a slot, and your
   phone simply **reconnects** — now two phones are online together.

If the new phone never shows up, the window expires on its own, the KVM
returns to its normal advertising policy, and your phone reconnects as if
nothing happened. Nothing is erased, ever.

## 3. Sharing, step by step

1. On the phone that currently owns the KVM, open the companion app and go to
   **Pairing & Security**.
2. Tap **Issue invite code**. The app shows a six-digit code and its
   expiration time. **The KVM disconnects your phone right away and starts
   advertising** — this is expected.
3. Send the code to the other person by any channel (chat, AirDrop — it is
   just a six-digit number, valid a few minutes, usable once). Without this
   step the new phone can still pair with the fixed PIN.
4. On the other phone, open Bluetooth settings and select the KVM (default
   name `KeyMod`) while the window is open. Enter the **invite code** (or the
   fixed PIN) in the pairing dialog.
5. When pairing succeeds, reconnect your phone from the app. Both phones are
   now connected at the same time.

**Order matters.** The invite code and the handover command are only accepted
over an encrypted Bluetooth link or USB, so issue them while your phone is
still connected. If the window closes before the other phone had its chance,
the app can open it again (the code stays valid until it expires).

## 4. What the timers do

| Timer | Controls | Behaviour |
| --- | --- | --- |
| Invite code TTL (30–600 s) | The code | Wrong entries do not consume it; a successful pairing consumes it; expiry removes it. The handover window can be re-opened while it is valid. |
| Handover window (30 s default; 10–60 s on demand) | The open advertising period | While open, the previous phone's reconnects are refused by design (so it cannot occupy the advertising moment). When it lapses, normal policy resumes and the previous phone reconnects. |

## 5. Limits and good-to-know

- **The invited phone is a guest.** It can control the KVM, but it cannot
  re-share it, read or change the pairing code, rename the device, change the
  network settings, erase the device, or reboot it. Those commands are refused
  over Bluetooth as soon as the guest is paired; manage a shared device over
  USB (or with the 5-second BOOT reset). See
  [Guest Authority Gating](Guest-Authority-Gating).
- **Keep the invite code private for its lifetime.** Anyone who sees it within
  the time limit can pair first, because the first successful pairing
  consumes it. The fixed PIN always works as a fallback.
- **Bond slots:** 2 by default (configurable 1–4 over USB). Adding a third
  phone requires raising the limit or removing a pairing first.
- **Connection slots:** 2. A third simultaneous connection is refused.
- **While the window is open the previous phone cannot reconnect.** It is
  short (≤60 s) and issuing the invite is what opens it; once the window has
  dropped your link, cancellation over Bluetooth is no longer possible — wait
  out the window, or use the USB command in Appendix A.
- **iOS does not let an app fill in the system pairing dialog.** The invite
  code must be typed manually by the person receiving it.

## 6. FAQ

**Does the invite code change my permanent PIN?**
No. Your PIN stays exactly as it was. The invite code only takes its place
while it is valid.

**Why does my phone disconnect right after issuing the invite?**
That is the handover window working: the KVM drops your link so it can
advertise in a way the new phone can actually join. Reconnect after the new
phone finished pairing — both of you can then be online at the same time.

**Can I reuse a code to add another phone later?**
No. Each code works for exactly one successful pairing. Issue a new one each
time. The fixed PIN, however, always works.

**What if the invited phone enters a wrong code?**
Pairing fails and the code remains valid until it expires, so they can retry.
The handover window may have lapsed in the meantime — open it again from the
app (the code is still usable until it expires).

**Why can't the other phone see the KVM at all?**
The handover window must be open. While your phone stays connected the KVM
can only send non-connectable advertising, which phones do not offer to
connect to. Issuing an invite opens the window automatically; the app can
also open it on demand.

**Why does my phone keep failing to reconnect during sharing?**
The handover window is open — the KVM refuses your reconnects on purpose so
the invited phone gets its chance. Wait for the window to expire (at most
60 seconds), or cancel via USB.

**Can two phones control the computer at the same time?**
Yes. Both connected phones receive the device's notifications; the tunnel
(control data path) follows the first-connected phone.

## Appendix A: Advanced USB commands (integrators)

These are for recovery and integration only. Normal users do not need them.
Send a CH9329 frame to the KVM's USB serial port. All multi-byte values are
little-endian.

| Action | Command frame |
| --- | --- |
| Raise pairing limit to 4 | `57 AB 00 22 02 05 04 2F` |
| Read pairing status | `57 AB 00 22 01 06 2B` |
| Issue invite, TTL 300 s (opens the handover window automatically) | `57 AB 00 22 03 0A 2C 01 5E` |
| Open handover window, 30 s (no new code) | `57 AB 00 22 02 0D 1E 4B` |
| Cancel invite / window | `57 AB 00 22 01 0B 30` |
| Read invite status | `57 AB 00 22 01 0C 31` |

The last byte in each frame is a checksum (the sum of all preceding bytes,
modulo 256); the values above are ready to send as written. For the invite
command, TTL is 2 bytes little-endian: `2C 01` is 300 seconds. For the window
command, the payload byte is the window length in seconds (clamped to
10–60). A `0x0A` reply contains the six-digit code followed by the TTL; a
`0x0C` reply contains an active flag, the remaining seconds, and the window
state.

Factory reset (BOOT button held about 5 seconds, or the app's reset action)
erases every pairing and invalidates any outstanding invite and window.
