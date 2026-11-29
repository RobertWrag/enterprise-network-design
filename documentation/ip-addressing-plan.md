# IP Addressing Plan

## 1. Introduction

### 1.1 Purpose

This document defines the IPv4 addressing scheme for the enterprise network of Adriatic Tech Solutions d.o.o.

It specifies the network addresses, subnet masks, usable host ranges, broadcast addresses, default gateways, and address capacity for each VLAN and WAN connection.

The addressing plan is designed to provide logical separation between locations, departments, infrastructure services, and network security zones.

### 1.2 Addressing Design Principles

The following principles are used:

- Private IPv4 addressing based on RFC 1918.
- Separate address ranges for Zagreb and Split.
- Dedicated subnets for individual VLANs.
- Consistent default gateway addressing.
- Dedicated address ranges for WAN and VPN connectivity.
- Sufficient address capacity for existing devices and reasonable future growth.
- No overlapping subnets.

## 2. Private IPv4 Address Allocation

The company uses the private IPv4 address space 10.0.0.0/8.

The following ranges are reserved:

| Network Area | Reserved Address Range | Purpose |
|---|---|---|
| Zagreb | 10.10.0.0/16 | Headquarters LAN and infrastructure |
| Split | 10.20.0.0/16 | Branch LAN and infrastructure |
| WAN and VPN | 10.255.0.0/16 | Inter-site links and remote connectivity |

Each location uses an independent addressing range to simplify routing and prevent overlapping networks.

## 3. Subnetting Reference

IPv4 subnetting divides a larger network into smaller networks.

The number of usable host addresses depends on the subnet prefix.

| CIDR | Subnet Mask | Total Addresses | Usable Host Addresses |
|---|---|---:|---:|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /30 | 255.255.255.252 | 4 | 2 |

For conventional IPv4 subnets, the network address and broadcast address cannot be assigned to hosts.

The default gateway also consumes one usable host address.

## 4. Zagreb Headquarters – IPv4 Addressing

The Zagreb headquarters requires separate subnets for departmental networks, internal infrastructure, public-facing services, voice, IoT, management, and guest access.

### 4.1 Zagreb VLAN Addressing Table

| VLAN | Network | CIDR | Subnet Mask | Gateway |
|---:|---|---|---|---|
| 10 | 10.10.10.0 | /25 | 255.255.255.128 | 10.10.10.1 |
| 20 | 10.10.20.0 | /26 | 255.255.255.192 | 10.10.20.1 |
| 30 | 10.10.30.0 | /26 | 255.255.255.192 | 10.10.30.1 |
| 40 | 10.10.40.0 | /27 | 255.255.255.224 | 10.10.40.1 |
| 50 | 10.10.50.0 | /27 | 255.255.255.224 | 10.10.50.1 |
| 100 | 10.10.100.0 | /26 | 255.255.255.192 | 10.10.100.1 |
| 150 | 10.10.150.0 | /27 | 255.255.255.224 | 10.10.150.1 |
| 200 | 10.10.200.0 | /24 | 255.255.255.0 | 10.10.200.1 |
| 210 | 10.10.210.0 | /26 | 255.255.255.192 | 10.10.210.1 |
| 99 | 10.10.99.0 | /26 | 255.255.255.192 | 10.10.99.1 |
| 250 | 10.10.250.0 | /24 | 255.255.255.0 | 10.10.250.1 |

### 4.2 Detailed Zagreb Subnet Allocation

| VLAN | First Usable IP | Last Usable IP | Broadcast | Usable Hosts |
|---:|---|---|---|---:|
| 10 | 10.10.10.1 | 10.10.10.126 | 10.10.10.127 | 126 |
| 20 | 10.10.20.1 | 10.10.20.62 | 10.10.20.63 | 62 |
| 30 | 10.10.30.1 | 10.10.30.62 | 10.10.30.63 | 62 |
| 40 | 10.10.40.1 | 10.10.40.30 | 10.10.40.31 | 30 |
| 50 | 10.10.50.1 | 10.10.50.30 | 10.10.50.31 | 30 |
| 100 | 10.10.100.1 | 10.10.100.62 | 10.10.100.63 | 62 |
| 150 | 10.10.150.1 | 10.10.150.30 | 10.10.150.31 | 30 |
| 200 | 10.10.200.1 | 10.10.200.254 | 10.10.200.255 | 254 |
| 210 | 10.10.210.1 | 10.10.210.62 | 10.10.210.63 | 62 |
| 99 | 10.10.99.1 | 10.10.99.62 | 10.10.99.63 | 62 |
| 250 | 10.10.250.1 | 10.10.250.254 | 10.10.250.255 | 254 |

