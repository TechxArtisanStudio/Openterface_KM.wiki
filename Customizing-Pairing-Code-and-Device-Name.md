# Customizing the Pairing Code and Device Name

**Applies to:** KeyMod Plus, KeyMod Mini, and KVM-GO with Bluetooth enabled.
Mini-KVM (v1.2) has no Bluetooth, so this guide does not apply to it.

This guide explains how to change the two things people most often want to
customize on an Openterface KVM: the **Bluetooth pairing code** and the
**Bluetooth device name**. Both can be changed from the KeyCmd companion app or,
for advanced users, over USB. Both are saved in the device's Flash memory and
survive power cycles.

> **While the device is shared with a temporary phone (a guest), change both
> settings over USB.** A guest cannot change them, and the KVM refuses these
> commands over Bluetooth while a guest is paired. See
> [Guest Authority Gating](Guest-Authority-Gating).

## At a glance

| Setting | Factory default | Limits | Where to change it | Takes effect |
| --- | --- | --- | --- | --- |
| Pairing code (PIN) | `666666` | Exactly 6 digits, `000000`–`999999` | KeyCmd app or USB | Next time a phone pairs |
| Device name | `KeyMod` (KVM-GO: `KVM-GO`) | 1–20 UTF-8 bytes, no control characters | KeyCmd app or USB | Immediately after a device restart |

Both settings are restored to their factory values by a full factory reset
(BOOT button held about 5 seconds, or the reset command in the app).

## Part 1: The pairing code

### What the code is for

The pairing code is the six-digit Bluetooth PIN a phone is asked for **once**,
when it first pairs with the KVM. After that the phone and the KVM remember
each other and reconnect without asking again. The KVM has no screen or keypad;
the code is typed on the phone.

Every unit leaves the factory with the same public code, `666666`. Change it
after the first pairing so that a stranger nearby cannot claim the pairing slot
before you do.

### Changing it in KeyCmd

1. Connect your phone to the KVM in KeyCmd. The link must be encrypted, which
   it is for a phone that is already paired.
2. Open **Pairing & Security**.
3. The app reads back the code currently in effect and shows it as six digits.
4. Enter a new six-digit code and save. The app writes it to the KVM and reads
   it back again to confirm.

Rules worth knowing:

- The new code must be exactly six digits. `000000` is accepted.
- You do **not** need to know the old code. Access to a paired phone (or USB)
  is the authorization, so keep the paired phone locked.
- Phones that are already paired are not affected. They keep using the key
  stored at their original pairing; only a **new** phone has to enter the new
  code.
- The KVM cannot display the code on its own. The app can read it because it
  asks the firmware over the encrypted link; if your app version does not offer
  a read-back, write the new code down somewhere safe.

**Can I read the current code from the app?** Only recent firmware supports the
read-back command. On older firmware the app simply shows no code; the change
command may still work. If neither works, update the firmware or use USB.

### When to change it

- Right after pairing your first phone, to replace `666666`.
- If someone may have seen or guessed the code.
- Periodically, if the KVM is used in a shared or public space.

If you have lost access through Bluetooth but still have a USB cable, use the
command in Appendix A — the old code is not required.

## Part 2: The device name

### What the name is

The device name is the label shown in your phone's Bluetooth list and in the
KeyCmd app. It is not a security credential; it only helps you tell your KVM
apart from other nearby devices. The Bluetooth address stays the same when you
rename the device.

Factory names:

| Model | Factory name |
| --- | --- |
| KeyMod Plus / KeyMod Mini | `KeyMod` |
| KVM-GO (Bluetooth enabled) | `KVM-GO` |

### Changing it in KeyCmd

1. Connect your phone to the KVM.
2. In the connection dialog, choose **Rename Device** (the exact menu label may
   vary slightly by app version).
3. The current name is pre-filled. Edit it and tap **Save**.
4. The app validates the name locally: **1–20 UTF-8 bytes**, no control
   characters. Leading and trailing whitespace is trimmed. A byte counter
   shows how much of the 20-byte budget you have used.
