---
title: SysAdmin, IT Support & CCNA Master Study Guide
aliases:
  - Networking Interview Prep
  - CCNA Notes
  - IT Interview Q&A
  - SysAdmin Interview Questions
tags:
  - networking
  - ccna
  - protocols
  - active-directory
  - windows-server
  - it-support
  - intune
  - entra-id
  - interview-prep
status: complete
---
# SysAdmin, IT Support & CCNA Master Study Guide

> [!info] About This Note
> This study guide consolidates core CCNA concepts, essential networking protocols, Active Directory, Windows Server administration, Microsoft Intune, Microsoft Entra ID, and practical troubleshooting scenarios into a structured Obsidian reference. Questions use collapsible callouts (`> [!question]-`) so you can test yourself before revealing the answer.

---

## Part 1: CCNA Core Concepts

### Section 1: Networking Fundamentals

> [!question]- 1.How is a computer network defined?
> A network consists of two or more interconnected devices configured to exchange data and share hardware or software resources.

> [!question]- 2.What are the primary categories of networks by geographic scope?
> - **PAN** (Personal Area Network)
> - **LAN** (Local Area Network)
> - **WLAN** (Wireless Local Area Network)
> - **MAN** (Metropolitan Area Network)
> - **WAN** (Wide Area Network)

> [!question]- 3.What are the OSI and TCP/IP models?
> - **<span style="color: #ce5d97;">OSI Model</span> (7 Layers):**
>   1.**Physical**
>   2.**Data Link**
>   3.**Network**
>   4.**Transport** (TCP/UDP)
>   5.**Session**
>   6.**Presentation**
>   7.**Application**
> - **<span style="color: #ce5d97;">TCP-IP Model</span> (4 Layers):** Application, Transport, Internet, and Network Access.
> - **Troubleshooting Tip:** Analysis typically starts from the lower layers (Layer 1) and moves upward.

> [!question]- 4.What happens at each layer of the <span style="color: #ce5d97;">OSI Model</span> (PDUs, Protocols & Devices)?
> | Layer | Name | PDU | Key Protocols / Examples | Devices |
> | :--- | :--- | :--- | :--- | :--- |
> | **7** | Application | Data | HTTP/S, DNS, DHCP, SMTP, SMB, LDAP | Layer 7 Load Balancer, WAF, Proxy |
> | **6** | Presentation | Data | SSL/TLS encryption, compression, JPEG/ASCII | — |
> | **5** | Session | Data | NetBIOS, RPC, session setup/teardown | — |
> | **4** | Transport | Segment / Datagram | <span style="color: #ce5d97;">TCP</span>, <span style="color: #ce5d97;">UDP</span>, Port numbers | Layer 4 Load Balancer, Stateful Firewall |
> | **3** | Network | Packet | <span style="color: #ce5d97;">IPv4</span>/<span style="color: #ce5d97;">IPv6</span>, <span style="color: #ce5d97;">ICMP</span>, IPsec, Routing | <span style="color: #ce5d97;">Router</span>, Layer 3 Switch |
> | **2** | Data Link | Frame | Ethernet, <span style="color: #ce5d97;">MAC Address</span>, <span style="color: #ce5d97;">VLAN</span> (802.1Q), <span style="color: #ce5d97;">ARP</span> | <span style="color: #ce5d97;">Switch</span>, NIC, Bridge |
> | **1** | Physical | Bits | Electrical/optical signals, cables, RJ45, Fiber | Hub, Repeater, Cabling |

> [!question]- 5.What is the difference between Layer 4 and Layer 7?
> | Feature | Layer 4 (Transport) | Layer 7 (Application) |
> | :--- | :--- | :--- |
> | **Visibility** | Inspects only **IP addresses, protocol (TCP/UDP), and Port numbers** | Inspects **application payload** (URLs, HTTP headers, cookies, DNS queries) |
> | **TLS / Decryption** | Passes encrypted traffic through without decrypting | Can terminate TLS to inspect content |
> | **Performance** | Very fast, minimal CPU overhead | Higher CPU overhead due to deep inspection |
> | **Load Balancing Example** | Routes traffic by `IP:443` without knowing the requested page | Routes `/api` to API servers and `/images` to media servers |
> | **Security Example** | Traditional firewall blocking Port `23` or `445` | **WAF** blocking SQL Injection or XSS inside an HTTP request |

> [!question]- 6.How do <span style="color: #ce5d97;">TCP</span> and <span style="color: #ce5d97;">UDP</span> differ?
> - **<span style="color: #ce5d97;">TCP</span>:** Establishes a connection before transmitting, guarantees delivery, and preserves packet order.
> - **<span style="color: #ce5d97;">UDP</span>:** Operates without a formal handshake, prioritizing low latency and speed over guaranteed delivery.

> [!question]- 7.What is a <span style="color: #ce5d97;">MAC Address</span>?
> A permanent 48-bit physical identifier burned into a network interface card (NIC), written in hexadecimal (e.g., `00:1A:2B:3C:4D:5E`).

> [!question]- 8.What is an <span style="color: #ce5d97;">IP Address</span>?
> A logical network-layer identifier assigned to a host for routing purposes.<span style="color: #ce5d97;">IPv4</span> uses 32 bits, while <span style="color: #ce5d97;">IPv6</span> uses 128 bits.

> [!question]- 9.What is ARP?
> - **<span style="color: #ce5d97;">ARP</span> (Address Resolution Protocol):** Maps IPv4 addresses to **MAC addresses** (e.g., `192.168.1.5` → `00:11:22:33:44:55`).
> - **Behavior:** ARP requests are **broadcast**; ARP replies are **unicast**.
> - **Gratuitous ARP:** Detects IP address conflicts.
> - **Security:** Mitigate ARP spoofing with static ARP entries and **Dynamic ARP Inspection (DAI)**.
> - **Command:** `arp -a` (views ARP cache).

> [!question]- 10.What is a Subnet Mask, CIDR, VLSM, and Private IP Ranges?
> - **Subnet Mask:** Separates the network portion and host portion of an IP address (e.g., `255.255.255.0` = `/24`).The **Network ID** is calculated using a **bitwise AND** operation between the IP address and the subnet mask.
> - **<span style="color: #ce5d97;">CIDR</span> (Classless Inter-Domain Routing):** Allows variable subnet masks using slash notation (e.g., `192.168.1.0/24`).
> - **<span style="color: #ce5d97;">VLSM</span> (Variable Length Subnet Mask):** Enables efficient IP address utilization by subnetting a network into differently sized subnets (e.g., splitting `192.168.1.0/24` into four `/26` subnets: `.0/26`, `.64/26`, `.128/26`, `.192/26`).
> - **Private IP Ranges:**
>   - `10.0.0.0/8`
>   - `172.16.0.0/12`
>   - `192.168.0.0/16`

> [!question]- 11.What is a Default Gateway?
> - The router IP used to send traffic destined for networks outside the local subnet.
> - Represented by the `0.0.0.0/0` route in the routing table; when multiple gateways exist, **route metrics** determine priority.
> - **Commands:** `route print` (CMD) and `Get-NetRoute` (PowerShell).

> [!question]- 12.What is DNS, why is it critical for Active Directory, and what are DNS Zone Types?
> - **<span style="color: #ce5d97;">DNS</span> (Domain Name System):** Resolves domain names/hostnames to IP addresses (Port `53`).
> - **Criticality for <span style="color: #ce5d97;">Active Directory</span>:** AD is tightly integrated with DNS and relies on it to locate Domain Controllers, services, and resources.Without proper DNS configuration, AD will not function correctly.
> - **DNS Zone Types:**
>   - **Primary Zone:** Read/write copy of the zone database.
>   - **Secondary Zone:** Read-only copy updated via zone transfer.
>   - **Stub Zone:** Contains only Name Server (`NS`), `SOA`, and glue `A` records.
>   - **AD-Integrated Zone:** Stored in Active Directory (`Application Partition`) and supports multi-master replication and secure dynamic updates.
> - **Lookup & Forwarding:**
>   - **Forward Lookup Zones:** Resolve names → IP addresses.
>   - **Reverse Lookup Zones:** Resolve IP addresses → names.
>   - **Conditional Forwarders:** Forward queries for specific domains.
> - **Zone Transfer Types:** Full (`AXFR`) and Incremental (`IXFR`).

> [!question]- 13.What are the main DNS Record types?
> - **A:** Maps a hostname to an **IPv4** address.
> - **AAAA:** Maps a hostname to an **IPv6** address.
> - **CNAME:** Creates an alias pointing to another hostname.
> - **MX:** Specifies mail servers and their priority.
> - **NS:** Specifies the authoritative DNS name servers for a zone.
> - **PTR:** Reverse DNS lookup (IP → hostname).
> - **TXT:** Stores text data such as **SPF**, **DKIM**, or **DMARC**.
> - **SRV:** Defines service locations and ports (used heavily by **<span style="color: #ce5d97;">Active Directory</span>** to locate Domain Controllers).

> [!question]- 14.What is the difference between DNS Forwarders and Root Hints?
> - **DNS Forwarders:** Send unresolved queries to another designated DNS server (preferred in internal enterprise environments).
> - **Conditional Forwarders:** Forward queries for specific domain names.
> - **Root Hints:** Provide a built-in list of internet root DNS servers used to resolve external domains directly.

