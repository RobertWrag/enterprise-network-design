# Network Requirements

## 1. Introduction

### 1.1 Purpose

This document defines the functional, technical, and security requirements for the enterprise network infrastructure of Adriatic Tech Solutions d.o.o.

It translates the company's business needs into technical requirements that will guide the network design, implementation, and testing phases.

### 1.2 Network Environment

The proposed network infrastructure consists of two interconnected locations:

| Location | Employees | Role |
|---|---:|---|
| Zagreb | 200 | Headquarters and primary data center |
| Split | 50 | Regional branch office |
| **Total** | **250** | |

The network must support office-based employees, hybrid workers, remote users, internal infrastructure services, and external connectivity.

## 2. Functional Requirements

Functional requirements describe what the network infrastructure must provide.

### FR-01: Inter-Site Connectivity

The Zagreb headquarters and Split branch must communicate through a secure Site-to-Site VPN connection.

The connection must allow authorized users and systems in Split to access centralized services hosted in Zagreb.

### FR-02: Departmental Network Segmentation

Employees must be separated into logical network segments based on their departments and responsibilities.

VLANs must be used to separate departmental traffic and improve network security and manageability.

The design must support the following departments:

**Zagreb:**
- Research & Development
- Customer Support & Operations
- Sales & Marketing
- Finance, Legal & HR
- IT Administration & Security
- Management

**Split:**
- Regional Sales & Marketing
- Technical Support – Tier 1
- Administration & Local IT

### FR-03: Centralized Infrastructure Services

The Zagreb data center must provide centralized infrastructure services, including:

- Active Directory (AD)
- Domain Name System (DNS)
- Dynamic Host Configuration Protocol (DHCP)
- Git Server
- Database Servers
- Application Servers

Authorized users from both locations must be able to access the services required for their roles.

### FR-04: Local Branch Services

The Split branch must maintain selected local infrastructure services to support branch operations.

These services include:
- Read-Only Domain Controller (RODC)
- Local file services
- Local print services

### FR-05: Internet Connectivity

Both locations must have Internet connectivity.

Corporate users must be able to access external resources while network security policies control traffic between internal networks and the Internet.

### FR-06: Remote Access

Remote employees must be able to connect to the corporate network through Remote Access VPN.

Remote access must provide access only to authorized internal resources.

Remote Access VPN must be treated as a separate service from the Site-to-Site VPN connection.

### FR-07: Voice Communication

The network must support IP telephony at both locations.

Voice traffic must be separated from regular corporate data traffic using dedicated Voice VLANs.

### FR-08: Guest Wireless Access

Both locations must provide wireless Internet access for visitors and guests.

Guest devices must be isolated from internal corporate networks and must not be able to access internal servers or management interfaces.

### FR-09: Public-Facing Services

Public-facing services must be placed in a dedicated Demilitarized Zone (DMZ).

The DMZ must be separated from internal corporate and server networks.

### FR-10: Network Administration

Network devices and infrastructure management interfaces must be accessible only to authorized IT administrators.

Management access must use dedicated management network segments and secure administrative protocols where supported.

## 3. Network Security Requirements

Security requirements define how communication between network segments must be controlled.

### SR-01: Access Control

Communication between VLANs must be controlled using Access Control Lists (ACLs) and firewall policies where applicable.

Only traffic required for business operations should be permitted.

### SR-02: Least Privilege

Users and devices must receive only the network access necessary to perform their assigned responsibilities.

### SR-03: Guest Network Isolation

Guest wireless clients must not have access to:
- Corporate workstations
- Internal servers
- Network management interfaces
- Other restricted internal resources

### SR-04: Server Network Protection

Access to the data center network must be restricted according to the purpose of each server and the role of the requesting user or device.

### SR-05: DMZ Isolation

Traffic between the Internet, DMZ, and internal networks must be controlled.

Public-facing services must not have unrestricted access to internal corporate resources.

### SR-06: Infrastructure Management Protection

Administrative access to routers, switches, and other network devices must be restricted to authorized management systems and administrators.

### SR-07: Voice and IoT Separation

Voice and IoT devices must be separated from regular employee workstations.

Access between these segments must be restricted according to operational requirements.

## 4. IP Addressing Requirements

### 4.1 Private Addressing

The network must use private IPv4 addressing.

The proposed addressing structure is:

| Network Area | Address Range |
|---|---|
| Zagreb | 10.10.0.0/16 |
| Split | 10.20.0.0/16 |
| WAN and VPN links | 10.255.0.0/16 |

### 4.2 Subnetting

Each VLAN must have an appropriately sized subnet based on:
- Expected number of connected devices
- Default gateway requirements
- Infrastructure devices
- Potential future growth

Subnet sizes must provide sufficient usable IP addresses without unnecessary address waste.

### 4.3 Address Separation

Zagreb and Split must use separate IP address ranges to avoid overlapping subnets.

WAN links and VPN addressing must use dedicated address ranges.

## 5. Network Performance and Scalability

### NFR-01: Capacity

The network must support approximately 250 employees across both locations.

Capacity planning must also account for additional devices, including:
- Workstations and laptops
- IP phones
- Printers and scanners
- Wireless clients
- Network infrastructure devices
- Servers

### NFR-02: Scalability

The network design must allow additional employees, devices, and services to be introduced without requiring a complete redesign.

### NFR-03: Network Availability

The network must provide reliable connectivity between both locations and access to essential internal services.

Potential availability improvements may be considered during later design stages.

### NFR-04: Manageability

The network must use consistent VLAN naming, IP addressing conventions, and device configuration practices.

Network documentation must be maintained throughout the project.

### NFR-05: Performance

Traffic should be logically separated to reduce unnecessary broadcast traffic and improve network management.

Voice traffic must be handled separately from regular data traffic.

## 6. Implementation Requirements

The proposed network will be implemented and documented using the following tools:

| Tool | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation and device configuration |
| diagrams.net | Network topology diagrams |
| Git | Version control |
| GitHub | Project documentation and portfolio hosting |

The implementation phase must include:
- Device selection and topology construction.
- VLAN creation and assignment.
- IP addressing configuration.
- Inter-VLAN routing.
- Routing between locations.
- Infrastructure service configuration where supported.
- ACL and access-control configuration.
- Connectivity testing.

Any feature that cannot be fully implemented in Packet Tracer must be documented as a simulation limitation.

## 7. Testing and Validation Requirements

The final network implementation must be tested against the requirements defined in this document.

| Test ID | Requirement | Expected Result |
|---|---|---|
| TEST-01 | Inter-VLAN routing | Authorized VLANs can communicate according to access policies |
| TEST-02 | Department isolation | Restricted communication between departments is blocked |
| TEST-03 | Inter-site connectivity | Authorized devices in Split can reach permitted resources in Zagreb |
| TEST-04 | DHCP | Clients receive valid IP configuration |
| TEST-05 | DNS | Clients can resolve configured internal hostnames |
| TEST-06 | Server access | Authorized clients can reach required internal services |
| TEST-07 | Guest isolation | Guest clients cannot access internal corporate resources |
| TEST-08 | Management access | Only authorized management systems can access network devices |
| TEST-09 | Voice segmentation | Voice devices are assigned to the appropriate Voice VLAN |
| TEST-10 | DMZ isolation | Public-facing systems are separated from internal networks |

Test results, configuration evidence, and relevant screenshots will be documented in the testing directory.

## 8. Project Constraints and Assumptions

The following constraints apply to the project:

- The company and its infrastructure are fictional.
- The network is designed for educational and portfolio purposes.
- Cisco Packet Tracer is the primary simulation environment.
- Some enterprise technologies may have limited simulation support.
- Actual production hardware, ISP connectivity, and external VPN services are outside the scope of the simulation.
- Final device selection and network capabilities will be documented during implementation.

## 9. Acceptance Criteria

The network design will be considered complete when:

1. Both locations are represented in the final network topology.
2. All required network segments and VLANs are documented.
3. The IPv4 addressing plan is complete and validated.
4. Routing between authorized network segments is functional.
5. Inter-site connectivity is demonstrated within the simulation's capabilities.
6. Basic network access restrictions are implemented and tested.
7. Infrastructure services are configured where supported.
8. Testing results are documented.
9. The final project documentation accurately reflects the implemented design.

## 10. Summary

This document establishes the functional, technical, and security requirements for the proposed enterprise network.

These requirements will serve as the foundation for network segmentation, IP addressing, topology design, device configuration, and validation.

The next project phase will focus on defining the network segmentation strategy and assigning VLANs to the required network areas.
