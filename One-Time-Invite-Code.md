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
| Effect on your pairing | Kept until handover completes | Your bond is only erased once the invited phone starts pairing; cancelling or expiry keeps it |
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

Issuing an invite is a **handover**: you are giving the device away. Three
things happen together:

1. **A temporary code is generated.** The KVM keeps it in memory with a
   countdown timer. When the timer runs out, the code is gone.
2. **The device opens up and starts advertising while you stay connected.**
   A second connection slot is reserved for the invited phone; it can scan and
   connect whenever it is ready, fast or slow.
3. **The handover completes when the invited phone connects.** At that exact
   moment your link is dropped and your stored pairing is erased, freeing the
   slot for the new phone's pairing. A successful pairing consumes the code;
   the new phone is now the sole owner.

Because the old link is only dropped when the invited phone actually connects,
there is no timing race: it does not matter how fast or slow the other phone
is. If you cancel the invite or it expires before any phone connects, the KVM
returns to its normal state with **your pairing intact** — just reconnect.

## 3. Before you start

| Requirement | Why it matters | How to check |
| --- | --- | --- |
| Firmware with invite + handover support | Older firmware only re-opened advertising on the live link, which other phones could not use | The companion app shows "This firmware does not support invite codes yet"; on current firmware the KVM disconnects you right after issuing |

Visibility and pairing-limit settings do not need to be changed: the handover
forces the device open while the code is valid, regardless of the `Bonded`
visibility or pairing limit you configured.

## 4. Sharing, step by step

1. On the phone that currently owns the KVM, open the companion app and go to
   **Pairing & Security**.
2. Tap **Issue invite code**. The app shows a six-digit code and its expiration
   time.
3. Send the code to the other person. Share sheet, AirDrop, a message — any
   channel works, because it is just a six-digit number. It is not a password
   that protects a account; it only works for a few minutes and only once.
4. On the other phone, open Bluetooth settings and select the KVM (default name
   `KeyMod`). It appears normally while your connection stays up.
5. When the pairing dialog asks for a PIN, enter the **invite code**, not your
   permanent PIN.
6. The moment the other phone connects, your link is dropped and the KVM
   completes the handover with the new phone. Pairing succeeds; the code is
   now invalid.

**Order matters.** Issue the code while the current phone is still connected.
The issue command is only accepted over an encrypted Bluetooth link or USB, so
you cannot issue a code after disconnecting. Cancelling works from the app for
as long as your phone is still connected.

## 5. Testing with a single phone

You do not need a second phone to verify the feature. The same phone can play
both roles in sequence:

1. Connect the phone to the KVM and issue an invite code. Note the six digits.
   The KVM stays connected to you and starts advertising for the next phone.
2. In iOS Settings → Bluetooth, forget the KVM (your phone keeps its old
   pairing, which would otherwise conflict), then disconnect in the app. The
   invite keeps counting down.
3. In the app, scan and connect again. When iOS asks for the PIN, enter the
   invite code; the KVM erases the old pairing when you connect. Success
   proves the code works.
4. To confirm it is single-use, forget the device again and try pairing with
   the **same** code. It should be rejected. Issue a new code and pairing works
   again.

## 6. What the timer does and does not do

The countdown controls **the code**, not the Bluetooth connection.

| Event | Result |
| --- | --- |
| Timer expires before the other phone connects | The code is gone and share advertising stops. Your pairing is still intact — reconnect or keep using the device. |
| Timer expires after the other phone connects but before it pairs | The link stays up, but the code is invalid, so pairing falls back to the permanent PIN. Disconnect, issue a new code, and retry. |
| Other phone connects | Your link is dropped at that moment and your stored pairing is erased; cancelling afterwards cannot bring it back. |
| Other phone pairs successfully | Code is consumed immediately; timer no longer matters. |
| KVM is power-cycled | Code is removed from memory; pairings behave as stored. |
| Factory reset | Code is removed and every pairing is erased. |

In short, the timer is **not a lease on the connection**. The handover
disconnect happens when the code is issued, not when it expires.

## 7. Limits and good-to-know

- **This is a handover, not shared control.** While the invited phone is
  connected, the previous phone is offline. Two people cannot control the same
  computer at the same time.
- **Your bond is erased only once the invited phone starts pairing.** Cancel
  the invite or let it expire, and you can reconnect as before. But once the
  other phone commits to pairing, taking the device back means pairing again —
  with the permanent PIN, or with a new invite code issued by the other phone.
- **Keep the code private for its lifetime.** Anyone who sees it within the
  time limit can pair before the intended recipient, because the first
  successful pairing consumes it.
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
Confirm the firmware supports the handover (the KVM should disconnect you right
after the code is issued) and that the invite has not expired — check the
status with the USB command in Appendix A. If the KVM never disconnects you,
the firmware is the old share-window build; update it.

**How do I cancel a share before it expires?**
Tap **Cancel invite** in the app, or use the USB command in Appendix A. This
invalidates the code immediately and keeps your pairing — reconnect as normal.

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