> [!question]- 15.What is DHCP, how is it configured on Windows Server, and how does DHCP Failover work?
> - **<span style="color: #ce5d97;">DHCP</span> (Dynamic Host Configuration Protocol):** Automatically assigns IP addresses and network configuration parameters to clients (UDP Ports `67/68`).
> - **Windows Server Installation:**
>   ```powershell
>   Install-WindowsFeature DHCP
>   ```
> - **Key Configuration Details:**
>   - A **Scope** defines the IP range, subnet mask, default gateway, and DNS servers.
>   - **Default Lease Duration:** 8 days.
>   - **Reservations:** Assign a fixed IP address based on a device's **MAC address**.
>   - Must be **authorized in Active Directory**.
> - **DHCP Failover (Windows Server 2012+):** Ensures high availability across two DHCP servers sharing the same scope using two modes:
>   - **Load Balance:** Both servers actively lease IP addresses simultaneously (default 50/50 split).
>   - **Hot Standby:** One primary server leases IPs while the standby server takes over automatically if the primary fails.

> [!question]- 16.How does the <span style="color: #ce5d97;">DHCP</span> DORA process work, and what is Reservation vs.Exclusion?
> - **DORA Process (UDP Ports `67` Server / `68` Client):**
>   1.**Discover:** Client sends a broadcast looking for available DHCP servers.
>   2.**Offer:** DHCP server responds with an available IP lease offer.
>   3.**Request:** Client formally requests the offered IP address.
>   4.**Acknowledge (ACK):** Server confirms the lease and sends subnet mask, gateway, and DNS options.
> - **Lease Renewal Timers:** Client attempts renewal at **50% (`T1`)** via unicast and rebinding at **87.5% (`T2`)** via broadcast.
> - **Reservation vs.Exclusion:**
>   - **Reservation:** Permanently assigns a specific IP inside the scope to a device via its **MAC address**.
>   - **Exclusion:** Removes a range of IPs from the DHCP pool so they are never leased (used for statically configured servers/routers).
> - **DHCP Relay Agent (`ip helper-address`):** Forwards DHCP broadcasts as unicast packets across routers to a DHCP server on another subnet/VLAN.

---
### Section 2: IP Addressing & Subnetting

> [!question]- 17.What is <span style="color: #ce5d97;">Subnetting</span>?
> The practice of partitioning a larger IP network into smaller, more manageable sub-networks to improve organization, security, and address utilization.

> [!question]- 18.What is the purpose of the loopback address?
> `127.0.0.1` (and the `127.0.0.0/8` range) routes traffic back to the local host to verify that the local TCP/IP stack is functioning properly.

> [!question]- 19.What is <span style="color: #ce5d97;">APIPA</span>?
> Automatic Private IP Addressing assigns a link-local IP in the `169.254.0.0/16` range when a client fails to reach a <span style="color: #ce5d97;">DHCP</span> server.

> [!question]- 20.How do public and private IP addresses differ?
> - **Public IPs** are globally unique and routable across the public internet.
> - **Private IPs** are restricted to internal local networks and require translation to reach the internet.

> [!question]- 21.What is NAT, its types, and pros/cons?
> - **<span style="color: #ce5d97;">NAT</span> (Network Address Translation):** Converts private IP addresses into public IP addresses; configured on routers or firewalls (e.g., **Azure NAT Gateway**).
> - **Types:**
>   - **Static NAT:** 1:1 mapping between a private IP and a public IP.
>   - **Dynamic NAT:** Maps private IPs to a pool of public IPs.
>   - **<span style="color: #ce5d97;">PAT</span> / NAPT (NAT Overload):** Port-based translation allowing many private IPs to share one public IP.
> - **Advantages:** Conserves public IPv4 addresses and improves security.
> - **Disadvantages:** Potential issues with **VoIP** and **peer-to-peer (P2P)** applications.

> [!question]- 22.What is Port Forwarding?
> - Redirects traffic from a public IP and port to a private internal IP and port (e.g., `Public_IP:8080` → `192.168.1.10:80`).
> - Configured on **NAT routers** or **firewalls**; a **DMZ** is often used for publicly accessible servers.
> - **Alternatives / Automation:** **UPnP** enables automatic port forwarding; **Reverse Proxies** serve as a more secure alternative.

> [!question]- 23.What is IPv6 and how does it differ from IPv4?
> | Feature | <span style="color: #ce5d97;">IPv4</span> | <span style="color: #ce5d97;">IPv6</span> |
> | :--- | :--- | :--- |
> | **Address Size** | 32-bit (~4.3 billion addresses) | 128-bit (virtually unlimited) |
> | **Format** | Dotted decimal (`192.168.0.1`) | Hexadecimal (`2001:db8::1`) |
> | **Auto-Config & NAT** | Relies on DHCP / NAT | Supports **SLAAC**; **NAT** is not required |
> | **Resolution & Broadcast** | Uses **ARP** & Broadcast | Uses **Neighbor Discovery**; Multicast only (no broadcast) |
> | **Security** | Optional IPsec | **IPsec** is built-in |
> - **Dual-Stack:** Environments running IPv4 and IPv6 simultaneously.

---

### Section 3: Switching (Layer 2)

> [!question]- 24.What does a network <span style="color: #ce5d97;">Switch</span> do?
> A Layer 2 device that learns <span style="color: #ce5d97;">MAC Address|MAC addresses</span> and selectively forwards Ethernet frames out the appropriate port.

> [!question]- 25.What is a VLAN, its benefits, and Trunk vs Access ports?
> - **<span style="color: #ce5d97;">VLAN</span> (Virtual Local Area Network):** Logically segments a network at **Layer 2** (VLAN IDs range from `1` to `4094`).
> - **Benefits:** Improves security by isolating broadcast domains, reduces broadcast traffic, and boosts efficiency.
> - **Port Types:**
>   - **Access Ports:** Carry a single VLAN.
>   - **Trunk Ports:** Carry multiple VLANs across one link using **802.1Q** tagging.
> - **Inter-VLAN Routing:** Requires a **Layer 3 switch** or **router**.

> [!question]- 26.What is <span style="color: #ce5d97;">VTP</span>?
> VLAN Trunking Protocol is a Cisco-proprietary mechanism for centrally propagating and synchronizing VLAN configurations across switches in the same domain.

> [!question]- 27.What is <span style="color: #ce5d97;">STP</span>?
> Spanning Tree Protocol prevents Layer 2 switching loops and broadcast storms by selectively blocking redundant paths.

> [!question]- 28.How does <span style="color: #ce5d97;">RSTP</span> improve upon STP?
> Rapid Spanning Tree Protocol significantly reduces the time required for a switched network to converge after a topology change.

> [!question]- 29.What is a <span style="color: #ce5d97;">BPDU</span>?
> A Bridge Protocol Data Unit is a control frame exchanged between switches running <span style="color: #ce5d97;">STP</span> to elect a root bridge and calculate loop-free paths.

> [!question]- 30.What is <span style="color: #ce5d97;">Port Security</span>?
> A Layer 2 security feature that restricts which and how many MAC addresses are permitted to communicate through a specific switch port.

> [!question]- 31.What is <span style="color: #ce5d97;">EtherChannel</span>?
> Link aggregation technology that combines multiple physical switch links into a single logical channel for increased bandwidth and redundancy.

---

### Section 4: Routing (Layer 3)

> [!question]- 32.What is the role of a <span style="color: #ce5d97;">Router</span>?
> A Layer 3 device that examines destination IP addresses and forwards packets between different networks based on its routing table.

> [!question]- 33.How does a Routing Table work?
> - Stores network routes used to forward packets, listing **destination**, **netmask**, **gateway**, **interface**, and **metric**.
> - **Longest Prefix Match** determines route selection.
> - Routes can be added manually (**static**) or learned via dynamic protocols (**RIP**, **OSPF**).

> [!question]- 34.What distinguishes static routing from dynamic routing?
> - **Static Routing:** Paths are manually entered and maintained by a network administrator.
> - **Dynamic Routing:** Routers automatically discover, share, and update paths using routing protocols.

> [!question]- 35.What is <span style="color: #ce5d97;">RIP</span>?
> Routing Information Protocol is a distance-vector routing protocol that measures path cost by hop count, with a maximum limit of **15 hops**.

> [!question]- 36.How do RIPv1 and RIPv2 compare?
> | Feature | RIPv1 | RIPv2 |
> | :--- | :--- | :--- |
> | Addressing | Classful | Classless |
> | VLSM Support | No | Yes |
> | Authentication | Not supported | Supported |

> [!question]- 37.What is <span style="color: #ce5d97;">OSPF</span>?
> Open Shortest Path First is an open-standard link-state routing protocol that uses interface **cost** as its metric and computes the shortest loop-free path with **Dijkstra's SPF** algorithm.

> [!question]- 38.What are the 5 <span style="color: #ce5d97;">OSPF</span> packet types?
> 1.**Hello**
> 2.**DBD** (Database Description)
> 3.**LSR** (Link-State Request)
> 4.**LSU** (Link-State Update)
> 5.**LSAck** (Link-State Acknowledgment)

