# Getting Started

> Written for the KeyMod family. Board facts come from `build/makefile` and the code paths named inline; the tree is `ad18781`.

KeyMod is a USB dongle that sits between you and a second computer. Its male
connector goes into the machine you want to control; the other port is where your
own computer connects when you want a cable. Input arrives over Bluetooth or over
that cable, and the same link can carry a network — so you get keyboard, mouse and
a TCP path to the target from one device.

This page is the order to do things in. Every step links to the page that covers
it properly.

## 1. Which model you have

All three KeyMod builds target the same board revision (`BOARD_VERSION=3`), so the
firmware is one family. What differs is the 32 kHz clock source and, on Mini, the
host-side USB function:

| | KeyMod Plus | KeyMod Plus Beta | KeyMod Mini |
| --- | --- | --- | --- |
| 32 kHz clock | external crystal (LSE) | internal RC (LSI) | internal RC (LSI) |
| Bluetooth range | full specification | **5–10 dB weaker** | internal RC by design, so looser than Plus (not measured) |
| USB network (default) | NCM on both ports | NCM on both ports | NCM on both ports |
| Host-port COM port (`--ecm`) | present | present | **absent** |
| Firmware source | `keymod-plus` | `keymod-plus-beta` branch, GitHub Actions only | `keymod-mini` |

Two consequences worth knowing before you flash anything:

