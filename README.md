# Enterprise LAN Design with Inter-VLAN Routing and EtherChannel for High Availability

## Project Overview

This project demonstrates the design and implementation of an Enterprise LAN using **Cisco Packet Tracer**.

The network is designed for a medium-sized enterprise with three departments: Human Resources (HR), Information Technology (IT), and Finance.

The main objective is to provide network segmentation, inter-VLAN communication, centralized VLAN management, and improved link availability using EtherChannel.

## Project Objectives

- Separate departments using VLANs for better network segmentation.
- Manage VLAN information centrally using VTP.
- Enable communication between different VLANs through a router.
- Implement LACP EtherChannel for link aggregation and redundancy.
- Improve basic network security using router passwords and switch port security.

## Network Topology

The network consists of:

- 1 × Cisco 2911 Router (R1)
- 1 × Cisco 3560 Multilayer/Core Switch (CORE-SW)
- 2 × Cisco 2960 Distribution Switches (DS1 and DS2)
- 4 × End Devices (PCs)

## Technologies & Protocols Used

| Technology | Purpose |
|---|---|
| VLAN | Department-wise network segmentation |
| VTP | Centralized VLAN management |
| Inter-VLAN Routing | Communication between VLANs |
| Router-on-a-Stick | Routing using router subinterfaces |
| IEEE 802.1Q | VLAN trunking |
| EtherChannel | Link aggregation and redundancy |
| LACP | Dynamic EtherChannel negotiation |
| Port Security | Restrict unauthorized devices |
| Cisco IOS CLI | Device configuration |

## VLAN and IP Addressing Plan

| Department | VLAN ID | Network | Default Gateway |
|---|---:|---|---|
| HR | 10 | 172.31.10.0/24 | 172.31.10.1 |
| IT | 20 | 172.31.20.0/24 | 172.31.20.1 |
| Finance | 30 | 172.31.30.0/24 | 172.31.30.1 |

### End Device IP Configuration

| Device | Department | IP Address | Default Gateway |
|---|---|---|---|
| PC8 | HR | 172.31.10.10 | 172.31.10.1 |
| PC9 | IT | 172.31.20.10 | 172.31.20.1 |
| PC10 | Finance | 172.31.30.10 | 172.31.30.1 |
| PC11 | HR | 172.31.10.11 | 172.31.10.1 |

Subnet Mask: `255.255.255.0`

## EtherChannel Implementation

LACP EtherChannel is configured between the Core Switch and both Distribution Switches.

### Port-Channel 1 (Po1)
- CORE-SW: FastEthernet 0/1 and 0/2
- DS1: FastEthernet 0/1 and 0/2
- Protocol: LACP
- Mode: Active

### Port-Channel 2 (Po2)
- CORE-SW: FastEthernet 0/3 and 0/4
- DS2: FastEthernet 0/1 and 0/2
- Protocol: LACP
- Mode: Active

## Inter-VLAN Routing

Router-on-a-Stick is implemented using the router's GigabitEthernet 0/0 physical interface.

The following subinterfaces are configured:

- Gi0/0.10 — 172.31.10.1/24
- Gi0/0.20 — 172.31.20.1/24
- Gi0/0.30 — 172.31.30.1/24

The Core Switch connects to the router through an 802.1Q trunk link.

## Network Security

Basic security configurations include:

- Enable Secret Password
- Console Password
- VTY Password
- Password Encryption
- Switch Port Security
- Sticky MAC Address Learning
- Maximum One MAC Address per Access Port
- Shutdown on Port Security Violation

## Configuration Files

The `Configurations` folder contains the Cisco IOS CLI configurations for:

- CORE-SW
- DS1
- DS2
- R1

The `Documentation` folder contains the full project configuration guide in PDF format.

## Verification Commands

The following commands can be used to verify the network configuration:

**VLAN Verification**
```cisco
show vlan brief
```

**Trunk Verification**
```cisco
show interfaces trunk
```

**EtherChannel Verification**
```cisco
show etherchannel summary
```

**VTP Verification**
```cisco
show vtp status
```

**Router Interface Verification**
```cisco
show ip interface brief
```

**Connectivity Testing**
```cisco
ping 172.31.10.1
ping 172.31.20.10
ping 172.31.30.10
```

## How to Use This Project

1. Download or clone this repository.
2. Open Cisco Packet Tracer.
3. Open the `.pkt` topology file from the `Packet-Tracer` folder.
4. Review the device configurations in the `Configurations` folder.
5. Follow the PDF guide in the `Documentation` folder.
6. Run the verification commands and connectivity tests.

## Learning Outcomes

Through this project, I practiced:

- Enterprise LAN design and implementation.
- VLAN creation and management using VTP.
- Inter-VLAN routing configuration.
- LACP EtherChannel implementation.
- 802.1Q trunk configuration.
- Basic router and switch security.
- Network configuration verification and troubleshooting.

## Project Information

**Project Name:** Enterprise LAN Design with Inter-VLAN Routing and EtherChannel for High Availability

**Platform:** Cisco Packet Tracer

**Category:** Computer Networking / Enterprise Networking

**Project Type:** Hands-on Networking Lab

---

## Author

**MD Abdullah Al Mahmud**

Aspiring Network Engineer | CCNA | Cisco Networking | MikroTik

- LinkedIn: https://www.linkedin.com/in/md-abdullah-al-mahmud-8b755740a/
- GitHub: https://github.com/Abdullah-Al-Mahmud269

---

*This project was developed for practical learning and hands-on experience in enterprise networking.*
