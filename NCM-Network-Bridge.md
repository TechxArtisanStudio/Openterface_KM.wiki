# NCM Network Bridge

> This page mirrors [docs/ncm-architecture.md](https://github.com/TechxArtisanStudio/Openterface_KM/blob/main/docs/ncm-architecture.md) and [docs/ncm-bridge.md](https://github.com/TechxArtisanStudio/Openterface_KM/blob/main/docs/ncm-bridge.md) in the repository, rewritten for the user's side of the cable.

KeyMod Plus, KeyMod Plus Beta and KeyMod Mini present a **CDC-NCM** network
interface on **both** USB ports. Plug both ports in and the two computers end up
on the same Ethernet segment, with an address each, without installing anything.

NCM is the default transport since firmware 2026-11-28. The older CDC-ECM build
still exists (`./build.sh --ecm <product>`); §6 tells you which one you want.

## 1. What you get

```
 operator PC ──USB──► [ host port ]  NCM NIC 192.168.20.1
                            │
                     the dongle forwards frames
                            │
 target PC  ──USB──► [ target port ] NCM NIC 192.168.20.2
                                      + keyboard / mouse / media HID
```

* **The target port is Windows-native.** Windows has an in-box NCM driver
  (`UsbNcm.sys`) and no ECM one, which is the whole reason NCM exists here. The
  firmware serves the Microsoft OS descriptors Windows needs, so no INF and no
  driver install is involved.
* **The host port is class-driver only.** Linux binds `cdc_ncm`, macOS binds
  `AppleUSBNCMData`. Windows on the host port would need an INF — use the target
  port for Windows.
* **Keyboard, mouse, absolute mouse and media keys stay on the target port.**
  The host port carries no HID in this mode; input arrives over Bluetooth.

## 2. Which build has it

| Product | Default build | NCM build | ECM build |
| --- | --- | --- | --- |
| KeyMod Plus | mode 8, NCM on both ports | `./build.sh keymod-plus` | `./build.sh --ecm keymod-plus` |
| KeyMod Plus Beta | mode 8, NCM on both ports | `./build.sh keymod-plus-beta` | `./build.sh --ecm keymod-plus-beta` |
| KeyMod Mini | mode 8, NCM on both ports | `./build.sh keymod-mini` | `./build.sh --ecm keymod-mini` |

One trade to know before flashing: **mode 8 has no CDC-ACM interface on the host
port.** If your tooling talks to the dongle over a COM port (`tools/kvmgo_tool.py`,
`verify_firmware.py`), build with `--ecm` instead. `build.sh` prints a reminder
when you build a KeyMod Plus image in NCM mode.

## 3. Addressing

| Entity | Address | Notes |
| --- | --- | --- |
| Operator PC (host port) | `192.168.20.1` | offered over DHCP, 1 h lease |
| Target PC (target port) | `192.168.20.2` | offered over DHCP, 5 min lease |
| Firmware, host side | `192.168.20.3` | answers ARP/ICMP, runs the DHCP server |
| Firmware, target side | `192.168.20.5` | answers ARP/ICMP, runs the DHCP server |
| Subnet mask | `255.255.255.0` | same on both sides |

**No default gateway is advertised, on purpose.** A gateway would make your
machine try to send its whole routing table into a link that forwards nothing,
and the USB link must not override your Wi-Fi or Ethernet route. Only the
`192.168.20.0/24` prefix goes through the dongle.

The two leases differ deliberately: the target's is 5 minutes because the lease
carries a DNS hint that a firmware update may need to refresh; the operator's is
an hour because that machine is not a transient guest.

Each NIC presents a MAC derived from the chip's UID (`02:xx:xx:xx:xx:01`), and
your machine adopts it as its own interface MAC. Frames the dongle injects use
`…0x32` towards the host port and `…0x33` towards the target port, so two units
never collide.

Addresses are stored in a flash record and can be changed at runtime — see
[KeyMod Network Configuration](KeyMod-Network-Configuration).

## 4. Getting an address

Both sides run a small DHCP server, so with default settings the addresses above
are assigned automatically.

macOS:

```bash
ifconfig | grep -A4 '^en'            # find the new enXX interface
ipconfig getpacket en20 | grep yiaddr
```

Linux:

```bash
ip -br addr show                     # find the new enxXXXX interface
ip addr show enx0123456789ab
```

Windows (target port): nothing to do. The adapter appears as a normal NIC and
gets `.2` on its own.

If you prefer static addressing, give each side an address in
`192.168.20.0/24` and keep clear of `.3` and `.5`:

```bash
sudo ip addr add 192.168.20.1/24 dev enx0123456789ab   # Linux
sudo ifconfig en20 inet 192.168.20.1 netmask 255.255.255.0 up   # macOS
```

## 5. Checking that it works

Check **both** ports. Every NCM bug so far hid behind a single-port check.

```bash
lsusb -t                              # one NCM function per controller
ip -br addr show | grep 192.168.20    # this side holds its address
ip neigh show  | grep 192.168.20      # the dongle answers, MAC 02:xx:xx:xx:xx:32
```

On a Windows target, `ipconfig /all` should show an address in
`192.168.20.0/24`, an **empty** default gateway, a 5-minute lease, and adapter
state **Up** — not `Media disconnected`.

Ping is the quickest end-to-end test. Pinging the far peer — `192.168.20.2` from
the operator, `192.168.20.1` from the target — exercises DHCP, ARP, the
forwarder and the notification state machines at once. Pinging the dongle itself
(`.3` / `.5`) only proves the local side is alive.

The portal and the file manager run on the **operator machine**, not on the
dongle: `http://192.168.20.1/` redirects to the file manager on `:8080`. The
firmware's part is pointing DNS at `.1` for the first lookup; see
[portal-and-file-access.md](https://github.com/TechxArtisanStudio/Openterface_KM/blob/main/docs/portal-and-file-access.md).

## 6. NCM or ECM?

| | CDC-NCM (mode 8, default) | CDC-ECM (mode 7, `--ecm`) |
| --- | --- | --- |
| Windows peer | works out of the box (in-box `UsbNcm.sys`) | not supported without a third-party driver |
| macOS / Linux peer | works (class driver) | works (class driver) |
| Host-port COM port | **absent** | present (CDC-ACM) |
| Host port also carries HID | no | no |
| Use it when | Windows is on either end | your tooling needs the COM port, or you are on macOS/Linux only |

## 7. When it does not come up

| Symptom | Likely cause |
| --- | --- |
| Windows shows Code 10 | not a mode 8 image, or an ECM build flashed on a Windows peer |
| Windows shows Code 56 (`CM_PROB_NEED_CLASS_CONFIG`) | Microsoft OS descriptors not served — wrong build |
| Adapter says `Media disconnected` | link notifications not arriving; try replugging, then reflash |
| Peer falls back to `169.254.x.x` | DHCP was not answered — old firmware, or a static address already set on the peer |
| Interface never appears on macOS | class/subclass/protocol mismatch — fixed in current firmware, so check you flashed a current image |
| Link works, no traffic across | wrong side: each port only forwards to its peer; check `ip neigh` on both ends |

The firmware-side diagnostics (frame counters, NTB parse errors, TX counts) are
documented in the repository: [docs/ncm-bridge.md](https://github.com/TechxArtisanStudio/Openterface_KM/blob/main/docs/ncm-bridge.md) §8.

## 8. Where to read more

- [docs/ncm-architecture.md](https://github.com/TechxArtisanStudio/Openterface_KM/blob/main/docs/ncm-architecture.md): two controllers, data path, interrupt model, memory cost
- [docs/ncm-bridge.md](https://github.com/TechxArtisanStudio/Openterface_KM/blob/main/docs/ncm-bridge.md): DHCP, DNS greeting, portal, diagnostics, limits
- [docs/usb-endpoint-map-mode8.md](https://github.com/TechxArtisanStudio/Openterface_KM/blob/main/docs/usb-endpoint-map-mode8.md): endpoint and descriptor map
- [docs/portal-and-file-access.md](https://github.com/TechxArtisanStudio/Openterface_KM/blob/main/docs/portal-and-file-access.md): reaching files on the target
- [docs/cdc-ecm-vs-cdc-ncm.md](https://github.com/TechxArtisanStudio/Openterface_KM/blob/main/docs/cdc-ecm-vs-cdc-ncm.md): the full comparison