The first usable address in each subnet is reserved for the default gateway.

### 4.3 Zagreb Subnet Capacity

The selected subnets provide the following capacity:

| VLAN | Estimated Devices | Usable Hosts | Remaining After Gateway and Estimate |
|---:|---:|---:|---:|
| 10 | 90 | 126 | 35 |
| 20 | 45 | 62 | 16 |
| 30 | 30 | 62 | 31 |
| 40 | 20 | 30 | 9 |
| 50 | 15 | 30 | 14 |
| 100 | 30 | 62 | 31 |
| 150 | 14 | 30 | 15 |
| 200 | 200 | 254 | 53 |
| 210 | 30 | 62 | 31 |
| 99 | 30 | 62 | 31 |
| 250 | 200 | 254 | 53 |

The DMZ subnet was increased from /28 to /27 to accommodate the estimated number of public-facing systems, the default gateway, and additional capacity.

## 5. Split Branch – IPv4 Addressing

The Split branch uses the 10.20.0.0/16 address range.

Its subnets are allocated independently from the Zagreb headquarters.

### 5.1 Split VLAN Addressing Table

| VLAN | Network | CIDR | Subnet Mask | Gateway |
|---:|---|---|---|---|
| 20 | 10.20.20.0 | /27 | 255.255.255.224 | 10.20.20.1 |
| 30 | 10.20.30.0 | /27 | 255.255.255.224 | 10.20.30.1 |
| 50 | 10.20.50.0 | /28 | 255.255.255.240 | 10.20.50.1 |
| 100 | 10.20.100.0 | /28 | 255.255.255.240 | 10.20.100.1 |
| 200 | 10.20.200.0 | /26 | 255.255.255.192 | 10.20.200.1 |
| 210 | 10.20.210.0 | /27 | 255.255.255.224 | 10.20.210.1 |
| 99 | 10.20.99.0 | /27 | 255.255.255.224 | 10.20.99.1 |
| 250 | 10.20.250.0 | /25 | 255.255.255.128 | 10.20.250.1 |

### 5.2 Detailed Split Subnet Allocation

| VLAN | First Usable IP | Last Usable IP | Broadcast | Usable Hosts |
|---:|---|---|---|---:|
| 20 | 10.20.20.1 | 10.20.20.30 | 10.20.20.31 | 30 |
| 30 | 10.20.30.1 | 10.20.30.30 | 10.20.30.31 | 30 |
| 50 | 10.20.50.1 | 10.20.50.14 | 10.20.50.15 | 14 |
| 100 | 10.20.100.1 | 10.20.100.14 | 10.20.100.15 | 14 |
| 200 | 10.20.200.1 | 10.20.200.62 | 10.20.200.63 | 62 |
| 210 | 10.20.210.1 | 10.20.210.30 | 10.20.210.31 | 30 |
| 99 | 10.20.99.1 | 10.20.99.30 | 10.20.99.31 | 30 |
| 250 | 10.20.250.1 | 10.20.250.126 | 10.20.250.127 | 126 |

### 5.3 Split Subnet Capacity

| VLAN | Estimated Devices | Usable Hosts | Remaining After Gateway and Estimate |
|---:|---:|---:|---:|
| 20 | 20 | 30 | 9 |
| 30 | 20 | 30 | 9 |
| 50 | 10 | 14 | 3 |
| 100 | 6 | 14 | 7 |
| 200 | 50 | 62 | 11 |
| 210 | 14 | 30 | 15 |
| 99 | 14 | 30 | 15 |
| 250 | 60 | 126 | 65 |