* **Plus Beta is prototype hardware.** Early R&D units never had the crystal
  fitted, which is why their radio is weaker and pairing takes longer. USB, HID and
  the wired network tunnel are unaffected — see
  [docs/KEYMOD_PLUS_BETA_NOTICE.md](https://github.com/TechxArtisanStudio/Openterface_KM/blob/main/docs/KEYMOD_PLUS_BETA_NOTICE.md).
* **Do not cross-flash the variants.** A `keymod-plus` image on a board without the
  crystal (or the reverse) leaves the 32 kHz source unconfigured. If Bluetooth
  misbehaves in ways this wiki does not explain, confirm the image matches the
  hardware first.

Mini drops the host-side CDC-ACM interface in its ECM build (mode 4 rather than
mode 7), so the COM-port tools do not apply to it even with `--ecm`. NCM, the
default, is unaffected — every model presents the same network on both ports.

## 2. What it can do

| You want | Use | Page |
| --- | --- | --- |
| Type and move the mouse on the target | Bluetooth from the KeyCmd app, or the cable | [KeyMod Network Configuration](KeyMod-Network-Configuration) |
| A network between your computer and the target over the cable | CDC-NCM, on by default | [NCM Network Bridge](NCM-Network-Bridge) |
| SSH into the target with no second cable | BLE-ETH tunnel | [Wireless SSH over Bluetooth](Wireless-SSH-over-Bluetooth) |
| Pair a second phone, or share the KVM | invite codes, PIN | [Sharing & Invite Codes](One-Time-Invite-Code) |
| Change the PIN or rename the device | BLE commands / the app | [Customizing the Pairing Code and Device Name](Customizing-Pairing-Code-and-Device-Name) |

## 3. First plug-in

1. Plug the male connector into the target machine. The target enumerates a
   keyboard, a mouse (relative and absolute) and, on the default build, a network
   adapter.
2. Power is drawn from that port — the unit is bus-powered and has no separate
   supply. Behind an unpowered hub it can drop off under load, which shows up as
   an intermittent disconnect rather than an error.
3. Watch the LED.

On KeyMod the LED is a **single colour**, and it reports **Bluetooth state, not
network state**:

| LED | Meaning |
| --- | --- |
| slow blink, 1 s period | advertising, waiting for a phone or computer |
| solid | a Bluetooth link is up |
| fast blink, 500 ms | the link just dropped |
| rapid blink, 80 ms | Bluetooth stack error |
| solid, right after a pairing attempt | pairing succeeded |
| blink, 250 ms | pairing failed (wrong PIN, or rejected) |
| blink, 120 ms | a handover window is about to close |

This trips people up: a solid LED does **not** mean the network is up, and a
blinking LED does not mean the network is down. To judge the USB network, look at
the adapter on the target machine, not at the LED.

## 4. Pair a phone

The KeyCmd app (iOS and Android) pairs with the unit over Bluetooth and then drives
keyboard and mouse.

* the unit ships with PIN **`666666`** — change it before you rely on it
* eight bond slots, so eight permanent devices; a bond created from a one-time
  invite code never consumes a slot, which is what makes sharing free
* the app matches on a name prefix (`openterface`, `kvm`, `keymod`), so renaming
  the unit does not orphan it

If pairing succeeds and then nothing works, check [Guest Authority
Gating](Guest-Authority-Gating) — an invite-paired phone is deliberately limited.

## 5. The wired path

Plug both ports in and the two computers end up on `192.168.20.0/24`, each holding
an address, with no driver install on Windows. That is the whole point of the NCM
default.

```bash
# on your computer, once both ports are in
ifconfig | grep -A4 '^en'                 # macOS: find the new interface
ip -br addr show                          # Linux
ping 192.168.20.2                         # reach the target
```

Full addressing, verification and the NCM-vs-ECM trade are on
[NCM Network Bridge](NCM-Network-Bridge). The one thing to know here: **there is no
default gateway, on purpose** — the USB link must not take over your Wi-Fi route.

## 6. The wireless path

With the unit plugged into the target only, the BLE-ETH tunnel gives you a TCP
connection to it over Bluetooth — enough for SSH:

```bash
python3 -m pip install -r tools/requirements.txt
python3 tools/ssh_through_ble_eth.py --device-name KeyMod --user <name>
```

Expect roughly 0.5 MiB/s and keep terminal windows modest for full-screen apps.
The calibration ladder and the five silent failure modes are on
[Wireless SSH over Bluetooth](Wireless-SSH-over-Bluetooth).

## 7. The BOOT button does two different things

Same button, different hold, completely different outcome:

| Action | Result |
| --- | --- |
| hold **BOOT** and plug in, then release | **update mode** — LED goes off, ready for flashing |
| hold **BOOT for 5 s** while running | **factory reset** |

The reset sequence is deliberate: at 5 s the LED fast-blinks to ask you to let go,
and the reset is applied on **release**, not on the hold. Letting go early cancels
silently. The reboot waits for release because BOOT0 is high while the button is
down, and resetting then would land in the ROM bootloader instead of the firmware.

What the reset clears: every Bluetooth bond, the PIN override, guest bookkeeping
and any invite code — the unit goes back to being visible to every scanner.

What it does **not** clear: the IP configuration. Network addresses survive a
factory reset; use `python3 tools/ble_ecm_ip.py reset` if you want those back to
factory too.

## 8. Keeping the firmware current

KeyMod firmware updates are flashed from a desktop application (Openterface KVM on
Windows, Linux or macOS). The phone app cannot update firmware.

The short version: unplug, hold BOOT, plug in, release — the LED is now off and the
unit is in ISP mode — then flash the `.bin` or `.hex`. The step-by-step procedure,
including how to verify afterwards, is in
[docs/keymod-firmware-update-guide.md](https://github.com/TechxArtisanStudio/Openterface_KM/blob/main/docs/keymod-firmware-update-guide.md).

Two things that surprise people after a flash:

* the unit comes back **without its bonds**, so the computer that flashed it may
  refuse to reconnect until you forget the device in the OS Bluetooth panel
* the very first Bluetooth connection after a flash spends its opening seconds
  pairing, and commands sent during that window are silently dropped — connect
  again and everything answers

Both are covered in [Wireless SSH over Bluetooth](Wireless-SSH-over-Bluetooth) §9.

## 9. Where to go next

- [NCM Network Bridge](NCM-Network-Bridge) — the wired network, default build
- [KeyMod Network Configuration](KeyMod-Network-Configuration) — addresses, runtime changes, ECM/NCM selection
- [Wireless SSH over Bluetooth](Wireless-SSH-over-Bluetooth) — cable-free TCP to the target
- [BLE Pairing Code Security](BLE-Pairing-Code-Security) — the PIN, and what it does and does not protect
- [Sharing & Invite Codes](One-Time-Invite-Code) — handing the KVM to another phone temporarily
- [Customizing the Pairing Code and Device Name](Customizing-Pairing-Code-and-Device-Name)
- [BLE Pairing, Visibility and Sharing Mechanism](BLE-Pairing-and-Sharing-Mechanism) — firmware internals, for when the behaviour surprises you