5. The KVM confirms, then **restarts about half a second later**. KeyCmd shows
   "Waiting for device to restart..." and reconnects automatically. If it
   cannot find the device again, it asks you to scan manually.

Notes:

- The limit is **bytes**, not characters. A name with non-ASCII characters
  (for example accented letters or Chinese) uses more bytes per character and
  may hit the 20-byte limit sooner than you expect.
- The new name is committed to Flash before the restart, so it survives being
  unplugged.
- Multi-byte names are supported; the firmware stores the raw UTF-8 bytes.

### Resetting the name

The same screen has **Reset to Factory Name**. It erases the custom name and
restores the model's factory name (`KeyMod` or `KVM-GO`). The device restarts in
the same way. This action is idempotent — doing it twice is harmless.

A full factory reset also restores the factory name.

## Part 3: How the two differ

| Aspect | Pairing code | Device name |
| --- | --- | --- |
| Purpose | Decides who may connect over Bluetooth | Just a visible label |
| Secret? | Yes — treat it as a credential | No — it is broadcast publicly |
| Storage | Flash, dedicated security page | Flash, separate name page |
| Restart needed? | No | Yes, about 0.5 s after confirmation |
| Affects existing connections? | No; next pairing only | Briefly, because of the restart |
| Restored by factory reset? | Yes, to `666666` | Yes, to model default |

## Part 4: Troubleshooting

**The app shows no current pairing code.**
Your firmware may not support code read-back. Update the firmware, or use the
USB command in Appendix A. Changing the code may still work even when reading
it does not.

**I changed the code, but my phone still connects without being asked.**
Expected behaviour. An already-paired phone uses its stored key. Only a phone
pairing for the first time uses the code.

**Renaming failed with "no response from the device".**
The firmware does not support renaming, or the device dropped the link. Check
the firmware version and retry while connected.

**Renaming failed with "device rejected the new name".**
The name was empty, longer than 20 UTF-8 bytes, or contained control
characters. Shorten it and try again.

**The app got stuck at "Waiting for device to restart...".**
The device restarted but could not be found within 20 seconds. Use the app's
scan button to find it manually; the new name has still been saved.

**The phone shows an old name after renaming.**
iOS caches the name from the last scan. Forget the device in Bluetooth
settings and scan again, or simply reconnect in KeyCmd.

**I forgot the new code and no phone is paired.**
The KVM cannot display it on its own. Set a new one from a USB host using the
command below, or perform a factory reset to return to `666666`.

## Appendix A: USB commands (advanced)

For integrators and recovery only. Normal users should use the app. Send these
CH9329 frames to the KVM's USB serial port. The last byte is the 8-bit sum of
all preceding bytes. Success replies use `command | 0x80`, errors `command |
0xC0`.

| Action | Frame |
| --- | --- |
| Set code to `123456` | `57 AB 00 22 07 04 31 32 33 34 35 36 64` |
| Read current code | `57 AB 00 22 01 07 2C` |
| Read pairing status | `57 AB 00 22 01 03 28` |
| Set name to `MyKVM` | `57 AB 00 23 05 4D 79 4B 56 4D DE` |
| Restore factory name | `57 AB 00 31 01 00 34` |
| Factory reset (all settings) | `57 AB 00 22 01 02 27` |

Notes:

- The code payload is sub-command `04` followed by six ASCII digits; `123456`
  is `31 32 33 34 35 36`.
- The name payload is the raw UTF-8 bytes of the name and its length byte. The
  frame above uses the 5-byte name `MyKVM`.
- The set-name command stores the name; the factory-name command also triggers
  a restart, like the app's reset button.
- The read-code reply contains the six digits as ASCII. No command returns the
  currently active name over this interface; read it from the advertising data
  or the app.
- A factory reset clears the code override, restores one pairing slot,
  restores `Always` visibility, and restores the factory name.
