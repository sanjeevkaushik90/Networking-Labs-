# Topic 01 — Networking Fundamentals: Lab Notes

## 1. What is a Computer Network?

A computer network is a group of two or more devices connected through wired or wireless links to exchange data and share resources.

An internet connection is not required for devices to form a network.

## 2. Types of Networks

| Network | Meaning |
|---|---|
| LAN | Local Area Network |
| WAN | Wide Area Network |
| WLAN | Wireless Local Area Network |
| PAN | Personal Area Network |
| MAN | Metropolitan Area Network |

## 3. Networking Models

### OSI Model

| Layer | Name | Function |
|---|---|---|
| 7 | Application | Provides network services to applications |
| 6 | Presentation | Data formatting, encryption and compression |
| 5 | Session | Manages communication sessions |
| 4 | Transport | End-to-end data delivery |
| 3 | Network | Logical addressing and routing |
| 2 | Data Link | Framing and MAC addressing |
| 1 | Physical | Transmission of bits |

### TCP/IP Model

1. Application
2. Transport
3. Internet
4. Network Access

## 4. Networking Devices

| Device | Function |
|---|---|
| Router | Connects different IP networks |
| Switch | Forwards frames using MAC addresses |
| Hub | Repeats signals to connected ports |
| NIC | Provides a network interface |
| Modem | Modulates and demodulates signals for a communication link |

## 5. IP Address vs MAC Address

### IP Address

A logical address used to identify an interface in an IP network and help route packets between networks.

### MAC Address

A link-layer address used for delivery over a local network link.

| IP Address | MAC Address |
|---|---|
| Logical address | Link-layer address |
| Used by IP | Used by Ethernet |
| Used for routing | Used for local frame delivery |

## 6. Important Networking Protocols

| Protocol | Purpose |
|---|---|
| IP | Logical addressing and packet forwarding |
| TCP | Reliable, ordered transport |
| UDP | Connectionless transport |
| ARP | Resolves IPv4 addresses to MAC addresses |
| DHCP | Automatically assigns IP configuration |
| DNS | Resolves domain names to IP addresses |
| ICMP | Network control and diagnostic messages |

## 7. Encapsulation

Encapsulation is the process of adding protocol information as data moves down the networking layers.

Common Protocol Data Units (PDUs):

- Application: Data
- Transport: Segment (TCP) / Datagram (UDP)
- Network: Packet
- Data Link: Frame
- Physical: Bits

## 8. ARP — Address Resolution Protocol

ARP is used to discover the MAC address associated with an IPv4 address on the local network.

Basic process:

1. A device checks whether it knows the destination MAC address.
2. If unknown, it sends an ARP request.
3. The device with the matching IPv4 address replies with its MAC address.
4. The sender can then construct an Ethernet frame.

## 9. DHCP — Dynamic Host Configuration Protocol

DHCP automatically provides network configuration to clients.

### DORA Process

1. Discover
2. Offer
3. Request
4. Acknowledgment

DHCP can provide:
- IP address
- Subnet mask
- Default gateway
- DNS server information

## 10. Practical Lab — Two-LAN Network

### Objective

Connect two different IP networks through a router and configure DHCP for both networks.

### Network Configuration

| Interface | IP Address | Subnet Mask |
|---|---|---|
| Router G0/0/0 | 192.168.0.1 | 255.255.255.0 |
| Router G0/0/1 | 192.168.1.1 | 255.255.255.0 |

### DHCP Configuration

LAN 1:
- Network: 192.168.0.0/24
- Default gateway: 192.168.0.1

LAN 2:
- Network: 192.168.1.0/24
- Default gateway: 192.168.1.1

### Commands Used

```text
show ip interface brief
show running-config
show ip dhcp pool
show ip dhcp binding
```


## 11. Troubleshooting

| Problem | Investigation | Solution |
|---|---|---|
| PC did not receive IP address | Checked DHCP configuration | Configured the correct DHCP pool |
| Router interface was down | Checked interface status and physical connection | Connected and enabled the interface |
| Communication failed | Checked IP address, gateway and connectivity | [Your actual solution] |

## 12. What I Learned

Write your own answers to these questions:

1. Why do we need a router to communicate between different networks?
2. Why does a switch use MAC addresses?
3. How do IP and MAC addresses work together?
4. What happens when a PC sends data to another PC in the same LAN?
5. What happens when a PC sends data to a device in another network?
6. Why is DHCP useful?
7. How can we identify basic network connectivity problems?