The Guest VLAN was increased from /26 to /25 to provide additional capacity for wireless clients and future growth.

## 6. WAN and VPN Addressing

The WAN and VPN infrastructure uses the dedicated 10.255.0.0/16 address range.

### 6.1 Site-to-Site VPN

The proposed point-to-point addressing for the Zagreb–Split connection is:

| Parameter | Value |
|---|---|
| Network | 10.255.1.0/30 |
| Subnet Mask | 255.255.255.252 |
| Zagreb Endpoint | 10.255.1.1 |
| Split Endpoint | 10.255.1.2 |
| Broadcast | 10.255.1.3 |

This /30 network provides two usable IPv4 addresses for a point-to-point connection.

The actual tunnel addressing and VPN implementation will depend on the selected network devices and simulation capabilities.

### 6.2 Zagreb Core Switch – Edge Firewall

| Parameter | Value |
|---|---|
| Network | 10.255.10.0/30 |
| Subnet Mask | 255.255.255.252 |
| Core Switch | 10.255.10.1 |
| Edge Firewall | 10.255.10.2 |
| Broadcast | 10.255.10.3 |

### 6.3 Split Edge Router – Core Switch

| Parameter | Value |
|---|---|
| Network | 10.255.20.0/30 |
| Subnet Mask | 255.255.255.252 |
| Edge Router | 10.255.20.1 |
| Core Switch | 10.255.20.2 |
| Broadcast | 10.255.20.3 |

### 6.4 Remote Access VPN Pool

Remote employees will receive IP addresses from a dedicated VPN address pool.

| Parameter | Value |
|---|---|
| Network | 10.255.100.0/24 |
| Subnet Mask | 255.255.255.0 |
| First Address | 10.255.100.1 |
| Last Address | 10.255.100.254 |
| Available Addresses | 254 |

The address pool is reserved for remote VPN clients and is not assigned to a regular office VLAN.

Actual address allocation, authentication, and access policies will depend on the VPN implementation.

## 7. Default Gateway Strategy

The first usable IP address in each VLAN subnet is reserved for its default gateway.

For example:

- VLAN 10: 10.10.10.1
- VLAN 20: 10.10.20.1
- VLAN 100: 10.10.100.1
- VLAN 250: 10.10.250.1

The default gateway provides Layer 3 connectivity between the local VLAN and other networks.

The final network architecture will determine whether these gateway addresses are configured on a Layer 3 switch, router, or another routing device.

## 8. Address Assignment Strategy

The proposed address assignment approach is:

### 8.1 Dynamic Address Assignment

DHCP will be used for regular employee workstations and devices where dynamic addressing is appropriate.

DHCP scopes will be created according to the corresponding VLAN subnets.

### 8.2 Static Address Assignment

Static IP addressing or DHCP reservations will be used for infrastructure components requiring predictable addresses.

Examples include:
- Network devices.
- Servers.
- Printers.
- Infrastructure management interfaces.
- Selected IoT devices.

### 8.3 Address Reservation

The default gateway address is reserved as the first usable address in each subnet.

Additional infrastructure reservations will be defined during the implementation phase.

## 9. Addressing Validation

The addressing plan must satisfy the following conditions:

- No overlapping IPv4 subnets.
- Correct subnet masks and CIDR prefixes.
- Correct network and broadcast addresses.
- Sufficient usable host addresses.
- Valid default gateway addresses.
- Separate address ranges for Zagreb and Split.
- Dedicated WAN and VPN address ranges.

The subnet calculations will be validated before implementation in Cisco Packet Tracer.

## 10. Design Considerations

The current addressing plan is based on estimated device counts.

Actual device requirements may differ from employee counts because each employee may use multiple devices.

The plan therefore includes additional capacity where appropriate.

Subnet sizes may be adjusted if future requirements introduce additional users, devices, or infrastructure services.

## 11. Summary

The IPv4 addressing plan provides a structured addressing scheme for the Zagreb headquarters, Split branch, and WAN/VPN infrastructure.

Each VLAN has a dedicated subnet, default gateway, and usable address range.

The design provides the foundation for routing configuration, VLAN implementation, and network connectivity testing in Cisco Packet Tracer.
