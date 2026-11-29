# Network Segmentation Strategy

## 1. Introduction

### 1.1 Purpose

This document defines the network segmentation strategy for Adriatic Tech Solutions d.o.o.

The objective is to divide the enterprise network into smaller logical network segments using Virtual Local Area Networks (VLANs).

Network segmentation improves security, reduces unnecessary broadcast traffic, simplifies network administration, and allows access control policies to be applied between different network segments.

### 1.2 Design Principles

The proposed network segmentation follows these principles:

- Separate departments according to their business functions.
- Isolate internal servers from employee workstations.
- Separate voice traffic from regular data traffic.
- Isolate printers and IoT devices from corporate workstations.
- Restrict network management access to authorized IT administrators.
- Prevent guest devices from accessing internal corporate resources.
- Use dedicated network segments for public-facing services.

Each VLAN represents a separate Layer 2 broadcast domain.

Communication between different VLANs requires Layer 3 routing and may be restricted using Access Control Lists (ACLs) or firewall policies.

## 2. Network Segmentation Overview

The network is divided into five main logical areas:

| Segment | Purpose |
|---|---|
| Corporate LAN | Employee workstations separated by department |
| Data Center / Servers | Centralized internal infrastructure services |
| DMZ | Public-facing services |
| Voice & IoT | IP phones, printers, scanners, and access control devices |
| Management & Guest | Network administration and isolated guest access |

These five areas represent broad security and functional categories. Each area may contain multiple VLANs.

Management and Guest are separate network segments with different access requirements.

## 3. Zagreb Headquarters – VLAN Design

The Zagreb headquarters hosts approximately 200 employees and the primary data center.

The following VLAN structure is proposed:

| VLAN ID | VLAN Name | Network | Subnet Mask | Gateway | Purpose |
|---:|---|---|---|---|---|
| 10 | ZG-RD | 10.10.10.0/25 | 255.255.255.128 | 10.10.10.1 | Research & Development |
| 20 | ZG-SUPPORT | 10.10.20.0/26 | 255.255.255.192 | 10.10.20.1 | Customer Support & Operations |
| 30 | ZG-SALES | 10.10.30.0/26 | 255.255.255.192 | 10.10.30.1 | Sales & Marketing |
| 40 | ZG-FINANCE-HR | 10.10.40.0/27 | 255.255.255.224 | 10.10.40.1 | Finance, Legal & HR |
| 50 | ZG-IT-MGMT | 10.10.50.0/27 | 255.255.255.224 | 10.10.50.1 | IT Administration & Management |
| 100 | ZG-SERVERS | 10.10.100.0/26 | 255.255.255.192 | 10.10.100.1 | Internal Data Center |
| 150 | ZG-DMZ | 10.10.150.0/28 | 255.255.255.240 | 10.10.150.1 | Public-facing services |
| 200 | ZG-VOICE | 10.10.200.0/24 | 255.255.255.0 | 10.10.200.1 | IP telephony |
| 210 | ZG-IOT | 10.10.210.0/26 | 255.255.255.192 | 10.10.210.1 | Printers, scanners, and IoT |
| 99 | ZG-MANAGEMENT | 10.10.99.0/26 | 255.255.255.192 | 10.10.99.1 | Network device management |
| 250 | ZG-GUEST | 10.10.250.0/24 | 255.255.255.0 | 10.10.250.1 | Guest wireless access |

### 3.1 Corporate LAN

Corporate LAN VLANs separate employees according to their departments.

This separation allows the network administrator to apply different access policies to each department.

For example:
- R&D users may require access to development servers and Git services.
- Customer Support users may require access to customer support applications.
- Finance users may require access to financial systems.
- Sales users may require access to business applications.

Access between departmental VLANs should be restricted unless business requirements justify communication.

### 3.2 Data Center VLAN

VLAN 100 contains centralized internal infrastructure services.

Planned systems include:
- Active Directory.
- DNS and DHCP.
- Git Server.
- Database Servers.
- Application Servers.

Access to these systems must be controlled according to user roles and service requirements.

### 3.3 DMZ VLAN

VLAN 150 is reserved for public-facing infrastructure.

Planned systems include:
- Public web services.
- Reverse proxy.
- Mail gateway.
- VPN-related infrastructure, depending on the final firewall architecture.

The DMZ must be separated from internal server and corporate networks.

### 3.4 Voice VLAN

VLAN 200 is dedicated to IP phones.

Separating voice traffic from regular data traffic simplifies administration and allows voice-specific traffic policies to be applied.

### 3.5 IoT VLAN

VLAN 210 contains printers, scanners, and other network-connected infrastructure devices.

These devices should not have unrestricted access to employee workstations or internal servers.

### 3.6 Management VLAN

VLAN 99 is dedicated to network infrastructure management.

It is intended for authorized administrative access to devices such as:
- Routers.
- Switches.
- Wireless infrastructure.
- Other network management interfaces.

Access should be restricted to authorized IT administrators.

### 3.7 Guest VLAN

VLAN 250 provides Internet access for visitors and guest wireless clients.

Guest devices must be isolated from:
- Corporate LAN.
- Internal servers.
- Network management interfaces.
- Other restricted internal resources.

## 4. Split Branch – VLAN Design

The Split branch employs approximately 50 people and connects to centralized services in Zagreb.

The following VLAN structure is proposed:

