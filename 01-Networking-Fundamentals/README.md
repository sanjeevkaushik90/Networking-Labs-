# Topic 01 — Networking Fundamentals: Lab Notes

## 1. What is a Network?

A network is a group of two or more devices connected together to exchange data and share resources.

A network does not necessarily require an internet connection.

## 2. Network Models

### OSI Model

| Layer | Name | Main Function |
|---|---|---|
| 7 | Application | Network services for applications |
| 6 | Presentation | Data formatting and encryption |
| 5 | Session | Manages communication sessions |
| 4 | Transport | End-to-end data delivery |
| 3 | Network | Logical addressing and routing |
| 2 | Data Link | Frames and MAC addressing |
| 1 | Physical | Transmission of bits |

### TCP/IP Model

- Application
- Transport
- Internet
- Network Access

## 3. Important Networking Devices

| Device | Main Function |
|---|---|
| Router | Connects different IP networks |
| Switch | Forwards Ethernet frames using MAC addresses |
| Hub | Repeats incoming signals to connected ports |
| NIC | Provides a network interface to a device |

## 4. IP Address vs MAC Address

**IP Address:** A logical address used for communication between networks.

**MAC Address:** A link-layer address used for delivery over an Ethernet network.

## 5. Important Protocols

| Protocol | Purpose |
|---|---|
| ARP | Resolves IPv4 addresses to MAC addresses on a local network |
| DHCP | Automatically assigns IP configuration |
| DNS | Resolves domain names to IP addresses |
| TCP | Provides reliable, ordered transport |
| UDP | Provides connectionless transport |
| IP | Provides logical addressing and packet forwarding |

## 6. DHCP Process

DHCP uses four main steps:

1. Discover
2. Offer
3. Request
4. Acknowledgment

This process is commonly called DORA.

## 7. Practical Lab Observations

### Router Configuration

Record the router interface configuration used in the lab here.

### DHCP Configuration

Record the DHCP pools, network addresses, default gateways, and excluded addresses here.

### Connectivity Tests

| Test | Result |
|---|---|
| PC to PC in same LAN | [Write your result] |
| PC to PC in different LAN | [Write your result] |
| DHCP address assignment | [Write your result] |

## 8. Troubleshooting

Record the problems encountered and how you diagnosed them.

| Problem | Investigation | Solution |
|---|---|---|
| PC did not receive an IP address | Checked DHCP configuration | Configured the correct DHCP pool |
| Interface was down | Checked interface status and connection | Connected and enabled the interface |

## 9. What I Learned

Write your own explanation:

- How devices communicate inside a LAN.
- Why a router is needed to connect different networks.
- How DHCP assigns IP addresses.
- How IP and MAC addresses work together.
- How to perform basic connectivity troubleshooting.

