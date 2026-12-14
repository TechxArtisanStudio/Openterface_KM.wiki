# Openterface KVM Wiki

User-facing documentation for Openterface KVM devices.

## Start here

- [Getting Started](Getting-Started) — the three KeyMod models, what differs
  between them, first plug-in, pairing, and the order to read the rest in.

## Guides

- [NCM Network Bridge](NCM-Network-Bridge) — the default USB network link:
  CDC-NCM on both ports, addressing, verification, NCM vs ECM.
- [KeyMod Network Configuration](KeyMod-Network-Configuration) — USB ECM/NCM
  bridge and BLE-ETH tunnel, addressing, runtime IP changes.
- [Wireless SSH over Bluetooth](Wireless-SSH-over-Bluetooth) — a TCP path to the
  target with no second cable: proxy, interactive and scripted SSH, and the five
  faults that all look like silence.
- [BLE Pairing Code Security](BLE-Pairing-Code-Security)
- [Sharing & Invite Codes](One-Time-Invite-Code) — let another phone pair with
  a one-time invite code or the fixed PIN, and share the KVM between phones.
- [Customizing the Pairing Code and Device Name](Customizing-Pairing-Code-and-Device-Name)
  — change your Bluetooth PIN or rename your KVM.

## Technical reference

- [BLE Pairing, Visibility and Sharing Mechanism](BLE-Pairing-and-Sharing-Mechanism)
  — firmware internals: bonds, PIN, advertising policy, invite codes and the
  handover flow.
- [Guest Authority Gating](Guest-Authority-Gating)
  — what an invite-paired (guest) phone may and may not do, and why the
  restriction is based on the bond count.
