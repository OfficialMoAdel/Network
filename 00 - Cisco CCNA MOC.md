---
title: Cisco CCNA Complete Study Guide (MOC)
date: 2026-11-25
tags:
  - cisco/ccna
  - networking/moc
  - index
aliases:
  - Cisco CCNA Index
  - CCNA MOC
status: completed
source: "CISCO CCNA.pdf (94 pages) + CCNA Commands & Troubleshooting"
related:
  - "[[CCNA Commands & Troubleshooting]]"
---

# Cisco CCNA Complete Study Guide

> [!abstract] Overview
> Master index for the **Cisco CCNA** technical notes converted from `CISCO CCNA.pdf` into **4 comprehensive Obsidian Markdown guides** with CLI labs and **Mermaid** network topologies, paired with the unified quick-reference cheat sheet [[CCNA Commands & Troubleshooting]].

## Study Roadmap (4 Core Guides + Theory & References)
|       #       |   Scope / Pages    | Note                                                                                     | Core Topics                                                                                                                                                                                                                                                                                                                  |
| :-----------: | :----------------: | :--------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|    **01**     |  PDF 1–24 + Labs   | [[01 - Fundamentals, VLANs & Inter-VLAN\|Part 01: Fundamentals, VLANs, SVI & DHCP]]      | OSI Model, Subnetting, Basic CLI, ARP & MAC Tables, VLANs, 802.1Q Trunking, DTP, Native VLAN, Router-on-a-Stick, SVI, DHCP Pools, Static Reservations & DHCP Relay (`ip helper-address`) TCP vs UDP, Cabling, VLSM & Summarization, DORA                                                                                     |
|    **02**     |  PDF 25–43 + Labs  | [[02 - Remote Access, VTP & Port Security\|Part 02: Remote Access, VTP & Port Security]] | Telnet Plaintext Risks, Router & Switch SSH, Default Gateway, VTP Modes (incl. `Off` & Extended VLANs) & Revision Reset, Static/Sticky MAC & Port Security Violation Modes                                                                                                                                                   |
|    **03**     |  PDF 44–76 + Labs  | [[03 - STP, EtherChannel & IPv4 Routing\|Part 03: STP, EtherChannel & IPv4 Routing]]     | STP Election, Cost & Bandwidth Manipulation, PVSTP, PortFast, L2/L3 EtherChannel (LACP/PAgP/Static), Static & Floating Static Routing, EIGRP & Unequal-Cost (`variance`), Single/Multi-Area OSPF (Cost & Default Route), eBGP & Multi-Protocol Redistribution OSPF/EIGRP Internals (DR/BDR, DUAL, Loop Prevention)           |
|    **04**     |  PDF 77–94 + Labs  | [[04 - ACL, NAT & IPv6\|Part 04: ACL, NAT, IPv6 & FHRP]]                                 | Standard/Extended/Named ACLs & Sequence Numbers, Default Routing, Dynamic NAT/PAT Overload, Static NAT, IPv6 Addressing & Compression, IPv6 Static/OSPFv3/EIGRPv6, and FHRP Suite (HSRP, VRRP, MHSRP & GLBP) VPN, IPSec & GRE Tunnel IPv6 EUI-64/Anycast/Multicast, NTP, Syslog, SNMP, NetFlow, IOS Boot & Password Recovery |
|    **Ref**    |    Cheat Sheet     | [[CCNA Commands & Troubleshooting\|Commands & Troubleshooting Reference]]                | Complete CLI Quick Reference (incl. CDP, Voice VLAN, SVI, L3 EtherChannel, RIPv2 + MD5 Auth, OSPF/EIGRP Auth, BGP, Redistribution, OSPFv3/EIGRPv6, DHCP Relay/Reservation, FHRP, PPP, Frame Relay) + Symptom-Based Show Commands Syslog, SNMP, NetFlow, TFTP & Password Recovery                                             |
| **Deep Dive** |  Theory (5 Pages)  | [[STP (Spanning Tree Protocol)\|STP Deep Dive (Theory & Protection)]]                    | Switching Loops, Broadcast Storms, BID Election, RSTP (`802.1w`), MSTP, Timers, BPDU Types (`Config`/`TCN`/`TCA`), Port Priority, PortFast, BPDU Guard, Root Guard, Loop Guard, BPDU Filter                                                                                                                                  |
|   **Labs**    | Theory & Labs (AR) | [[CCNA Theory & Labs\|CCNA Theory & Personal Labs]]                                      | Routing Protocol Classification, IP Addressing & DNS, VLAN Summary, OSPF LSA Types (`1–5, 7`), IOS CLI Lesson 1, Extended ACL & VTY Lab + Error Log, Python Automation & Lab Resources                                                                                                                                       |




![[00 - Cisco CCNA Visual Map.canvas]]