> [!question]- 39.What is <span style="color: #ce5d97;">EIGRP</span> and what algorithm does it use?
> Enhanced Interior Gateway Routing Protocol is a Cisco-originated advanced distance-vector (hybrid) protocol that primarily evaluates **bandwidth** and **delay**.It relies on **DUAL** (Diffusing Update Algorithm) to guarantee loop-free convergence.

> [!question]- 40.What is <span style="color: #ce5d97;">BGP</span>?
> Border Gateway Protocol is the exterior gateway protocol responsible for exchanging routing information between different Autonomous Systems (ASes) across the internet.

---

### Section 5: WAN Technologies

> [!question]- 41.What are <span style="color: #ce5d97;">HDLC</span> and <span style="color: #ce5d97;">PPP</span>?
> - **HDLC:** Cisco's default Layer 2 encapsulation for synchronous serial WAN links.
> - **PPP (Point-to-Point Protocol):** An open-standard serial link protocol supporting authentication and multi-protocol transport.

> [!question]- 42.What is <span style="color: #ce5d97;">MPLS</span>?
> Multiprotocol Label Switching accelerates packet forwarding across service provider networks by making forwarding decisions based on short path labels rather than full IP routing table lookups.

> [!question]- 43.What is a <span style="color: #ce5d97;">GRE Tunnel</span>?
> Generic Routing Encapsulation wraps one network protocol's packets inside another to create point-to-point logical tunnels across an intermediate network.

> [!question]- 44.What is a VPN and what types/protocols exist?
> - **<span style="color: #ce5d97;">VPN</span> (Virtual Private Network):** Creates a secure encrypted tunnel over the internet.
> - **Deployment Models:** Site-to-Site, Remote Access, **DMVPN** (scalable multi-site), and **Always On VPN** (modern replacement for DirectAccess).
> - **Common Protocols:**
>   - **PPTP:** Legacy/deprecated, weak security.
>   - **L2TP/IPsec:** Layer 2 tunneling paired with IPsec encryption.
>   - **SSTP:** HTTPS-based VPN protocol.
>   - **IKEv2:** Mobile-friendly and resilient.
>   - **OpenVPN:** Third-party open-source VPN.
> - **Tunneling & Auth:** Supports **split tunneling** or **full tunneling**; authentication is often handled via **<span style="color: #ce5d97;">RADIUS</span> (NPS)**.

> [!question]- 45.What is IPsec and how is it configured?
> - **<span style="color: #ce5d97;">IPsec</span>:** Secures IP traffic through encryption and authentication (widely used for VPNs).
> - **Protocols:** **AH** (Authentication Header) and **ESP** (Encapsulating Security Payload).
> - **Modes:** **Transport Mode** and **Tunnel Mode**.
> - **Key Exchange:** Handled by **IKE**.
> - **Windows Configuration:** Done via **Windows Firewall with Advanced Security** or **Group Policy**.

> [!question]- 46.What is <span style="color: #ce5d97;">DMVPN</span>?
> Dynamic Multipoint VPN is a scalable Cisco architecture that allows multiple branch sites to build dynamic mesh tunnels without manually configuring every peer-to-peer connection.

> [!question]- 47.What are <span style="color: #ce5d97;">Metro Ethernet</span> and <span style="color: #ce5d97;">Frame Relay</span>?
> - **Metro Ethernet:** High-speed Carrier Ethernet service used for metropolitan and WAN connectivity.
> - **Frame Relay:** A legacy packet-switched WAN technology largely superseded by MPLS and modern broadband/Ethernet links.

---

### Section 6: Security & First-Hop Redundancy

> [!question]- 48.What is an <span style="color: #ce5d97;">ACL</span> (Access Control List)?
> A sequential set of permit or deny rules applied to a router or switch interface to filter network traffic.

> [!question]- 49.What are the two main types of <span style="color: #ce5d97;">ACL</span>?
> - **Standard ACL:** Filters traffic based solely on the **source IP** address.
> - **Extended ACL:** Filters traffic based on **source IP, destination IP, protocol, and port numbers**.

> [!question]- 50.What is <span style="color: #ce5d97;">DHCP Snooping</span>?
> A Layer 2 switch security feature that distinguishes between trusted and untrusted ports to block rogue <span style="color: #ce5d97;">DHCP</span> servers and prevent DHCP spoofing attacks.

> [!question]- 51.What is <span style="color: #ce5d97;">DAI</span> (Dynamic ARP Inspection)?
> A Layer 2 security mechanism that validates <span style="color: #ce5d97;">ARP</span> packets against the DHCP snooping binding table to prevent ARP spoofing and man-in-the-middle attacks.

> [!question]- 52.What is AAA, and what is the difference between Authentication and Authorization?
> - **<span style="color: #ce5d97;">AAA</span>:** Stands for **Authentication, Authorization, and Accounting**.
>   - **Authentication:** Verifies identity (*who you are*).
>   - **Authorization:** Determines access rights (*what you are allowed to do*).
>   - **Accounting:** Tracks and logs user activity (*what you did*).

> [!question]- 53.How do <span style="color: #ce5d97;">RADIUS</span> and <span style="color: #ce5d97;">TACACS+</span> compare?
> | Feature | RADIUS | TACACS+ |
> | :--- | :--- | :--- |
> | Standard | Open standard | Cisco-proprietary |
> | Transport Protocol | <span style="color: #ce5d97;">UDP</span> | <span style="color: #ce5d97;">TCP</span> |
> | Primary Use | Network access AAA | Device administration AAA |

> [!question]- 54.How do <span style="color: #ce5d97;">HSRP</span> and <span style="color: #ce5d97;">VRRP</span> compare?
> - **HSRP (Hot Standby Router Protocol):** Cisco-proprietary First-Hop Redundancy Protocol (FHRP) providing default gateway failover.
> - **VRRP (Virtual Router Redundancy Protocol):** Open-standard FHRP providing automatic default gateway redundancy across multi-vendor routers.

---

### Section 7: Advanced Routing & Services

> [!question]- 55.What are <span style="color: #ce5d97;">OSPF</span> DR and BDR?
> The **Designated Router (DR)** and **Backup Designated Router (BDR)** manage LSA flooding on multi-access broadcast networks to minimize full-mesh adjacency overhead.

> [!question]- 56.How is an <span style="color: #ce5d97;">OSPF</span> DR elected?
> 1.Highest OSPF interface **priority** (default is `1`; `0` opts out of election).
> 2.Tie-breaker: Highest **Router ID**.

> [!question]- 57.What is <span style="color: #ce5d97;">Route Redistribution</span>?
> The process of advertising and exchanging routing information between two different routing protocols (e.g., between OSPF and EIGRP).

> [!question]- 58.What is a <span style="color: #ce5d97;">Stub Area</span> in OSPF?
> A specialized OSPF area that blocks external LSAs (Type 5) from entering, reducing routing table size and memory/CPU overhead on area routers.

> [!question]- 59.What is <span style="color: #ce5d97;">Route Summarization</span>?
> Aggregating multiple contiguous subnets into a single summary prefix advertisement to shrink routing tables and contain topology instability.

> [!question]- 60.What is a <span style="color: #ce5d97;">Floating Static Route</span>?
> A backup static route configured with a higher **Administrative Distance (AD)** than the primary route so it only enters the routing table if the primary path fails.

> [!question]- 61.What are the default <span style="color: #ce5d97;">BGP</span> Administrative Distances?
> - **External BGP (eBGP):** `20`
> - **Internal BGP (iBGP):** `200`

> [!question]- 62.How does <span style="color: #ce5d97;">BGP</span> select the best path (metric)?
> Rather than a single numeric metric, BGP evaluates **path attributes**—including `AS_PATH`, `LOCAL_PREF`, and `MED`.

> [!question]- 63.What is the <span style="color: #ce5d97;">MPLS</span> 32-bit label header format?
> - **Label:** 20 bits
> - **EXP (Traffic Class / QoS):** 3 bits
> - **S (Bottom of Stack flag):** 1 bit
> - **TTL (Time to Live):** 8 bits

> [!question]- 64.What is QoS, and what is Policing vs Shaping?
> - **<span style="color: #ce5d97;">QoS</span> (Quality of Service):** Prioritizes network traffic to ensure performance for critical apps like **VoIP** and **video**.
> - **Marking:** Traffic is marked using **DSCP** values.
> - **Techniques:** **Policing** drops excess traffic; **Shaping** delays (buffers) excess traffic.
> - **Windows Configuration:** Configured via **Group Policy** or PowerShell (`New-NetQosPolicy`).

---

### Section 8: Focused Concepts & Monitoring

> [!question]- 65.What are NetFlow, IPFIX, and sFlow?
> - **<span style="color: #ce5d97;">NetFlow</span>:** Cisco-developed protocol that collects network traffic statistics for analysis.
> - **IPFIX:** The standardized version of NetFlow.
> - **sFlow:** Uses packet sampling for traffic monitoring.
> - **Use Case:** Provides visibility into traffic patterns, bandwidth usage, and security events; feeds into monitoring and **SIEM** systems.

> [!question]- 66.What is <span style="color: #ce5d97;">Syslog</span>?
> A standard logging protocol used by routers, switches, and servers to send event and diagnostic log messages to a centralized log server.