| VLAN ID | VLAN Name | Network | Subnet Mask | Gateway | Purpose |
|---:|---|---|---|---|---|
| 30 | ST-SALES | 10.20.30.0/27 | 255.255.255.224 | 10.20.30.1 | Regional Sales & Marketing |
| 20 | ST-SUPPORT | 10.20.20.0/27 | 255.255.255.224 | 10.20.20.1 | Technical Support Tier 1 |
| 50 | ST-ADMIN-IT | 10.20.50.0/28 | 255.255.255.240 | 10.20.50.1 | Administration & Local IT |
| 100 | ST-LOCAL-SERVICES | 10.20.100.0/28 | 255.255.255.240 | 10.20.100.1 | Local infrastructure services |
| 200 | ST-VOICE | 10.20.200.0/26 | 255.255.255.192 | 10.20.200.1 | IP telephony |
| 210 | ST-IOT | 10.20.210.0/27 | 255.255.255.224 | 10.20.210.1 | Printers and access control |
| 99 | ST-MANAGEMENT | 10.20.99.0/27 | 255.255.255.224 | 10.20.99.1 | Network device management |
| 250 | ST-GUEST | 10.20.250.0/26 | 255.255.255.192 | 10.20.250.1 | Guest wireless access |

### 4.1 Corporate LAN

The Split branch uses separate VLANs for Sales & Marketing, Technical Support, and Administration & Local IT.

These VLANs provide logical separation between departments and allow access policies to be applied according to business responsibilities.

### 4.2 Local Services VLAN

VLAN 100 contains selected local infrastructure services.

Planned systems include:
- Read-Only Domain Controller (RODC).
- Local file services.
- Local print services.

The subnet was increased to /28 to provide sufficient usable addresses for infrastructure devices and the default gateway.

### 4.3 Voice VLAN

VLAN 200 is dedicated to IP phones at the Split branch.

Voice traffic is separated from employee workstation traffic.

### 4.4 IoT VLAN

VLAN 210 contains local printers, scanners, and access control devices.

A /27 subnet is allocated to provide additional capacity beyond the initial estimated device count.

### 4.5 Management VLAN

VLAN 99 is reserved for network device management.

Administrative access should be limited to authorized IT systems and personnel.

A /27 subnet provides additional capacity for infrastructure management interfaces.

### 4.6 Guest VLAN

VLAN 250 provides guest wireless connectivity.

Guest users must have Internet access without access to internal company resources.

The proposed /26 subnet supports the estimated initial requirement of approximately 60 guest devices, with limited additional capacity.

## 5. VLAN ID Reuse Between Locations

Some VLAN IDs are reused in Zagreb and Split.

For example:
- VLAN 20 represents Support in both locations.
- VLAN 100 represents server-related infrastructure in both locations.
- VLAN 200 represents Voice in both locations.

This is acceptable because each location operates within a separate Layer 2 network.

The same VLAN ID does not automatically create one shared VLAN across both sites.

Communication between locations is handled through Layer 3 routing over the Site-to-Site VPN.

## 6. Inter-VLAN Communication and Access Control

Traffic between VLANs must be controlled according to business and security requirements.

The following policies represent the initial design intentions:

| Source | Destination | Policy | Reason |
|---|---|---|---|
| Corporate LAN | Required internal servers | Allow selected services | Business operations |
| Corporate LAN | Other departments | Restrict by default | Department isolation |
| IT Administration | Network Management | Allow | Infrastructure administration |
| Non-IT users | Network Management | Deny | Protect network devices |
| Guest | Internet | Allow | Guest connectivity |
| Guest | Internal networks | Deny | Internal network protection |
| IoT | Required internal services | Allow selected services | Device functionality |
| IoT | Corporate workstations | Deny by default | Device isolation |
| Internet | DMZ | Allow selected services | Public service access |
| Internet | Internal corporate LAN | Deny unsolicited access | Internal network protection |
| Split | Authorized Zagreb servers | Allow selected services | Centralized infrastructure |

These policies are high-level design requirements. Exact protocols, ports, source addresses, and destination addresses will be defined during the ACL and firewall configuration phase.

## 7. IP Address Capacity Considerations

Subnet sizes are selected according to the estimated number of devices in each network segment.

The design must account for:
- Employee workstations.
- IP phones.
- Printers and other network devices.
- Default gateway addresses.
- Infrastructure systems.
- Potential future growth.

The following subnet adjustments have been made to improve address capacity:

| Location | VLAN | Original Subnet | Proposed Subnet | Reason |
|---|---:|---|---|---|
| Split | 100 | /29 | /28 | More capacity for local services |
| Split | 210 | /28 | /27 | Additional capacity for IoT devices |
| Split | 99 | /28 | /27 | Additional capacity for management interfaces |

The final addressing plan will be validated separately in the IP Addressing Plan document.

## 8. Security Benefits of the Proposed Design

The proposed segmentation provides several security and operational benefits:

- Reduces unnecessary Layer 2 broadcast traffic.
- Limits direct communication between departments.
- Separates critical infrastructure from user devices.
- Protects management interfaces.
- Isolates guest wireless clients.
- Separates voice and IoT devices from corporate workstations.
- Creates clear boundaries for applying ACLs and firewall policies.
- Simplifies troubleshooting and network administration.

## 9. Design Limitations and Future Improvements

The current design represents an initial segmentation strategy.

Potential improvements for future design iterations include:

- Separating Finance from Legal and HR.
- Separating IT Administration from Management.
- Introducing dedicated wireless corporate VLANs.
- Implementing 802.1X network access control.
- Introducing centralized AAA authentication.
- Applying more granular firewall policies.
- Reviewing subnet capacity for future employee growth.

These improvements may be introduced if justified by the project scope and implementation capabilities.

## 10. Summary

The proposed segmentation strategy divides the enterprise network into logical security and functional areas.

Zagreb and Split use separate IP address ranges and independent Layer 2 networks while maintaining consistent VLAN naming and numbering conventions.

This design provides the foundation for the next project phase: validating the IPv4 addressing plan and creating the logical network topology.
