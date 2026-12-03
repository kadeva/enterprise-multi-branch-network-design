# Enterprise Multi-Branch LAN/WAN Network Design, Security, & IPAM Documentation

## Project Overview
This repository contains a complete enterprise multi-branch network architecture designed, implemented, and verified in **Cisco Packet Tracer**. The topology simulates a realistic corporate deployment consisting of a **Headquarters (HQ)**, a **Remote Branch Office**, and an **Upstream ISP / Public Internet DMZ**.

The project demonstrates end-to-end network engineering practices—including efficient **VLSM addressing**, **802.1Q VLAN segmentation**, **OSPF dynamic routing with default route propagation**, **NAT/PAT Overload**, and **Layer 2 / Layer 3 security hardening**.

---

## Core Architecture & Features
* **VLSM & IPAM Design:** Hierarchical private addressing from `10.10.0.0/23` and RFC 5737 documentation public IP blocks (`203.0.113.0/30`, `198.51.100.0/29`) to eliminate IP wastage.
* **Switching & Inter-VLAN Routing:** 802.1Q Trunking, Router-on-a-Stick (`R-HQ`), trunk pruning, and dedicated Management (`VLAN 99`) & Blackhole (`VLAN 999`) VLANs.
* **Dynamic Routing & WAN Connectivity:** Single-Area OSPF (Area 0) over HQ-to-Branch P2P WAN with `passive-interface default` and `default-information originate`.
* **Edge Services:** Local Cisco IOS DHCP pools with static exclusions, Public DNS resolution (`www.public-cloud.com`), and PAT/NAT Overload on the HQ edge router.
* **Defense-in-Depth Security:**
  * **Extended ACL (`ACL_GUEST_IN`):** Applied inbound on Guest Wi-Fi (`VLAN 30`) to block lateral movement into IT/Servers, Staff, Branch, and Management subnets while allowing DHCP and Internet access.
  * **Layer 2 Hardening:** Switch Port Security (sticky MAC, `maximum 1`, violation `shutdown`/`restrict`), unused ports shut down and parked in `VLAN 999`, and Native VLAN hardened to `999`.
  * **Secure Device Management:** SSHv2 (1024-bit RSA) enabled across all routers and switches with Telnet completely disabled (`transport input ssh`).

---

## Logical Topology
![Logical Network Topology](./screenshots/01-logical-topology.png)

---

## IPAM & VLSM Subnetting Plan

| Network Name | VLAN ID | Network / CIDR | Subnet Mask | Usable IP Range | Default Gateway | Max Hosts |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| HQ Staff LAN | 20 | `10.10.0.0/25` | `255.255.255.128` | `10.10.0.1 - 10.10.0.126` | `10.10.0.1` | 126 |
| HQ Guest Wi-Fi | 30 | `10.10.0.128/26` | `255.255.255.192` | `10.10.0.129 - 10.10.0.190` | `10.10.0.129` | 62 |
| Branch Office LAN | 40 | `10.10.0.192/26` | `255.255.255.192` | `10.10.0.193 - 10.10.0.254` | `10.10.0.193` | 62 |
| HQ IT/Admin & Servers | 10 | `10.10.1.0/27` | `255.255.255.224` | `10.10.1.1 - 10.10.1.30` | `10.10.1.1` | 30 |
| HQ Network Management | 99 | `10.10.1.32/28` | `255.255.255.240` | `10.10.1.33 - 10.10.1.46` | `10.10.1.33` | 14 |
| WAN P2P (HQ - Branch) | N/A | `10.10.1.48/30` | `255.255.255.252` | `10.10.1.49 - 10.10.1.50` | N/A | 2 |
| WAN Public (HQ - ISP) | N/A | `203.0.113.0/30` | `255.255.255.252` | `203.0.113.1 - 203.0.113.2` | `203.0.113.1` | 2 |
| Public Internet DMZ | N/A | `198.51.100.0/29` | `255.255.255.248` | `198.51.100.1 - 198.51.100.6` | `198.51.100.1` | 6 |

---

## VLAN Segmentation & Security Policy

