[GitHub_02_CCNA_Network_README.md](https://github.com/user-attachments/files/27048154/GitHub_02_CCNA_Network_README.md)
# 🌐 Network Engineering & CCNA Lab

![Cisco](https://img.shields.io/badge/Cisco-CCNA_Path-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![TCP/IP](https://img.shields.io/badge/Protocol-TCP%2FIP-orange?style=flat-square)
![GNS3](https://img.shields.io/badge/Simulator-Packet_Tracer-1BA0D7?style=flat-square)
![Status](https://img.shields.io/badge/Status-Running-brightgreen?style=flat-square)

A hands-on networking lab built to develop and validate CCNA-level skills in routing, switching, subnetting, and network troubleshooting. Aligned with the Cisco CCNA curriculum and supplemented by live training at the Ghana-India Kofi Annan Centre of Excellence in ICT (GI-KACE).

---

## 🎯 Objective

To move beyond theoretical networking knowledge and demonstrate practical ability to design, configure, and troubleshoot enterprise network topologies — the core competency for Network Administrator and Junior Network Engineer roles.

---

## 🛠️ Environment

| Component | Details |
|---|---|
| Simulation Tool | Cisco Packet Tracer |
| Physical Training | GI-KACE, Accra (CCNA Programme) |
| Protocols Covered | TCP/IP, OSPF, STP, VLANs, DHCP |
| Devices Simulated | Cisco Routers (ISR), Cisco Switches (Catalyst) |

---

## ✅ What Was Built & Practised

### 1. IP Addressing & Subnetting
- Designed addressing schemes for networks of varying sizes
- Practised VLSM (Variable Length Subnet Masking) to efficiently allocate IP space
- Verified connectivity using `ping`, `traceroute`, and `show ip route`

**Example subnetting exercise:**
```
Given: 192.168.50.0/24
Requirements: 4 departments — IT (50 hosts), Finance (25 hosts), HR (10 hosts), Management (5 hosts)

Solution:
IT:         192.168.50.0/26   (62 usable hosts)
Finance:    192.168.50.64/27  (30 usable hosts)
HR:         192.168.50.96/28  (14 usable hosts)
Management: 192.168.50.112/29 (6 usable hosts)
```

### 2. VLAN Configuration & Inter-VLAN Routing
- Created and named VLANs on Cisco Catalyst switches
- Configured trunk ports between switches
- Implemented Router-on-a-Stick for inter-VLAN routing
- Verified VLAN isolation and controlled communication

### 3. Routing Protocols
- Configured static routes and verified routing tables
- Implemented OSPF (Open Shortest Path First) across multi-router topologies
- Verified neighbour adjacency and route propagation with `show ip ospf neighbor`

### 4. Spanning Tree Protocol (STP)
- Observed default STP behaviour in switched networks
- Configured root bridge priority
- Identified and resolved switching loops

### 5. Network Troubleshooting Methodology
Practised a structured approach to diagnosing network faults:

```
Step 1 → Physical layer check (cables, interfaces up/down)
Step 2 → IP addressing verification (correct subnet, gateway)
Step 3 → Routing table inspection (show ip route)
Step 4 → Protocol verification (ping, traceroute)
Step 5 → ACL / VLAN membership check
Step 6 → Log review (show logging, debug ip packet)
```

---

## 🔍 Key Troubleshooting Scenarios Practised

- No connectivity between VLANs → identified missing inter-VLAN routing config
- OSPF neighbour not forming → fixed mismatched hello/dead timers
- Routing loop causing packet drops → resolved with correct administrative distances
- DHCP not assigning IPs across VLANs → configured `ip helper-address` on router interface

---

## 📸 Screenshots

> _Packet Tracer topology diagrams and CLI output screenshots will be added here._

---

## 📚 Skills Demonstrated

`TCP/IP` `Subnetting` `VLSM` `VLANs` `Trunking` `OSPF` `Static Routing` `STP` `Inter-VLAN Routing` `Cisco IOS` `Network Troubleshooting` `Packet Tracer`

---

## 🔗 Related Projects

- [Active Directory Infrastructure Lab](../01-active-directory-lab)
- [Enterprise Virtual Lab Environment](../04-virtualisation-lab)