> [!question]- 67.What is <span style="color: #ce5d97;">Port Mirroring</span> (<span style="color: #ce5d97;">SPAN</span>)?
> Switched Port Analyzer copies traffic from one or more source ports or VLANs to a designated destination port for packet capture and monitoring (e.g., Wireshark or IDS).

> [!question]- 68.What is <span style="color: #ce5d97;">CoPP</span> (Control Plane Policing)?
> A security mechanism that rate-limits and filters traffic destined for a router's CPU to protect the control plane from DoS attacks and excessive traffic.

> [!question]- 69.What are Jumbo Frames?
> - Ethernet frames with an **MTU** larger than the standard `1500` bytes (typically **~9000 bytes**).
> - **Benefits & Use Cases:** Improves performance by reducing packet overhead; common in **iSCSI**, **NFS**, and **backup traffic**.
> - **Requirement:** Every device along the network path must support Jumbo Frames.
> - **Test Command:** `ping -l 8972 -f <target>`

> [!question]- 70.What is the difference between the <span style="color: #ce5d97;">Data Plane</span> and the <span style="color: #ce5d97;">Control Plane</span>?
> - **Data Plane (Forwarding Plane):** Responsible for the high-speed forwarding of packets from ingress to egress interfaces.
> - **Control Plane:** Responsible for building routing tables, exchanging routing protocol updates, and making forwarding decisions.

> [!question]- 71.What is <span style="color: #ce5d97;">Convergence</span>?
> The time it takes for all routers in a network to share topology updates, recalculate paths, and reach a consistent view of the network after a change.

> [!question]- 72.What is the difference between Ping, Tracert, and NSLookup?
> - **<span style="color: #ce5d97;">Ping</span>:** Tests network connectivity and reachability using ICMP echo requests/replies.
> - **<span style="color: #ce5d97;">Tracert</span>:** Traces and displays the hop-by-hop route packets take to reach a destination.
> - **<span style="color: #ce5d97;">NSLookup</span>:** Queries DNS servers to verify and troubleshoot DNS name resolution.

---

## Part 2: Core Networking Protocols & Reference

### Transport & Internet Layer Comparisons

#### <span style="color: #ce5d97;">TCP</span> vs.<span style="color: #ce5d97;">UDP</span>

| Characteristic | TCP | UDP |
| :--- | :--- | :--- |
| Reliability | Guaranteed delivery with error checking & retransmission | Best-effort, no acknowledgments or retransmission |
| Connection Model | Connection-oriented | Connectionless |
| Packet Ordering | Preserves exact sequence | No ordering guarantees |
| Speed / Latency | Slower due to overhead | Faster, minimal latency |
| Typical Use Cases | File downloads, banking, web browsing | Voice/video calls, live streaming, online gaming |

---

### Web, File Transfer & Email Protocols

#### <span style="color: #ce5d97;">HTTP</span> vs.<span style="color: #ce5d97;">HTTPS</span>

| Characteristic | HTTP | HTTPS |
| :--- | :--- | :--- |
| Encryption | Plaintext (unencrypted) | Encrypted via <span style="color: #ce5d97;">SSL</span>/<span style="color: #ce5d97;">TLS</span> |
| Default Port | `80` | `443` |
| Security Level | Vulnerable to interception | Protected confidentiality & integrity |

#### <span style="color: #ce5d97;">POP3</span> vs.<span style="color: #ce5d97;">IMAP</span>

| Characteristic | POP3 | IMAP |
| :--- | :--- | :--- |
| Email Handling | Downloads messages to the client | Synchronizes messages across devices |
| Primary Storage | Local device | Mail server |
| Default Port | `110` | `143` |

- **<span style="color: #ce5d97;">FTP</span> (Port 21):** Standard protocol for transferring files between client and server (e.g., publishing web assets).
- **<span style="color: #ce5d97;">SFTP</span> (Port 22):** Encrypted file transfer running over an <span style="color: #ce5d97;">SSH</span> session.
- **<span style="color: #ce5d97;">TFTP</span> (Port 69):** Minimalist, UDP-based file transfer protocol often used for network device firmware updates.
- **<span style="color: #ce5d97;">SMTP</span> (Port 25):** Handles outgoing email transmission between clients and mail servers.

---

### Management, Security & Discovery Protocols

- **<span style="color: #ce5d97;">ARP</span>:** Resolves a known Layer 3 IP address into its corresponding Layer 2 MAC address on a local segment.
- **<span style="color: #ce5d97;">ICMP</span>:** Delivers network error reporting and diagnostic utilities such as `ping`.
- **<span style="color: #ce5d97;">SSH</span> (Port 22) vs.<span style="color: #ce5d97;">Telnet</span> (Port 23):** Both provide remote command-line access, but **SSH** encrypts all session traffic while **Telnet** transmits credentials and data in plaintext.
- **<span style="color: #ce5d97;">SNMP</span> (Ports 161/162):** Monitors and manages network infrastructure devices like switches and routers.
- **<span style="color: #ce5d97;">NTP</span> (Port 123):** Keeps system clocks synchronized across servers and network hardware.
- **<span style="color: #ce5d97;">LDAP</span> (Port 389 / 636 LDAPS):** Queries and manages centralized directory services and user authentication (such as Active Directory).
- **<span style="color: #ce5d97;">SSL</span> & <span style="color: #ce5d97;">TLS</span>:** Cryptographic protocols for securing network communications; **TLS** is the modern, secure successor to the deprecated **SSL**.

---

### Real-Time, WAN, IoT & Web API Protocols

- **<span style="color: #ce5d97;">SIP</span> (Port 5060 / 5061 TLS):** Establishes, modifies, and terminates VoIP and multimedia sessions.
- **<span style="color: #ce5d97;">RTP</span>:** Transports real-time audio and video streams (e.g., video conferencing).
- **<span style="color: #ce5d97;">PPPoE</span>:** Encapsulates PPP frames inside Ethernet frames, widely used in DSL broadband access.
- **<span style="color: #ce5d97;">L2TP</span>:** Layer 2 Tunneling Protocol; creates tunnels and is typically paired with <span style="color: #ce5d97;">IPsec</span> for encryption.
- **<span style="color: #ce5d97;">PPTP</span>:** An outdated VPN tunneling protocol avoided today due to known security weaknesses.
- **<span style="color: #ce5d97;">SCTP</span>:** Stream Control Transmission Protocol; a transport protocol commonly utilized in telecommunications signaling.
- **<span style="color: #ce5d97;">MQTT</span>:** Lightweight publish/subscribe messaging protocol tailored for IoT sensors and devices.
- **<span style="color: #ce5d97;">CoAP</span>:** Constrained Application Protocol built for efficient communication on low-power IoT hardware.
- **<span style="color: #ce5d97;">WebSocket</span>:** Enables persistent, bidirectional (full-duplex) communication between client and server (e.g., live chat, real-time financial tickers).
- **<span style="color: #ce5d97;">SOAP</span>:** Protocol using XML formatting for structured web service exchanges, common in enterprise and banking integrations.
- **<span style="color: #ce5d97;">REST</span>:** Architectural style for web APIs leveraging standard HTTP verbs (`GET`, `POST`, `PUT`, `DELETE`) to operate on resources (e.g., `GET /products`, `POST /orders`).

---

### Quick Reference: Common Protocol Port Numbers

| Protocol | Default Port(s) | Primary Purpose |
| :--- | :--- | :--- |
| **FTP** | `21` | File transfer control |
| **SSH / SFTP** | `22` | Secure remote access & secure file transfer |
| **Telnet** | `23` | Unencrypted remote login |
| **SMTP** | `25` | Sending email |
| **DNS** | `53` (TCP/UDP) | Domain name resolution & AD `SRV` lookup |
| **DHCP** | `67` / `68` (UDP) | Automatic IP assignment (Server / Client) |
| **TFTP** | `69` (UDP) | Lightweight UDP file transfer |
| **HTTP** | `80` | Unencrypted web traffic |
| **Kerberos** | `88` (TCP/UDP) | Active Directory authentication (`TGT`/`TGS`) |
| **POP3** | `110` | Retrieving email locally |
| **NTP** | `123` (UDP) | Clock synchronization |
| **RPC Endpoint Mapper** | `135` + `49152–65535` | AD replication and remote management |
| **IMAP** | `143` | Synchronized server-side email |
| **SNMP** | `161` / `162` | Network monitoring & traps |
| **LDAP / LDAPS** | `389` / `636` | Directory services & secure LDAP |
| **HTTPS** | `443` | Encrypted web traffic |
| **SMB** | `445` | Network file/printer sharing & `SYSVOL` GPO access |
| **Global Catalog (GC)** | `3268` / `3269` | Forest-wide AD search & Universal Group lookup |
| **RDP** | `3389` | Remote Desktop access |
| **SIP** | `5060` | VoIP session signaling |
| **SIP (TLS)** | `5061` | Encrypted VoIP session signaling |

---

## Section 9 – Active Directory

