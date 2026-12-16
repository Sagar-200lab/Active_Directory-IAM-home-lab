
# Active Directory – Identity and Access Management (IAM) Home Lab

**Author:** Sagar Oli  
**Project Status:** In Progress  
**Domain:** Identity and Access Management | Cybersecurity

## 1. Project Overview

This project demonstrates the practical implementation of an Identity and Access Management (IAM) environment using Microsoft Active Directory Domain Services (AD DS), Windows Server 2022, and VMware Workstation Pro.

The objective of this project is to simulate an enterprise identity management environment and develop hands-on experience in centralized authentication, authorization, identity administration, access control, network configuration, and security policy management.

This is an ongoing cybersecurity home lab designed to bridge the gap between theoretical cybersecurity knowledge and real-world enterprise security implementations.

## 2. Project Objectives

- Build a virtual enterprise Active Directory environment.
- Configure and administer a Windows Server domain controller.
- Understand centralized identity and access management.
- Implement user and security group management.
- Implement Role-Based Access Control (RBAC).
- Configure NTFS and shared folder permissions.
- Understand DNS integration with Active Directory.
- Implement centralized security policies using Group Policy Objects (GPOs).
- Validate authentication and authorization mechanisms.
- Develop practical troubleshooting and security administration skills.

## 3. Technologies and Tools

| Technology | Purpose |
|---|---|
| VMware Workstation Pro | Virtualization platform |
| Windows Server 2022 | Server operating system |
| Active Directory Domain Services | Centralized identity management |
| DNS Server | Name resolution and domain service discovery |
| Active Directory Users and Computers | User, group, and OU administration |
| Group Policy Management | Centralized policy administration |
| NTFS | File and folder access control |
| TCP/IP | Network communication |
| Windows 11 Pro | Planned domain-joined client |

## 4. Lab Architecture

### Current Infrastructure

| Component | Configuration |
|---|---|
| Host Operating System | Windows 11 |
| Virtualization Platform | VMware Workstation Pro |
| Server Operating System | Windows Server 2022 |
| Domain Controller | DC01 |
| Active Directory Domain | cyberlab.test |
| NetBIOS Domain Name | CYBERLAB |
| Network Type | NAT |
| Virtual Network | VMnet8 |
| Network Subnet | 192.168.19.0/24 |
| Server IP Assignment | Static IPv4 |
| DNS Server | Domain Controller (DC01) |

### Network Architecture

```mermaid
flowchart TD
    A["Physical Host - Windows 11"]
    B["VMware Workstation Pro"]
    C["VMnet8 - NAT Network"]
    D["DC01 - Windows Server 2022"]
    E["Active Directory Domain Services"]
    F["DNS Server"]
    G["Users, Groups and OUs"]
    H["RBAC and NTFS Permissions"]
    I["Group Policy - In Progress"]
    J["Windows 11 Pro Client - Planned"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    E --> G
    E --> H
    E --> I
    C -.-> J
```

## 5. Technical Implementation

### 5.1 Virtualization Environment

- Installed and configured VMware Workstation Pro.
- Created a Windows Server 2022 virtual machine.
- Configured virtual CPU, memory, storage, and network resources.
- Installed VMware Tools.
- Configured NAT networking using VMnet8.

### 5.2 Network Configuration

- Identified the VMware NAT network subnet.
- Examined the DHCP address allocation range.
- Configured a static IPv4 address for the server.
- Configured the subnet mask and default gateway.
- Configured the domain controller to use its own DNS service.

A static IP address ensures that the domain controller maintains a consistent network address for authentication, directory services, and DNS resolution.

### 5.3 Active Directory Domain Services

- Installed the Active Directory Domain Services role.
- Promoted Windows Server 2022 to a domain controller.
- Created a new Active Directory forest and domain.
- Configured the cyberlab.test domain.
- Configured DNS integration.
- Enabled Global Catalog functionality.
- Configured Directory Services Restore Mode (DSRM).

