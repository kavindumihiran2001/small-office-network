# Small Office Network Design & Implementation

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-049FD9)
![Networking](https://img.shields.io/badge/Networking-LAN-blue)
![DHCP](https://img.shields.io/badge/DHCP-Configured-green)

## Project Overview

This project demonstrates the design, configuration, and testing of a small office network using Cisco Packet Tracer.

The network connects six computers across three departments: HR, Finance, and IT. All departments operate within a single IPv4 local area network.

## Network Topology

![Network Topology](./screenshots/01-network-topology.png)

## Project Objectives

- Design and implement a small office LAN.
- Configure Cisco routers and switches.
- Implement automatic IPv4 address allocation using DHCP.
- Verify network connectivity.
- Perform basic network troubleshooting.
- Document network configurations and testing results.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- Cisco 2911 Router
- Cisco 2960 Switch
- IPv4 Addressing
- DHCP
- ARP
- ICMP
- Ethernet

## Network Infrastructure

| Component | Quantity |
|---|---:|
| Router | 1 |
| Switch | 1 |
| Computers | 6 |
| Departments | 3 |

## Network Configuration

| Parameter | Value |
|---|---|
| Network Address | 192.168.10.0/24 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.10.1 |
| Switch Management IP | 192.168.10.2 |
| IP Allocation | DHCP |

## Configuration Verification

### Router Interface

![Router Interface](./screenshots/02-router-interface.png)

### DHCP Address Allocation

![DHCP Bindings](./screenshots/03-dhcp-binding.png)

### Switch Interfaces

![Switch Interfaces](./screenshots/04-switch-interface.png)

### Client IP Configuration

![PC Configuration](./screenshots/05-pc-ip-configuration.png)

## Network Testing Results

| Test | Packet Loss | Status |
|---|---:|---|
| Gateway Connectivity | 0% | PASS |
| Initial Switch Connectivity | 25% | RETEST |
| Switch Connectivity Retest | 0% | PASS |
| Ping to 192.168.10.21 | 0% | PASS |
| Ping to 192.168.10.22 | 0% | PASS |

### Initial Connectivity Test

![Initial Ping Test](./screenshots/06-initial-ping-test.png)

### ARP Verification and Ping Retest

![ARP and Ping Retest](./screenshots/07-arp-and-ping-retest.png)

### PC Connectivity Testing

![PC Connectivity](./screenshots/08-pc-connectivity.png)

## Troubleshooting

The initial switch connectivity test experienced one request timeout, resulting in 25% packet loss.

The ARP table was inspected using the arp -a command, and the connectivity test was repeated.

The retest achieved four successful replies with 0% packet loss.

Initial ARP resolution was a possible explanation for the timeout, although the exact root cause was not confirmed.

## Project Files

- [Packet Tracer Simulation](./packet-tracer/Small-Office-Network.pkt)
- [Router Configuration](./configurations/router-config.md)
- [Switch Configuration](./configurations/switch-config.md)
- [IP Addressing Documentation](./documentation/ip-addressing.md)
- [Testing Report](./documentation/testing-report.md)
- [Project Screenshots](./screenshots)

## How to Run

1. Install Cisco Packet Tracer.
2. Download the repository.
3. Open Small-Office-Network.pkt.
4. Inspect router and switch configurations.
5. Verify DHCP address allocation.
6. Perform network connectivity tests.

## Skills Demonstrated

- Network topology design
- Cisco router and switch configuration
- IPv4 addressing
- DHCP configuration
- Network connectivity testing
- ARP verification
- Basic network diagnostics
- Technical documentation

## Future Improvements

- Department-based VLANs
- Inter-VLAN routing
- Access Control Lists
- DNS and web server configuration
- NAT and simulated internet connectivity

## Author

**Kavindu Mihiran**

ICT Undergraduate  
Uva Wellassa University of Sri Lanka

- [GitHub Profile](https://github.com/kavindumihiran2001)
- [LinkedIn Profile](https://www.linkedin.com/in/kavindu-mihiran-9589a2280)

December 2026
