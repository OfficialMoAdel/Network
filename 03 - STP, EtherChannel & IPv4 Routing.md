---
title: "03 - STP, EtherChannel & IPv4 Routing"
date: 2026-11-25
tags:
  - cisco/ccna
  - networking/stp
  - networking/pvstp
  - networking/etherchannel
  - networking/lacp
  - networking/pagp
  - networking/routing
  - networking/static-routing
  - networking/eigrp
  - networking/ospf
  - networking/bgp
aliases:
  - CCNA Part 03
  - STP EtherChannel and IPv4 Routing
status: completed
related:
  - "[[00 - Cisco CCNA MOC]]"
  - "[[02 - Remote Access, VTP & Port Security]]"
  - "[[04 - ACL, NAT & IPv6]]"
  - "[[CCNA Commands & Troubleshooting]]"
---

# 03 - STP, EtherChannel & IPv4 Routing

> [!abstract] Navigation
> **Previous:** [[02 - Remote Access, VTP & Port Security]] | **Index:** [[00 - Cisco CCNA MOC]] | **Next:** [[04 - ACL, NAT & IPv6]] | **Commands:** [[CCNA Commands & Troubleshooting#4) STP, EtherChannel & CDP|STP/EC]] • [[CCNA Commands & Troubleshooting#6) OSPF|OSPF]] • [[CCNA Commands & Troubleshooting#7) EIGRP|EIGRP]] • [[CCNA Commands & Troubleshooting#7B) BGP (eBGP Basics)|BGP]]
> **Covers:** PDF Pages 44–76 (STP Election, Cost & Speed Manipulation, PVSTP Load Balancing, Port States & PortFast, EtherChannel LACP/PAgP/L3, Static Routing 1–4 Routers, EIGRP, Single/Multi-Area OSPF, IGP vs. EGP, and eBGP).

---

## 1. Spanning Tree Protocol (STP) Fundamentals

**STP (IEEE 802.1D)** is enabled by default on Cisco switches to prevent **Layer 2 switching loops** in redundant topologies.

```mermaid
flowchart LR
    PC1["PC1"] ---|"Fa0/3"| SW1["SW1 (2960-24TT)<br/>MAC: 000a.418c.be2b<br/>Root Bridge"]
    SW1 ===|"Fa0/1 (DP) <== FWD ==> Fa0/1 (RP)"| SW2["SW2 (2960-24TT)<br/>MAC: 0090.0c43.3a87<br/>Non-Root Bridge"]
    SW1 -.-|"Fa0/2 (DP) - - BLK - - Fa0/2 (AP)"| SW2
    SW2 ---|"Fa0/3"| PC2["PC2"]

    style SW1 fill:#dcfce7,stroke:#16a34a,color:#000
```

$$
\text{Bridge ID} = \text{Priority (Default } 32768\text{)} + \text{VLAN ID (Extended System ID)} + \text{MAC Address}
$$

> [!info] Election Rules (Lowest Value Always Wins)
> 1. **Root Bridge (RB):** Lowest Priority; tie-breaker is lowest MAC address.
> 2. **Designated Port (DP — FWD):** All ports on the Root Bridge, plus the lowest-cost/lowest-BID side on every remaining link.
> 3. **Root Port (RP — FWD):** One port per Non-Root switch with the lowest cumulative path cost to the Root Bridge.
> 4. **Alternate Port (AP — BLK):** Any remaining port is blocked to break the loop.

### 3-Switch Election Lab (`show interface vlan 1` & `show spanning-tree`)

| Switch | Base MAC Address | Bridge Priority (VLAN 1) | Role |
| :---: | :--- | :---: | :--- |
| **SWA** | `0090.0c70.75e4` | `32769` | Non-Root Bridge (`Fa0/2` Blocked) |
| **SWB** | ==`0009.7c1b.5d12`== | `32769` | ==Root Bridge== (Lowest MAC) |
| **SWC** | `0060.4717.c883` | `32769` | Non-Root Bridge |

```mermaid
flowchart TB
    SWA["SWA (2960-24TT)<br/>MAC: 0090.0c70.75e4<br/>Non-Root Bridge"]
    SWB["SWB (2960-24TT)<br/>MAC: 0009.7c1b.5d12<br/>ROOT BRIDGE"]
    SWC["SWC (2960-24TT)<br/>MAC: 0060.4717.c883<br/>Non-Root Bridge"]

    SWB ===|"Fa0/1 (DP) <== 100Mb (Cost 19) ==> Fa0/1 (RP)"| SWA
    SWB ===|"Fa0/2 (DP) <== 100Mb (Cost 19) ==> Fa0/1 (RP)"| SWC
    SWC -.-|"Fa0/2 (DP) - - 100Mb (BLK) - - Fa0/2 (AP)"| SWA

    style SWB fill:#dcfce7,stroke:#16a34a,color:#000
```

### STP Path Cost & Bandwidth Manipulation

| Link Bandwidth | IEEE STP Cost |
| :---: | :---: |
| **10 Mbps** | `100` |
| **100 Mbps** | `19` |
| **1 Gbps** | `4` |
| **10 Gbps** | `2` |

^stp-cost-table

Forcing `Fa0/1` between `SWA` and `SWB` to **10 Mbps** (`speed 10`) raises its cost from `19` to `100`. Since the 2-hop path via `SWC` costs $19 + 19 = 38 < 100$, `SWA` moves its **Root Port** to `Fa0/2` and blocks `Fa0/1`:

```cisco
! Apply on both SWA and SWB
Switch(config)# interface fa0/1
Switch(config-if)# speed 10
```

---

## 2. PVSTP Load Balancing, Port States & PortFast

### Per-VLAN Spanning Tree (`PVST+`) Load Balancing

```mermaid
flowchart TB
    PC5["PC5 (VLAN 1)"] ---|"Fa0/3"| SWA["SWA<br/>VLAN 1: Fa0/2 BLK<br/>VLAN 2: Fa0/1 BLK"]
    PC6["PC6 (VLAN 2)"] ---|"Fa0/4"| SWA

    PC3["PC3 (VLAN 1)"] ---|"Fa0/3"| SWB["SWB<br/>ROOT for VLAN 1 (32769)"]
    PC4["PC4 (VLAN 2)"] ---|"Fa0/4"| SWB

    SWC["SWC<br/>ROOT for VLAN 2 (20482)"]

    SWB ===|"VLAN 1 Active Path<br/>(VLAN 2 Blocked at SWA)"| SWA
    SWB ===|"VLAN 2 Active Path"| SWC
    SWC ===|"VLAN 2 Active Path<br/>(VLAN 1 Blocked at SWA)"| SWA

    style SWB fill:#fce7f3,stroke:#db2777,color:#000
    style SWC fill:#e0f2fe,stroke:#0284c7,color:#000
```

```cisco
! Make SWC the Root Bridge for VLAN 2 (priority must be a multiple of 4096)
SWC(config)# spanning-tree vlan 2 priority 20480

! Or use root primary / secondary macro (sets priority to 24576 / 28672)
SW2(config)# spanning-tree vlan 1 root primary
```

### Standard STP Port States & PortFast

```mermaid
flowchart LR
    BLK["Blocking (BLK)<br/>Max Age: 20 sec<br/>Receives BPDUs only"] -->|"Topology Change"| LSN["Listening (LSN)<br/>Forward Delay: 15 sec<br/>Sends/Receives BPDUs"]
    LSN -->|"15 sec"| LRN["Learning (LRN)<br/>Forward Delay: 15 sec<br/>Populates MAC Table"]
    LRN -->|"15 sec"| FWD["Forwarding (FWD)<br/>Normal Data Traffic"]

    style BLK fill:#fee2e2,stroke:#dc2626,color:#000
    style LSN fill:#fef3c7,stroke:#d97706,color:#000
    style LRN fill:#fef3c7,stroke:#d97706,color:#000
    style FWD fill:#dcfce7,stroke:#16a34a,color:#000
```

```cisco
! Skip 30-second Listening/Learning delay on end-host access ports ONLY
SW1(config)# interface fa0/3
SW1(config-if)# spanning-tree portfast
```

> [!danger] PortFast Safety Warning
> ==🔴Never enable PortFast on switch-to-switch links.== Use it only on access ports connected to single end hosts (pair with `spanning-tree bpduguard enable` in production).

```cisco
! Modern IOS syntax (per-interface)
SW1(config)# interface fa0/3
SW1(config-if)# spanning-tree portfast edge
SW1(config-if)# spanning-tree bpduguard enable

! Global deployment for ALL access ports (automatically skips trunk ports)
SW1(config)# spanning-tree portfast default
SW1(config)# spanning-tree portfast bpduguard default
```

---

## 3. EtherChannel (LACP, PAgP & Layer 3)

**EtherChannel** bundles multiple physical cables into a single logical `Port-channel` (e.g., $3 \times 100\text{ Mbps} = 300\text{ Mbps}$) without STP blocking.

| Protocol | Layer | Vendor Support | Compatible Mode Pairs | Incompatible Pair |
| :--- | :---: | :--- | :--- | :--- |
| **LACP** (`802.3ad`) | L2 & L3 | ==Open Standard (All Vendors)== | `active`+`active`, `active`+`passive` | `passive`+`passive` |
| **PAgP** | L2 & L3 | Cisco Proprietary | `desirable`+`desirable`, `desirable`+`auto` | `auto`+`auto` |
| **Static (`on`)** | L2 & L3 | All Vendors (No Negotiation) | `on`+`on` | `on` + any dynamic mode |

^etherchannel-types

### Layer 2 EtherChannel Lab (LACP + PAgP)

```mermaid
flowchart LR
    PC0["PC0"] ---|"Fa0/4"| SW0["Switch0 (2960)"]
    SW0 ===|"Po1 (LACP: active/passive)<br/>Fa0/1–Fa0/3 (300 Mbps Trunk)"| SW1["Switch1 (2960)"]
    SW1 ---|"Fa0/4"| PC1["PC1"]
    SW1 ===|"Po2 (PAgP: desirable/desirable)<br/>Fa0/5–Fa0/7 <-> Fa0/1–Fa0/3 (300 Mbps Trunk)"| MLS0["Multilayer Switch0 (3560-24PS)"]
    MLS0 ---|"Fa0/4"| PC2["PC2"]
```

```cisco
! --- LACP: Switch0 (Group 1, active) <-> Switch1 (Group 1, passive) ---
Switch0(config)# interface range fa0/1-3
Switch0(config-if-range)# switchport mode trunk
Switch0(config-if-range)# channel-group 1 mode active

Switch1(config)# interface range fa0/1-3
Switch1(config-if-range)# switchport mode trunk
Switch1(config-if-range)# channel-group 1 mode passive

! --- PAgP: Switch1 (Group 2, desirable) <-> MLS0 (Group 2, desirable) ---
Switch1(config)# interface range fa0/5-7
Switch1(config-if-range)# switchport mode trunk
Switch1(config-if-range)# channel-group 2 mode desirable

MLS0(config)# interface range fa0/1-3
MLS0(config-if-range)# switchport trunk encapsulation dot1q
MLS0(config-if-range)# switchport mode trunk
MLS0(config-if-range)# channel-group 2 mode desirable

! Verify: Po1(SU) LACP | Po2(SU) PAgP  (S=Layer2, U=In Use, P=In Port-Channel)
Switch1# show etherchannel summary
```

### Layer 3 EtherChannel (`MLS1` $\leftrightarrow$ `MLS2`)

```mermaid
flowchart LR
    MLS1["Multilayer Switch1 (3560)<br/>int Po1: 10.10.10.1/24"] ===|"Po1 (RU) — Layer 3 Static (mode on)<br/>Fa0/1–Fa0/3 (300 Mbps Routed)"| MLS2["Multilayer Switch2 (3560)<br/>int Po1: 10.10.10.2/24"]
```

```cisco
MLS1(config)# interface range fa0/1-3
MLS1(config-if-range)# no switchport
MLS1(config-if-range)# channel-group 1 mode on
MLS1(config-if-range)# exit
MLS1(config)# interface po1
MLS1(config-if)# ip address 10.10.10.1 255.255.255.0
! Verify: Po1(RU)  (R=Layer3, U=In Use)
```

### Layer 3 LACP EtherChannel & Layer 2 Static (`mode on`)

In production, **Layer 3 EtherChannel with LACP** is generally preferred over `mode on` because LACP detects miswiring and unidirectional link issues before bundling ports.

```cisco
! --- Layer 3 LACP (SW3: active <-> SW4: passive) ---
SW3(config)# interface range e0/0-1
SW3(config-if-range)# no switchport
SW3(config-if-range)# no ip address
SW3(config-if-range)# channel-group 34 mode active
SW3(config-if-range)# no shutdown
SW3(config-if-range)# exit

SW3(config)# interface port-channel 34
SW3(config-if)# no switchport
SW3(config-if)# ip address 10.1.1.1 255.255.255.0
SW3(config-if)# no shutdown

! On SW4: identical commands with 'channel-group 34 mode passive' and IP 10.1.1.2/24

! --- Layer 2 Static EtherChannel (No Negotiation: both sides must be 'on') ---
SW2(config)# interface range e0/2-3
SW2(config-if-range)# switchport trunk encapsulation dot1q
SW2(config-if-range)# switchport mode trunk
SW2(config-if-range)# channel-group 24 mode on
```

> [!tip] Redundancy Test & Common Mismatch Checklist
> - **Failover Test:** Run `shutdown` on one member interface (`e0/0`), then check `show etherchannel summary`. The logical `Po34(RU)` stays **up/up** as long as at least one member remains active (`P`).
> - **Suspended Ports (`I` / `s` / `err-disabled`):** All bundled ports must match in **Speed**, **Duplex**, **Switchport Mode** (access/trunk or `no switchport`), **Native VLAN**, and **Allowed VLANs**.
> - **Verify Negotiation:** `show lacp neighbor` | `show pagp neighbor` | `show etherchannel load-balance`


> [!info] EtherChannel Load Balancing (Per-Flow Hashing)
> EtherChannel distributes traffic **per-flow** (not per-packet) using a hash of frame headers (`src-mac`, `dst-mac`, `src-dst-mac`, `src-ip`, `dst-ip`, or **`src-dst-ip`**) so packets within the same flow stay in order:
> ```cisco
> Switch(config)# port-channel load-balance src-dst-ip
> Switch# show etherchannel load-balance
> ```

---

## 4. Static Routing (1 to 4 Routers + VLANs)

Syntax: `ip route <destination-network> <subnet-mask> <next-hop-ip>`

### 3-Router Static Topology (5 Networks)

```mermaid
flowchart LR
    PC1["PC1<br/>192.168.1.10/24"] ---|"Fa0/0: 192.168.1.1"| R1["Router 1"]
    R1 ===|"Fa0/1: 10.10.10.1 <==> Fa0/0: 10.10.10.2"| R2["Router 2"]
    R2 ---|"Fa0/1: 192.168.2.1"| PC2["PC2<br/>192.168.2.10/24"]
    R2 ===|"Fa1/0: 10.20.20.1 <==> Fa0/1: 10.20.20.2"| R3["Router 3"]
    R3 ---|"Fa0/0: 192.168.3.1"| PC3["PC3<br/>192.168.3.10/24"]
```

```cisco
! Router 1
R1(config)# ip route 192.168.2.0 255.255.255.0 10.10.10.2
R1(config)# ip route 10.20.20.0 255.255.255.0 10.10.10.2
R1(config)# ip route 192.168.3.0 255.255.255.0 10.10.10.2

! Router 2 (middle router asks R1 for left networks and R3 for right networks)
R2(config)# ip route 192.168.1.0 255.255.255.0 10.10.10.1
R2(config)# ip route 192.168.3.0 255.255.255.0 10.20.20.2

! Router 3
R3(config)# ip route 192.168.2.0 255.255.255.0 10.20.20.1
R3(config)# ip route 10.10.10.0 255.255.255.0 10.20.20.1
R3(config)# ip route 192.168.1.0 255.255.255.0 10.20.20.1
```

### 4-Router + VLANs 40 & 50 Topology (9 Total Paths)

```mermaid
flowchart LR
    PC1["PC1<br/>192.168.1.10/24"] --- R1["R1<br/>LAN: .1.1"]
    R1 ===|"10.10.10.0/24<br/>.1 <-> .2"| R2["R2<br/>LAN: .2.1"]
    R2 --- LP1["Laptop1<br/>192.168.2.10/24"]
    R2 ===|"10.20.20.0/24<br/>.1 <-> .2"| R3["R3<br/>LAN: .3.1"]
    R3 --- PC2["PC2<br/>192.168.3.10/24"]
    R3 ===|"10.30.30.0/24<br/>.1 <-> .2"| R4["R4<br/>LAN: .4.1"]
    R4 --- LP0["Laptop0<br/>192.168.4.10/24"]
    R4 ===|"Fa1/0 (Trunk)"| SW["Switch (2960)"]
    SW --- V40["VLAN 40<br/>192.168.40.0/24"]
    SW --- V50["VLAN 50<br/>192.168.50.0/24"]
```

> [!example]- Complete 9-Path Static Routing Matrix
>
> | Destination Network | Router 1 | Router 2 | Router 3 | Router 4 |
> | :--- | :--- | :--- | :--- | :--- |
> | `192.168.1.0/24` | `C` (`Fa0/0`) | `S` via `10.10.10.1` | `S` via `10.20.20.1` | `S` via `10.30.30.1` |
> | `10.10.10.0/24` | `C` (`Fa0/1`) | `C` (`Fa0/0`) | `S` via `10.20.20.1` | `S` via `10.30.30.1` |
> | `192.168.2.0/24` | `S` via `10.10.10.2` | `C` (`Fa0/1`) | `S` via `10.20.20.1` | `S` via `10.30.30.1` |
> | `10.20.20.0/24` | `S` via `10.10.10.2` | `C` (`Fa1/0`) | `C` (`Fa0/1`) | `S` via `10.30.30.1` |
> | `192.168.3.0/24` | `S` via `10.10.10.2` | `S` via `10.20.20.2` | `C` (`Fa0/0`) | `S` via `10.30.30.1` |
> | `10.30.30.0/24` | `S` via `10.10.10.2` | `S` via `10.20.20.2` | `C` (`Fa1/0`) | `C` (`Fa0/0`) |
> | `192.168.4.0/24` | `S` via `10.10.10.2` | `S` via `10.20.20.2` | `S` via `10.30.30.2` | `C` (`Fa0/1`) |
> | `192.168.40.0/24` (VLAN 40) | `S` via `10.10.10.2` | `S` via `10.20.20.2` | `S` via `10.30.30.2` | `C` (`Fa1/0.40`) |
> | `192.168.50.0/24` (VLAN 50) | `S` via `10.10.10.2` | `S` via `10.20.20.2` | `S` via `10.30.30.2` | `C` (`Fa1/0.50`) |

### Floating Static Routing (Backup Path Failover)

A **Floating Static Route** is configured with a higher **Administrative Distance (AD)** than the primary route so it remains hidden from the routing table until the primary path fails.

```mermaid
flowchart LR
    R1["R1<br/>Lo1: 1.1.1.1/32"]
    R2["R2<br/>Lo2: 2.2.2.2/32"]

    R1 ===|"Fa0/0: 10.0.0.1/30 <== Primary (AD 1) ==> Fa0/0: 10.0.0.2/30"| R2
    R1 -.-|"Fa1/0: 11.0.0.1/30 - - Backup (AD 200) - - Fa1/0: 11.0.0.2/30"| R2
```

```cisco
! --- R1 ---
R1(config)# interface lo1
R1(config-if)# ip address 1.1.1.1 255.255.255.255
R1(config)# interface fa0/0
R1(config-if)# description PRIMARY_TO_R2
R1(config-if)# ip address 10.0.0.1 255.255.255.252
R1(config-if)# no shutdown
R1(config)# interface fa1/0
R1(config-if)# description BACKUP_TO_R2
R1(config-if)# ip address 11.0.0.1 255.255.255.252
R1(config-if)# no shutdown

! Primary Static Route (Default AD = 1) + Floating Backup (AD = 200)
R1(config)# ip route 2.2.2.2 255.255.255.255 10.0.0.2
R1(config)# ip route 2.2.2.2 255.255.255.255 11.0.0.2 200

! --- R2 ---
R2(config)# interface lo2
R2(config-if)# ip address 2.2.2.2 255.255.255.255
R2(config)# interface fa0/0
R2(config-if)# ip address 10.0.0.2 255.255.255.252
R2(config-if)# no shutdown
R2(config)# interface fa1/0
R2(config-if)# ip address 11.0.0.2 255.255.255.252
R2(config-if)# no shutdown

R2(config)# ip route 1.1.1.1 255.255.255.255 10.0.0.1
R2(config)# ip route 1.1.1.1 255.255.255.255 11.0.0.1 200
```

> [!warning] Best Practice: Next-Hop IP vs. Exit Interface on Ethernet
> Avoid using a bare Ethernet exit interface (`ip route 2.2.2.2 255.255.255.255 fa0/0`) without a next-hop IP. On multi-access Ethernet links, that forces the router to rely on **Proxy ARP** for every destination IP. Specify the **next-hop IP** (or both exit interface + next-hop IP: `fa0/0 10.0.0.2`).

> [!info] Choosing the Floating AD Value
> - Backing up a **Static Route (`AD 1`)** $\rightarrow$ use any AD $> 1$ (e.g., `5` or `200`).
> - Backing up **EIGRP (`AD 90`)** $\rightarrow$ use AD $> 90$ (e.g., `100`).
> - Backing up **OSPF (`AD 110`)** $\rightarrow$ use AD $> 110$ (e.g., `130`).

> [!example]- Failover & Failback Verification
> ```text
> ! 1. Normal State (Primary Active)
> R1# show ip route static
> S     2.2.2.2/32 [1/0] via 10.0.0.2
>
> ! 2. Simulate Primary Failure (shutdown Fa0/0 on R1)
> R1(config-if)# shutdown
> R1# show ip route static
> S     2.2.2.2/32 [200/0] via 11.0.0.2
> R1# ping 2.2.2.2 source 1.1.1.1     ! Succeeds via backup link
>
> ! 3. Restore Primary (no shutdown Fa0/0) -> automatically reverts to [1/0] via 10.0.0.2
> ```


---

## 5. Dynamic Routing: EIGRP, OSPF & BGP

| Protocol | Category | Standard | Route Code / AD | Primary Use Case |
| :--- | :---: | :--- | :---: | :--- |
| **EIGRP** | IGP | Cisco Proprietary | `D` / `90` | Cisco-only enterprises; fast convergence, unequal-cost load balancing |
| **OSPF** | IGP | ==Open Standard== | `O` / `110` | Multi-vendor enterprises; link-state, hierarchical areas & backbone |
| **IS-IS** | IGP | ==Open Standard== | `i` / `115` | Very large ISP core networks |
| **BGP** | **EGP** | ==Open Standard== | `B` / `20` (eBGP) | Routing **between Autonomous Systems (AS)** across the global Internet |

^dynamic-routing-comparison

### A. EIGRP (Autonomous System Number Must Match)

```mermaid
flowchart LR
    PC1["PC1<br/>192.168.1.2/24"] ---|"Fa0/1: .1.1"| R1["R1 (2811)<br/>EIGRP AS 10"]
    R1 ===|"Fa0/0: 10.10.10.1/24 <==> Fa0/0: 10.10.10.2/24"| R2["R2 (2811)<br/>EIGRP AS 10"]
    R2 ---|"Fa0/1: .2.1"| PC2["PC2<br/>192.168.2.2/24"]
```

```cisco
! Router 1
R1(config)# router eigrp 10
R1(config-router)# network 10.10.10.0
R1(config-router)# network 192.168.1.0

! Router 2
R2(config)# router eigrp 10
R2(config-router)# network 10.10.10.0
R2(config-router)# network 192.168.2.0

! Verify
R2# show ip eigrp neighbors
R2# show ip route
```

#### EIGRP Internals: Tables, Packets, DUAL & Metric Formula

- **3 EIGRP Tables:**
  1. **Neighbor Table** (`show ip eigrp neighbors`) — Directly connected EIGRP peers.
  2. **Topology Table** (`show ip eigrp topology`) — All learned paths (**Successor** = primary best path; **Feasible Successor** = loop-free backup path).
  3. **Routing Table** (`show ip route eigrp`) — Best paths installed in the RIB.
- **5 EIGRP Packet Types:** `Hello` (neighbor discovery), `Update` (route changes), `Query` (asking neighbors when a route fails), `Reply` (answering queries), and `ACK` (reliable delivery confirmation).
- **DUAL (Diffusing Update Algorithm):** Guarantees loop-free routing and instant failover to a Feasible Successor without recomputation.
- **Composite Metric Formula:** Uses 5 K-values (by default $K_1 = 1, K_3 = 1$ and $K_2 = K_4 = K_5 = 0$, meaning **Bandwidth** and **Delay** only):

$$\text{EIGRP Metric} = 256 \times \left(\frac{10^7}{\text{Lowest Bandwidth (Kbps)}} + \sum \text{Delays (tens of }\mu\text{s)}\right)$$

> [!info] Distance-Vector Routing Loop Prevention Mechanisms
> - **Max Hop Count:** Caps metric reachability (e.g., RIP = `15`, unreachable at `16`; EIGRP default = `100`, max = `255`).
> - **Split Horizon:** Never advertise a route back out the same interface it was learned on.
> - **Route Poisoning:** Immediately advertises a failed network with an infinite metric so neighbors discard it.
> - **Triggered Updates:** Sends an update immediately upon link failure instead of waiting for periodic timers.
> - **Hold-Down Timers:** Temporarily suppresses accepting new updates for a down route to allow convergence.

#### EIGRP Unequal-Cost Load Balancing (`variance`)

EIGRP supports unequal-cost load balancing across multiple paths using the **`variance <multiplier>`** command (default is `1`, meaning equal-cost only).

```mermaid
flowchart TB
    R1["R1 (EIGRP AS 1)<br/>variance 2"]
    R2["R2 (EIGRP AS 1)<br/>Lo1: 2.2.2.2/32"]
    R3["R3 (EIGRP AS 1)"]

    R1 ===|"Se1/0: 10.0.0.1/30 <==> Se1/0: 10.0.0.2/30<br/>Successor (Metric: 2,297,856)"| R2
    R1 -.-|"Se1/1: 11.0.0.1/30 <==> Se1/1: 11.0.0.2/30<br/>Feasible Successor (Metric: 2,300,416)"| R3
    R3 ===|"Fa0/0: 12.0.0.3/24 <==> Fa0/0: 12.0.0.2/24"| R2
```

> [!important] Two Mandatory Conditions for `variance` to Work
> 1. **Feasibility Condition (FC):** The backup path **must first qualify as a Feasible Successor** ($\text{RD} < \text{FD}$, where Reported Distance is the neighbor's metric to the destination, and Feasible Distance is R1's best total metric). If it fails FC, even `variance 128` will not install it.
> 2. **Variance Multiplier Rule:** The backup path's total metric must satisfy:
> $$\text{Backup Total Metric} < \text{FD} \times \text{Variance}$$
>
> **Lab Math for `2.2.2.2/32`:**
> - **Feasibility Check:** $\text{RD}_{\text{R3}} = 156,160 < \text{FD}_{\text{R1}} = 2,297,856$ $\rightarrow$ **Pass** (Valid Feasible Successor).
> - **Variance 2 Check:** $2,300,416 < (2,297,856 \times 2 = 4,595,712)$ $\rightarrow$ **Pass** (Installed in RIB).

```cisco
! --- R1 ---
R1(config)# interface s1/0
R1(config-if)# ip address 10.0.0.1 255.255.255.252
R1(config-if)# no shutdown
R1(config)# interface s1/1
R1(config-if)# ip address 11.0.0.1 255.255.255.252
R1(config-if)# no shutdown

R1(config)# router eigrp 1
R1(config-router)# no auto-summary
R1(config-router)# network 10.0.0.1 0.0.0.0
R1(config-router)# network 11.0.0.1 0.0.0.0
R1(config-router)# variance 2

! --- R2 ---
R2(config)# interface lo1
R2(config-if)# ip address 2.2.2.2 255.255.255.255
R2(config)# interface s1/0
R2(config-if)# ip address 10.0.0.2 255.255.255.252
R2(config-if)# no shutdown
R2(config)# interface fa0/0
R2(config-if)# ip address 12.0.0.2 255.255.255.0
R2(config-if)# no shutdown

R2(config)# router eigrp 1
R2(config-router)# no auto-summary
R2(config-router)# network 2.2.2.2 0.0.0.0
R2(config-router)# network 10.0.0.2 0.0.0.0
R2(config-router)# network 12.0.0.2 0.0.0.0

! --- R3 ---
R3(config)# interface s1/1
R3(config-if)# ip address 11.0.0.2 255.255.255.252
R3(config-if)# no shutdown
R3(config)# interface fa0/0
R3(config-if)# ip address 12.0.0.3 255.255.255.0
R3(config-if)# no shutdown

R3(config)# router eigrp 1
R3(config-router)# no auto-summary
R3(config-router)# network 11.0.0.2 0.0.0.0
R3(config-router)# network 12.0.0.3 0.0.0.0
```

> [!example]- Verification Outputs (Before vs. After `variance 2`)
> ```text
> ! 1. Topology Table BEFORE variance (1 successor, 1 feasible successor)
> R1# show ip eigrp topology
> P 2.2.2.2/32, 1 successors, FD is 2297856
>         via 10.0.0.2 (2297856/128256), Serial1/0
>         via 11.0.0.2 (2300416/156160), Serial1/1
>
> ! 2. Routing Table AFTER variance 2 (both unequal paths installed)
> R1# show ip route eigrp
> D     2.2.2.2/32 [90/2300416] via 11.0.0.2, 00:00:13, Serial1/1
>                  [90/2297856] via 10.0.0.2, 00:00:13, Serial1/0
>
> ! 3. Verify Exact Traffic Share Ratio
> R1# show ip route 2.2.2.2
>   * 10.0.0.2, from 10.0.0.2, via Serial1/0
>       Route metric is 2297856, traffic share count is 1
>     11.0.0.2, from 11.0.0.2, via Serial1/1
>       Route metric is 2300416, traffic share count is 1
>
> ! 4. Traceroute confirms packets alternate across both links
> R1# traceroute 2.2.2.2
>   1 10.0.0.2 36 msec
>     11.0.0.2 48 msec
>     10.0.0.2 20 msec
> ```

> [!tip] Observing a True Unequal Ratio (e.g., 2:1)
> Because `2,297,856` and `2,300,416` are almost identical, integer division gives a **1:1** `traffic share count`. To see a **2:1** split in your lab, increase the delay on `R1`'s `Serial1/1` (e.g., `delay 4000` tens of microseconds) and re-check `show ip route 2.2.2.2`. Also use `show ip eigrp topology all-links` if a backup path fails FC and is hidden from the default topology table.




---

### B. OSPF (Single-Area & Multi-Area)

Wildcard Mask Formula: $\text{Wildcard Mask} = 255.255.255.255 - \text{Subnet Mask}$ (`/24` $\rightarrow$ `0.0.0.255`, `/30` $\rightarrow$ `0.0.0.3`).

```mermaid
flowchart LR
    subgraph AREA0["OSPF Area 0 (Backbone)"]
        R1["R1<br/>LAN: 192.168.1.0/24"] ===|"10.10.10.0/24"| R2["R2<br/>LAN: 192.168.2.0/24"]
    end

    R2 ===|"10.20.20.0/30 (Area 0)"| R3["R3 (ABR)<br/>Bridges Area 0 & Area 1"]

    subgraph AREA1["OSPF Area 1"]
        R3 --- LAN3["LAN: 192.168.3.0/24"]
        R3 ===|"10.30.30.0/30 (Area 1)"| R4["R4<br/>LAN: 192.168.4.0/24"]
        R4 ===|"Trunk"| SW["Switch<br/>VLAN 10 (.10.0/24)<br/>VLAN 20 (.20.0/24)<br/>VLAN 30 (.30.0/24)"]
    end

    style R3 fill:#fef3c7,stroke:#d97706,color:#000
```

```cisco
! Router 1 (Area 0)
router ospf 1
 network 10.10.10.0 0.0.0.255 area 0
 network 192.168.1.0 0.0.0.255 area 0

! Router 2 (Area 0)
router ospf 1
 network 10.10.10.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.255 area 0
 network 10.20.20.0 0.0.0.3 area 0

! Router 3 (ABR — bridges Area 0 and Area 1)
router ospf 1
 network 10.20.20.0 0.0.0.3 area 0
 network 192.168.3.0 0.0.0.255 area 1
 network 10.30.30.0 0.0.0.3 area 1

! Router 4 (Area 1)
router ospf 1
 network 10.30.30.0 0.0.0.3 area 1
 network 192.168.4.0 0.0.0.255 area 1
 network 192.168.10.0 0.0.0.255 area 1
 network 192.168.20.0 0.0.0.255 area 1
 network 192.168.30.0 0.0.0.255 area 1
```

#### OSPF Internals: Tables, Packets, Router ID & DR/BDR Election

- **3 OSPF Tables:**
  1. **Neighbor Table** (`show ip ospf neighbor`) — Adjacent OSPF peers (requires matching **Area ID**, **Hello/Dead timers**—default `10s / 40s` on Ethernet, **Subnet**, and **Auth**).
  2. **LSDB / Topology Table** (`show ip ospf database`) — Complete map of all LSAs in the area; **SPF (Dijkstra)** algorithm runs on this table.
  3. **Routing Table** (`show ip route ospf`) — Shortest loop-free paths installed in the RIB.
- **5 OSPF Packet Types:** `Hello` $\rightarrow$ `DBD` (*Database Description*) $\rightarrow$ `LSR` (*Link-State Request*) $\rightarrow$ `LSU` (*Link-State Update*) $\rightarrow$ `LSAck` (*Acknowledgment*).
- **Router ID Election Priority (Highest Wins):**
  1. Manually configured **`router-id <a.b.c.d>`** *(run `clear ip ospf process` to apply immediately)*.
  2. Highest IP address on an active **Loopback** interface.
  3. Highest IP address on an active **Physical** interface.
- **OSPF Network Types:** **Point-to-Point** (no DR/BDR), **Broadcast Multi-Access** (Ethernet — elects DR/BDR), and **NBMA** (Non-Broadcast Multi-Access — requires manual neighbor config).
- **DR / BDR Election (Broadcast Segments):**
  - Elected by **highest interface priority** (`0–255`, default `1`; setting `ip ospf priority 0` prevents becoming DR/BDR). Tie-breaker is **highest Router ID**.
  - **Non-Preemptive:** Adding a router with a higher priority will ==not== preempt an existing DR until the current DR fails or OSPF restarts.
  - **Multicast Addresses:** Routers send updates to DR/BDR on ==`224.0.0.6`==; DR floods updates to all OSPF routers on ==`224.0.0.5`==.
- **Passive Interface:** `passive-interface <int>` stops sending OSPF `Hello` packets on LAN/user-facing ports (saves CPU and blocks rogue OSPF peers) while still advertising the subnet.

#### Interface-Level OSPF, Cost Engineering & Default Route Origination

Instead of `network` statements under `router ospf`, you can enable OSPF directly on an interface with **`ip ospf <pid> area <id>`** (cleaner and less prone to wildcard errors).

```mermaid
flowchart TB
    ISP["ISP / Edge<br/>192.168.1.2/24"]
    R1["R1 (OSPF ASBR)<br/>Fa2/0: 192.168.1.1/24<br/>default-information originate"]
    R2["R2<br/>Lo1: 2.2.2.2/32"]
    R3["R3"]

    ISP ---|"Default Route<br/>0.0.0.0/0"| R1
    R1 -.-|"Fa0/0: 10.0.0.1/30 <-> Fa0/0: 10.0.0.2/30<br/>Manual Cost = 30 (Avoided)"| R2
    R1 ===|"Fa1/0: 11.0.0.1/30 <-> Fa1/0: 11.0.0.2/30<br/>Cost = 1 (Preferred)"| R3
    R3 ===|"Fa0/0: 12.0.0.1/30 <-> Fa1/0: 12.0.0.2/30<br/>Cost = 1 (Preferred)"| R2
```

$$\text{OSPF Cost} = \frac{\text{Reference Bandwidth (Default } 100\text{ Mbps)}}{\text{Interface Bandwidth}}$$

```cisco
! --- R1: Interface-Level OSPF + Cost Manipulation + Default Route ---
R1(config)# interface fa0/0
R1(config-if)# ip address 10.0.0.1 255.255.255.252
R1(config-if)# ip ospf 1 area 0
R1(config-if)# ip ospf cost 30
R1(config-if)# no shutdown

R1(config)# interface fa1/0
R1(config-if)# ip address 11.0.0.1 255.255.255.252
R1(config-if)# ip ospf 1 area 0
R1(config-if)# ip ospf cost 1
R1(config-if)# no shutdown

R1(config)# interface fa2/0
R1(config-if)# description TO_ISP
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown

! Static Default Route toward ISP + Advertise into OSPF as Type 5 LSA (O*E2)
R1(config)# ip route 0.0.0.0 0.0.0.0 192.168.1.2
R1(config)# router ospf 1
R1(config-router)# default-information originate

! --- R2 (Match Cost 30 on Fa0/0 to prevent Asymmetric Routing) ---
R2(config)# interface lo1
R2(config-if)# ip address 2.2.2.2 255.255.255.255
R2(config-if)# ip ospf 1 area 0
R2(config)# interface fa0/0
R2(config-if)# ip address 10.0.0.2 255.255.255.252
R2(config-if)# ip ospf 1 area 0
R2(config-if)# ip ospf cost 30
R2(config-if)# no shutdown
R2(config)# interface fa1/0
R2(config-if)# ip address 12.0.0.2 255.255.255.252
R2(config-if)# ip ospf 1 area 0
R2(config-if)# no shutdown

! --- R3 ---
R3(config)# interface fa0/0
R3(config-if)# ip address 12.0.0.1 255.255.255.252
R3(config-if)# ip ospf 1 area 0
R3(config-if)# no shutdown
R3(config)# interface fa1/0
R3(config-if)# ip address 11.0.0.2 255.255.255.252
R3(config-if)# ip ospf 1 area 0
R3(config-if)# no shutdown
```

> [!warning] Production Gotchas in OSPF Engineering
> - **Asymmetric Routing:** If you raise `ip ospf cost 30` only on `R1 Fa0/0`, outbound traffic (`R1` $\rightarrow$ `R2`) travels via `R3`, while return traffic (`R2` $\rightarrow$ `R1`) still takes the direct link (`Fa0/0`). Tune cost on **both ends** of the link for symmetric routing.
> - **Reference Bandwidth (`100 Mbps` default):** By default, FastEthernet (`100M`), Gigabit (`1G`), and 10Gig interfaces all get Cost `1`. Raise it consistently on **every OSPF router**: `auto-cost reference-bandwidth 10000` (for 10 Gbps).
> - **`default-information originate` vs. `always`:** Without `always`, `R1` advertises `0.0.0.0/0` **only if** a default route exists in its RIB. Adding `always` injects `0.0.0.0/0` unconditionally (useful for labs or static edge gateways).

> [!example]- Verification Outputs (Cost Selection & `O*E2` Default Route)
> ```text
> ! R1 selects R3 (Cost 1 + 1 + 1 = 3) over direct link to R2 (Cost 30 + 1 = 31)
> R1# show ip route ospf
> O     2.2.2.2/32 [110/3] via 11.0.0.2, 00:02:14, FastEthernet1/0
> R1# traceroute 2.2.2.2       ! Path: R1 -> R3 (11.0.0.2) -> R2 (12.0.0.2)
>
> ! R2 & R3 learn default route as External Type 2 (O*E2, default metric = 1)
> R3# show ip route ospf
> O*E2  0.0.0.0/0 [110/1] via 11.0.0.1, 00:01:45, FastEthernet1/0
>
> ! Confirm Type 5 External LSA for 0.0.0.0
> R3# show ip ospf database external
> ```


---

### C. IGP vs. EGP & eBGP (2-Router & 3-Router Labs)

```mermaid
flowchart LR
    subgraph AS1["AS 1"]
        PC1["PC1<br/>192.168.1.2/24"] ---|"Fa0/0: .1.1"| R1["R1"]
    end
    subgraph AS2["AS 2"]
        R2["R2"] ---|"Fa0/0: .2.1"| PC2["PC2<br/>192.168.2.2/24"]
    end
    subgraph AS3["AS 3"]
        R3["R3"] ---|"Fa0/1: .3.1"| PC3["PC3<br/>192.168.3.2/24"]
    end

    R1 ===|"10.10.10.0/30<br/>.1 <-> .2"| R2
    R2 ===|"10.10.10.4/30<br/>.5 <-> .6"| R3
```

```cisco
! --- Router 1 (AS 1) ---
R1(config)# router bgp 1
R1(config-router)# neighbor 10.10.10.2 remote-as 2
R1(config-router)# network 10.10.10.0 mask 255.255.255.252
R1(config-router)# network 192.168.1.0 mask 255.255.255.0

! --- Router 2 (AS 2) ---
R2(config)# router bgp 2
R2(config-router)# neighbor 10.10.10.1 remote-as 1
R2(config-router)# neighbor 10.10.10.6 remote-as 3
R2(config-router)# network 10.10.10.0 mask 255.255.255.252
R2(config-router)# network 10.10.10.4 mask 255.255.255.252
R2(config-router)# network 192.168.2.0 mask 255.255.255.0

! --- Router 3 (AS 3) ---
R3(config)# router bgp 3
R3(config-router)# neighbor 10.10.10.5 remote-as 2
R3(config-router)# network 10.10.10.4 mask 255.255.255.252
R3(config-router)# network 192.168.3.0 mask 255.255.255.0
```

> [!warning] Troubleshooting BGP State
> In `show ip bgp summary`, a **number** under `State/PfxRcd` confirms an **Established** session receiving prefixes. **`Active`** or **`Idle`** means peering has failed.

---

### D. Multi-Protocol Route Redistribution (EIGRP ↔ OSPF ↔ RIPv2)

**Route Redistribution** exchanges routes between different routing domains on boundary routers (**ASBRs**). Because each protocol calculates metrics differently, you must supply a **Seed Metric** when redistributing into **EIGRP** or **RIPv2**, and include the **`subnets`** keyword when redistributing into **OSPF**.

```mermaid
flowchart LR
    subgraph EIGRP["EIGRP AS 100"]
        R1["R1<br/>Lo1: 1.1.1.1/32"]
    end

    R2["R2 (ASBR 1)<br/>EIGRP ↔ OSPF"]

    subgraph OSPF["OSPF Area 0"]
        R3["R3<br/>Lo3: 3.3.3.3/32"]
    end

    R4["R4 (ASBR 2)<br/>OSPF ↔ RIPv2"]

    subgraph RIP["RIPv2"]
        R5["R5<br/>Lo5: 5.5.5.5/32"]
    end

    R1 ===|"Fa0/0: 10.12.0.0/30<br/>.1 <-> .2"| R2
    R2 ===|"Fa0/1 <-> Fa0/0<br/>10.23.0.0/30 (.1 <-> .2)"| R3
    R3 ===|"Fa0/1 <-> Fa0/0<br/>10.34.0.0/30 (.1 <-> .2)"| R4
    R4 ===|"Fa0/1 <-> Fa0/0<br/>10.45.0.0/30 (.1 <-> .2)"| R5

    style R2 fill:#fef3c7,stroke:#d97706,color:#000
    style R4 fill:#fef3c7,stroke:#d97706,color:#000
```

#### Seed Metric Requirements (Critical Rules)

| Target Protocol | Default Seed Metric | Required Redistribution Syntax | External Route Code & AD |
| :--- | :--- | :--- | :---: |
| **OSPF** | `20` (Type E2) | Must add **`subnets`** (else classful only!) | `O E2` / `110` |
| **EIGRP** | **Infinity** (dropped!) | Must set **`metric <BW> <DLY> <Rel> <Load> <MTU>`** | `D EX` / `170` |
| **RIPv2** | **Infinity** (dropped!) | Must set **`metric <1–15>`** (hop count) | `R` / `120` |

^redistribution-seed-metrics

#### Complete 5-Router Lab Configuration

```cisco
! --- R1 (EIGRP AS 100) ---
R1(config)# interface lo1
R1(config-if)# ip address 1.1.1.1 255.255.255.255
R1(config)# interface fa0/0
R1(config-if)# ip address 10.12.0.1 255.255.255.252
R1(config-if)# no shutdown
R1(config)# router eigrp 100
R1(config-router)# no auto-summary
R1(config-router)# network 1.1.1.1 0.0.0.0
R1(config-router)# network 10.12.0.0 0.0.0.3

! --- R2 (ASBR: EIGRP AS 100 <-> OSPF Area 0) ---
R2(config)# interface fa0/0
R2(config-if)# ip address 10.12.0.2 255.255.255.252
R2(config-if)# no shutdown
R2(config)# interface fa0/1
R2(config-if)# ip address 10.23.0.1 255.255.255.252
R2(config-if)# ip ospf 1 area 0
R2(config-if)# no shutdown

R2(config)# router eigrp 100
R2(config-router)# no auto-summary
R2(config-router)# network 10.12.0.0 0.0.0.3
R2(config-router)# redistribute ospf 1 match internal external 1 external 2 metric 10000 100 255 1 1500

R2(config)# router ospf 1
R2(config-router)# redistribute eigrp 100 subnets

! --- R3 (OSPF Area 0 Core) ---
R3(config)# interface lo3
R3(config-if)# ip address 3.3.3.3 255.255.255.255
R3(config-if)# ip ospf 1 area 0
R3(config)# interface fa0/0
R3(config-if)# ip address 10.23.0.2 255.255.255.252
R3(config-if)# ip ospf 1 area 0
R3(config-if)# no shutdown
R3(config)# interface fa0/1
R3(config-if)# ip address 10.34.0.1 255.255.255.252
R3(config-if)# ip ospf 1 area 0
R3(config-if)# no shutdown

! --- R4 (ASBR: OSPF Area 0 <-> RIPv2) ---
R4(config)# interface fa0/0
R4(config-if)# ip address 10.34.0.2 255.255.255.252
R4(config-if)# ip ospf 1 area 0
R4(config-if)# no shutdown
R4(config)# interface fa0/1
R4(config-if)# ip address 10.45.0.1 255.255.255.252
R4(config-if)# no shutdown

R4(config)# router ospf 1
R4(config-router)# redistribute rip subnets

R4(config)# router rip
R4(config-router)# version 2
R4(config-router)# no auto-summary
R4(config-router)# network 10.0.0.0
R4(config-router)# redistribute ospf 1 metric 2

! --- R5 (RIPv2) ---
R5(config)# interface lo5
R5(config-if)# ip address 5.5.5.5 255.255.255.255
R5(config)# interface fa0/0
R5(config-if)# ip address 10.45.0.2 255.255.255.252
R5(config-if)# no shutdown
R5(config)# router rip
R5(config-router)# version 2
R5(config-router)# no auto-summary
R5(config-router)# network 5.0.0.0
R5(config-router)# network 10.0.0.0
```

> [!example]- End-to-End Verification Across All 3 Domains
> ```text
> ! On R1 (EIGRP): Remote OSPF & RIP networks appear as D EX (AD 170)
> R1# show ip route eigrp
> D EX  3.3.3.3/32 [170/307200] via 10.12.0.2, FastEthernet0/0
> D EX  5.5.5.5/32 [170/307200] via 10.12.0.2, FastEthernet0/0
>
> ! On R3 (OSPF): Remote EIGRP & RIP networks appear as O E2 (AD 110, Cost 20)
> R3# show ip route ospf
> O E2  1.1.1.1/32 [110/20] via 10.23.0.1, FastEthernet0/0
> O E2  5.5.5.5/32 [110/20] via 10.34.0.2, FastEthernet0/1
>
> ! On R5 (RIPv2): Remote EIGRP & OSPF networks appear as R (AD 120)
> R5# show ip route rip
> R     1.1.1.1/32 [120/2] via 10.45.0.1, FastEthernet0/0
> R     3.3.3.3/32 [120/2] via 10.45.0.1, FastEthernet0/0
>
> ! Cross-Domain Connectivity Test
> R1# ping 5.5.5.5 source 1.1.1.1    ! !!!!! (100%)
> R5# ping 1.1.1.1 source 5.5.5.5    ! !!!!! (100%)
> ```
