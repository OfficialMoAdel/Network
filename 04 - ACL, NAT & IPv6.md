---
title: "04 - ACL, NAT & IPv6"
date: 2026-11-25
tags:
  - cisco/ccna
  - networking/acl
  - networking/security
  - networking/nat
  - networking/pat
  - networking/default-routing
  - networking/ipv6
  - networking/ospfv3
  - networking/eigrpv6
aliases:
  - CCNA Part 04
  - ACL NAT and IPv6
status: completed
related:
  - "[[00 - Cisco CCNA MOC]]"
  - "[[03 - STP, EtherChannel & IPv4 Routing]]"
  - "[[CCNA Commands & Troubleshooting]]"
---

# 04 - ACL, NAT & IPv6

> [!abstract] Navigation
> **Previous:** [[03 - STP, EtherChannel & IPv4 Routing]] | **Index:** [[00 - Cisco CCNA MOC]] | **Commands:** [[CCNA Commands & Troubleshooting#9) ACLs — Complete Reference|ACL]] • [[CCNA Commands & Troubleshooting#10) DHCP, NAT & Management|NAT]] • [[CCNA Commands & Troubleshooting#8) IPv6|IPv6]]
> **Covers:** PDF Pages 77–94 (Standard & Extended ACLs, Sequence Numbers, Named ACLs, Default Routing, Dynamic NAT / PAT Overload, Static NAT, IPv6 Address Types, Compression/Uncompression, IPv6 Static Routing, OSPFv3, and EIGRPv6).

---

## 1. Access Control Lists (ACL)

| Feature | Standard ACL | Extended ACL |
| :--- | :--- | :--- |
| **Number Range** | `1–99` (`1300–1999`) or Named | `100–199` (`2000–2699`) or Named |
| **Filtering Criteria** | ==Source IP / Network only== | ==Source IP, Destination IP, Protocol & Port== |
| **Placement Best Practice** | **Closest to Destination** (`R2`) | **Closest to Source** (`R1`) |
| **Evaluation Logic** | Top-down first-match + implicit **`deny any`** | Top-down first-match + implicit **`deny ip any any`** |

^acl-comparison

### ACL Lab Topology

```mermaid
flowchart LR
    subgraph CLIENTS["Client VLANs (Behind R1)"]
        V10["VLAN 10: 192.168.10.0/24<br/>PC0 (.10.2), PC1"]
        V20["VLAN 20: 192.168.20.0/24<br/>PC2, PC3"]
        V30["VLAN 30: 192.168.30.0/24<br/>PC4, PC5"]
    end

    SW1["Switch 1 (2960)"]
    R1["R1 (2811)<br/>Extended ACL Applied Here<br/>(Closest to Source)"]
    R2["R2 (2811)<br/>Standard ACL Applied Here<br/>(Closest to Destination)"]
    SW2["Switch 2 (2960)"]

    subgraph SERVERS["Server Farm: 192.168.1.0/24"]
        SVR1["SVR1: 192.168.1.10"]
        SVR2["SVR2: 192.168.1.20"]
        SVR3["SVR3: 192.168.1.30"]
    end

    V10 & V20 & V30 --- SW1
    SW1 ===|"Fa0/0 (Trunk)"| R1
    R1 ===|"Fa0/1: 10.10.10.1/30 <==> Fa0/0: 10.10.10.2/30"| R2
    R2 ---|"Fa0/1 (Outbound to Servers)"| SW2
    SW2 --- SVR1 & SVR2 & SVR3
```

### Standard ACL, Sequence Editing & Named Standard ACL (`R2`)

```cisco
! 1. Block VLAN 20, permit everything else
R2(config)# access-list 1 deny 192.168.20.0 0.0.0.255
R2(config)# access-list 1 permit any
R2(config)# interface fa0/1
R2(config-if)# ip access-group 1 out

! 2. Re-order rule priority using Sequence Numbers (insert before seq 20)
R2(config)# ip access-list standard 1
R2(config-std-nacl)# no 30
R2(config-std-nacl)# 15 deny host 192.168.10.2

! 3. Named Standard ACL (Only Permit VLAN 30; implicit deny blocks others)
R2(config)# ip access-list standard PermitVLAN30
R2(config-std-nacl)# permit 192.168.30.0 0.0.0.255
R2(config)# interface fa0/1
R2(config-if)# ip access-group PermitVLAN30 out
```

### Extended & Named Extended ACL (`R1`)

```mermaid
flowchart TD
    PKT["Incoming Packet"] --> R10{"Seq 10: Src = VLAN 10<br/>AND Dst = SVR1:443?"}
    R10 -->|"Yes"| P1["PERMIT (HTTPS to SVR1)"]
    R10 -->|"No"| R20{"Seq 20: Any Src<br/>AND Dst = SVR1?"}
    R20 -->|"Yes"| D1["DENY (All other traffic to SVR1)"]
    R20 -->|"No"| R30{"Seq 30: permit ip any any"}
    R30 -->|"Match"| P2["PERMIT (Access to SVR2 & SVR3)"]

    style P1 fill:#dcfce7,stroke:#16a34a,color:#000
    style P2 fill:#dcfce7,stroke:#16a34a,color:#000
    style D1 fill:#fee2e2,stroke:#dc2626,color:#000
```

```cisco
! Case A: Numbered Extended ACL 100 (Block HTTP to all servers + per-VLAN server access)
R1(config)# access-list 100 deny tcp any 192.168.1.0 0.0.0.255 eq 80
R1(config)# access-list 100 permit ip any host 192.168.1.10
R1(config)# access-list 100 permit ip 192.168.20.0 0.0.0.255 host 192.168.1.20
R1(config)# access-list 100 permit ip 192.168.30.0 0.0.0.255 host 192.168.1.30
R1(config)# interface fa0/1
R1(config-if)# ip access-group 100 out

! Case B: Named Extended ACL (VLAN 10 HTTPS only to SVR1; block all else to SVR1; allow SVR2/3)
R1(config)# interface fa0/1
R1(config-if)# no ip access-group 100 out
R1(config)# ip access-list extended ACL
R1(config-ext-nacl)# permit tcp 192.168.10.0 0.0.0.255 host 192.168.1.10 eq 443
R1(config-ext-nacl)# deny ip any host 192.168.1.10
R1(config-ext-nacl)# permit ip any any
R1(config)# interface fa0/1
R1(config-if)# ip access-group ACL out
```

---

## 2. Default Routing & NAT (Dynamic/PAT & Static)

| NAT Type | Mapping | Primary Use Case |
| :--- | :---: | :--- |
| **Static NAT** | **One-to-One** | Publishing an internal web/mail server on a fixed Public IP |
| **Dynamic NAT** | **Pool-Based** | Outbound Internet access from a shared pool of public IPs |
| **PAT / Overload** | **Many-to-One (+ Ports)** | Most common in homes & offices; shares 1 Public IP across many clients |

^nat-types

### The 4 NAT Address Terms

| Term | Meaning | Example |
| :--- | :--- | :--- |
| **Inside Local** | Private IP assigned to an internal host | `192.168.10.2` |
| **Inside Global** | Public IP representing the internal host to the Internet | `10.20.20.2` |
| **Outside Global** | Public IP of the remote external server | `172.16.10.2` |
| **Outside Local** | IP of the external host as seen by the internal network | `172.16.10.2` *(usually same as Outside Global)* |

> [!tip] Static PAT (Port Forwarding)
> To expose a specific internal service port (e.g., internal Web Server `192.168.30.2:80`) on a public IP without mapping the entire IP:
> ```cisco
> R3-Customer(config)# ip nat inside source static tcp 192.168.30.2 80 10.20.20.2 80
> ```

```mermaid
flowchart LR
    subgraph GOOGLE["AS 1 — Google"]
        GSVR["Google Server<br/>172.16.10.2/24<br/>GW: 172.16.10.1"] ---|"Fa0/0: 172.16.10.1/24"| R1["R1-Google (2811)<br/>BGP AS 1"]
    end

    subgraph ISP["AS 2 — ISP"]
        R2["R2-ISP (2811)<br/>BGP AS 2"]
    end

    subgraph CUST["Customer Network (Default Route + NAT)"]
        R3["R3-Customer (2811)<br/>Fa0/0 (OUTSIDE): 10.20.20.2/24<br/>Static NAT Public: 10.20.20.3/24<br/>Fa0/1.10/.20/.30 (INSIDE)"]
        SW["Switch (2960)"]
        V10["VLAN 10: 192.168.10.0/24<br/>PC1, PC2 (PAT Overload)"]
        V20["VLAN 20: 192.168.20.0/24<br/>Laptop1, Laptop2 (PAT Overload)"]
        V30["VLAN 30: Local Web Server<br/>192.168.30.2 (Static NAT)"]

        R3 ===|"Fa0/1 (Trunk)"| SW
        SW --- V10 & V20 & V30
    end

    R1 ===|"Fa0/1: 10.10.10.1/24 <== eBGP ==> Fa0/0: 10.10.10.2/24"| R2
    R2 ===|"Fa0/1: 10.20.20.1/24 <== WAN ==> Fa0/0: 10.20.20.2/24"| R3
```

### PAT Overload Flow (Outbound) & Static NAT Flow (Inbound)

```mermaid
sequenceDiagram
    participant PC1 as PC1 (192.168.10.2)
    participant R3 as R3-Customer (NAT)
    participant Google as Google Server (172.16.10.2)
    participant Web as Local Web Server (192.168.30.2)

    PC1->>R3: PAT Outbound: Src 192.168.10.2 -> Dst 172.16.10.2
    R3->>Google: Translated: Src 10.20.20.2 -> Dst 172.16.10.2
    Google->>R3: Static NAT Inbound: HTTP -> 10.20.20.3
    R3->>Web: Translated: Dst 192.168.30.2
```

```cisco
! 1. Default Route (Gateway of Last Resort) toward ISP
R3-Customer(config)# ip route 0.0.0.0 0.0.0.0 10.20.20.1

! 2. PAT / Dynamic NAT Overload for VLAN 10 & VLAN 20
R3-Customer(config)# access-list 1 permit 192.168.10.0 0.0.0.255
R3-Customer(config)# access-list 1 permit 192.168.20.0 0.0.0.255
R3-Customer(config)# ip nat inside source list 1 interface fa0/0 overload

! 3. Static NAT (One-to-One) for Internal Web Server (192.168.30.2 -> 10.20.20.3)
R3-Customer(config)# ip nat inside source static 192.168.30.2 10.20.20.3

! 4. Mark Outside (ISP) and Inside (LAN/VLAN) interfaces
R3-Customer(config)# interface fa0/0
R3-Customer(config-if)# ip nat outside
R3-Customer(config)# interface fa0/1.10
R3-Customer(config-subif)# ip nat inside
R3-Customer(config)# interface fa0/1.20
R3-Customer(config-subif)# ip nat inside
R3-Customer(config)# interface fa0/1.30
R3-Customer(config-subif)# ip nat inside
```

---

## 3. IPv6 Addressing, Types & Compression

### IPv6 Address Types

| Address Type | Prefix / Range | Internet Routable? | IPv4 Equivalent | Primary Purpose |
| :--- | :--- | :---: | :--- | :--- |
| **Link-Local** | `FE80::/10` | No | APIPA (`169.254.0.0/16`) | Single-link communication, **SLAAC**, & **NDP** |
| **Global Unicast** | `2000::/3` | ==Yes== | Public IPv4 | Globally unique Internet-routable addresses |
| **Unique Local (ULA)** | `FC00::/7` (`FD00::/8`) | No | Private IPv4 (RFC 1918) | Internal private organizational networks |

^ipv6-address-types

### IPv4 vs. IPv6 Quick Comparison

| Feature | IPv4 | IPv6 |
| :--- | :--- | :--- |
| **Address Space** | `32 bits` (Decimal `.`) | `128 bits` (Hexadecimal `:`) |
| **Possible Addresses** | $\approx 4.29 \times 10^9$ | $\approx 3.4 \times 10^{38}$ |
| **Typical LAN Prefix** | `/24` (3 net + 1 host octets) | `/64` (4 net + 4 host hextets) |

### Address Compression Rules

```mermaid
flowchart LR
    FULL["Full Address (8 Hextets)<br/>2001:0db8:0be0:75a2:0000:0000:0000:0001"]
    R1["Rule 1: Drop Leading Zeros<br/>2001:db8:be0:75a2:0:0:0:1"]
    R2["Rule 2: Replace One Zero Run with ::<br/>2001:db8:be0:75a2::1"]

    FULL --> R1 --> R2
```

> [!danger] Critical Rule: Use `::` Only Once!
> For `2001:0db8:0000:0000:0010:0000:0000:0001`:
> - ==🔴Wrong:== `2001:db8::10::1`
> - ==🟢Correct:== `2001:db8::10:0:0:1` **or** `2001:db8:0:0:10::1`

> [!example]- Compression & Uncompression Exercises
> - `2001:0db8:0ab0:0000:0000:0000:0000:0c01` $\rightarrow$ `2001:db8:ab0::c01`
> - `2001:0db8:0000:4c05:0000:0000:05ad:0bb1` $\rightarrow$ `2001:db8:0:4c05::5ad:bb1`
> - `2001:0db8:0000:0000:1234:0000:0000:da61` $\rightarrow$ `2001:db8::1234:0:0:da61`
> - `2001:db8:ab::c0c1` $\rightarrow$ `2001:0db8:00ab:0000:0000:0000:0000:c0c1`
> - `2001:db8:2000:c05:60::1` $\rightarrow$ `2001:0db8:2000:0c05:0060:0000:0000:0001`
> - `2001:db8:0:1234::61` $\rightarrow$ `2001:0db8:0000:1234:0000:0000:0000:0061`


### IPv6 Communication Types, EUI-64 & Well-Known Multicast

- **Communication Types:** IPv6 eliminates **Broadcast** and uses **Unicast**, **Multicast** (`FF00::/8`), and **Anycast** (same IPv6 address assigned to multiple servers/routers; packets automatically route to the **nearest** instance).
- **NDP (Neighbor Discovery Protocol):** Replaces IPv4 **ARP**, using Link-Local (`FE80::/10`) and Multicast addresses for Layer 2 resolution.
- **EUI-64 (Auto-Generating the 64-bit Interface ID from a 48-bit MAC):**
  1. Split the 48-bit MAC address into two 24-bit halves (e.g., `1612.3456.789A` $\rightarrow$ `1612.34` and `56.789A`).
  2. Insert **`FFFE`** in the middle $\rightarrow$ `1612.34FF.FE56.789A`.
  3. Invert the **7th bit** (Universal/Local bit) of the first byte (`0x16` = `0001 0110` $\rightarrow$ `0001 0100` = `0x14`) $\rightarrow$ ==`1412:34FF:FE56:789A`==.

| Well-Known IPv6 Multicast | Target Group |
| :--- | :--- |
| `FF02::1` | All IPv6 nodes on the local link |
| `FF02::2` | All IPv6 routers on the local link |
| `FF02::5` | All **OSPFv3** routers |
| `FF02::6` | **OSPFv3** DR / BDR routers |
| `FF02::A` | All **EIGRPv6** routers |

^ipv6-multicast

---

## 4. IPv6 Routing (Static, OSPFv3 & EIGRPv6)

```mermaid
flowchart LR
    PC1["PC1<br/>2001:db8:1::2/64<br/>GW: 2001:db8:1::1"] ---|"Fa0/0<br/>2001:db8:1::1/64"| R1["R1 (2811)<br/>Router-ID: 10.10.10.1"]

    R1 ===|"Fa0/1: 2001:db8:10::1/64 <==> Fa0/1: 2001:db8:10::2/64"| R2["R2 (2811)<br/>Router-ID: 10.10.10.2"]

    R2 ---|"Fa1/0<br/>2001:db8:2::1/64"| LP1["Laptop1<br/>2001:db8:2::2/64<br/>GW: 2001:db8:2::1"]

    R2 ===|"Fa0/0: 2001:db8:20::1/64 <==> Fa0/0: 2001:db8:20::2/64"| R3["R3 (2811)<br/>Router-ID: 10.10.10.3"]

    R3 ---|"Fa0/1<br/>2001:db8:3::1/64"| SVR1["Server1<br/>2001:db8:3::2/64<br/>GW: 2001:db8:3::1"]
```

### A. IPv6 Static Routing

```cisco
! Enable IPv6 routing globally on R1, R2, and R3
R1(config)# ipv6 unicast-routing
R1(config)# ipv6 route 2001:db8:2::/64 2001:db8:10::2
R1(config)# ipv6 route 2001:db8:20::/64 2001:db8:10::2
R1(config)# ipv6 route 2001:db8:3::/64 2001:db8:10::2

R2(config)# ipv6 unicast-routing
R2(config)# ipv6 route 2001:db8:1::/64 2001:db8:10::1
R2(config)# ipv6 route 2001:db8:3::/64 2001:db8:20::2

R3(config)# ipv6 unicast-routing
R3(config)# ipv6 route 2001:db8:2::/64 2001:db8:20::1
R3(config)# ipv6 route 2001:db8:10::/64 2001:db8:20::1
R3(config)# ipv6 route 2001:db8:1::/64 2001:db8:20::1
```

### B. OSPFv3 (Enabled Directly per Interface)

```cisco
! --- Router 1 ---
R1(config)# ipv6 router ospf 1
R1(config-rtr)# router-id 10.10.10.1
R1(config)# interface fa0/0
R1(config-if)# ipv6 ospf 1 area 0
R1(config)# interface fa0/1
R1(config-if)# ipv6 ospf 1 area 0

! --- Router 2 ---
R2(config)# ipv6 router ospf 2
R2(config-rtr)# router-id 10.10.10.2
R2(config)# interface fa0/0
R2(config-if)# ipv6 ospf 2 area 0
R2(config)# interface fa0/1
R2(config-if)# ipv6 ospf 2 area 0
R2(config)# interface fa1/0
R2(config-if)# ipv6 ospf 2 area 0

! --- Router 3 ---
R3(config)# ipv6 router ospf 3
R3(config-rtr)# router-id 10.10.10.3
R3(config)# interface fa0/0
R3(config-if)# ipv6 ospf 3 area 0
R3(config)# interface fa0/1
R3(config-if)# ipv6 ospf 3 area 0
```

### C. EIGRP for IPv6 (Requires `no shutdown` & Matching AS)

```cisco
! --- Router 1 ---
R1(config)# ipv6 router eigrp 10
R1(config-rtr)# eigrp router-id 10.10.10.1
R1(config-rtr)# no shutdown
R1(config)# interface fa0/0
R1(config-if)# ipv6 eigrp 10
R1(config)# interface fa0/1
R1(config-if)# ipv6 eigrp 10

! --- Router 2 ---
R2(config)# ipv6 router eigrp 10
R2(config-rtr)# eigrp router-id 10.10.10.2
R2(config-rtr)# no shutdown
R2(config)# interface fa0/0
R2(config-if)# ipv6 eigrp 10
R2(config)# interface fa0/1
R2(config-if)# ipv6 eigrp 10
R2(config)# interface fa1/0
R2(config-if)# ipv6 eigrp 10

! --- Router 3 ---
R3(config)# ipv6 router eigrp 10
R3(config-rtr)# eigrp router-id 10.10.10.3
R3(config-rtr)# no shutdown
R3(config)# interface fa0/0
R3(config-if)# ipv6 eigrp 10
R3(config)# interface fa0/1
R3(config-if)# ipv6 eigrp 10
```

| Feature | OSPFv3 | EIGRPv6 |
| :--- | :--- | :--- |
| **Prerequisite** | `ipv6 unicast-routing` | `ipv6 unicast-routing` |
| **Router ID Command** | `router-id <a.b.c.d>` | `eigrp router-id <a.b.c.d>` |
| **Process Activation** | Active by default | ==Requires `no shutdown`== |
| **ID Matching** | Process ID is local; **Area ID must match** | **AS Number must match** |
| **Interface Command** | `ipv6 ospf <pid> area <id>` | `ipv6 eigrp <as>` |

---

## 5. First Hop Redundancy Protocols (FHRP)

**FHRPs** allow multiple routers or Layer 3 switches to share a single **Virtual IP (VIP)** and **Virtual MAC** address as the hosts' default gateway, eliminating the default gateway as a single point of failure.

| Feature | HSRP (v1 / v2) | VRRP (v2 / v3) | GLBP |
| :--- | :--- | :--- | :--- |
| **Standard** | Cisco Proprietary | ==Open Standard== (RFC 5798) | Cisco Proprietary |
| **Roles** | **Active** / Standby / Listen | **Master** / Backup | **AVG** (Gateway) + up to 4 **AVFs** (Forwarders) |
| **Virtual MAC** | v1: `0000.0c07.acXX`<br/>v2: `0000.0c9f.fXXX` | `0000.5e00.01XX` | `0007.b400.XXYY` *(XX=Group, YY=AVF)* |
| **Multicast / Protocol** | v1: `224.0.0.2` / v2: `224.0.0.102`<br/>(UDP `1985`) | `224.0.0.18`<br/>(IP Protocol `112`) | `224.0.0.102`<br/>(UDP `3222`) |
| **Default Priority / Preempt** | `100` / **Disabled** (`preempt` needed) | `100` / ==Enabled by default== | `100` / **Disabled** (`preempt` needed) |
| **Default Timers (Hello / Hold)** | `3s` / `10s` | `1s` / `~3.6s` | `3s` / `10s` |
| **Load Balancing** | Per-VLAN (via **MHSRP**) | Per-VLAN (Multiple Groups) | ==Built-in per single group== (Weighted / Round-Robin / Host-Dependent) |

^fhrp-comparison

---

### 5.1 HSRP (with MD5 Auth & Interface Tracking) + VRRP Equivalent

```mermaid
flowchart TB
    EXT["External Target<br/>8.8.8.0/24"] ---|"Fa0/0: 8.8.8.1/24"| R1["R1 (Core Router)<br/>EIGRP AS 200"]

    R1 ===|"Fa1/0: 192.168.10.1/24 <-> Fa1/0: .10.2<br/>(Tracked Uplink)"| R2["R2 (Primary Gateway)<br/>Fa0/0: 192.168.1.2/24<br/>Priority 102 | Preempt | Track 1 (-20)"]
    R1 ===|"Fa2/0: 192.168.20.1/24 <-> Fa1/0: .20.3"| R3["R3 (Backup Gateway)<br/>Fa0/0: 192.168.1.3/24<br/>Priority 100 (Default) | Preempt"]

    R2 ---|"Virtual GW: 192.168.1.1"| SW["Layer 2 Switch"]
    R3 ---|"Virtual GW: 192.168.1.1"| SW

    SW --- PC1["PC1: 192.168.1.10/24<br/>GW: 192.168.1.1"]
    SW --- PC2["PC2: 192.168.1.20/24<br/>GW: 192.168.1.1"]

    style R2 fill:#dcfce7,stroke:#16a34a,color:#000
    style R3 fill:#fef3c7,stroke:#d97706,color:#000
```

#### Core Routing & Option A: HSRP Configuration

```cisco
! --- R1 (Core Router) ---
R1(config)# interface fa0/0
R1(config-if)# ip address 8.8.8.1 255.255.255.0
R1(config-if)# no shutdown
R1(config)# interface fa1/0
R1(config-if)# ip address 192.168.10.1 255.255.255.0
R1(config-if)# no shutdown
R1(config)# interface fa2/0
R1(config-if)# ip address 192.168.20.1 255.255.255.0
R1(config-if)# no shutdown
R1(config)# router eigrp 200
R1(config-router)# no auto-summary
R1(config-router)# network 0.0.0.0

! --- R2 (HSRP Active + Uplink Tracking) ---
R2(config)# track 1 interface fa1/0 line-protocol

R2(config)# interface fa1/0
R2(config-if)# ip address 192.168.10.2 255.255.255.0
R2(config-if)# no shutdown

R2(config)# interface fa0/0
R2(config-if)# ip address 192.168.1.2 255.255.255.0
R2(config-if)# standby version 2
R2(config-if)# standby 1 ip 192.168.1.1
R2(config-if)# standby 1 priority 102
R2(config-if)# standby 1 preempt
R2(config-if)# standby 1 authentication md5 key-string cisco
R2(config-if)# standby 1 track 1 decrement 20
R2(config-if)# no shutdown

R2(config)# router eigrp 200
R2(config-router)# no auto-summary
R2(config-router)# network 0.0.0.0

! --- R3 (HSRP Standby) ---
R3(config)# interface fa1/0
R3(config-if)# ip address 192.168.20.3 255.255.255.0
R3(config-if)# no shutdown

R3(config)# interface fa0/0
R3(config-if)# ip address 192.168.1.3 255.255.255.0
R3(config-if)# standby version 2
R3(config-if)# standby 1 ip 192.168.1.1
R3(config-if)# standby 1 preempt
R3(config-if)# standby 1 authentication md5 key-string cisco
R3(config-if)# no shutdown

R3(config)# router eigrp 200
R3(config-router)# no auto-summary
R3(config-router)# network 0.0.0.0
```

> [!warning] Common HSRP Tracking Mistake
> Always apply `standby 1 track 1 decrement 20` on the **LAN gateway interface (`Fa0/0`)** where HSRP runs—not on the tracked uplink interface (`Fa1/0`). When `Fa1/0` goes down, `R2`'s priority drops from `102` to `82` (`< 100`), forcing `R3` to preempt and take over as **Active**.

#### Option B: VRRP Equivalent Configuration (Same Topology)

To deploy the open-standard **VRRP** instead of HSRP on `R2` and `R3` (remove `standby` commands first):

```cisco
! --- R2 (VRRP Master) ---
R2(config)# track 1 interface fa1/0 line-protocol
R2(config)# interface fa0/0
R2(config-if)# vrrp 1 ip 192.168.1.1
R2(config-if)# vrrp 1 priority 102
R2(config-if)# vrrp 1 authentication md5 key-string cisco
R2(config-if)# vrrp 1 track 1 decrement 20

! --- R3 (VRRP Backup — Preempt is ON by default in VRRP) ---
R3(config)# interface fa0/0
R3(config-if)# vrrp 1 ip 192.168.1.1
R3(config-if)# vrrp 1 authentication md5 key-string cisco
```

> [!example]- HSRP / VRRP Verification & Failover Test
> ```text
> ! 1. Verify Normal Operation (HSRP)
> R2# show standby brief
> Interface   Grp  Pri P State   Active          Standby         Virtual IP
> Fa0/0       1    102 P Active  local           192.168.1.3     192.168.1.1
>
> R2# show track 1
> Track 1
>   Interface FastEthernet1/0 line-protocol
>   Line protocol is Up
>
> ! 2. Verify Normal Operation (VRRP)
> R2# show vrrp brief
> Interface          Grp Pri Time  Own Pre State   Master addr     Group addr
> Fa0/0              1   102 3601       Y  Master  192.168.1.2     192.168.1.1
>
> ! 3. Failover Test: Shut down R2 Fa1/0 while PC1 pings 8.8.8.1
> !    -> Track 1 goes Down -> R2 priority drops 102 -> 82 -> R3 becomes Active/Master.
> ! 4. Recovery Test: 'no shutdown' on R2 Fa1/0
> !    -> Track 1 returns Up -> R2 priority returns to 102 -> R2 preempts back to Active/Master.
> ```

---

### 5.2 Multiple HSRP (MHSRP) — Per-VLAN Load Sharing on L3 Switches

With **MHSRP**, two Multilayer Distribution Switches share gateway duties across multiple VLANs: **`DIST1-sw`** is Active for **VLAN 10** (and Standby for VLAN 20), while **`DIST2-sw`** is Active for **VLAN 20** (and Standby for VLAN 10).

```mermaid
flowchart TB
    R1["Upstream Router<br/>Fa0/0: 8.8.8.1/24<br/>Fa1/0: 192.168.11.1/30<br/>Fa2/0: 192.168.12.1/30"]

    D1["DIST1-sw (L3 MLS)<br/>VLAN 10: Active (Pri 102) | STP Root V10<br/>VLAN 20: Standby (Pri 100)<br/>VIP V10: .10.250 | V20: .20.250"]
    D2["DIST2-sw (L3 MLS)<br/>VLAN 10: Standby (Pri 100)<br/>VLAN 20: Active (Pri 102) | STP Root V20<br/>VIP V10: .10.250 | V20: .20.250"]

    A1["Access-SW1 (L2)<br/>E0/1: VLAN 20 | E0/2: VLAN 10"]
    A2["Access-SW2 (L2)<br/>E0/1: VLAN 10 | E0/2: VLAN 20"]

    R1 ===|"E0/0: 192.168.11.2/30 (Tracked)"| D1
    R1 ===|"E0/0: 192.168.12.2/30 (Tracked)"| D2
    D1 ===|"802.1Q Trunks (E0/2, E0/3)"| A1
    D1 ===|"802.1Q Trunk"| A2
    D2 ===|"802.1Q Trunks (E0/2, E0/3)"| A1
    D2 ===|"802.1Q Trunk"| A2

    style D1 fill:#e0f2fe,stroke:#0284c7,color:#000
    style D2 fill:#fce7f3,stroke:#db2777,color:#000
```

| VLAN | Subnet | Virtual Gateway (VIP) | `DIST1-sw` SVI / Role | `DIST2-sw` SVI / Role |
| :---: | :--- | :--- | :--- | :--- |
| **10** | `192.168.10.0/24` | `192.168.10.250` | `.10.251` — **Active** (`Pri 102`) | `.10.252` — Standby (`Pri 100`) |
| **20** | `192.168.20.0/24` | `192.168.20.250` | `.20.251` — Standby (`Pri 100`) | `.20.252` — **Active** (`Pri 102`) |

```cisco
! --- Upstream Router ---
Router(config)# interface fa0/0
Router(config-if)# ip address 8.8.8.1 255.255.255.0
Router(config-if)# no shutdown
Router(config)# interface fa1/0
Router(config-if)# ip address 192.168.11.1 255.255.255.252
Router(config-if)# no shutdown
Router(config)# interface fa2/0
Router(config-if)# ip address 192.168.12.1 255.255.255.252
Router(config-if)# no shutdown
Router(config)# router eigrp 100
Router(config-router)# no auto-summary
Router(config-router)# network 0.0.0.0

! --- DIST1-sw (Active for VLAN 10, Standby for VLAN 20) ---
DIST1-sw(config)# ip routing
DIST1-sw(config)# vlan 10,20
DIST1-sw(config)# spanning-tree mode rapid-pvst
DIST1-sw(config)# spanning-tree vlan 10 root primary
DIST1-sw(config)# spanning-tree vlan 20 root secondary

DIST1-sw(config)# interface e0/0
DIST1-sw(config-if)# no switchport
DIST1-sw(config-if)# ip address 192.168.11.2 255.255.255.252
DIST1-sw(config-if)# no shutdown

DIST1-sw(config)# interface range e0/2-3
DIST1-sw(config-if-range)# switchport trunk encapsulation dot1q
DIST1-sw(config-if-range)# switchport mode trunk
DIST1-sw(config-if-range)# no shutdown

DIST1-sw(config)# track 1 interface e0/0 line-protocol

DIST1-sw(config)# interface vlan 10
DIST1-sw(config-if)# ip address 192.168.10.251 255.255.255.0
DIST1-sw(config-if)# standby 10 ip 192.168.10.250
DIST1-sw(config-if)# standby 10 priority 102
DIST1-sw(config-if)# standby 10 preempt
DIST1-sw(config-if)# standby 10 track 1 decrement 10
DIST1-sw(config-if)# no shutdown

DIST1-sw(config)# interface vlan 20
DIST1-sw(config-if)# ip address 192.168.20.251 255.255.255.0
DIST1-sw(config-if)# standby 20 ip 192.168.20.250
DIST1-sw(config-if)# standby 20 preempt
DIST1-sw(config-if)# no shutdown

DIST1-sw(config)# router eigrp 100
DIST1-sw(config-router)# no auto-summary
DIST1-sw(config-router)# network 0.0.0.0

! --- DIST2-sw (Standby for VLAN 10, Active for VLAN 20) ---
DIST2-sw(config)# ip routing
DIST2-sw(config)# vlan 10,20
DIST2-sw(config)# spanning-tree mode rapid-pvst
DIST2-sw(config)# spanning-tree vlan 20 root primary
DIST2-sw(config)# spanning-tree vlan 10 root secondary

DIST2-sw(config)# interface e0/0
DIST2-sw(config-if)# no switchport
DIST2-sw(config-if)# ip address 192.168.12.2 255.255.255.252
DIST2-sw(config-if)# no shutdown

DIST2-sw(config)# interface range e0/2-3
DIST2-sw(config-if-range)# switchport trunk encapsulation dot1q
DIST2-sw(config-if-range)# switchport mode trunk
DIST2-sw(config-if-range)# no shutdown

DIST2-sw(config)# track 1 interface e0/0 line-protocol

DIST2-sw(config)# interface vlan 10
DIST2-sw(config-if)# ip address 192.168.10.252 255.255.255.0
DIST2-sw(config-if)# standby 10 ip 192.168.10.250
DIST2-sw(config-if)# standby 10 preempt
DIST2-sw(config-if)# no shutdown

DIST2-sw(config)# interface vlan 20
DIST2-sw(config-if)# ip address 192.168.20.252 255.255.255.0
DIST2-sw(config-if)# standby 20 ip 192.168.20.250
DIST2-sw(config-if)# standby 20 priority 102
DIST2-sw(config-if)# standby 20 preempt
DIST2-sw(config-if)# standby 20 track 1 decrement 10
DIST2-sw(config-if)# no shutdown

DIST2-sw(config)# router eigrp 100
DIST2-sw(config-router)# no auto-summary
DIST2-sw(config-router)# network 0.0.0.0

! --- Access-SW1 & Access-SW2 (Create VLANs + Uplinks as Trunks + Access Ports) ---
Access-SW1(config)# vlan 10,20
Access-SW1(config)# interface range e0/2-3
Access-SW1(config-if-range)# switchport trunk encapsulation dot1q
Access-SW1(config-if-range)# switchport mode trunk
Access-SW1(config)# interface e0/0
Access-SW1(config-if)# switchport mode access
Access-SW1(config-if)# switchport access vlan 10
Access-SW1(config)# interface e0/1
Access-SW1(config-if)# switchport mode access
Access-SW1(config-if)# switchport access vlan 20
```

> [!tip] Align STP Root Bridge with the HSRP Active Switch
> Always make the **HSRP Active** switch the **STP Root Bridge** for the same VLAN (`DIST1-sw` for VLAN 10; `DIST2-sw` for VLAN 20). Otherwise, hosts take suboptimal Layer 2 paths across inter-switch links to reach their gateway.

> [!example]- MHSRP Verification (`show standby brief`)
> | Device | Interface | Group | Priority | State | Virtual IP |
> | :--- | :--- | :---: | :---: | :---: | :--- |
> | `DIST1-sw` | `Vlan10` | `10` | `102` | **Active** | `192.168.10.250` |
> | `DIST1-sw` | `Vlan20` | `20` | `100` | Standby | `192.168.20.250` |
> | `DIST2-sw` | `Vlan10` | `10` | `100` | Standby | `192.168.10.250` |
> | `DIST2-sw` | `Vlan20` | `20` | `102` | **Active** | `192.168.20.250` |

---

### 5.3 GLBP (Gateway Load Balancing Protocol — Weighted & Tracked)

**GLBP** provides automatic gateway load balancing within a **single subnet and single group**. One router is elected **AVG (Active Virtual Gateway)** to answer ARP requests for the Virtual IP (`192.168.1.100`) with different **Virtual MAC** addresses belonging to up to four **AVFs (Active Virtual Forwarders)**.

```mermaid
flowchart TB
    R4["R4 (Upstream Router)<br/>E0/0: 8.8.8.1/24<br/>EIGRP AS 100"]

    R1["R1 (AVF 1 | Listen AVG)<br/>E0/0: 192.168.1.1/24<br/>Pri 101 | Weight 50<br/>vMAC: 0007.b400.0a01"]
    R2["R2 (AVF 2 | Standby AVG)<br/>E0/0: 192.168.1.2/24<br/>Pri 102 | Weight 100<br/>vMAC: 0007.b400.0a02"]
    R3["R3 (AVF 3 | Active AVG)<br/>E0/0: 192.168.1.3/24<br/>Pri 103 | Weight 150 (Tracked)<br/>vMAC: 0007.b400.0a03"]

    SW["Layer 2 Switch<br/>Virtual GW: 192.168.1.100"]
    PCS["PC1, PC2, PC3<br/>All use GW: 192.168.1.100<br/>(Distributed 1:2:3 by Weight)"]

    R4 ===|"192.168.10.0/30"| R1
    R4 ===|"192.168.20.0/30"| R2
    R4 ===|"192.168.30.0/30"| R3
    R1 & R2 & R3 --- SW --- PCS

    style R3 fill:#dcfce7,stroke:#16a34a,color:#000
    style R2 fill:#fef3c7,stroke:#d97706,color:#000
```

```cisco
! --- R1 (AVF 1, Weight 50, Priority 101) ---
R1(config)# track 1 interface e0/1 line-protocol
R1(config)# interface e0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# glbp 10 ip 192.168.1.100
R1(config-if)# glbp 10 priority 101
R1(config-if)# glbp 10 preempt
R1(config-if)# glbp 10 load-balancing weighted
R1(config-if)# glbp 10 weighting 50 lower 30 upper 40
R1(config-if)# glbp 10 weighting track 1 decrement 30
R1(config-if)# no shutdown
R1(config)# interface e0/1
R1(config-if)# ip address 192.168.10.2 255.255.255.252
R1(config-if)# no shutdown
R1(config)# router eigrp 100
R1(config-router)# no auto-summary
R1(config-router)# network 0.0.0.0

! --- R2 (AVF 2 & Standby AVG, Weight 100, Priority 102) ---
R2(config)# track 1 interface e0/1 line-protocol
R2(config)# interface e0/0
R2(config-if)# ip address 192.168.1.2 255.255.255.0
R2(config-if)# glbp 10 ip 192.168.1.100
R2(config-if)# glbp 10 priority 102
R2(config-if)# glbp 10 preempt
R2(config-if)# glbp 10 load-balancing weighted
R2(config-if)# glbp 10 weighting 100 lower 70 upper 85
R2(config-if)# glbp 10 weighting track 1 decrement 40
R2(config-if)# no shutdown
R2(config)# interface e0/1
R2(config-if)# ip address 192.168.20.2 255.255.255.252
R2(config-if)# no shutdown
R2(config)# router eigrp 100
R2(config-router)# no auto-summary
R2(config-router)# network 0.0.0.0

! --- R3 (AVF 3 & Active AVG, Weight 150, Priority 103) ---
R3(config)# track 1 interface e0/1 line-protocol
R3(config)# interface e0/0
R3(config-if)# ip address 192.168.1.3 255.255.255.0
R3(config-if)# glbp 10 ip 192.168.1.100
R3(config-if)# glbp 10 priority 103
R3(config-if)# glbp 10 preempt
R3(config-if)# glbp 10 load-balancing weighted
R3(config-if)# glbp 10 weighting 150 lower 100 upper 120
R3(config-if)# glbp 10 weighting track 1 decrement 60
R3(config-if)# no shutdown
R3(config)# interface e0/1
R3(config-if)# ip address 192.168.30.2 255.255.255.252
R3(config-if)# no shutdown
R3(config)# router eigrp 100
R3(config-router)# no auto-summary
R3(config-router)# network 0.0.0.0

! --- R4 (Upstream Router) ---
R4(config)# interface e0/0
R4(config-if)# ip address 8.8.8.1 255.255.255.0
R4(config-if)# no shutdown
R4(config)# interface e0/1
R4(config-if)# ip address 192.168.10.1 255.255.255.252
R4(config-if)# no shutdown
R4(config)# interface e0/2
R4(config-if)# ip address 192.168.20.1 255.255.255.252
R4(config-if)# no shutdown
R4(config)# interface e0/3
R4(config-if)# ip address 192.168.30.1 255.255.255.252
R4(config-if)# no shutdown
R4(config)# router eigrp 100
R4(config-router)# no auto-summary
R4(config-router)# network 0.0.0.0
```

> [!info] Why Set `load-balancing weighted` & `weighting track` on All Routers?
> - Setting `glbp 10 load-balancing weighted` on every router ensures weighted distribution (`50 : 100 : 150` $\rightarrow$ `1 : 2 : 3`) persists even if `R3` fails and `R2` becomes the new AVG.
> - Pairing `weighting <max> lower <low> upper <high>` with `weighting track 1 decrement <val>` automatically forces an AVF to yield its virtual MAC to another router if its uplink fails (e.g., on `R3`, weight drops from `150` to `90`, which is below `lower 100`).

> [!example]- GLBP Verification (`show glbp brief`)
> ```text
> R3# show glbp brief
> Interface   Grp  Fwd Pri State    Address         Active router   Standby router
> Et0/0       10   -   103 Active   192.168.1.100   local           192.168.1.2
> Et0/0       10   1   -   Listen   0007.b400.0a01  192.168.1.1     -
> Et0/0       10   2   -   Listen   0007.b400.0a02  192.168.1.2     -
> Et0/0       10   3   -   Active   0007.b400.0a03  local           -
> ```
> - **Row `-`:** Shows the **AVG** state (`R3` Active, `R2` Standby, `R1` Listen).
> - **Rows `1, 2, 3`:** Show each **AVF** and its assigned virtual MAC (`0007.b400.0a01`–`0a03`).


---

## 6. VPN, IPSec & GRE Tunneling

A **VPN (Virtual Private Network)** creates a secure, encrypted virtual tunnel across an untrusted public network (the Internet) to connect remote sites or users at a fraction of the cost of dedicated leased lines.

### 6.1 Core VPN Pillars & Types

| Pillar | Purpose | Mechanism / Protocol |
| :--- | :--- | :--- |
| **Confidentiality** | Prevents eavesdropping on data in transit | Encryption (**DES**, **3DES**, **AES 128/192/256**) |
| **Authentication** | Verifies the identity of the remote peer | **PSK** (Pre-Shared Key) or **PKI** (Digital Certificates) |
| **Data Integrity** | Ensures packets were not altered in transit | Hashing (**MD5** `128-bit`, **SHA** `160-bit+`) |
| **Anti-Replay** | Blocks attackers from capturing and re-sending packets | Sequence numbers per packet |

- **Remote Access VPN:** Connects individual remote users (laptops/phones) to the corporate network.
- **Site-to-Site VPN:** Connects two or more fixed branch offices (**Intranet** within the same company, or **Extranet** with partner organizations).

### 6.2 IPSec & Cryptography Quick Reference

- **Tunneling Protocols:** **GRE** (*Generic Routing Encapsulation* — open standard RFC 2784, supports multicast/routing protocols, ==no built-in encryption==), **L2TP**, and **PPTP** (legacy).
- **IPSec Security Protocols:**
  - **AH (Authentication Header):** Provides authentication and integrity **only** (no encryption).
  - **ESP (Encapsulating Security Payload):** Provides **encryption + authentication + integrity** (most widely used).
- **Key Exchange & Encryption:**
  - **Symmetric Encryption:** Same shared key encrypts and decrypts (`DES 56-bit`, `3DES 168-bit`, **`AES 128/192/256-bit`** — fast, used for bulk data).
  - **Asymmetric Encryption:** Public/Private key pairs (`RSA`, **Diffie-Hellman `DH` groups**) — used to securely exchange symmetric keys and authenticate peers.

### 6.3 GRE Tunnel Lab Configuration (`Cairo` $\leftrightarrow$ `Alex`)

```mermaid
flowchart LR
    R1["Cairo Router<br/>Fa0/0: 192.168.12.1/24<br/>Tunnel 1: 172.16.13.1/24"]
    ISP(("Public Network /<br/>Internet"))
    R2["Alex Router<br/>Fa0/1: 192.168.23.1/24<br/>Tunnel 1: 172.16.13.2/24"]

    R1 ===|"GRE Tunnel (Logical Point-to-Point)"| R2
    R1 -.- ISP -.- R2
```

```cisco
! --- Cairo Router ---
Cairo(config)# interface fa0/0
Cairo(config-if)# ip address 192.168.12.1 255.255.255.0
Cairo(config-if)# no shutdown

Cairo(config)# interface tunnel 1
Cairo(config-if)# ip address 172.16.13.1 255.255.255.0
Cairo(config-if)# tunnel mode gre ip
Cairo(config-if)# tunnel source fa0/0
Cairo(config-if)# tunnel destination 192.168.23.1

! --- Alex Router ---
Alex(config)# interface fa0/1
Alex(config-if)# ip address 192.168.23.1 255.255.255.0
Alex(config-if)# no shutdown

Alex(config)# interface tunnel 1
Alex(config-if)# ip address 172.16.13.2 255.255.255.0
Alex(config-if)# tunnel mode gre ip
Alex(config-if)# tunnel source fa0/1
Alex(config-if)# tunnel destination 192.168.12.1

! Verify tunnel status (then run OSPF/EIGRP over the 172.16.13.0/24 tunnel subnet)
Cairo# show interface tunnel 1
```

> [!warning] GRE Alone Is Unencrypted
> **GRE** encapsulates traffic (allowing OSPF/EIGRP multicast across the Internet) but transmits payloads in plaintext. In production, always pair **GRE over IPSec** for encryption.


---

## 7. Network Management (NTP, Syslog, SNMP & NetFlow)

### 7.1 NTP (Network Time Protocol)

Synchronizes clocks across all network devices so logs, certificates, and authentication lifetimes remain accurate.

```cisco
! Manual clock set (Privileged EXEC)
Router# clock set 08:05:17 29 Mar 2026

! Synchronize automatically with an NTP server
Router(config)# ntp server 10.1.1.20

! Verify
Router# show ntp status
Router# show ntp associations
```

### 7.2 Syslog (System Logging)

Sends device event messages (e.g., `%LINEPROTO-5-UPDOWN`) to an external Syslog server or local RAM buffer (`logging buffered`).

| Level | Keyword | Meaning |
| :---: | :--- | :--- |
| **0** | `emergencies` | System is unusable |
| **1** | `alerts` | Immediate action required |
| **2** | `critical` | Critical conditions |
| **3** | `errors` | Error conditions |
| **4** | `warnings` | Warning conditions |
| **5** | `notifications` | Normal but significant events |
| **6** | `informational` | Informational messages |
| **7** | `debugging` | Output from `debug` commands |

^syslog-levels

```cisco
Router(config)# logging host 192.168.10.1
Router(config)# logging trap warnings          ! Sends levels 0–4 (emergencies through warnings)
Router(config)# service timestamps log datetime msec
! Optional: replace timestamps with sequence numbers -> 'no service timestamps' + 'service sequence-numbers'

Router# show logging
```

### 7.3 SNMP (Simple Network Management Protocol)

Monitors device health (CPU, RAM, uptime, interface status/bandwidth) using three components: **NMS** (monitoring server), **SNMP Agent** (monitored router/switch), and **MIB** (database of OIDs/metrics).

- **Message Types:** `Get` / `GetResponse` (NMS polls Agent), `Set` (NMS modifies Agent config), and `Trap` (Agent proactively alerts NMS).
- **Versions:**
  - **SNMPv1 / v2c:** Uses plaintext **Community Strings** (`RO` Read-Only or `RW` Read-Write) — restrict with an ACL.
  - **SNMPv3:** ==Recommended== — adds **Authentication** (integrity) and **Encryption** (privacy).

```cisco
! Restrict SNMPv2c Read-Only access to NMS (10.10.10.101)
Router(config)# ip access-list standard SNMP_NMS
Router(config-std-nacl)# permit host 10.10.10.101
Router(config-std-nacl)# exit

Router(config)# snmp-server community MY_RO_STR RO SNMP_NMS
Router(config)# snmp-server enable traps snmp linkdown linkup
Router(config)# snmp-server contact Network_Admin
Router(config)# snmp-server location HQ_Datacenter
```

### 7.4 NetFlow (Traffic Flow Analysis)

While **SNMP** monitors ==device health== (CPU/interface counters), **NetFlow** analyzes ==traffic flows== passing through the device using 7 key fields (**Src/Dst IP, Src/Dst Port, IP Protocol, Ingress Interface, ToS**) and exports summaries from its **Flow Cache** to a NetFlow Analyzer. *(Other vendors: Juniper `J-Flow`, Huawei `NetStream`.)*

```cisco
Router(config)# interface fa0/0
Router(config-if)# ip flow ingress
Router(config-if)# ip flow egress
Router(config-if)# exit

Router(config)# ip flow-export version 5
Router(config)# ip flow-export source loopback 0
Router(config)# ip flow-export destination 10.10.10.50 2055
Router(config)# ip flow-cache timeout active 1
Router(config)# ip flow-cache timeout inactive 15

! Verify local cache
Router# show ip cache flow
```

---

## 8. Managing Cisco IOS (Boot Sequence, TFTP Backup & Password Recovery)

### 8.1 Router Boot Sequence

```mermaid
flowchart LR
    POST["1. POST<br/>(Hardware Check in ROM)"] --> BOOT["2. Bootstrap<br/>(Checks Config-Register 0x2102)"]
    BOOT --> IOS["3. Load IOS Image (.bin)<br/>Flash -> TFTP -> ROMmon"]
    IOS --> CFG["4. Load startup-config<br/>NVRAM -> TFTP -> Setup Mode"]
```

### 8.2 TFTP Backup & Restore (IOS & Configurations)

```cisco
! Backup IOS image & configs to TFTP server
Router# copy flash: tftp:
Router# copy running-config tftp:
Router# copy startup-config tftp:

! Restore IOS image or config from TFTP server
Router# copy tftp: flash:
Router# copy tftp: startup-config

! Inspect & clean Flash
Router# show flash:
Router# delete flash:<filename.bin>
```

### 8.3 Cisco Router Password Recovery (`0x2142`)

Changing the **Configuration Register** from default **`0x2102`** to **`0x2142`** sets **Bit 6 = `1`**, instructing the router to ==bypass `startup-config` in NVRAM== during boot without erasing it.

1. Connect via **Console**, power-cycle the router, and press **`Ctrl + Break`** during boot to enter **ROMmon**.
2. Bypass NVRAM and reboot:
   ```text
   rommon 1 > confreg 0x2142
   rommon 2 > reset
   ```
3. Decline initial configuration dialog (`no`), copy the saved config into RAM, reset the password, restore **`0x2102`**, and save:
   ```cisco
   Router> enable
   Router# copy startup-config running-config
   Router# configure terminal
   Router(config)# enable secret NEW_PASSWORD
   Router(config)# config-register 0x2102
   Router(config)# end
   Router# copy running-config startup-config
   Router# reload
   ```