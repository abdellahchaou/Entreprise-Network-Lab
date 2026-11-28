# Enterprise Network Lab

**Cisco Packet Tracer | Networking | Network Security**

A segmented, hardened enterprise network built and tested in Cisco Packet Tracer: three-tier switching (core / distribution / access), VLAN segmentation, inter-VLAN routing, DHCP, and security controls (SSH-only management, ACLs, port security). Every result below comes from a test run in the lab.

---

## Topology

![Topology](screenshots/01-topology.png)

| Layer | Device | Hostname | Management IP |
|---|---|---|---|
| Router | Router0 (Cisco 1941) | R1 | 192.168.99.1 |
| Core | Switch4 (2960) | SW-CORE | 192.168.99.2 |
| Distribution | Switch0 | SW-DIST-1 | 192.168.99.3 |
| Distribution | Switch1 | SW-DIST-2 | 192.168.99.4 |
| Access | Switch2 | SW-ACC-1 | 192.168.99.5 |
| Access | Switch3 | SW-ACC-2 | 192.168.99.6 |
| Access | Switch5 | SW-ACC-3 | 192.168.99.7 |
| Access | Switch6 | SW-ACC-4 | 192.168.99.8 |

## Addressing plan

| VLAN | Name | Subnet | Gateway | Hosts |
|---|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 | PC0, PC6 (SW-ACC-1) |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 | PC1, PC2 (SW-ACC-2) · PC8, PC4 (SW-ACC-3) |
| 30 | HR | 192.168.30.0/24 | 192.168.30.1 | PC5, PC7 (SW-ACC-4) |
| 99 | MGMT | 192.168.99.0/24 | 192.168.99.1 | Switch management · native VLAN on trunks |
| 999 | BLACKHOLE | – | – | Unused ports (shut down) |

VLAN 20 (IT) spans both sides of the network, so its traffic crosses the core over 802.1Q trunks.

---

## What was implemented

**Switching**
- 802.1Q trunks between all switches and to the router, allowed VLANs limited to 10, 20, 30, 99
- Native VLAN moved from 1 to 99 (fixes the native VLAN mismatch seen before the trunks were configured)
- Access ports assigned per department, with PortFast

**Routing and services**
- Router-on-a-stick on R1 (sub-interfaces G0/0.10, .20, .30, .99)
- DHCP pools for ADMIN, IT and HR, first 10 addresses excluded

**Security**
- `enable secret`, `service password-encryption`, login banner on every device
- SSH v2 only (Telnet refused), local user accounts, management allowed from VLAN 10 ADMIN only (`access-class`)
- Extended ACL `HR-POLICY`: HR cannot reach ADMIN or MGMT, HR can still reach IT
- Port security on access ports: max 2 MACs, sticky learning, violation `restrict`
- Unused ports shut down and moved to VLAN 999

Full device configurations: [`configs/`](configs/)

---

## Test results

| # | Test | Expected | Result |
|---|---|---|---|
| 1 | PC0 obtains an address by DHCP | 192.168.10.x | ✅ 192.168.10.11, gateway 192.168.10.1 |
| 2 | PC5 obtains an address by DHCP | 192.168.30.x | ✅ 192.168.30.11, gateway 192.168.30.1 |
| 3 | Inter-VLAN: PC0 (ADMIN) → PC5 (HR), before ACL | Replies | ✅ 4/4, TTL=127 (one routed hop) |
| 4 | SSH from PC0 (ADMIN) to SW-CORE | Login | ✅ Banner shown, `SW-CORE#` prompt |
| 5 | SSH from PC5 (HR) to SW-CORE | Refused | ✅ `Connection timed out` |
| 6 | Ping PC5 (HR) → PC0 (ADMIN) | Blocked | ✅ `Destination host unreachable` from 192.168.30.1 |
| 7 | Ping PC5 (HR) → 192.168.20.11 (IT) | Allowed | ✅ 3/4 replies (first lost to ARP), TTL=127 |
| 8 | `show access-lists` on R1 | Deny counters increase | ✅ HR→ADMIN: 4 matches · HR→MGMT: 24 matches |
| 9 | `show port-security` on SW-ACC-1 | Fa0/2 and Fa0/3 secured | ✅ Both listed, max 2, action Restrict |

Note on test 9: Fa0/2 showed 0 learned addresses because its PC had not sent traffic yet; sticky learning records a MAC address on the first frame received.

### Screenshots

| | |
|---|---|
| ![DHCP](screenshots/02-dhcp-pc0.png) <br> DHCP lease on PC0 | ![Inter-VLAN](screenshots/03-intervlan-ping.png) <br> Inter-VLAN routing (TTL 127) |
| ![SSH allowed](screenshots/04-ssh-admin-allowed.png) <br> SSH from ADMIN allowed | ![SSH blocked](screenshots/05-ssh-hr-blocked.png) <br> SSH from HR blocked |
| ![ACL](screenshots/06-acl-hr-tests.png) <br> HR → ADMIN blocked, HR → IT allowed | ![ACL counters](screenshots/07-acl-counters.png) <br> ACL match counters |
| ![Port security](screenshots/08-port-security.png) <br> Port security on SW-ACC-1 | |

---

## Challenges and solutions

| Problem | Cause | Fix |
|---|---|---|
| Devices asked for an unknown enable password | Earlier configuration, password lost | Erased NVRAM, rebooted, rebuilt every device from documented configs |
| `%CDP-4-NATIVE_VLAN_MISMATCH` between switches | Inter-switch links were access ports in different VLANs | Configured 802.1Q trunks with native VLAN 99 on both ends |
| First ping between VLANs lost one packet | ARP resolution on the first packet | Expected behaviour, confirmed by a second ping at 0% loss |

## Repository structure

```
Entreprise-Network-Lab/
├── README.md
├── Projet-Enterprise-Network-Lab.pkt   # Packet Tracer file
├── configs/                            # one file per device
└── screenshots/                        # test evidence
```

## How to reproduce

1. Open `Projet-Enterprise-Network-Lab.pkt` in Cisco Packet Tracer.
2. Or rebuild: paste each file from `configs/` into the matching device's CLI.
3. Set every PC to DHCP (Desktop → IP Configuration).

> The credentials in `configs/` are lab-only values for this simulation and are not used anywhere else.

## Skills demonstrated

VLAN design · 802.1Q trunking · Router-on-a-stick · DHCP · SSH hardening · Standard and extended ACLs · Port security · Cisco IOS · Troubleshooting · Documentation

---

**Author:** Abdellah Chaou, Cybersecurity student, CMC OFPPT · [Portfolio](https://abdellahchaou.github.io) · [GitHub](https://github.com/abdellahchaou)
