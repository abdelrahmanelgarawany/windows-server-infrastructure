# Windows Server & Active Directory Infrastructure Lab

## Project Overview

A hands-on enterprise-style IT infrastructure lab designed and implemented using Windows Server 2019 and VMware Workstation.

The project focuses on centralized identity management, network services, virtualization, system administration, and troubleshooting.

## Technologies Used

- Windows Server 2019
- Windows Server Core
- Active Directory Domain Services (AD DS)
- Domain Name System (DNS)
- Dynamic Host Configuration Protocol (DHCP)
- Group Policy Objects (GPO)
- VMware Workstation
- Microsoft Hyper-V
- PowerShell

## Infrastructure Architecture

```mermaid
graph TD
    A[VMware Workstation] --> B[PDC19 - Domain Controller]
    A --> C[Windows Server Core]
    A --> D[Administration Client]
    B --> E[Active Directory]
    B --> F[DNS]
    B --> G[DHCP]
    B --> H[Group Policy]
    B --> C
    B --> D
    B --> I[Hyper-V]
    I --> J[Nested Virtual Machine]
```

## Lab Environment

| Machine | Role |
|---|---|
| PDC19 | Domain Controller, DNS, DHCP |
| CORE | Windows Server Core |
| ADMIN | Administration Client |

## Implementation

### 1. Active Directory

- Installed and configured AD DS.
- Created an Active Directory domain.
- Managed organizational units, users, and groups.
- Joined machines to the domain.

### 2. DNS and DHCP

- Configured DNS services.
- Configured DHCP scopes and reservations.
- Verified domain name resolution and connectivity.

### 3. Group Policy

- Created and managed Group Policy Objects.
- Applied centralized policies to domain resources.

### 4. File and Storage Management

- Configured shared folders.
- Managed NTFS and share permissions.
- Practiced disk and storage administration.

### 5. Virtualization

- Managed virtual machines using VMware Workstation.
- Configured nested Hyper-V virtualization.
- Created virtual switches and virtual machines.

### 6. Administration and Troubleshooting

- Administered Windows Server Core.
- Used PowerShell for administrative tasks.
- Troubleshot network connectivity and DNS resolution.
- Verified domain controller availability.

## Key Learning Outcomes

- Windows Server Administration
- Centralized Identity Management
- Network Services Administration
- Virtualization
- Access Control and Permissions
- Infrastructure Troubleshooting

## Screenshots

Lab screenshots and configuration evidence will be added.

## Project Type

Personal Home Lab — IT Infrastructure and System Administration.

## Author

Abdelrahman Essam
