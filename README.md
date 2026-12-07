# Small Office Network Design & Implementation

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-049FD9)
![Networking](https://img.shields.io/badge/Networking-LAN-blue)
![DHCP](https://img.shields.io/badge/DHCP-Configured-green)

## Project Overview

This project demonstrates the design,
configuration, and testing of a small
office network using Cisco Packet Tracer.

The network connects six computers across
three departments: HR, Finance, and IT.

All departments operate within a single
IPv4 local area network.

## Network Topology

![Network Topology](screenshots/01-network-topology.png)

## Project Objectives

- Design a small office LAN.
- Configure Cisco routers and switches.
- Implement automatic IPv4 addressing.
- Verify DHCP address allocation.
- Perform network connectivity tests.
- Practice basic network troubleshooting.
- Document network configurations.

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
| Network | 192.168.10.0/24 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.10.1 |
| Management IP | 192.168.10.2 |
| IP Allocation | DHCP |

## Testing Results

- Six DHCP allocations observed.
- Successful gateway connectivity test.
- Successful switch connectivity retest.
- Successful selected PC connectivity tests.
- Dynamic ARP entries verified.

![Ping Test](screenshots/07-arp-and-ping-retest.png)

## Project Files

- [Packet Tracer Simulation](packet-tracer/Small-Office-Network.pkt)
- [Router Configuration](configurations/router-config.txt)
- [Switch Configuration](configurations/switch-config.txt)
- [IP Addressing Documentation](documentation/ip-addressing.md)
- [Testing Report](documentation/testing-report.md)
- [Troubleshooting Report](documentation/troubleshooting-report.md)

## How to Run

1. Install Cisco Packet Tracer.
2. Download or clone this repository.
3. Open the Small-Office-Network.pkt file.
4. Inspect router and switch configurations.
5. Verify DHCP allocation on client PCs.
6. Perform connectivity tests using ping.

## Skills Demonstrated

- Network topology design
- Cisco device configuration
- IPv4 network configuration
- DHCP configuration
- Connectivity testing
- ARP verification
- Basic network troubleshooting
- Technical documentation

## Future Improvements

- Department-based VLANs
- Inter-VLAN routing
- Access Control Lists
- DNS and web server configuration
- NAT and simulated internet connectivity

