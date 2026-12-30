# Topic 01 — Networking Fundamentals

## Overview

This topic focuses on the fundamental concepts of computer networking and how devices communicate with each other.

The purpose of this lab was to understand network architecture, networking devices, IP addressing, MAC addressing, network protocols, and basic communication between devices.

## Learning Objectives

- Understand computer networks and their purpose.
- Understand LAN, WAN, and the Internet.
- Learn the difference between IP addresses and MAC addresses.
- Understand the OSI and TCP/IP models.
- Understand the role of routers, switches, and end devices.
- Learn about Ethernet frames and IP packets.
- Understand ARP, DHCP, DNS, TCP, and UDP.
- Understand how data travels across networks.
- Perform basic network troubleshooting.

## Practical Lab — Building a Two-LAN Network

### Objective

Build a small network using a router, two switches, and four PCs. Configure IP addressing and DHCP, then test communication between devices in the same and different networks.

### Network Devices

- 1 Cisco ISR 4431 Router
- 2 Cisco 2960 Switches
- 4 PCs
- Ethernet cables

### Network Topology

[Insert topology.png here]

### IP Addressing

| Network | Network Address | Default Gateway |
|---|---|---|
| LAN 1 | 192.168.0.0/24 | 192.168.0.1 |
| LAN 2 | 192.168.1.0/24 | 192.168.1.1 |

### Services and Configuration

- Configured router interfaces for two separate networks.
- Configured DHCP pools for automatic IP assignment.
- Configured default gateways for both networks.
- Tested communication between connected devices.

### Testing Performed

- Verified DHCP address assignment.
- Tested communication between PCs in the same LAN.
- Tested communication between PCs in different LANs.
- Checked network interface status.
- Investigated connectivity problems.



## Skills Practised

- Basic network design
- IP addressing and subnet masks
- DHCP configuration
- Router interface configuration
- LAN communication
- Basic network troubleshooting
- Cisco Packet Tracer

## Project Files

- `lab.pkt` — Packet Tracer project.
- `topology.png` — Network topology diagram.
- `lab-notes.md` — Technical explanations and observations.
- `screenshots/` — Evidence of configurations and tests.