> [!question]- What is <span style="color: #ce5d97;">Active Directory</span>, and how does it differ from a Domain Controller and a Domain?
> - **Active Directory (AD):** The logical directory service and centralized database (`NTDS.dit`) that stores network objects (users, computers, groups, printers) and manages authentication, authorization, and Group Policies.
> - **Domain:** The logical administrative and security boundary grouping AD objects under one DNS namespace (e.g., `company.local`) sharing the same database and password/Kerberos policies.
> - **Domain Controller (DC):** The physical or virtual Windows Server running the **AD DS** role that hosts a writable copy of `NTDS.dit`, authenticates logins, issues Kerberos tickets, and replicates changes with other DCs.

> [!question]- What is a Domain?
> A logical boundary in <span style="color: #ce5d97;">Active Directory</span> that defines a security and administrative scope.All objects within a domain share the same AD database, security policies, and trust relationships.Identified by DNS names (e.g., `company.local`).

> [!question]- What is the difference between a <span style="color: #ce5d97;">Workgroup</span> and a <span style="color: #ce5d97;">Domain</span>?
> - **Workgroup:** Peer-to-peer model where each computer manages its own local users and settings with no centralized authentication. Best suited for small environments.
> - **Domain:** Managed by **<span style="color: #ce5d97;">Active Directory</span>** with centralized authentication, administration, and security policies. Ideal for businesses with multiple users and devices.

> [!question]- What is a Forest?
> The highest-level logical container in <span style="color: #ce5d97;">Active Directory</span>.Consists of one or more domains that share a common schema, configuration, and global catalog.Trust relationships between domains in the same forest are **automatic and transitive**.

> [!question]- What is an Organizational Unit (OU)?
> A container used to organize objects (users, computers, groups) within a domain.Enables **delegation of administrative control** and **targeted Group Policy application**.
> > [!note] OUs do **not** provide security boundaries like domains.

> [!question]- What is the Global Catalog (GC)?
> A special Domain Controller role that stores a **partial, read-only copy** of all objects in the forest.Used for user logon (especially in multi-domain environments) and resolving **universal group memberships** (Ports `3268` / `3269`).

> [!question]- What is Kerberos authentication?
> The default authentication protocol in <span style="color: #ce5d97;">Active Directory</span> (Port `88`).Uses **tickets** (`TGT`/`TGS`) and a trusted third party—the **Key Distribution Center (KDC)** on the DC—to authenticate users securely without transmitting passwords over the network.Requires clock skew under **5 minutes**.

> [!question]- What is a Trust Relationship?
> Allows users in one domain to access resources in another domain.Trusts can be **one-way or two-way**, and **transitive or non-transitive**.Within a forest, trusts between domains are created automatically.

> [!question]- What are FSMO roles?
> **Flexible Single Master Operations** roles are specialized tasks assigned to specific Domain Controllers to prevent conflicts in critical AD operations:
> - **Forest-wide:** Schema Master, Domain Naming Master
> - **Domain-wide:** RID Master, PDC Emulator, Infrastructure Master

> [!question]- What is the PDC Emulator role?
> Handles **time synchronization**, **password changes**, **account lockouts**, and legacy compatibility.It is the most critical <span style="color: #ce5d97;">FSMO</span> role and should be placed on a highly available Domain Controller.

> [!question]- What does each of the 5 <span style="color: #ce5d97;">FSMO</span> roles do, and what is Transfer vs.Seize?
> | Role | Scope | Primary Responsibility |
> | :--- | :--- | :--- |
> | **Schema Master** | Forest-wide | Controls updates to the AD Schema (object classes & attributes).|
> | **Domain Naming Master** | Forest-wide | Controls adding or removing domains/trees in the forest.|
> | **PDC Emulator** | Domain-wide | Time sync (NTP), urgent password changes, account lockouts, and GPO edits.|
> | **RID Master** | Domain-wide | Allocates Relative ID (RID) pools to DCs so every new object gets a unique SID.|
> | **Infrastructure Master** | Domain-wide | Updates cross-domain object references (should not be on a GC in multi-domain forests unless all DCs are GCs).|
> - **Transfer vs.Seize:**
>   - **Transfer:** Graceful move of a role when the current holder DC is **online** (`Move-ADDirectoryServerOperationMasterRole`).
>   - **Seize:** Forced takeover using `ntdsutil` or `-Force` when the holder DC is **permanently dead**.
> > [!warning] Never bring a seized FSMO holder back online on the network—it can cause severe replication conflicts.

> [!question]- What are the 4 <span style="color: #ce5d97;">Active Directory</span> (`NTDS.dit`) Partitions?
> 1.**Domain Partition:** Stores domain-specific objects (users, computers, groups).Replicates **only to DCs in the same domain**.
> 2.**Configuration Partition:** Stores forest topology, Sites & Services, and enterprise services.Replicates **forest-wide**.
> 3.**Schema Partition:** Stores definitions of all object classes and attributes.Replicates **forest-wide**.
> 4.**Application Partition:** Stores application-specific data (most commonly **AD-Integrated DNS Zones**).Replicates only to **specified DCs** running that service.

> [!question]- What are the core <span style="color: #ce5d97;">Active Directory</span> protocols and port numbers?
> | Protocol | Port(s) | Function in Active Directory |
> | :--- | :--- | :--- |
> | **DNS** | `TCP/UDP 53` | Name resolution & locating DCs via `SRV` records |
> | **Kerberos** | `TCP/UDP 88` | Primary authentication (TGT / TGS tickets); `464` for password change |
> | **NTP** | `UDP 123` | Time sync (max **5-minute skew** before Kerberos fails) |
> | **RPC** | `TCP 135` + `49152–65535` | DC-to-DC replication and management |
> | **LDAP / LDAPS** | `TCP 389` / `636` | Querying and modifying objects in the **local domain** (Read/Write) |
> | **SMB** | `TCP 445` | Accessing `SYSVOL` for GPOs, logon scripts, and file shares |
> | **Global Catalog (GC)** | `TCP 3268` / `3269` | Forest-wide partial **Read-Only** search & Universal Group lookup at logon |

> [!question]- What is Group Policy?
> A feature used to centrally manage user and computer settings in <span style="color: #ce5d97;">Active Directory</span>.Policies are applied through **Group Policy Objects (GPOs)** linked to sites, domains, or OUs.

> [!question]- How does Group Policy processing work?
> Processed in the **LSDOU** order:
> `Local` → `Site` → `Domain` → `OU`
> If multiple policies conflict, the **last applied policy takes precedence** unless **Enforcement** or **Block Inheritance** is configured.

> [!question]- What is Group Policy Inheritance?
> Allows child OUs to inherit GPOs from parent containers.Inheritance can be **blocked** at the OU level, while specific GPOs can be **enforced** to override blocking.

> [!question]- If a GPO with User Configuration settings is linked to an OU containing only Computer objects, will it apply?
> - **No.** User Configuration settings only apply to **user objects** located inside the linked OU, not to computer objects.
> - **Solution (<span style="color: #ce5d97;">Loopback Processing</span>):** Enable **Configure user Group Policy loopback processing mode** inside the same GPO (under Computer Configuration) so the user settings apply to anyone logging into those specific computers:
>   - **Merge Mode:** Combines the user's normal GPOs with the computer's GPOs (computer GPO takes precedence on conflicts).
>   - **Replace Mode:** Ignores the user's normal GPOs and applies *only* the user settings defined on the computer's GPO.
> - **Best Practice:** Never link a new GPO directly to the entire domain; test it first on a dedicated test OU containing a test computer and user, then verify applied policies with:
>   ```cmd
>   gpresult /h report.html
>   ```

> [!question]- What is SYSVOL?
> A shared directory on Domain Controllers that stores **Group Policy templates** and **logon scripts**.Replicated between DCs using **DFS Replication (DFSR)**.

> [!question]- What is AD Replication?
> Ensures consistency of directory data across all Domain Controllers using **multi-master replication**, configurable for sites, schedules, and costs.
>- **Key Diagnostic Commands:** `repadmin /showrepl`, `repadmin /replsummary`, `repadmin /syncall /AdeP`.

> [!question]- What are AD Sites and Services?
> AD Sites represent **physical network locations**.They optimize replication traffic and client authentication by directing clients to the **nearest Domain Controller** based on IP subnets.

> [!question]- What is a Security Group vs a Distribution Group?
> - **Security Groups:** Used to assign permissions to resources.
> - **Distribution Groups:** Used only for email distribution; **cannot** be used for access control.

> [!question]- What is a Universal Group?
> - Can contain users and groups from **any domain in the forest** and be assigned permissions in any domain.
> - Membership changes are replicated through the **<span style="color: #ce5d97;">Global Catalog</span>**.

> [!question]- What is Delegation of Control?
> - Allows administrators to assign specific administrative tasks (such as password resets) to non-admin users without granting full **Domain Admin** privileges.

> [!question]- What is a Read-Only Domain Controller (RODC)?
> - Hosts a **read-only copy** of Active Directory.
> - Deployed in **branch offices** to improve security by preventing unauthorized changes and limiting credential exposure.

> [!question]- What is the AD Schema?
> - Defines all **object classes** and **attributes** in Active Directory.
> > [!warning] Schema changes affect the **entire forest** and must be performed carefully.

> [!question]- What is a Fine-Grained Password Policy (FGPP)?
> - Allows applying different password and account lockout policies to specific users or groups within the **same domain**, overriding the default domain policy.

