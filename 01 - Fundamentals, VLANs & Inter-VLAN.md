---
title: "01 - Fundamentals, VLANs & Inter-VLAN"
date: 2026-11-25
tags:
  - cisco/ccna
  - networking/osi-model
  - networking/subnetting
  - networking/cisco-ios
  - networking/arp
  - networking/vlan
  - networking/trunking
  - networking/dtp
  - networking/inter-vlan
  - networking/svi
  - networking/dhcp
aliases:
  - CCNA Part 01
  - Cisco Fundamentals and VLANs
status: completed
related:
  - "[[00 - Cisco CCNA MOC]]"
  - "[[02 - Remote Access, VTP & Port Security]]"
  - "[[CCNA Commands & Troubleshooting]]"
---

# 01 - Fundamentals, VLANs & Inter-VLAN

> [!abstract] Navigation
> **Index:** [[00 - Cisco CCNA MOC]] | **Next:** [[02 - Remote Access, VTP & Port Security]] | **Commands:** [[CCNA Commands & Troubleshooting#1) Basic CLI & Device Management|CLI]] • [[CCNA Commands & Troubleshooting#3) VLANs, Trunks & VTP|VLANs]]
> **Covers:** PDF Pages 1–24 (OSI Model, IPv4 Subnetting, Basic Cisco IOS CLI, Interface Verification, ARP & MAC Tables, VLANs, 802.1Q Trunking, DTP, Native VLAN, Router-on-a-Stick, DHCP Server, and Multilayer Switch SVI).

---

## 1. The 7 Layers of the OSI Model

The **OSI (Open Systems Interconnection)** model standardizes network communication into seven logical layers, from end-user applications down to physical transmission media.

```mermaid
flowchart TB
    L7["7. Application Layer<br/>HTTP, FTP, IRC, SSH, DNS"]
    L6["6. Presentation Layer<br/>SSL, SSH, IMAP, FTP, MPEG, JPEG"]
    L5["5. Session Layer<br/>APIs, Sockets, WinSock"]
    L4["4. Transport Layer<br/>End-to-End Connections (TCP, UDP)"]
    L3["3. Network Layer<br/>Packets (IP, ICMP, IPSec, IGMP)"]
    L2["2. Data Link Layer<br/>Frames (Ethernet, PPP, Switch, Bridge)"]
    L1["1. Physical Layer<br/>Bits & Media (Coax, Fiber, Wireless, Hubs, Repeaters)"]

    L7 -->|"Data"| L6
    L6 -->|"Data"| L5
    L5 -->|"Data"| L4
    L4 -->|"Segments / Datagrams"| L3
    L3 -->|"Packets"| L2
    L2 -->|"Frames"| L1
```

| Layer | Name | Role / PDU | Key Protocols & Components |
| :---: | :--- | :--- | :--- |
| **7** | **Application** | End-User Layer | `HTTP`, `FTP`, `IRC`, `SSH`, `DNS` |
| **6** | **Presentation** | Syntax & Encryption Layer | `SSL`, `SSH`, `IMAP`, `FTP`, `MPEG`, `JPEG` |
| **5** | **Session** | Sync & Send to Port | `APIs`, `Sockets`, `WinSock` |
| **4** | **Transport** | End-to-End Connections | `TCP`, `UDP` |
| **3** | **Network** | ==Packets== & Logical Addressing | `IP`, `ICMP`, `IPSec`, `IGMP` |
| **2** | **Data Link** | ==Frames== & MAC Addressing | `Ethernet`, `PPP`, Switch, Bridge |
| **1** | **Physical** | Physical Structure & Signals | Coax, Fiber, Wireless, Hubs, Repeaters |

^osi-table
### OSI vs. TCP/IP (4-Layer Model)

| OSI Layer | TCP/IP Layer | Key Function |
| :--- | :--- | :--- |
| Application, Presentation, Session | **Application** | User interfaces, data formatting, encryption, sessions |
| Transport | **Transport** | End-to-end delivery (`TCP` / `UDP`) |
| Network | **Internet** | Logical addressing & routing (`IP`, `ICMP`) |
| Data Link, Physical | **Network Access** | Framing, MAC addressing & physical signaling |

### TCP vs. UDP (Layer 4 Transport Protocols)

| Feature | TCP (Transmission Control Protocol) | UDP (User Datagram Protocol) |
| :--- | :--- | :--- |
| **Connection Type** | Connection-oriented (Virtual Circuit) | Connectionless |
| **Reliability & Order** | ==Reliable==, sequenced, uses **ACK** | Unreliable (Best-Effort), unsequenced, **No ACK** |
| **Speed / Overhead** | Slower (higher overhead for verification) | ==Faster== (low latency) |
| **Common Use Cases** | Web (`HTTP/HTTPS`), Email (`SMTP`), `SSH`, `FTP` | Live streaming, `VoIP`, `DNS`, `DHCP`, Online gaming |

^tcp-vs-udp

### Essential Well-Known Ports & Protocols

| Protocol | Transport | Port(s) | Purpose |
| :--- | :---: | :---: | :--- |
| **FTP** | TCP | `20` (Data), `21` (Control) | Reliable file transfer |
| **SSH** | TCP | `22` | Encrypted remote CLI access |
| **Telnet** | TCP | `23` | Unencrypted remote CLI (avoid in production) |
| **SMTP / SMTPS** | TCP | `25` / `465` | Sending/routing email |
| **DNS** | UDP / TCP | `53` | Resolves domain names to IP addresses (Resolver $\rightarrow$ ISP DNS $\rightarrow$ Root `.` $\rightarrow$ TLD `.com` $\rightarrow$ Authoritative) |
| **DHCP** | UDP | `67` (Server), `68` (Client) | Dynamic IPv4 assignment |
| **TFTP** | UDP | `69` | Lightweight, connectionless file transfer (IOS backups) |
| **HTTP / HTTPS** | TCP | `80` / `443` | Web browsing (plain vs. SSL/TLS encrypted) |
| **POP3 / POP3S** | TCP | `110` / `995` | Download email to client (supports offline reading) |
| **IMAP / IMAPS** | TCP | `143` / `993` | Sync and manage email directly on the server |
| **SNMP** | UDP | `161` (Poll), `162` (Trap) | Network device monitoring |
| **Syslog** | UDP | `514` | Centralized device event logging |

^well-known-ports

### Ethernet Cabling (UTP) & Duplex / CSMA/CD

- **Straight-Through Cable:** Connects **unlike** device groups (`PC / Router` $\leftrightarrow$ `Switch / Hub`). Both ends follow the same color order (T568B: `W-Orange, Orange, W-Green, Blue, W-Blue, Green, W-Brown, Brown`).
- **Crossover Cable:** Connects **like** device groups (`PC ↔ PC`, `Router ↔ Router`, `Switch ↔ Switch`). Swaps pins **`1 ↔ 3`** and **`2 ↔ 6`** on one end. *(Modern switches support `mdix auto` to auto-sense cable types.)*
- **Max Copper Distance:** ==100 meters== (beyond 100m, signal attenuates and requires a switch or repeater).
- **Half-Duplex & CSMA/CD:** Devices cannot send and receive simultaneously; **CSMA/CD** (*Carrier Sense Multiple Access / Collision Detection*) arbitrates access to detect and recover from collisions.
- **Full-Duplex:** Simultaneous send and receive on separate wire pairs—**no collisions** and **CSMA/CD is disabled**.

---

## 2. Prefix & IPv4 Subnetting

### Private IPv4 Address Ranges (RFC 1918)

| Class | Address Range | Default Mask |
| :---: | :--- | :--- |
| **Class A** | `10.0.0.0` – `10.255.255.255` | `255.0.0.0` (`/8`) |
| **Class B** | `172.16.0.0` – `172.31.255.255` | `255.240.0.0` (`/12`) |
| **Class C** | `192.168.0.0` – `192.168.255.255` | `255.255.0.0` (`/16`) |

> [!warning] Clarification on Source Slide
> The original PDF slide labels these three blocks under "IP Public / Unregistered," but in networking standards (RFC 1918) they are ==Private (non-routable on the public internet) IPv4 ranges==.

### Subnetting Formulas

For any IPv4 prefix `/n` (where $n \in [24, 32]$ for fourth-octet subnetting):

$$
\text{Total IPs} = 2^{(32 - n)}
$$

$$
\text{Usable Hosts} = 2^{(32 - n)} - 2
$$

$$
\text{Last Octet of Subnet Mask} = 256 - \text{Total IPs}
$$

^subnet-formulas

### Example 1: `192.168.0.0/25` (Requirement: 100 PCs)

- **Prefix:** `/25`
- **Host Bits:** $32 - 25 = 7$
- **Total IPs per Subnet:** $2^7 = 128$ (Usable hosts: $128 - 2 = 126 \ge 100\text{ PCs}$)
- **Subnet Mask:** $256 - 128 = 128 \Rightarrow$ ==`255.255.255.128`==

| Subnet # | Network ID | Usable Host Range | Broadcast IP |
| :---: | :--- | :--- | :--- |
| **1** | `192.168.0.0` | `192.168.0.1` – `192.168.0.126` | `192.168.0.127` |
| **2** | `192.168.0.128` | `192.168.0.129` – `192.168.0.254` | `192.168.0.255` |

### Example 2: `10.10.10.0/27` (Requirement: 15 PCs)

- **Prefix:** `/27`
- **Host Bits:** $32 - 27 = 5$
- **Total IPs per Subnet:** $2^5 = 32$ (Usable hosts: $32 - 2 = 30 \ge 15\text{ PCs}$)
- **Subnet Mask:** $256 - 32 = 224 \Rightarrow$ ==`255.255.255.224`==
- **First Subnet Summary:**
  - **IP Network:** `10.10.10.0`
  - **Usable IP Range:** `10.10.10.1` – `10.10.10.30`
  - **IP Broadcast:** `10.10.10.31`

```mermaid
flowchart LR
    SW["Switch<br/>Subnet: 10.10.10.0/27<br/>Mask: 255.255.255.224"]
    PC1["PC1<br/>10.10.10.1"]
    PC2["PC2<br/>10.10.10.2"]
    PCN["... up to PC15<br/>(Usable up to 10.10.10.30)"]

    SW --- PC1
    SW --- PC2
    SW --- PCN
```

> [!example]- All `/27` Subnets in `10.10.10.0` (Block Size = 32)
>
> | Subnet # | Network IP | Usable Range | Broadcast IP |
> | :---: | :--- | :--- | :--- |
> | 1 | `10.10.10.0` | `10.10.10.1` – `10.10.10.30` | `10.10.10.31` |
> | 2 | `10.10.10.32` | `10.10.10.33` – `10.10.10.62` | `10.10.10.63` |
> | 3 | `10.10.10.64` | `10.10.10.65` – `10.10.10.94` | `10.10.10.95` |
> | 4 | `10.10.10.96` | `10.10.10.97` – `10.10.10.126` | `10.10.10.127` |
> | 5 | `10.10.10.128` | `10.10.10.129` – `10.10.10.158` | `10.10.10.159` |
> | 6 | `10.10.10.160` | `10.10.10.161` – `10.10.10.190` | `10.10.10.191` |
> | 7 | `10.10.10.192` | `10.10.10.193` – `10.10.10.222` | `10.10.10.223` |
> | 8 | `10.10.10.224` | `10.10.10.225` – `10.10.10.254` | `10.10.10.255` |


### IPv4 Address Classes & Special Ranges

| Class | First Octet Range | Default Mask | Primary Purpose |
| :---: | :---: | :--- | :--- |
| **A** | `1 – 126` | `255.0.0.0` (`/8`) | Large networks (~16.7M hosts) |
| **B** | `128 – 191` | `255.255.0.0` (`/16`) | Medium networks (65,534 hosts) |
| **C** | `192 – 223` | `255.255.255.0` (`/24`) | Small networks (254 hosts) |
| **D** | `224 – 239` | N/A | **Multicast** (e.g., OSPF `224.0.0.5`) |
| **E** | `240 – 255` | N/A | Experimental / Reserved |

> [!note] Loopback Address (`127.0.0.0/8`)
> `127.0.0.1` (`localhost`) is reserved for local TCP/IP stack testing (`ping 127.0.0.1` verifies the NIC and TCP/IP stack are functioning).

### VLSM (Variable Length Subnet Masking)

**VLSM** divides a network into **unequal-sized subnets** to avoid wasting IP addresses. ==Always start with the largest host requirement first.==

> [!example]- Worked VLSM Example: `192.168.10.0/24` (Needs: 100, 50, 30, 5, and 5 Hosts)
> | Subnet | Requirement | Host Bits ($2^h - 2$) | New Prefix | Block Size | Network ID | Usable Range |
> | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
> | **1** | 100 hosts | $h=7 \rightarrow 126$ | `/25` | `128` | `192.168.10.0/25` | `.1` – `.126` |
> | **2** | 50 hosts | $h=6 \rightarrow 62$ | `/26` | `64` | `192.168.10.128/26` | `.129` – `.190` |
> | **3** | 30 hosts | $h=5 \rightarrow 30$ | `/27` | `32` | `192.168.10.192/27` | `.193` – `.222` |
> | **4** | 5 hosts | $h=3 \rightarrow 6$ | `/29` | `8` | `192.168.10.224/29` | `.225` – `.230` |
> | **5** | 5 hosts | $h=3 \rightarrow 6$ | `/29` | `8` | `192.168.10.232/29` | `.233` – `.238` |

### Route Summarization (Supernetting / CIDR Aggregation)

**Summarization** combines multiple contiguous subnets into a **single summary route** to keep routing tables small and efficient:
1. Convert the **differing octet** of all subnets to **binary**.
2. Count the **matching leftmost bits** across all networks $\rightarrow$ this determines the new prefix length (`/n`).
3. Set all remaining non-matching bits to **`0`** to obtain the summary Network ID.

> [!example]- Summarization Example: `192.168.15.0/24` through `192.168.20.0/24`
> - First two octets (`192.168`) match completely ($16$ bits).
> - Compare the 3rd octet in binary:
>   - `15` = **`000`**`01111`
>   - `16` = **`000`**`10000`
>   - `20` = **`000`**`10100`
> - **Matching bits in 3rd octet:** `3` bits (`000`) $\rightarrow$ Total prefix = $16 + 3 =$ **`/19`**.
> - **Summary Route:** ==`192.168.0.0/19`== (Mask: `255.255.224.0`).

---

## 3. Basic Cisco IOS CLI & Interface Configuration

### Cisco IOS Mode Transitions

```mermaid
flowchart LR
    U["User EXEC Mode<br/>Router>"] -->|"enable"| P["Privileged EXEC Mode<br/>Router#"]
    P -->|"configure terminal (conf t)"| G["Global Config Mode<br/>Router(config)#"]
    G -->|"interface fa0/0"| I["Interface Config Mode<br/>Router(config-if)#"]
    I -->|"exit"| G
    I -->|"end / Ctrl+Z"| P
    G -->|"exit"| P
```

### Configuring a Router Interface

```cisco
Router1# configure terminal
Router1(config)# interface fa0/0
Router1(config-if)# no shutdown
! %LINK-5-CHANGED: Interface FastEthernet0/0, changed state to up
! %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0, changed state to up
Router1(config-if)# ip address 192.168.1.1 255.255.255.0
Router1(config-if)# end
! %SYS-5-CONFIG_I: Configured from console by console
```

### Hostname, Passwords & Saving Configuration

```cisco
Router(config)# hostname R1
R1(config)# enable secret cisco
R1(config)# do write
! Building configuration...
! [OK]
```

> [!tip] Essential Basic Cisco CLI Reference
>
> | Command | Mode | Purpose |
> | :--- | :--- | :--- |
> | `enable` | User EXEC (`>`) | Enter Privileged EXEC mode (`#`) |
> | `configure terminal` (`conf t`) | Privileged (`#`) | Enter Global Configuration mode |
> | `hostname Router1` | Global Config | Change device hostname |
> | `enable password 123` | Global Config | Set plaintext privileged EXEC password |
> | `enable secret cisco` | Global Config | Set ==encrypted== privileged EXEC password (preferred) |
> | `show running-config` | Privileged (`#`) | View active configuration in RAM |
> | `do show running-config` | Any Config Mode | Run a `show` command without exiting config mode |
> | `do write` | Any Config Mode | Save running-config to startup-config (NVRAM) |
> | `exit` / `end` | Any Mode | Step back one level (`exit`) or jump straight to `#` (`end`) |


### Cisco Device Memory Architecture & Factory Reset

| Memory Type | Volatility | Purpose |
| :--- | :---: | :--- |
| **RAM** | Volatile | Stores active `running-config`, routing tables, ARP/MAC tables |
| **NVRAM** | Non-Volatile | Stores saved `startup-config` (persists across reboots) |
| **Flash** | Non-Volatile | Stores the **Cisco IOS image** and switch **`vlan.dat`** database |
| **ROM** | Non-Volatile | Stores bootstrap code, POST diagnostics, and ROMmon recovery |

```cisco
! Complete Switch Factory Reset (erasing startup-config alone does NOT remove VLANs!)
Switch# delete flash:vlan.dat
Switch# erase startup-config
Switch# reload
```

---

## 4. Verifying Interfaces (`show` Commands)

### Detailed Interface Inspection (`show interface`)

```cisco
Switch# show interface
FastEthernet0/1 is down, line protocol is down (disabled)
  Hardware is Lance, address is 000a.f3d7.ab01 (bia 000a.f3d7.ab01)
  BW 100000 Kbit, DLY 1000 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Half-duplex, 100Mb/s
  input flow-control is off, output flow-control is off
```

> [!info] Reading `show interface` Output
> - **Line 1 (`is down, line protocol is down`):** First status reflects **Layer 1** (Physical); second reflects **Layer 2** (Data Link).
> - **Address / BIA:** Burned-In MAC Address (`000a.f3d7.ab01`).
> - **BW & Duplex:** Bandwidth (`100000 Kbit` = 100 Mbps) and duplex mode (`Half-duplex`).

### Quick Port Summary (`show ip interface brief`)

```cisco
Switch# show ip interface brief
```

| Interface | IP-Address | OK? | Method | Status | Protocol |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `FastEthernet0/1` | unassigned | YES | manual | down | down |
| `FastEthernet0/2` | unassigned | YES | manual | down | down |
| `FastEthernet0/3` | unassigned | YES | manual | down | down |
| `FastEthernet0/4` – `0/9` | unassigned | YES | manual | down | down |

---

## 5. ARP Table (PC) vs. MAC Address Table (Switch)

### How ARP Works (PDU Flow)

When `PC0` (`192.168.1.1`) pings `PC1` (`192.168.1.2`) for the first time, it resolves the destination MAC address using **ARP (Address Resolution Protocol)**:

```mermaid
sequenceDiagram
    participant PC0 as PC0 (192.168.1.1)<br/>MAC: 00E0.A3A5.476A
    participant SW as Switch (Layer 2)
    participant PC1 as PC1 (192.168.1.2)<br/>MAC: 0090.2B30.E880

    PC0->>SW: ARP Request (Ethernet II Broadcast)<br/>Dst MAC: FFFF.FFFF.FFFF | Target IP: 192.168.1.2
    SW->>PC1: Flood Broadcast Frame out FastEthernet0
    PC1->>SW: ARP Reply (Ethernet II Unicast)<br/>Src MAC: 0090.2B30.E880 -> Dst MAC: 00E0.A3A5.476A
    SW->>PC0: Forward Unicast Frame to PC0
```

#### Checking ARP Cache on a PC

```cmd
C:\> arp -a

Internet Address      Physical Address      Type
192.168.1.2           0090.2b30.e880        dynamic
```

### Switch MAC Address Table

While a PC uses an **ARP table** (mapping **IP $\leftrightarrow$ MAC**), a Layer 2 Switch uses a **MAC address table** (mapping **MAC Address $\leftrightarrow$ Switch Port & VLAN**).

```mermaid
flowchart LR
    PC_A["PC (Host A)<br/>MAC: 0090.2b30.e880"] ---|"Fa0/2 (VLAN 1)"| SW["Cisco Switch<br/>MAC Address Table"]
    SW ---|"Fa0/3 (VLAN 1)"| PC_B["PC (Host B)<br/>MAC: 0010.1146.3b67"]
```

```cisco
Switch# show mac-address-table
          Mac Address Table
-------------------------------------------
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0010.1146.3b67    DYNAMIC     Fa0/3
   1    0090.2b30.e880    DYNAMIC     Fa0/2

Switch# clear mac-address-table
```

> [!note] Key Distinction
> - **PC (Layer 3/2):** `arp -a` maps **IP Address $\rightarrow$ MAC Address**.
> - **Switch (Layer 2):** `show mac-address-table` maps **MAC Address $\rightarrow$ Physical Interface (Port)** per VLAN.

### How a Switch Works (CAM Table & Switching Logic)

A Layer 2 switch maintains its MAC address table in RAM (**CAM — Content Addressable Memory**) with a default **aging time of 300 seconds (5 minutes)**.

```mermaid
flowchart TD
    IN["Ethernet Frame Arrives<br/>(Min: 64 bytes | Max: 1518 bytes w/o 802.1Q)"] --> LEARN["1. Read Source MAC<br/>Learn / Reset 300s Aging Timer"]
    LEARN --> LOOKUP{"2. Destination MAC<br/>in CAM Table?"}
    LOOKUP -->|"Yes (Known Unicast)"| FWD["Forward ONLY out Target Port<br/>(Filtering)"]
    LOOKUP -->|"No (Unknown Unicast)<br/>or Broadcast (FFFF.FFFF.FFFF)"| FLOOD["Flood out ALL other ports<br/>in the same VLAN"]

    style FWD fill:#dcfce7,stroke:#16a34a,color:#000
    style FLOOD fill:#fef3c7,stroke:#d97706,color:#000
```

- **Collision Domain:** Each switch port is its own separate collision domain (**microsegmentation**); full-duplex eliminates collisions completely.
- **Broadcast Domain:** The entire switch (or a single **VLAN**) forms ==1 broadcast domain==. Only Layer 3 devices (Routers / L3 Switches) break broadcast domains.

#### Switching Methods Comparison

| Method | How It Works | Error Checking (FCS/CRC) | Speed / Usage |
| :--- | :--- | :---: | :--- |
| **Store-and-Forward** | Copies entire frame before forwarding | ==Yes (Full CRC check)== | Slower, error-free; **default on modern Cisco switches** |
| **Cut-Through** | Reads only Destination MAC (first 6 bytes) and forwards immediately | No | Fastest; risks forwarding corrupted frames |
| **Fragment-Free** | Reads first **64 bytes** (catches most collision runts) before forwarding | Partial | Hybrid balance between speed and reliability |


---

## 6. VLAN Concepts & Creation

A **VLAN (Virtual Local Area Network)** logically segments a single physical switch into multiple isolated **broadcast domains**. Broadcasts stay contained within their assigned VLAN and do not cross into other VLANs.

```mermaid
flowchart TB
    subgraph SW["1 Physical Switch (Logically 3 Isolated Switches)"]
        direction LR
        subgraph V10["VLAN 10: Accounting"]
            N10["192.168.10.0/24<br/>Broadcast Domain 1"]
        end
        subgraph V20["VLAN 20: Engineering"]
            N20["192.168.20.0/24<br/>Broadcast Domain 2"]
        end
        subgraph V30["VLAN 30: Marketing"]
            N30["192.168.30.0/24<br/>Broadcast Domain 3"]
        end
    end
```

### Creating and Naming a VLAN

```cisco
Switch(config)# vlan 10
Switch(config-vlan)# name Accounting
Switch(config-vlan)# exit
Switch(config)# do show vlan brief
```

---

## 7. Assigning Switch Ports to VLANs (Access Mode)

An **Access Port** (`switchport mode access`) connects to end devices (PCs, servers, printers) and carries traffic for a single VLAN.

```cisco
! Single interface
Switch(config)# interface fa0/2
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10

! Consecutive range
Switch(config)# interface range fa0/1-2
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 10

! Non-consecutive ports
Switch(config)# interface range fa0/1 , fa0/4
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 10
```

### Single-Switch VLAN Lab Topology

```mermaid
flowchart LR
    subgraph VLAN10["VLAN 10"]
        PC1["PC1<br/>192.168.1.1"]
        PC2["PC2<br/>192.168.1.2"]
        PC10["PC10"]
        PC11["PC11"]
    end

    SW2["Switch2 (2960)"]

    subgraph VLAN20["VLAN 20"]
        PC3["PC3<br/>192.168.1.3"]
        PC4["PC4"]
    end

    PC1 ---|"Fa0/2"| SW2
    PC2 ---|"Fa0/3"| SW2
    PC10 ---|"Fa0/5"| SW2
    PC11 ---|"Fa0/6"| SW2
    SW2 ---|"Fa0/4"| PC3
    SW2 ---|"Fa0/1"| PC4
```

> [!example]- Sample Output: `show vlan brief`
> ```text
> VLAN Name                             Status    Ports
> ---- -------------------------------- --------- -------------------------------
> 1    default                          active    Fa0/5, Fa0/6, Fa0/7, Fa0/8, ...
>                                                 Gig0/1, Gig0/2
> 10   Accounting                       active    Fa0/2, Fa0/3
> 20   Marketing                        active    Fa0/1, Fa0/4
> 1002 fddi-default                     active
> 1003 token-ring-default               active
> 1004 fddinet-default                  active
> 1005 trnet-default                    active
> ```

---

## 8. Trunking (802.1Q)

A **Trunk** link connects switches (or a switch to a router) and carries traffic for **multiple VLANs** simultaneously over a single physical cable.

### Two-Switch Trunk Topology

```mermaid
flowchart LR
    subgraph S1_V10["VLAN 10: Accounting"]
        PC1["PC1<br/>192.168.1.1"]
        PC2["PC2<br/>192.168.1.2"]
    end
    subgraph S1_V20["VLAN 20: Marketing"]
        PC3["PC3<br/>192.168.1.3"]
        PC4["PC4"]
    end

    SW1["Switch1 (2960)"]
    SW2["Switch2 (2960)"]

    subgraph S2_V10["VLAN 10: Accounting"]
        PC5["PC5"]
        PC6["PC6"]
    end
    subgraph S2_V20["VLAN 20: Marketing"]
        PC7["PC7"]
        PC8["PC8"]
    end

    PC1 ---|"Fa0/2"| SW1
    PC2 ---|"Fa0/3"| SW1
    PC3 ---|"Fa0/4"| SW1
    PC4 ---|"Fa0/1"| SW1

    SW1 ===|"Fa0/5 <== 802.1Q Trunk ==> Fa0/5"| SW2

    SW2 ---|"Fa0/2"| PC5
    SW2 ---|"Fa0/1"| PC6
    SW2 ---|"Fa0/3"| PC7
    SW2 ---|"Fa0/4"| PC8
```

### Configuring a Trunk & Allowed VLANs

```cisco
! Apply on both Switch1 and Switch2
Switch(config)# interface fa0/5
Switch(config-if)# switchport mode trunk

! Allow only VLAN 10 and VLAN 20
Switch(config-if)# switchport trunk allowed vlan 10,20

! Add VLAN 30 without overwriting existing allowed VLANs
Switch(config-if)# switchport trunk allowed vlan add 30

! Remove VLAN 10 from the allowed list
Switch(config-if)# switchport trunk allowed vlan remove 10

! Verify
Switch(config-if)# do show interface trunk
```

> [!warning] Always Use `add` or `remove`
> Running `switchport trunk allowed vlan 30` without the `add` keyword **overwrites** the entire allowed list and drops all other VLANs on that trunk.

### Trunking on a Multilayer Switch (MLS 3560) — 802.1Q vs. ISL

```mermaid
flowchart LR
    SW1["Switch1 (2960)<br/>VLAN 10 & 20"] ===|"Fa0/5 — Trunk — Fa0/5"| SW2["Switch2 (2960)<br/>VLAN 10, 20 & 30"]
    SW2 ===|"Fa0/7 — 802.1Q Trunk — Fa0/5"| MLS["Switch0 (MLS 3560-24PS)"]
    MLS ---|"Fa0/1"| PC11["PC11"]
    MLS ---|"Fa0/4"| PC12["PC12"]
    MLS ---|"Fa0/2"| PC13["PC13"]
    MLS ---|"Fa0/3"| PC14["PC14"]
```

On Multilayer Switches supporting both **ISL** and **802.1Q**, explicitly set `dot1q` encapsulation before `switchport mode trunk`:

```cisco
Switch(config)# interface fa0/5
Switch(config-if)# switchport trunk encapsulation dot1q
Switch(config-if)# switchport mode trunk
```

---

## 9. Dynamic Trunking Protocol (DTP)

**DTP** is a Cisco protocol that automatically negotiates trunking between two switches.

### DTP Negotiation Matrix

| Local Port \ Remote Port | Dynamic Auto | Dynamic Desirable | Trunk | Access |
| :--- | :---: | :---: | :---: | :---: |
| **Dynamic Auto** | ==Access== | Trunk | Trunk | Access |
| **Dynamic Desirable** | Trunk | Trunk | Trunk | Access |
| **Trunk** | Trunk | Trunk | Trunk | ==🔴Limited Connectivity== |
| **Access** | Access | Access | ==🔴Limited Connectivity== | Access |

^dtp-matrix

> [!info] Administrative Mode vs. Operational Mode
> Check both modes using `show interface fa0/5 switchport`:
> - **Administrative Mode:** What you configured (`dynamic auto`, `dynamic desirable`, `trunk`, or `static access`).
> - **Operational Mode:** The active result after DTP negotiation (`trunk` or `static access`).

```cisco
Switch(config)# interface fa0/5
Switch(config-if)# switchport mode dynamic desirable   ! Actively invites trunk
Switch(config-if)# switchport mode dynamic auto        ! Passively waits
Switch# show interface fa0/5 switchport
```

> [!note] Key DTP Rule
> - `dynamic desirable` + `dynamic auto` $\rightarrow$ **Trunk**
> - `dynamic auto` + `dynamic auto` $\rightarrow$ **Static Access** (inter-switch VLAN trunking fails).

---

## 10. 802.1Q Tagging & Native VLAN

### How 802.1Q Tags Frames on a Trunk

```mermaid
flowchart LR
    PRE["Preamble"] --- DST["Dest MAC<br/>0003.E4D7.2A35"]
    DST --- SRC["Src MAC<br/>0090.2B30.E880"]
    SRC --- TAG["802.1Q Tag (4 Bytes)<br/>TPID: 0x8100 | TCI: 0x000a (VLAN 10)"]
    TAG --- TYPE["Type / Length"]
    TYPE --- DATA["Payload Data<br/>Src: 192.168.1.1 -> Dst: 192.168.1.5"]
    DATA --- FCS["FCS"]

    style TAG fill:#f9d56e,stroke:#d97706,color:#000
```

The **4-byte 802.1Q Tag** inserted between the Source MAC and Type/Length field contains:
- **TPID (16 bits — `0x8100`):** Identifies the frame as IEEE 802.1Q tagged.
- **PRI / PCP (3 bits):** Class of Service (QoS priority).
- **CFI / DEI (1 bit):** Canonical Format Indicator (compatibility flag).
- **VID (12 bits):** VLAN ID (e.g., `0x000a` $= 10$ $\rightarrow$ **VLAN 10**; supports up to 4,096 values, usable `1–4094`).
### Native VLAN Configuration

```cisco
! Change Native VLAN to VLAN 20 on the trunk (untagged traffic)
Switch(config)# interface fa0/5
Switch(config-if)# switchport trunk native vlan 20

! Restore Native VLAN back to default (VLAN 1)
Switch(config-if)# switchport trunk native vlan 1
```

---

## 11. Inter-VLAN Routing (Router-on-a-Stick) & DHCP

```mermaid
flowchart TB
    R1["Router1 (2811)<br/>Fa0/0: 192.168.1.1 (VLAN 1)<br/>Fa0/0.10: 192.168.10.1 (VLAN 10)<br/>Fa0/0.20: 192.168.20.1 (VLAN 20)<br/>Fa0/0.30: 192.168.30.1 (VLAN 30)"]

    SW1["Switch1 (2960)"]
    SW2["Switch2 (2960)"]

    V10["VLAN 10: Accounting<br/>192.168.10.0/24<br/>e.g. PC1: 192.168.10.2"]
    V20["VLAN 20: Marketing<br/>192.168.20.0/24"]
    V30["VLAN 30: Engineering<br/>192.168.30.0/24"]

    R1 ===|"Fa0/0 <== Trunk ==> Fa0/8"| SW1
    SW1 ===|"Fa0/5 <== Trunk ==> Fa0/5"| SW2
    SW1 --- V10
    SW1 --- V20
    SW2 --- V30
```

```cisco
! Router1 Sub-interfaces
Router1(config)# interface fa0/0
Router1(config-if)# ip address 192.168.1.1 255.255.255.0
Router1(config-if)# no shutdown

Router1(config)# interface fa0/0.10
Router1(config-subif)# encapsulation dot1q 10
Router1(config-subif)# ip address 192.168.10.1 255.255.255.0

Router1(config)# interface fa0/0.20
Router1(config-subif)# encapsulation dot1q 20
Router1(config-subif)# ip address 192.168.20.1 255.255.255.0

Router1(config)# interface fa0/0.30
Router1(config-subif)# encapsulation dot1q 30
Router1(config-subif)# ip address 192.168.30.1 255.255.255.0

! Switch1 Uplink to Router1
Switch1(config)# interface fa0/8
Switch1(config-if)# switchport mode trunk

! Router1 DHCP Pools
Router1(config)# ip dhcp pool VLAN1
Router1(dhcp-config)# network 192.168.1.0 255.255.255.0
Router1(dhcp-config)# default-router 192.168.1.1
Router1(dhcp-config)# dns-server 8.8.8.8
Router1(dhcp-config)# exit

Router1(config)# ip dhcp pool VLAN20
Router1(dhcp-config)# network 192.168.20.0 255.255.255.0
Router1(dhcp-config)# default-router 192.168.20.1
Router1(dhcp-config)# dns-server 8.8.8.8
Router1(dhcp-config)# exit

Router1(config)# ip dhcp pool VLAN30
Router1(dhcp-config)# network 192.168.30.0 255.255.255.0
Router1(dhcp-config)# default-router 192.168.30.1
Router1(dhcp-config)# dns-server 8.8.8.8
Router1(dhcp-config)# exit
```

> [!tip] Native VLAN on a Sub-Interface
> Instead of assigning an IP to the physical interface (`Fa0/0`) for the Native VLAN, you can use a dedicated sub-interface with the **`native`** keyword:
> `Router1(config-subif)# encapsulation dot1q 1 native`


---

## 12. Switch Virtual Interface (SVI) on a Multilayer Switch

A **Multilayer Switch (MLS 3560 / 3650)** performs high-speed Inter-VLAN routing internally using **SVIs** once **`ip routing`** is enabled.

```mermaid
flowchart TB
    subgraph MLS["Multilayer Switch (3560-24PS) — ip routing enabled"]
        SVI1["SVI Vlan1<br/>192.168.1.1/24"]
        SVI10["SVI Vlan10<br/>192.168.10.1/24"]
        SVI20["SVI Vlan20<br/>192.168.20.1/24"]
        SVI30["SVI Vlan30<br/>192.168.30.1/24"]
        RT["Layer 3 Routing Engine + DHCP Server"]
        SVI1 --- RT
        SVI10 --- RT
        SVI20 --- RT
        SVI30 --- RT
    end

    H1["VLAN 1 Hosts"] --- SVI1
    H10["VLAN 10 Hosts"] --- SVI10
    H20["VLAN 20 Hosts"] --- SVI20
    H30["VLAN 30 Hosts"] --- SVI30
```

```cisco
! 1. Enable Layer 3 Routing (required — MLS defaults to Layer 2)
Switch(config)# ip routing

! 2. Create SVIs (no dot1q encapsulation needed on SVIs)
Switch(config)# interface vlan 1
Switch(config-if)# ip address 192.168.1.1 255.255.255.0
Switch(config-if)# no shutdown

Switch(config)# interface vlan 10
Switch(config-if)# ip address 192.168.10.1 255.255.255.0
Switch(config-if)# no shutdown

Switch(config)# interface vlan 20
Switch(config-if)# ip address 192.168.20.1 255.255.255.0
Switch(config-if)# no shutdown

Switch(config)# interface vlan 30
Switch(config-if)# ip address 192.168.30.1 255.255.255.0
Switch(config-if)# no shutdown

! 3. Configure DHCP Pools on the MLS
Switch(config)# ip dhcp pool VLAN1
Switch(dhcp-config)# network 192.168.1.0 255.255.255.0
Switch(dhcp-config)# default-router 192.168.1.1
Switch(dhcp-config)# dns-server 8.8.8.8
Switch(dhcp-config)# exit

Switch(config)# ip dhcp pool VLAN10
Switch(dhcp-config)# network 192.168.10.0 255.255.255.0
Switch(dhcp-config)# default-router 192.168.10.1
Switch(dhcp-config)# dns-server 8.8.8.8
Switch(dhcp-config)# exit

! Verify L3 routing table
Switch# show ip route
```


> [!info] Layer 3 Switching Internals (CEF & Routing Table Codes)
> - **CEF (Cisco Express Forwarding):** Multilayer switches route at wire speed in hardware (ASICs) using the **FIB (Forwarding Information Base)** and **Adjacency Table**—following the **"Route once, switch many"** model.
> - **Automatic `C` & `L` Routes:** Once an SVI is `up/up`, `show ip route` automatically installs both:
>   - **`C` (Connected):** The subnet route (e.g., `192.168.10.0/24 is directly connected, Vlan10`).
>   - **`L` (Local):** The exact `/32` SVI host address (e.g., `192.168.10.1/32 is directly connected, Vlan10`).

---

## 13. Advanced DHCPv4: Static Reservations & DHCP Relay

### How DHCPv4 Works (DORA Process)

```mermaid
sequenceDiagram
    participant C as DHCP Client (0.0.0.0)
    participant S as DHCP Server

    C->>S: 1. DHCP Discover (Broadcast: 255.255.255.255)
    S->>C: 2. DHCP Offer (Proposed IP, Mask, GW, DNS, Lease)
    C->>S: 3. DHCP Request (Broadcast: Accepting Offered IP)
    S->>C: 4. DHCP Acknowledge / ACK (Lease Confirmed)
```

### 13.1 DHCPv4 Manual Binding (Static Reservation)

A **DHCP Reservation** permanently binds a specific IPv4 address to a host (such as a printer or server) using a dedicated host pool matched by its **`client-identifier`** (for standard DHCP clients) or **`hardware-address`** (for BOOTP clients).

```mermaid
flowchart LR
    SRV["DHCP Router<br/>Fa0/0: 192.168.1.1/24<br/>Pool: LAN1 (.21–.254)<br/>Excluded: .1–.20"]
    SW["Switch (2960)"]
    PC1["Client PC<br/>Dynamic IP via LAN1<br/>(e.g., 192.168.1.21)"]
    PRT["Network Printer<br/>Reserved IP via PRINTER_POOL<br/>192.168.1.100/24"]

    SRV ---|"Fa0/0"| SW
    SW --- PC1
    SW --- PRT
```

```cisco
! 1. Ensure DHCP service is enabled (enabled by default on Cisco IOS)
DHCP(config)# service dhcp
DHCP(config)# interface fa0/0
DHCP(config-if)# ip address 192.168.1.1 255.255.255.0
DHCP(config-if)# no shutdown

! 2. Exclude static infrastructure IPs from dynamic allocation
DHCP(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.20

! 3. Main Dynamic Pool (Lease: 0 days, 6 hours)
DHCP(config)# ip dhcp pool LAN1
DHCP(dhcp-config)# network 192.168.1.0 255.255.255.0
DHCP(dhcp-config)# default-router 192.168.1.1
DHCP(dhcp-config)# dns-server 8.8.8.8
DHCP(dhcp-config)# lease 0 6
DHCP(dhcp-config)# exit

! 4. Dedicated Manual Binding Pool for Printer (Note the required 'host' keyword)
DHCP(config)# ip dhcp pool PRINTER_RESERVE
DHCP(dhcp-config)# host 192.168.1.100 255.255.255.0
DHCP(dhcp-config)# client-identifier 0100.5056.8a12.3456
DHCP(dhcp-config)# default-router 192.168.1.1
DHCP(dhcp-config)# dns-server 8.8.8.8
DHCP(dhcp-config)# exit

! 5. Configure a Cisco IOS Router interface as a DHCP Client (for lab testing)
ClientRouter(config)# interface fa0/0
ClientRouter(config-if)# ip address dhcp
ClientRouter(config-if)# no shutdown
```

> [!warning] `client-identifier` vs. `hardware-address`
> - **Windows / Linux / Cisco IOS DHCP clients** typically send a DHCP **Client-ID** (Option 61):
>   - For standard Ethernet hosts, prepend **`01`** (Ethernet media type) to the MAC address (e.g., MAC `0050.568a.1234` $\rightarrow$ `0100.5056.8a12.3456`).
>   - Cisco IOS routers acting as DHCP clients generate a longer ASCII-encoded Client-ID (`0063.6973.636f...`); obtain the exact string from `show ip dhcp binding` first, then run `clear ip dhcp binding *` after configuring the reservation pool.
> - Always include the **`host`** keyword in `host <ip> <mask>`—omitting it fails to create a manual binding.

---

### 13.2 DHCP Relay Agent (`ip helper-address`)

Routers block Layer 2/3 **broadcasts** (`255.255.255.255`) by default. When clients sit in a different subnet from the centralized DHCP server, configure **`ip helper-address`** on the ==client-facing router interface== to convert DHCP broadcasts into unicast packets directed to the DHCP server.

```mermaid
flowchart LR
    PC["Client PC<br/>Subnet: 192.168.1.0/24<br/>(Obtains IP via DHCP)"]
    R1["R1 (DHCP Relay)<br/>Fa1/0: 192.168.1.1/24<br/>(ip helper-address 10.0.0.2)<br/>Fa0/0: 10.0.0.1/24"]
    SRV["DHCP Server<br/>Fa0/0: 10.0.0.2/24<br/>Pool: LAN1 (192.168.1.0/24)"]

    PC ---|"Broadcast Discover"| R1
    R1 ===|"Unicast Relay (giaddr=192.168.1.1)"| SRV
```

```mermaid
sequenceDiagram
    participant C as Client (0.0.0.0)
    participant R as R1 Relay (Fa1/0: 192.168.1.1)
    participant S as DHCP Server (10.0.0.2)

    C->>R: DHCP Discover (Broadcast 255.255.255.255)
    Note over R: Inserts giaddr = 192.168.1.1
    R->>S: DHCP Discover (Unicast to 10.0.0.2)
    Note over S: Matches giaddr to Pool LAN1 (192.168.1.0/24)
    S->>R: DHCP Offer (Unicast to 192.168.1.1 via return route)
    R->>C: DHCP Offer (Forwarded to Client LAN)
```

```cisco
! --- R1 (Relay Agent) ---
R1(config)# interface fa0/0
R1(config-if)# description TO_DHCP_SERVER
R1(config-if)# ip address 10.0.0.1 255.255.255.0
R1(config-if)# no shutdown

R1(config)# interface fa1/0
R1(config-if)# description CLIENT_LAN
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# ip helper-address 10.0.0.2
R1(config-if)# no shutdown

! --- Centralized DHCP Server ---
DHCP(config)# interface fa0/0
DHCP(config-if)# ip address 10.0.0.2 255.255.255.0
DHCP(config-if)# no shutdown

DHCP(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
DHCP(config)# ip dhcp pool LAN1
DHCP(dhcp-config)# network 192.168.1.0 255.255.255.0
DHCP(dhcp-config)# default-router 192.168.1.1
DHCP(dhcp-config)# dns-server 8.8.8.8
DHCP(dhcp-config)# exit

! Critical: DHCP server must have a route back to the client subnet
DHCP(config)# ip route 192.168.1.0 255.255.255.0 10.0.0.1
```

> [!info] How the Server Picks the Right Pool (`giaddr`)
> When `R1` relays the DHCP Discover, it populates the **Gateway IP Address (`giaddr`)** field with the IP of the receiving interface (`192.168.1.1`). The DHCP server compares `giaddr` against its configured pools and leases an address from `LAN1` (`192.168.1.0/24`). In a Router-on-a-Stick setup, apply `ip helper-address` on **each VLAN sub-interface** (or SVI on an MLS).

> [!example]- Verification & Troubleshooting Commands
> ```cisco
> ! Verify helper address on R1
> R1# show ip interface fa1/0 | include Helper
> ! Helper address is 10.0.0.2
>
> ! Verify pool utilization, bindings, and conflicts on DHCP Server
> DHCP# show ip dhcp pool
> DHCP# show ip dhcp binding
> DHCP# show ip dhcp conflict
> DHCP# show ip dhcp server statistics
>
> ! Real-time packet debugging (remember: undebug all)
> DHCP# debug ip dhcp server packet
> ```