### 5.4 Identity and User Management

- Created and managed Active Directory user accounts.
- Created Organizational Units (OUs).
- Created and configured security groups.
- Managed user-to-group memberships.
- Explored centralized identity administration using Active Directory Users and Computers.

### 5.5 Role-Based Access Control (RBAC)

Implemented group-based access control using Active Directory security groups.

Rather than assigning resource permissions individually to each user, permissions were assigned to security groups based on organizational roles.

This approach supports:

- Centralized access management.
- Simplified permission administration.
- Scalable identity management.
- The principle of least privilege.

### 5.6 NTFS and Shared Folder Permissions

- Created a departmental shared folder.
- Configured Active Directory security group permissions.
- Examined default NTFS permissions.
- Explored permission inheritance.
- Configured group-based resource access.
- Examined the differences between share permissions and NTFS permissions.

Client-side access validation is planned as part of the next implementation phase.

### 5.7 Group Policy Management

Status: In Progress

- Created Group Policy Objects (GPOs).
- Explored GPO linking and administration.
- Examined security filtering.
- Examined Read and Apply Group Policy permissions.
- Explored security group-based policy targeting.

Client-side policy enforcement and validation will be performed after configuring a domain-joined Windows client.

## 6. Project Progress

- [x] VMware Workstation Pro configuration
- [x] Windows Server 2022 installation
- [x] Virtual network configuration
- [x] Static IPv4 configuration
- [x] Active Directory Domain Services installation
- [x] Domain controller promotion
- [x] Active Directory domain creation
- [x] DNS server configuration
- [x] Organizational Unit creation
- [x] User account management
- [x] Security group management
- [x] Group-based access control configuration
- [x] NTFS permission configuration
- [ ] Group Policy implementation and validation
- [ ] Windows 11 Pro client deployment
- [ ] Active Directory domain joining
- [ ] Domain user authentication testing
- [ ] Resource access and authorization testing
- [ ] Security auditing and event log analysis
- [ ] PowerShell-based IAM automation

## 7. Cybersecurity Concepts

This project explores the following cybersecurity concepts:

- Identity and Access Management (IAM)
- Authentication and Authorization
- Role-Based Access Control (RBAC)
- Principle of Least Privilege (PoLP)
- Centralized Identity Administration
- Directory Services
- Access Control Lists (ACLs)
- Security Group Management
- Permission Inheritance
- Group Policy Management
- DNS and Network Security Fundamentals

## 8. Skills Developed

- Windows Server Administration
- Active Directory Administration
- Identity and Access Management
- Virtualization and Virtual Networking
- TCP/IP and DNS Configuration
- User and Security Group Administration
- File System Access Control
- Group Policy Administration
- Technical Troubleshooting
- Cybersecurity Documentation

## 9. Future Enhancements

- Deploy a Windows 11 Pro client virtual machine.
- Join the client to the Active Directory domain.
- Validate domain user authentication.
- Test authorized and unauthorized resource access.
- Implement and validate Group Policy restrictions.
- Explore Kerberos and LDAP authentication mechanisms.
- Configure account lockout and password policies.
- Analyze Windows security event logs.
- Automate identity administration using PowerShell.
- Explore privileged access management concepts.

## 10. Technical Documentation and Screenshots

Detailed implementation procedures, configuration screenshots, troubleshooting steps, technical explanations, and security validation results will be added progressively as the project develops.

## 11. Author

**Sagar Oli**

- Master of Science in Cybersecurity
- Indiana Institute of Technology, Fort Wayne, Indiana
- Bachelor of Science in Information Technology

Areas of Interest: Identity and Access Management, Cybersecurity Engineering, Network Security, Security Operations, and Enterprise Security.

## 12. Disclaimer

This project is conducted within a controlled virtual home lab environment for educational and professional development purposes.

No production systems or real organizational identities are involved.