> [!question]- What is LDAP / LDAPS?
> - **<span style="color: #ce5d97;">LDAP</span> (Lightweight Directory Access Protocol):** Protocol used to query and modify directory services such as **Active Directory** (e.g., storing user information and handling authentication).
> - **Ports:** `389` (LDAP) and `636` (LDAPS – Secure LDAP).

---

## Section 10 – Windows Server Administration

> [!question]- How is Windows Server Backup configured?
> Built-in backup solution in Windows Server.
> - **Install:**
>   ```powershell
>   Install-WindowsFeature Windows-Server-Backup
>   ```
> - **Supported Types:** Full Server, System State, Custom, and Bare Metal Recovery.
> - **Key PowerShell Commands:** `New-WBPolicy`, `Add-WBSystemState`, `Start-WBBackup`, and `Start-WBSystemStateRecovery` (for system state recovery).Supports scheduled backups.

> [!question]- What is an IIS Application Pool?
> An isolated environment in <span style="color: #ce5d97;">IIS</span> where web applications run; each pool uses its own worker process (`w3wp.exe`).
> - **Fault Isolation:** If one application pool fails, others continue operating.
> - **Configurable Settings:** Recycling, identity, pipeline mode (Classic or Integrated), and `.NET` runtime version.
> - **Identities:** `ApplicationPoolIdentity`, `NetworkService`, `LocalSystem`, or a custom account.

> [!question]- What is a Hyper-V Checkpoint?
> Formerly called a *Snapshot*, it captures the state of a VM (disk, memory, and VM state) at a specific point in time.
> - **Types:** Production Checkpoints (VSS-based) and Standard Checkpoints.
> - **PowerShell:** `Checkpoint-VM`, `Restore-VMCheckpoint`.
> > [!warning] Excessive checkpoints negatively impact performance and should be avoided in production environments.

> [!question]- How does Server Manager work?
> The centralized management console for Windows Server.Enables role/feature installation, remote server management, Server Groups, and monitoring.Includes the **Best Practices Analyzer (BPA)** and integrates Event Viewer, Services, and Performance tools.

> [!question]- What is Windows Admin Center (WAC)?
> A browser-based server management platform supporting <span style="color: #ce5d97;">Hyper-V</span>, Failover Clusters, and Azure hybrid management.
> - **Communication:** Over HTTPS (port `443`) using PowerShell and WMI in the background.
> - **Features:** Remote Desktop, Event Viewer, Firewall, and Certificate management.
> - **Modes:** Gateway mode or Desktop mode.

> [!question]- What is the difference between Disk Management and Storage Spaces?
> | Feature | Disk Management (`diskmgmt.msc`) | Storage Spaces |
> | :--- | :--- | :--- |
> | **Scope** | Basic disk ops (partitioning, formatting, drive letters) | Software-defined storage (pools, tiering, thin provisioning) |
> | **Disks / Resiliency** | MBR & GPT; Basic & Dynamic disks | Mirror & Parity resiliency; more flexible and scalable |
> | **Hyper-Converged** | N/A | **Storage Spaces Direct (S2D)** enables HCI |

> [!question]- What is File Server Resource Manager (FSRM)?
> A toolset for managing file servers: **quota management**, **file screening** (blocking specific file types), **storage reporting**, and **file classification**.
> ```powershell
> Install-WindowsFeature FS-Resource-Manager
> ```

> [!question]- What is iSCSI and how is it configured?
> **Internet Small Computer Systems Interface** allows SCSI-based storage access over IP networks.
> - **Components:** **iSCSI Target** (storage server hosting virtual disks) and **iSCSI Initiator** (client).
> - **Enhancements:** **MPIO** for redundancy/performance; **CHAP** for authentication.
> ```powershell
> Install-WindowsFeature FS-iSCSITarget-Server
> ```

> [!question]- How is a Print Server configured?
> Centralizes printer management via the **Print Management** console (drivers on server, centralized queues, deployed via Group Policy Preferences).Supports **Printer Pooling** (multiple printers sharing one queue).
> ```powershell
> Install-WindowsFeature Print-Server
> ```

> [!question]- What is Windows Deployment Services (WDS)?
> Enables OS deployment over the network using **PXE boot** (requires <span style="color: #ce5d97;">DHCP</span>).
> - **Images:** Uses Boot Images, Install Images, and Capture Images (from reference systems).
> - **Multicast:** Deploys to multiple machines simultaneously.
> - **PowerShell:** `Add-WdsBootImage`, `Add-WdsInstallImage`.

> [!question]- What is Data Deduplication?
> Reduces disk usage by eliminating duplicate data blocks (32–128 KB chunks) as a background process on **NTFS** volumes (common for file servers, VDI, and backups).
> ```powershell
> Enable-DedupVolume -Volume D:\
> Get-DedupStatus
> ```

> [!question]- How is Server Core used as a Hyper-V host?
> Ideal for <span style="color: #ce5d97;">Hyper-V</span> due to minimal overhead and reduced attack surface.Managed remotely via Hyper-V Manager, PowerShell (`New-VM`, `Set-VM`, `Start-VM`), or **SCVMM**.
> ```powershell
> Install-WindowsFeature Hyper-V -IncludeManagementTools
> ```

> [!question]- What is Failover Cluster Quorum?
> Determines whether a cluster remains operational using a voting mechanism to prevent **split-brain** scenarios (often using a disk or file share **witness**).
> - **Models:** Node Majority, Node and Disk Majority, Node and File Share Majority.
> ```powershell
> Get-ClusterQuorum
> ```