| VLAN ID | VLAN Name | Location | Subnet | Role & Security Policy |
| :--- | :--- | :--- | :--- | :--- |
| `10` | `IT_ADMIN` | HQ | `10.10.1.0/27` | Privileged IT workstations & internal servers (`SRV-INT-01`) |
| `20` | `CORP_STAFF` | HQ | `10.10.0.0/25` | Corporate employees with internal & Internet access |
| `30` | `GUEST_WIFI` | HQ | `10.10.0.128/26` | WPA2-PSK wireless; isolated from internal LANs via Extended ACL |
| `40` | `BRANCH_STAFF` | Branch | `10.10.0.192/26` | Branch office clients & local switch management SVI |
| `99` | `MGMT` | HQ | `10.10.1.32/28` | Dedicated switch SVI management plane (`SW-HQ`) |
| `999` | `BLACKHOLE` | HQ & Branch | Unassigned | Native VLAN & parking VLAN for administratively down ports |

---

## Configuration Files
Full Cisco IOS CLI configurations are available in the [`./configs/`](./configs/) directory:
* [`R-HQ-running-config.txt`](./configs/R-HQ-running-config.txt) — Router-on-a-Stick, DHCP, OSPF, NAT/PAT Overload, Extended ACL, SSHv2
* [`R-BRANCH-running-config.txt`](./configs/R-BRANCH-running-config.txt) — Branch Gateway, Local DHCP, OSPF Area 0, SSHv2
* [`R-ISP-running-config.txt`](./configs/R-ISP-running-config.txt) — Simulated Upstream ISP Edge Router
* [`SW-HQ-running-config.txt`](./configs/SW-HQ-running-config.txt) — VLANs, 802.1Q Trunk Pruning, Port Security, Blackhole Ports, SVI Management
* [`SW-BRANCH-running-config.txt`](./configs/SW-BRANCH-running-config.txt) — Branch Access Switching, Port Security, SVI Management

---

## Verification & Testing Evidence

### 1. Layer 2: VLANs, 802.1Q Trunking, & Port Security (`SW-HQ`)
Verified active VLAN assignments, allowed VLAN pruning on `Gig0/1` (Native VLAN `999`), and sticky MAC learning with Port Security enabled.
![VLAN Trunk and Port Security](./screenshots/02-vlan-trunk-portsec.png)

### 2. Layer 3: OSPF Adjacency & Dynamic Default Route (`R-BRANCH`)
Confirmed OSPF `FULL` adjacency between `R-HQ` (`1.1.1.1`) and `R-BRANCH` (`2.2.2.2`), including propagation of the external default route (`O*E2 0.0.0.0/0`).
![OSPF Routing Table](./screenshots/03-ospf-routing-table.png)

### 3. Edge Connectivity: NAT/PAT Overload & Public DNS (`R-HQ`)
Validated end-to-end Internet access (`www.public-cloud.com`) from both HQ and Branch clients translated to the edge public IP `203.0.113.2`.
![NAT PAT Translations](./screenshots/04-nat-pat-translations.png)

### 4. Network Security: Extended ACL Guest Isolation (`R-HQ` & `MOBILE-GUEST`)
Confirmed `MOBILE-GUEST` successfully reaches public web/DNS services while ICMP/TCP access to `SRV-INT-01` (`10.10.1.10`) and `SW-HQ` (`10.10.1.34`) is explicitly dropped with incrementing ACL match counters.
![Extended ACL Guest Isolation](./screenshots/05-acl-guest-isolation.png)

### 5. Secure Remote Management: SSHv2 Enforcement (`PC-IT-01`)
Verified successful SSHv2 authentication to `SW-HQ` (`10.10.1.34`) and `SW-BRANCH` (`10.10.0.194`), while legacy Telnet connections are refused.
![SSH Remote Access](./screenshots/06-ssh-remote-access.png)

---

## How to Run This Lab
1. Clone this repository and open `./packet-tracer/enterprise-multi-branch-topology.pkt` using **Cisco Packet Tracer (v8.x or newer)**.
2. Allow ~30 seconds for Spanning Tree (PortFast) and OSPF adjacency convergence (or click **Fast Forward Time**).
3. Test connectivity and security policies using the credentials below:
   * **SSH Username:** `netadmin`
   * **SSH Password:** `CiscoAdmin2026!`
   * **Enable Secret:** `CiscoEnable2026!`
   * **Guest Wi-Fi SSID / Passphrase:** `Enterprise-Guest` / `GuestWifi2026!`

---

## Author
**Kabirudevalzah Koharu**
* Computer Engineering Undergraduate | Cisco Certified Support Technician (CCST) Networking
* Focus Areas: Network Engineering, NOC Operations, & Network Security
