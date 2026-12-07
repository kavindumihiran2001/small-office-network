# Network Testing Report

## Project

Small Office Network Design and Implementation

## Test Environment

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switch
- Six end-user computers

## Test Results

| ID | Test | Sent | Received | Loss | Status |
|---|---|---:|---:|---:|---|
| T01 | Gateway connectivity | 4 | 4 | 0% | PASS |
| T02 | Initial switch connectivity | 4 | 3 | 25% | RETEST |
| T03 | Switch connectivity retest | 4 | 4 | 0% | PASS |
| T04 | Ping to 192.168.10.21 | 4 | 4 | 0% | PASS |
| T05 | Ping to 192.168.10.22 | 4 | 4 | 0% | PASS |

## DHCP Verification

Six automatic IPv4 allocations were observed
in the router DHCP binding table.

HR-PC01 received a valid IPv4 address,
subnet mask, default gateway and DHCP server
configuration.

## ARP Verification

The ARP table contained dynamic entries for:

- Router: 192.168.10.1
- Switch: 192.168.10.2

## Observations

The initial switch ping test experienced one
request timeout.

A subsequent ping test returned four successful
replies with zero packet loss.

ARP resolution was a possible explanation
for the initial timeout.

## Conclusion

The observed DHCP, gateway, switch management
and selected endpoint connectivity tests
were successful after retesting.

Further endpoint mapping is required to verify
all department-to-department connections.

## Evidence

![Initial Ping Test](../screenshots/06-initial-ping-test.png)

![ARP and Retest](../screenshots/07-arp-and-ping-retest.png)

![PC Connectivity](../screenshots/08-pc-connectivity.png)