> [!question]- What are Cluster Shared Volumes (CSV)?
> Allows multiple cluster nodes to access the same disk simultaneously (commonly used for Hyper-V and SQL Server).
> - **Path:** `C:\ClusterStorage\`
> - **Modes & Performance:** Supports Direct I/O and Redirected I/O; **CSV cache** improves read performance.

> [!question]- What are Windows Server Containers?
> Provide application isolation using container technology (typically with <span style="color: #ce5d97;">Docker</span>, Windows Server Core base images, and Kubernetes Windows nodes).
> - **Windows Server Containers:** Shared kernel.
> - **Hyper-V Containers:** Isolated kernel.

> [!question]- What are the key features of SMB 3.0?
> - Transparent failover & continuously available file shares
> - Scale-out file shares
> - **SMB Direct (RDMA):** High-performance transfers
> - **SMB Multichannel:** Uses multiple network interfaces
> - **SMB Encryption:** Uses `AES-128`

> [!question]- What is SMB Signing?
> - Digitally signs <span style="color: #ce5d97;">SMB</span> packets to prevent tampering and **man-in-the-middle (MITM)** attacks.
> - Required by default on **Domain Controllers**; has a minor performance impact.
> - Configured via **PowerShell** or **Group Policy**.

> [!question]- What is NIC Teaming (LBFO)?
> - Combines multiple network interfaces for **redundancy** and **load balancing**.
> - **Modes:** Switch Independent and Switch Dependent.
> - **Load Balancing Algorithms:** Address Hash, Hyper-V Port, and Dynamic.
> - Supports configuring a **standby adapter** for failover.
> - **PowerShell:** `New-NetLbfoTeam`

> [!question]- What are NetBIOS and WINS?
> - **NetBIOS:** Legacy Windows naming and communication system (NetBIOS over TCP/IP uses ports `137–139`).
> - **WINS:** Resolves NetBIOS names to IP addresses (**deprecated** in favor of **<span style="color: #ce5d97;">DNS</span>**).
> - **Command:** `nbtstat -a <hostname>`

> [!question]- What is BranchCache?
> Reduces WAN bandwidth usage in branch offices for **HTTP** and **SMB** content (configured via PowerShell or Group Policy).
> - **Modes:** Hosted Cache (central server) and Distributed Cache (peer-to-peer).

> [!question]- What are Work Folders?
> On-premises file synchronization across devices (alternative to cloud sync).Requires **SSL certificates**; files are encrypted at rest and in transit.
> ```powershell
> Install-WindowsFeature FS-SyncShareService
> ```

> [!question]- What is DirectAccess?
> An always-on remote access solution (alternative to traditional VPNs) using **IPsec** and **IPv6 tunneling**.Requires domain-joined clients, a **Network Location Server (NLS)** to detect internal vs.external connectivity, and **Public PKI certificates**.

> [!question]- What is a Windows Server update strategy?
> - Use **WSUS** or **SCCM** with defined maintenance windows.
> - Test updates on **pilot groups** first.
> - Avoid automatic updates on **Domain Controllers** and critical servers.
> - Use **Cluster-Aware Updating (CAU)** for rolling updates on cluster nodes.

---

## Section 11 – Windows Security & Permissions

> [!question]- What are NTFS permissions?
> - Control access to files and folders (both **local** and **network** access).
> - **Basic Permissions:** Full Control, Modify, Read & Execute, Read, Write (plus granular Advanced permissions).
> - **Rules:** Child objects inherit parent permissions; effective permissions combine all group memberships; **Explicit Deny** overrides **Allow**.
> - **PowerShell:** `Get-Acl`, `Set-Acl`.

> [!question]- What is the difference between Share permissions and NTFS permissions?
> - **Share Permissions:** Apply **only to network access** (`Read`, `Change`, `Full Control`).
> - **NTFS Permissions:** Apply to both **local and network** access.
> - **Effective Permission:** The **most restrictive** combination of Share and NTFS permissions.
> - **Best Practice:** Grant `Everyone: Full Control` at the Share level and enforce granular access using **NTFS permissions**.
> - **Access-Based Enumeration (ABE):** Ensures users only see folders they have permission to access.

> [!question]- What is BitLocker?
> - Disk encryption technology protecting **data at rest** on OS drives, data drives, and removable media (**BitLocker To Go**).
> - **Algorithms:** `AES-128` and `AES-256`.
> - **Unlock Methods:** TPM, PIN, or USB key; recovery keys should be backed up to **Active Directory** or secure storage.
> - **PowerShell:** `Enable-BitLocker`

> [!question]- How is Windows Defender Antivirus managed?
> - Built-in anti-malware solution with real-time protection, cloud-delivered protection, automatic sample submission, and Quick/Full/Custom scans.
> - **Centralized Management:** Via **Group Policy**.
> - **PowerShell:** `Update-MpSignature` (update signatures), `Add-MpPreference` (configure exclusions).

> [!question]- What is AppLocker?
> - Application control (**whitelisting**) technology configured via **Group Policy**.
> - Controls Executables, Scripts, Windows Installer files, and Packaged Apps based on **Publisher**, **Path**, or **File Hash**.
> - Default rules allow administrators full access; always test in **Audit mode** before enforcement.

> [!question]- What is User Account Control (UAC)?
> - Prompts for approval when administrative privileges are required (using elevation prompts and **Administrator Approval Mode**), reducing unauthorized system changes.
> - Levels range from *Always Notify* to *Never Notify*; managed via **Group Policy** or registry settings.

> [!question]- What is Credential Guard?
> - Protects credentials using **virtualization-based security (VBS)** by isolating the **LSA** process to mitigate **pass-the-hash** and credential theft attacks.
> - Supported on Windows 10 Enterprise and Windows Server 2016+; requires **UEFI**, **TPM**, and **Hyper-V**.

> [!question]- What is LAPS (Local Administrator Password Solution)?
> - Automatically manages and rotates unique local administrator passwords on domain-joined computers, storing them securely in **Active Directory**.
> - Reduces **lateral movement** and credential reuse attacks.
> - **PowerShell:** `Get-AdmPwdPassword`

> [!question]- What is Windows Hello for Business?
> - Enables **passwordless authentication** using biometrics (fingerprint, facial recognition) or PINs backed by **TPM-protected public/private key pairs**.
> - Integrates with on-premises **Active Directory** and **Azure AD** to replace traditional passwords.

> [!question]- What is a Certificate Authority (CA)?
> - Issues and manages digital certificates as part of a **<span style="color: #ce5d97;">PKI</span>** (structured as **Root CAs** and **Subordinate CAs**).
> - **Certificate Templates** define usage and permissions; **Auto-enrollment** is configured via Group Policy.
> - **Revocation Checking:** Handled via **CRL** and **OCSP**.

> [!question]- How does Smart Card authentication work?
> - Provides **MFA** using certificates stored on physical cards (requires a smart card reader and **AD Certificate Services**).
> - Can be enforced via **Group Policy**; removing the card can automatically lock the session.

> [!question]- What is Windows Information Protection (WIP)?
> - A **Data Loss Prevention (DLP)** solution that protects corporate data from accidental leakage by separating personal and corporate data.
> - Supports automatic data classification/protection and integrates with **Intune** and **Azure Rights Management**.

> [!question]- What is a Security Baseline?
> - A predefined set of recommended security settings used to standardize and harden systems.
> - **Sources/Frameworks:** Microsoft **Security Compliance Toolkit**, **CIS Benchmarks**, and **STIGs**.

> [!question]- How is Audit Policy configured?
> - Records security-relevant events in the **Security log** (Advanced Audit Policy categories include Logon/Logoff, Object Access, Account Management).
> - Configured via **Group Policy** or `auditpol`; logs can be forwarded to **SIEM** systems.

> [!question]- How do you protect against ransomware?
> - Core defenses: **Offline and immutable backups**, anti-malware, application control, **least privilege**, and patch management.
> - Additional controls: Email filtering, user awareness training, network segmentation, and **Windows Defender Controlled Folder Access**.

> [!question]- What is Windows Defender Application Control (WDAC)?
> - Enterprise-grade application control enforcing execution policies using **code integrity rules** (supports kernel-mode and user-mode enforcement, plus Audit and Enforcement modes).
> - Integrates with **Hypervisor-protected Code Integrity (HVCI)**.

> [!question]- What is Multi-Factor Authentication (MFA)?
> - Requires **two or more** verification methods to significantly reduce credential-based attacks:
>   - Something you **know** (password)
>   - Something you **have** (token, phone / **Microsoft Authenticator**, or **security key**)
>   - Something you **are** (biometrics)

> [!question]- What is the Principle of Least Privilege?
> - Ensures users only have the minimum permissions necessary to perform their tasks, reducing the attack surface and limiting damage from compromised accounts.
> - Supported by **Just-In-Time (JIT)** access and **tiered administration** models.

> [!question]- What is Encryption at Rest vs Encryption in Transit?
> - **Encryption at Rest:** Protects stored data on disks (e.g., **<span style="color: #ce5d97;">BitLocker</span>**).
> - **Encryption in Transit:** Protects data traveling over networks (e.g., **<span style="color: #ce5d97;">TLS</span>**, **<span style="color: #ce5d97;">IPsec</span>**).
> - Both require effective **key management** and support regulatory compliance.

---

## Section 12 – Backup, Recovery, and Monitoring

> [!question]- What is VSS (Volume Shadow Copy Service)?
> - Creates point-in-time snapshots of volumes so backup applications can consistently back up open/active files (also powers the **"Previous Versions"** feature).
> - **Components:** **Providers** (system, software, hardware) and **Writers** (e.g., SQL Server, Exchange, Active Directory).
> - **Commands:** `vssadmin list shadows`, `vssadmin create shadow`.

> [!question]- How do you restore an accidentally deleted <span style="color: #ce5d97;">Active Directory</span> user account with all its group memberships and attributes?
> - **If <span style="color: #ce5d97;">AD Recycle Bin</span> was enabled prior to deletion (Recommended):** Restore the object directly with all SIDs, attributes, and group memberships intact using PowerShell:
>   ```powershell
>   Get-ADObject -Filter 'samAccountName -eq "ahmed"' -IncludeDeletedObjects | Restore-ADObject
>   ```
> - **If AD Recycle Bin was NOT enabled:** You must perform an **Authoritative Restore** from a System State backup (booting into DSRM and using `ntdsutil`), which is significantly more complex and disruptive.
> > [!tip] Best Practice
> > Enable **AD Recycle Bin** from Day 1 in every Active Directory forest.

---

## Section 13 – Interview Troubleshooting Scenarios

> [!question]- Scenario 1: A user cannot log in to the domain or access shared folders ("No logon servers available" / Kerberos error)
> - **Problem:** A workstation in a branch office fails domain login and cannot reach network shares.
> - **Step-by-Step Diagnosis (Bottom-Up OSI):**
>   1.Checked Layer 1–3 connectivity and IP config (`ipconfig /all`): valid IP and gateway, and `ping <DC_IP>` succeeded.
>   2.Found the client's DNS was set to a public DNS (`8.8.8.8`) instead of the internal DC, causing `nslookup company.local` and `SRV` record lookups to fail.
>   3.*(Alternative check if DNS is healthy)*: Verified time sync (`w32tm /query /status`); found a >5-minute clock skew breaking Kerberos authentication.
> - **Root Cause:** Misconfigured DHCP Scope Option `006` distributing a public DNS server (or broken NTP sync with the PDC Emulator).
> - **Resolution & Prevention:** Fixed DHCP Scope Option `006` to distribute internal AD DNS servers only, ran `ipconfig /renew` and `ipconfig /flushdns` (or `w32tm /resync` for time), and verified login with `nltest /dsgetdc:company.local`.

> [!question]- Scenario 2: User account keeps getting locked out repeatedly
> - **Problem:** A user's AD account locks out every few minutes even after unlocking it.
> - **Step-by-Step Diagnosis:**
>   1. Checked the **PDC Emulator** Security Event Log for **Event ID `4740`** (Account Lockout) to identify the `Caller Computer Name`:
>      ```powershell
>      Get-WinEvent -FilterHashtable @{LogName='Security';Id=4740}
>      ```
>   2. Traced the lockout source to an old cached session (mapped network drive, mobile email client, Windows Credential Manager, or scheduled task running with the old password).
> - **Resolution & Prevention:** Cleared stale credentials in **Credential Manager**, updated the password on mobile/mapped services, unlocked the account, and verified replication across DCs with `repadmin /replsummary`.

> [!question]- Scenario 3: A user says "I have no internet." What is your troubleshooting process?
> - **Step-by-Step Checklist (Bottom-Up):**
>   1. Check the physical cable or Wi-Fi connection.
>   2. Run `ipconfig` (or `ipconfig /all`) and verify the device has a valid IP address (not APIPA `169.254.x.x`).
>   3. Ping the **Default Gateway** to verify local network connectivity.
>   4. Ping an external IP (e.g., `8.8.8.8`) to test internet routing.
>   5. Run `nslookup` to verify DNS name resolution.
>   6. Restart the network adapter if needed.
>   7. Review **Event Viewer** logs for network or driver errors.

> [!question]- Scenario 4: A user has internet (or cannot sign in) and cannot access Microsoft 365. What would you check?
> - **Identity & Licensing:**
>   - **Account status** (enabled, not locked or expired) and **user authentication**
>   - **Licence assignment** (valid Microsoft 365 licence assigned)
>   - **Conditional Access** policies and **Entra Sign-in logs** for failure reasons
> - **Service & Client:**
>   - Microsoft 365 **Service Health** dashboard
>   - Test access via **Outlook on the web (OWA)** to isolate client vs. service issues
> - **Network:**
>   - **DNS configuration**
>   - **Firewall, proxy, or network restrictions** blocking Microsoft 365 endpoints

> [!question]- Scenario 5: You take over an Active Directory domain running on a single Domain Controller. What are your first steps?
> 1. **Add Redundancy:** Deploy a second Domain Controller on a separate physical host and configure all domain clients (via DHCP) to use both DCs as DNS servers.
> 2. **Configure & Test Backups:** Enable scheduled **System State** backups and actually test a restore procedure—do not assume a completed backup job guarantees recoverability.
> 3. **Fix Time Sync:** Configure external NTP synchronization on the **PDC Emulator** to prevent clock skew from breaking **Kerberos** authentication.
> 4. **Enforce Least Privilege:** Separate administrative accounts from daily-use accounts and audit membership of the **Domain Admins** group.
> 5. **Verify Replication:** After any change, confirm healthy replication across DCs using:
>    ```cmd
>    repadmin /showrepl
>    ```

---

## Section 14 – Microsoft Intune

> [!question]- What is a <span style="color: #ce5d97;">Compliance Policy</span>?
> Checks whether a device meets company security requirements, such as:
> - **BitLocker** enabled
> - **Antivirus** active
> - **Minimum OS version**
> - **PIN** configured
> - Device not **rooted or jailbroken**

> [!question]- What happens when a device becomes non-compliant?
> Intune marks the device as **non-compliant**. **<span style="color: #ce5d97;">Conditional Access</span>** can then block access to company resources until the compliance issue is resolved.

> [!question]- What is <span style="color: #ce5d97;">Windows Autopilot</span>?
> Simplifies the provisioning and setup of new Windows devices. It can automatically join the device to **Entra ID**, enroll it into **Intune**, apply policies, and install required apps.

> [!question]- What is the difference between <span style="color: #ce5d97;">Entra Registered</span> and <span style="color: #ce5d97;">Entra Joined</span>?
> - **Entra Registered:** Usually **personal devices (BYOD)** used to access work resources.
> - **Entra Joined:** **Company-owned devices** centrally managed through Intune.

> [!question]- How do you deploy an app through <span style="color: #ce5d97;">Intune</span>?
> Add the app to Intune, configure **install and uninstall commands**, set **requirement and detection rules**, **assign** it to users or devices, and **monitor** the deployment status.

> [!question]- What are <span style="color: #ce5d97;">Detection Rules</span>?
> Rules used by Intune to confirm whether an app is already installed on a device by checking an **MSI product code**, **file/folder**, **registry key**, or **custom script**.

> [!question]- A device is not receiving an Intune policy. What would you check?
> - **Intune licence** and **enrolment status**
> - **Group membership** and **policy assignment**
> - **Last sync time** and **internet connectivity**
> - **Policy conflicts**
> - **Company Portal** and **Intune Management Extension (IME)**
> - **Event Viewer** and **Intune logs**

> [!question]- What is an <span style="color: #ce5d97;">App Protection Policy</span>?
> Protects corporate data inside approved mobile/work apps (MAM). It can require an **app PIN**, **block copy and paste**, **restrict personal storage**, and **remotely wipe company data** without wiping the personal device.

> [!question]- How would you troubleshoot a failed app deployment in Intune?
> Review the **assignment**, **install command**, **detection rules**, **requirements**, **dependencies**, **return codes**, and **Intune Management Extension (IME) logs**.

> [!question]- What is the difference between a <span style="color: #ce5d97;">Configuration Policy</span> and a <span style="color: #ce5d97;">Compliance Policy</span>?
> - **Configuration Policy:** Applies and enforces settings on a device.
> - **Compliance Policy:** Evaluates whether the device meets security requirements and reports the compliance state.

> [!tip] Interview Tip
> Don't only explain what Intune does. Be ready to describe how you would troubleshoot a non-compliant device, failed app deployment, or Autopilot enrolment issue. Interviewers want to hear your troubleshooting order, the logs you would check, and how you would resolve it.

---

## Section 15 – Microsoft Entra ID & M365

> [!question]- What is <span style="color: #ce5d97;">Microsoft Entra ID</span>?
> Microsoft's cloud-based identity and access management service (formerly Azure AD). It manages users, groups, authentication, applications, **MFA**, **Conditional Access**, and devices.

> [!question]- What is the difference between <span style="color: #ce5d97;">Active Directory</span> and <span style="color: #ce5d97;">Entra ID</span>?
> | Feature | Active Directory (AD DS) | Microsoft Entra ID |
> | :--- | :--- | :--- |
> | **Deployment** | Mainly **on-premises** | **Cloud-based** |
> | **Core Components** | Domain Controllers, Group Policy (GPO) | Microsoft 365, Enterprise Apps, Conditional Access |
> | **Protocols / Auth** | LDAP, Kerberos, NTLM | Modern Authentication (OAuth 2.0, OIDC, SAML) |

> [!question]- What is <span style="color: #ce5d97;">Conditional Access</span>?
> A policy engine in Entra ID that controls access to resources based on conditions such as **user**, **location**, **device compliance**, **application**, or **sign-in risk**.

> [!question]- What is the difference between <span style="color: #ce5d97;">MFA</span> and <span style="color: #ce5d97;">Conditional Access</span>?
> - **MFA** is an **authentication method** (verifying identity with multiple factors).
> - **Conditional Access** is the **decision engine** that determines *when* MFA or another access control (block, require compliant device, etc.) should apply.

> [!question]- What is <span style="color: #ce5d97;">Single Sign-On (SSO)</span>?
> Allows users to sign in once with a single set of credentials and access multiple approved applications without repeatedly re-entering their password.

> [!question]- What is the difference between a <span style="color: #ce5d97;">Shared Mailbox</span>, <span style="color: #ce5d97;">Distribution List</span>, and <span style="color: #ce5d97;">Microsoft 365 Group</span>?
> - **Shared Mailbox:** A shared email address and inbox that multiple users can read and send from.
> - **Distribution List:** Sends a copy of one email to multiple recipients (no shared inbox).
> - **Microsoft 365 Group:** Provides a shared mailbox, calendar, **SharePoint** site, **Planner**, and collaboration tools.

> [!question]- What do <span style="color: #ce5d97;">Entra Sign-in Logs</span> show?
> Sign-in status (success/failure), **IP address**, **location**, **device**, **application**, **MFA result**, **Conditional Access result**, and the **failure reason**.

---

---

## Section 16 – Linux Administration Essentials

> [!question]- A server shows a <span style="color: #ce5d97;">Load Average</span> of `8`. Is that too high?
> - The number alone is meaningless without comparing it to the server's **CPU core count**:
>   ```bash
>   uptime
>   nproc
>   ```
> - On an **8-core** server, a load average of `8` represents roughly full utilization (100% capacity).
> - On a **2-core** server, a load average of `8` indicates severe contention with many processes queued waiting for CPU time.

> [!question]- You added a user to a Linux group, but they still don't have the new permissions. Why?
> - Group memberships are read at **login time**, so the user must log out and log back in (or start a new session with `newgrp`) for changes to take effect.
> - **Common Mistake:** Forgetting the `-a` (append) flag with `usermod` removes the user from all their existing supplementary groups. Always use `-aG` and verify with `id`:
>   ```bash
>   usermod -aG developers ahmed
>   id ahmed
>   ```

> [!question]- How do you mount a newly attached disk so it persists automatically after a reboot?
> 1. Find the disk's persistent **<span style="color: #ce5d97;">UUID</span>** (avoid device names like `/dev/sdb` because they can change across reboots):
>    ```bash
>    blkid
>    ```
> 2. Add the entry using its `UUID` inside `/etc/fstab`.
> 3. **Always test `/etc/fstab` before rebooting**—a syntax error can prevent the server from booting normally:
>    ```bash
>    sudo mount -a
>    ```

> [!question]- How do you safely change the IP address of a remote Ubuntu server without locking yourself out?
> - Edit the network configuration file under `/etc/netplan/` and apply it using:
>   ```bash
>   sudo netplan try
>   ```
> - This applies the new configuration temporarily and **automatically rolls back** to the previous working config if you do not confirm within **120 seconds**.

> [!tip] SysAdmin Best Practice
> Always create a dated backup before modifying any critical Linux configuration file:
> ```bash
> sudo cp /etc/fstab /etc/fstab.bak-$(date +%F)
> ```