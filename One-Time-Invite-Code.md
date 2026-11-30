# One-Time Invite Code: User Guide

**Applies to:** KeyMod (KeyMod Plus and KeyMod Mini) running firmware that
supports the one-time invite code. Other Openterface KVM models with Bluetooth
LE may support it in a future release. KVM-GO builds ship without Bluetooth, so
this guide does not apply to them.

This guide explains how to hand your KVM over to another phone **without giving
away your permanent pairing code**. It is written for end users. No special
tools are needed for the normal sharing flow.

## At a glance

| Item | Value | Notes |
| --- | --- | --- |
| Code format | 6 digits, `000000`–`999999` | Shown once when issued; not stored anywhere |
| Lifetime | 30–600 seconds (default 300) | Set when the code is issued; expires automatically |
| Uses | Once | Consumed as soon as the new phone pairs successfully |
| Stored on device | No | Held in memory only; a power cycle removes it |
| Permanent PIN | Unchanged | The invite code temporarily replaces it during sharing |
| Phones needed | Two (or one, for testing) | See section 5 for the one-phone test |

## 1. The problem it solves

By default, a KeyMod accepts **one phone at a time**. To let someone else use
it, the old workflow required you to tell them the permanent pairing code (or
reset the device so the code went back to the factory default `666666`). That
means either sharing a secret you may want to keep, or erasing your own setup.

The one-time invite code replaces that. You issue a short-lived code from the
companion app, send it to the other person by any chat or sharing method, and
they enter it in the standard iOS or Android pairing dialog. Their phone pairs
normally; **your permanent PIN is never revealed**.

## 2. What actually happens

Three things happen together when you issue an invite:

1. **A temporary code is generated.** The KVM keeps it in memory with a
   countdown timer. When the timer runs out, the code is gone.
2. **A "share window" opens.** While the code is valid, the KVM tries to keep
   advertising even though it is already connected, so the other phone can find
   it. This is a best-effort feature of the Bluetooth chip — see section 6.
3. **The next connection takes over.** Normally a second phone is rejected
   immediately. During the share window, the incoming phone is accepted and the
   previous phone is disconnected instead. The handover is complete once the
   new phone pairs.

The invite code is used **only for that one pairing**. After success it is
discarded, and the share window closes. The new phone is now the owner and can
share the device onward in the same way.

## 3. Before you start

Check these three things first. Missing any one of them is the most common
reason sharing fails.

| Requirement | Why it matters | How to check |
| --- | --- | --- |
| Firmware with invite support | Older firmware rejects the invite commands | The companion app shows "This firmware does not support invite codes yet" |
| Pairing limit of at least 2 | With the default limit of 1, a second phone cannot pair because the slot is full | In the app's Pairing & Security panel, look for "Paired phones: 1 of 2" or higher. Setting the limit is an advanced USB-only option; see Appendix A |
| Visibility set to `Always` | In `Bonded` mode a whitelist blocks new phones, so the invited phone cannot connect even with the right code | Check the visibility setting in the app; `Always` is the factory default |

## 4. Sharing, step by step

1. On the phone that currently owns the KVM, open the companion app and go to
   **Pairing & Security**.
2. Tap **Issue invite code**. The app shows a six-digit code and its expiration
   time.
3. Send the code to the other person. Share sheet, AirDrop, a message — any
   channel works, because it is just a six-digit number. It is not a password
   that protects a account; it only works for a few minutes and only once.
4. On the other phone, open Bluetooth settings and select the KVM (default name
   `KeyMod`). The KVM should appear while the share window is open.
5. When the pairing dialog asks for a PIN, enter the **invite code**, not your
   permanent PIN.
6. Pairing succeeds. The previous phone is disconnected, and the code is now
   invalid. If the other person tries the same code again, pairing fails.

**Order matters.** Issue the code while the current phone is still connected.
The issue command is only accepted over an encrypted Bluetooth link or USB, so
you cannot issue a code after disconnecting.

If the other phone cannot find the KVM while it is connected, issue the code
first, then use the old handover as a fallback: on the current phone go to
iOS Settings → Bluetooth → forget this device, and ask the other phone to scan
again. The invite code stays valid during this step.

