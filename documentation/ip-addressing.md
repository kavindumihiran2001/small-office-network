# IP Addressing Documentation

## Network Information

| Parameter | Value |
|---|---|
| Network Address | 192.168.10.0/24 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.10.1 |
| Switch Management IP | 192.168.10.2 |
| Broadcast Address | 192.168.10.255 |
| IP Allocation Method | DHCP |

## Infrastructure Devices

| Device | Interface | IP Address |
|---|---|---|
| OFFICE-R1 | GigabitEthernet0/0 | 192.168.10.1 |
| OFFICE-SW1 | VLAN 1 | 192.168.10.2 |

## Observed DHCP Allocations

The DHCP binding table showed six automatically
allocated IPv4 addresses:

- 192.168.10.21
- 192.168.10.22
- 192.168.10.23
- 192.168.10.24
- 192.168.10.25
- 192.168.10.26

## Verified Client Configuration

| Device | IP Address | Default Gateway |
|---|---|---|
| HR-PC01 | 192.168.10.25 | 192.168.10.1 |

## Evidence

- [DHCP Bindings](../screenshots/03-dhcp-binding.png)
- [PC Configuration](../screenshots/05-pc-ip-configuration.png)

Note: DHCP addresses may change when leases
are renewed or the simulation is restarted.
