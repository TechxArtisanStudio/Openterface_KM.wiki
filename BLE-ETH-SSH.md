# Wireless SSH over Bluetooth

> This page mirrors [docs/ble-eth-ssh-usage.md](https://github.com/TechxArtisanStudio/Openterface_KM/blob/main/docs/ble-eth-ssh-usage.md), rewritten for the user's side of the link and checked against the firmware tree at `ad18781`.

The BLE-ETH tunnel lets you open a **TCP connection to the machine on the target
port without a second USB cable**. A small proxy on your computer carries the TCP
stream over the Bluetooth link, and SSH rides on top of it:

```
 your computer ──BLE──► [ dongle ] ──USB──► target PC
   ssh → 127.0.0.1:18048             192.168.20.2:22
```

This is the path to use when the target is a headless box on a shelf, or when the
dongle is already plugged into the target and you would rather not run a cable
back to your own machine.

## 1. Which build has it

The tunnel is compiled whenever the USB mode has an Ethernet-capable target link
— that is CDC-ECM **and** CDC-NCM, so it survives the move to NCM:

| Product | BLE name | Tunnel available |
| --- | --- | --- |
| KeyMod Plus / Plus Beta / Mini | `KeyMod` | yes, in the default NCM build and in `--ecm` builds |
| KVM-GO | `KVM-GO` | yes (its default build already has an ECM target link) |
| Mini-KVM | — | no, that product ships without Bluetooth |

You need three things, and it is worth checking them in this order:

1. the dongle is powered and advertising over BLE
2. the target port is enumerated by the target machine (so the target has an address)
3. something on the target is listening on the port you are going to connect to

## 2. Which address it dials

The tunnel does not resolve names. It dials the **target-side peer address stored
in the device's IP configuration** — `192.168.20.2` at factory default — and
follows that record when you change it. Read it before you connect:

```bash
python3 tools/ble_ecm_ip.py get              # all fields
python3 tools/ble_ecm_ip.py get --sub target # just target host + target dev
```

Change it with the same tool (`set --target`, `set --all`, `reset`); the tunnel
picks the new identity up immediately, for new connections, with no replug and no
restart of the proxy. If you use `tools/ssh_through_ble_eth.py` without `--target`,
it reads this record from the device first, so it follows the change on its own.

That address is the *target port's peer* — the machine you plugged the dongle
into. It is not the operator machine and not the dongle itself.

## 3. Finding the device

`--device-name` defaults to `KVM-GO`, which is not what a KeyMod advertises. This
is less of a problem than it looks, and worth understanding rather than guessing
at:

* the scanner matches a **substring against an alias list** that already contains
  `kvm-go`, `keymod` and `openterface`, so the default finds a KeyMod unit too
* it also matches on the `0000fff0` service UUID, so a unit you renamed still
  connects
* the first match wins — **with more than one Openterface unit in range, the
  default can connect to the wrong one**

So: one unit nearby, defaults are fine. Several units nearby, be specific.

```bash
python3 tools/ssh_through_ble_eth.py --device-name KeyMod --user <name>
# or bypass name matching entirely
python3 tools/ssh_through_ble_eth.py --ble-addr <address> --user <name>
```

Run `python3 tools/ssh_through_ble_eth.py --help` for the full flag list; the ones
you will actually use are `--user`, `--target`, `--target-port`, `--local-port`
and `--trace-frames`.

## 4. Interactive SSH in one command

```bash
python3 -m pip install -r tools/requirements.txt   # once
python3 tools/ssh_through_ble_eth.py --user <name>
```

The wrapper connects over BLE, starts the local proxy and launches `ssh` with the
profile this transport needs already applied: password/keyboard-interactive auth
only, a narrow cipher and KEX set, no compression. You land in a shell on the
target.

If you want the same session by hand, run the proxy in one terminal and `ssh` in
another:

```bash
# terminal 1 — leave it running
python3 tools/ssh_through_ble_eth.py --proxy-only --local-port 18048

# terminal 2
ssh -p 18048 \
  -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
  -o PreferredAuthentications=keyboard-interactive,password \
  -o PubkeyAuthentication=no -o Compression=no \
  -o KexAlgorithms=curve25519-sha256 \
  -o Ciphers=aes128-ctr -o MACs=hmac-sha2-256 \
  <name>@127.0.0.1
```

The proxy listens on `127.0.0.1:18048` and forwards to `<target>:22`. Everything
it accepts looks like a plain local TCP service, so any program that can speak
TCP to a port can use the tunnel — not just `ssh`.

## 5. Scripted, non-interactive use

For a one-shot check, ask for a banner and exit:

```bash
python3 tools/ssh_through_ble_eth.py --test-banner
```

For automation, start the proxy, wait for it to report that it is active, then
drive `ssh` against the local port:

```bash
python3 tools/ssh_through_ble_eth.py --proxy-only --local-port 18048 &
sshpass -p '<password>' ssh -p 18048 \
  -o ConnectTimeout=20 -o NumberOfPasswordPrompts=1 \
  -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
  -o PreferredAuthentications=keyboard-interactive,password \
  -o PubkeyAuthentication=no -o Compression=no \
  -o KexAlgorithms=curve25519-sha256 \
  -o Ciphers=aes128-ctr -o MACs=hmac-sha2-256 \
  <name>@127.0.0.1 'echo LOGIN_OK && whoami && hostname'
```

`LOGIN_OK` on stdout is the whole verdict: it means the BLE link, the tunnel, the
TCP path and the SSH handshake all worked. Stop the proxy when the command
finishes.

## 6. What the tunnel does not do

| | Supported |
| --- | --- |
| TCP to the target address | yes |
| UDP | no |
| ICMP — `ping` through the proxy | no, it cannot work |
| Reaching a host *other* than the target address | no |
| Surviving a BLE disconnect mid-session | no, the TCP stream dies with the link |

`BLE_ETH_CMD_PING` (`0x1E`) is an echo inside the protocol, used to measure BLE
round-trip time. It is not a network ping and it proves nothing about the target.

To test reachability, probe the TCP port instead:

```bash
nc -vz 127.0.0.1 18048        # the proxy is up
```

Ping *does* work on the wired side — the bridge answers ICMP Echo on both USB
links, which is how the [NCM](NCM-Network-Bridge) page tells you to check that
link. Only the Bluetooth path is TCP-only.

## 7. High-refresh terminal apps

Full-screen redraws are the worst case for this link: `top`, `htop` and friends
rewrite the whole screen every refresh, and the bytes per redraw scale with the
window size. Any "safe window" is an empirical stability point, not a protocol
limit.

Start smaller than you think, then walk up:

1. start at `60x12`
2. run your workload for 3–5 minutes
3. grow in small steps (+10 columns, +3 rows): `75x15` → `90x20` → `100x25`
4. stop at the first disconnect or MAC error and use the previous size

Three repeated clean runs per size before you call it stable. Slowing the refresh
(`top -s 3`) helps but does not fix it — an interactive `top` still redraws the
full screen. Snapshot-style commands are much cheaper:

```bash
top -l 1 -n 15 -stats pid,command,cpu,mem
```

For repeatable stress runs, `bash tools/ble_top_poll.sh --port 18048 --interval 1
--top-n 120 --top-stats pid,command,cpu,mem` drives non-interactive snapshots
through the proxy.

## 8. What to expect from the link

Measured on macOS as host, Windows as target, one direction saturated at a time:

| Direction | Throughput |
| --- | --- |
| target → host | 0.50–0.56 MiB/s |
| host → target | 0.49–0.56 MiB/s |

Bulk throughput does not care whether the radio is on — the figures are the same
with the BLE link down. The radio's real cost is small-packet latency under load:
with a queue of only two frames per direction, a saturated link tail-drops
requests that arrive while both slots are full, so RTT swings between roughly
1.5 ms and 200 ms depending on load direction.

The firmware deliberately caps BLE-Eth notifications at **180 bytes** even when
the negotiated MTU is larger. That cap is a stability decision, not a bug.

## 9. When nothing answers

The hard part of this stack is that five different faults all look identical from
the outside: `connect()` returns success, the services resolve, a write is
accepted, and then no reply ever arrives. They are told apart by what preceded the
failure, so work backwards from the last thing you changed.

| Symptom | What it actually is | Fix |
| --- | --- | --- |
| Silent right after a flash | neither side holds a bond; the first connection spends its opening seconds on SMP pairing, and ATT writes in that window never reach the application | pair once, drop the link, connect again — the second connection answers |
| Connects, but `mtu_size` reads **60** | host-side stale identity: after a teardown macOS can surface the same unit under a second `CBPeripheral` UUID with no MTU exchange | **retry, do not reflash** — rescan and MTU comes back as 247 |
| Silent, and your code filters notifications on the request opcode | every positive reply is sent as `cmd \| 0x80`: `PING` `0x1E` answers `0x9E`, `INFO` `0x1F` answers `0x9F` | match on `cmd \| 0x80`. `0x25` answers `0xA5`, so a filter tuned to that one command looks correct while the rest time out |
| `CBErrorDomain Code=14`, "Peer removed pairing information" | the host still holds a bond the device no longer has — `wchisp` erases the flash, bonds included | forget the device in the OS Bluetooth panel, then connect again |
| `CONNECT failed: status=0xE1` | the tunnel open timed out before the TCP path established | retry; check the target is really listening on that port |
| One direction suddenly crawls and stays slow across fresh connections | seen once after a long sustained run; not reproduced | power-cycle the unit before investigating anything else |

Two notes on that table. A stale bond still *scans* fine, so a successful scan does
not mean the connection will work. And on macOS do not reach for
`blueutil --unpair`: it is marked EXPERIMENTAL and has been observed exiting 0
without removing the bond. Use the System Settings panel and re-check
`blueutil --paired` afterwards.

A wrong unit in range looks different from all of the above — it answers
`57 AB 00 D0 00 D2` (`CMD_ERROR`) because that image predates the command. Silence
and an error frame point at different causes.

For a real trace, add `--trace-frames` and read the raw `57 AB` frame list instead
of guessing.

## 10. Where to read more

- [docs/ble-eth-ssh-usage.md](https://github.com/TechxArtisanStudio/Openterface_KM/blob/main/docs/ble-eth-ssh-usage.md): the full guide, including the wrapper's option reference and stress notes
- [docs/ble-eth-protocol.md](https://github.com/TechxArtisanStudio/Openterface_KM/blob/main/docs/ble-eth-protocol.md): command set, framing, response opcodes
- [docs/ble-eth-receive-window.md](https://github.com/TechxArtisanStudio/Openterface_KM/blob/main/docs/ble-eth-receive-window.md): the ACK window and fragment flow control
- [NCM Network Bridge](NCM-Network-Bridge): the wired Ethernet side, and why it is the path to prefer when you can run a cable
- [KeyMod Network Configuration](KeyMod-Network-Configuration): changing the addresses the tunnel dials