## 5. Testing with a single phone

You do not need a second phone to verify the feature. The same phone can play
both roles in sequence:

1. Connect the phone to the KVM and issue an invite code. Note the six digits.
2. In iOS Settings → Bluetooth, forget the KVM. The app disconnects.
3. In the app, scan and connect again. When iOS asks for the PIN, enter the
   invite code. Success proves the code works.
4. To confirm it is single-use, forget the device again and try pairing with
   the **same** code. It should be rejected. Issue a new code and pairing works
   again.

## 6. What the timer does and does not do

The countdown controls **the code and the share window**, not the Bluetooth
connection itself.

| Event | Result |
| --- | --- |
| Timer expires while a phone is connected | That phone **stays connected**. Only the invite code and the share advertising stop. |
| Timer expires before the other phone connects | The other phone can no longer find the KVM through the share window. Issue a new code. |
| Timer expires after the other phone connects but before it pairs | The connection stays up, but the code is invalid, so pairing falls back to the permanent PIN. Disconnect, issue a new code, and retry. |
| Other phone pairs successfully | Code is consumed immediately; timer no longer matters. |
| KVM is power-cycled or factory reset | Code is removed from memory. Pairings remain unless a factory reset was performed. |

In short, the timer is **not a lease on the connection**. Disconnecting is
handled by separate logic and is not triggered by expiry.

## 7. Limits and good-to-know

- **This is a handover, not shared control.** While the invited phone is
  connected, the previous phone is offline. Two people cannot control the same
  computer at the same time.
- **Keep the code private for its lifetime.** Anyone who sees it within the
  time limit can pair before the intended recipient, because the first
  successful pairing consumes it.
- **Connected advertising is best-effort.** The Bluetooth stack may refuse to
  advertise while connected. If that happens, the KVM signals it with an error
  LED pattern, and the fallback in section 4 still works.
- **`Bonded` visibility is not compatible with sharing.** A whitelist cannot be
  changed while a link is active, so an unknown phone is blocked. Use `Always`.
- **iOS does not let an app fill in the system pairing dialog.** The invite code
  must be typed manually by the person receiving it. Sharing it via AirDrop
  sends the number, not the pairing itself.

## 8. FAQ

**Does the invite code change my permanent PIN?**
No. Your PIN stays exactly as it was. The invite code only takes its place
while it is valid.

**Can I reuse a code to add a second phone later?**
No. Each code works for exactly one successful pairing. Issue a new one each
time.

**What if the invited phone enters a wrong code?**
Pairing fails and the code remains valid until it expires, so they can retry.
If they enter the permanent PIN instead, that also works — but that defeats the
purpose of not revealing it.

**Why can't the other phone see the KVM at all?**
Try the fallback in section 4: issue the code, forget the device on the current
phone, and scan again. Also confirm visibility is `Always` and the pairing
limit allows another phone.

**How do I cancel a share before it expires?**
Tap **Cancel invite** in the app, or use the USB command in Appendix A. This
invalidates the code immediately and closes the share window.

## Appendix A: Advanced USB commands (integrators)

These are for recovery and integration only. Normal users do not need them.
Send a CH9329 frame to the KVM's USB serial port. All multi-byte values are
little-endian.

| Action | Command frame |
| --- | --- |
| Raise pairing limit to 2 | `57 AB 00 22 02 05 02 2D` |
| Read pairing status | `57 AB 00 22 01 06 2B` |
| Issue invite, TTL 300 s | `57 AB 00 22 03 0A 2C 01 5E` |
| Cancel invite | `57 AB 00 22 01 0B 30` |
| Read invite status | `57 AB 00 22 01 0C 31` |

The last byte in each frame is a checksum (the sum of all preceding bytes,
modulo 256); the values above are ready to send as written. For the issue
command, TTL is 2 bytes in little-endian order: `2C 01` is 300 seconds. The
firmware clamps TTL to 30–600 seconds. A `0x0A` reply contains the six-digit
code followed by the TTL; a `0x0C` reply contains an active flag and the
remaining seconds.

Factory reset (BOOT button held about 5 seconds, or the app's reset action)
erases every pairing and invalidates any outstanding invite.
