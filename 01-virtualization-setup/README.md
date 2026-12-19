
# Phase 01 — Virtualization and Windows Server Configuration

**Author:** Sagar Oli  
**Project:** Active Directory – IAM Home Lab  
**Implementation Status:** Completed  
**Documentation Status:** Hardware verification and evidence collection in progress

---

## 1. Objective

The objective of this phase was to establish a controlled,
logically separated virtual infrastructure for implementing
an enterprise-style Identity and Access Management (IAM)
environment using VMware Workstation Pro and Windows
Server 2022.

This environment provides the foundation for:

- Active Directory Domain Services (AD DS).
- Centralized authentication and authorization.
- DNS services.
- Identity and access management.
- Role-Based Access Control (RBAC).
- Group Policy administration.
- Security configuration and testing.

## 2. Physical Host Environment

| Component | Specification |
|---|---|
| Host Operating System | Windows 11 |
| Processor | Intel Core i7, 13th Generation |
| Physical Memory | 16 GB RAM |
| Virtualization Platform | VMware Workstation Pro |

## 3. Virtual Machine Configuration

A dedicated virtual machine named DC01 was provisioned
to serve as the domain controller for the IAM home lab.

### 3.1 Virtual Hardware Specifications

| Component | Configuration |
|---|---|
| Virtual Machine Name | DC01 |
| Guest Operating System | Windows Server 2022 |
| Edition | Standard Evaluation |
| Installation Type | Desktop Experience |
| Architecture | 64-bit |
| Firmware | UEFI |
| Virtual CPU Sockets | 1 |
| Cores per Socket | 2 |
| Total Virtual CPUs (vCPUs) | 2 |
| Allocated Memory (RAM) | 4 GB (4096 MB) |
| Virtual Disk Capacity | 60 GB |
| Virtual Disk Interface | NVMe |
| Disk Provisioning | Thin Provisioning (Non-preallocated) |
| Disk Storage Format | Split into multiple VMDK files |
| CD/DVD Interface | SATA |
| Network Adapter | NAT |
| Virtual Network | VMnet8 |
| USB Controller | Present |
| Sound Card | Auto Detect |
| Display | Auto Detect |
| Installation Media | Windows Server 2022 ISO |
| VMware Tools | Installed |

### 3.2 Virtualization Engine Configuration

| Feature | Configuration |
|---|---|
| Nested Virtualization (Intel VT-x/EPT or AMD-V/RVI) | Disabled |
| Virtual CPU Performance Counters | Disabled |
| Virtual IOMMU | Disabled |

These optional guest virtualization features are not
required for the current Active Directory IAM workload.

## 4. Implementation Procedure

### 4.1 VMware Workstation Pro Configuration

VMware Workstation Pro was configured on the Windows 11
host operating system to provide a virtualized environment
for deploying and managing guest operating systems.

Virtualization allows multiple operating systems to
operate independently on a single physical machine
while sharing underlying hardware resources.

### 4.2 Virtual Machine Creation

The following configuration steps were performed:

1. Launched VMware Workstation Pro.
2. Selected Create a New Virtual Machine.
3. Selected the Custom configuration method.
4. Selected Microsoft Windows as the guest operating system.
5. Selected Windows Server 2022 as the operating system version.
6. Configured the virtual machine for DC01.
7. Selected UEFI firmware.
8. Configured one virtual CPU socket with two cores.
9. Allocated 4 GB of RAM.
10. Selected NAT networking.
11. Created a 60 GB NVMe virtual disk.
12. Configured non-preallocated disk storage.
13. Selected the multiple-file virtual disk format.
14. Attached the Windows Server 2022 installation ISO.
15. Enabled the virtual CD/DVD device to connect at power on during installation.

### 4.3 Windows Server 2022 Installation

Windows Server 2022 was installed using Microsoft
evaluation installation media.

The Standard Evaluation edition with Desktop Experience
was selected to provide a graphical interface for
server administration and Active Directory configuration.

The installation involved:

- Booting the virtual machine from the installation ISO.
- Selecting the appropriate operating system edition.
- Selecting the Custom installation method.
- Selecting the allocated virtual disk.
- Completing the operating system installation.
- Configuring the local administrator account.
- Logging into the Windows Server environment.

### 4.4 VMware Tools Installation

VMware Tools was installed inside the Windows Server
guest operating system using the Typical installation
option.

The virtual machine was restarted after installation.

VMware Tools provides:

- Improved graphics performance.
- Improved mouse and keyboard integration.
- Virtual device driver support.
- Guest operating system integration.
- Improved virtual machine usability.

## 5. Technical Design Decisions

Virtual hardware resources were allocated based on
guest operating system requirements, anticipated
server workloads, physical host resources, and
future lab expansion requirements.

The configuration is intended for a small-scale
educational IAM environment rather than a production
enterprise deployment.

### 5.1 Why VMware Workstation Pro?

VMware Workstation Pro was selected to provide a
controlled environment for implementing and testing
enterprise infrastructure without requiring
dedicated physical servers.

Virtualization supports:

- Multiple guest operating systems.
- Flexible hardware allocation.
- Virtual network configuration.
- Infrastructure experimentation.
- Configuration testing and troubleshooting.
- Future lab expansion.

### 5.2 Why Windows Server 2022?

Windows Server 2022 provides enterprise directory
services and centralized administration capabilities
required for implementing an Active Directory-based
IAM environment.

Relevant server capabilities include:

- Active Directory Domain Services.
- DNS Server.
- Group Policy Management.
- Centralized user and computer administration.
- File and resource access management.
- Security auditing.

### 5.3 Why Desktop Experience?

Desktop Experience provides a graphical user interface
for administering Windows Server through tools such as:

- Server Manager.
- Active Directory Users and Computers (ADUC).
- DNS Manager.
- Group Policy Management Console (GPMC).
- Event Viewer.

This installation option was selected to develop
practical familiarity with Windows Server
administration tools.

### 5.4 Why UEFI Firmware?

UEFI (Unified Extensible Firmware Interface) provides
a modern firmware interface for initializing virtual
hardware and booting the guest operating system.

UEFI supports modern operating system deployment
and security capabilities such as Secure Boot when
appropriately configured.

Secure Boot enforcement is not claimed as a verified
configuration in this phase.

### 5.5 Why NAT Networking?

Network Address Translation (NAT) was selected to
provide network connectivity through the physical
host while maintaining a separate private virtual
network.

The virtual machine uses VMware's VMnet8 network
rather than connecting directly to the physical
network through bridged networking.

This configuration provides:

- Private virtual network addressing.
- Communication between virtual machines on VMnet8.
- Outbound network connectivity through the host.
- Reduced direct exposure to the physical network.

NAT does not provide complete network isolation
and does not replace host-based firewalls or
other security controls.

Detailed network configuration will be documented
in Phase 02.

### 5.6 Virtual Storage Configuration and Design Decisions

#### NVMe Storage Interface

NVMe (Non-Volatile Memory Express) was selected
as the virtual disk interface because it provides
a modern storage architecture supported by
Windows Server 2022.

Actual storage performance depends on the underlying
physical storage, virtualization platform, and
workload.

#### Virtual Disk Capacity

A maximum virtual disk capacity of 60 GB was
configured to accommodate the anticipated storage
requirements of:

- Windows Server 2022 Desktop Experience.
- Active Directory Domain Services.
- DNS services.
- Operating system updates.
- Security event logs.
- Configuration files.
- File sharing and lab resources.

Storage utilization will be monitored as the
environment expands.

#### Thin Provisioning

The virtual disk was configured without preallocating
the entire 60 GB capacity.

Physical storage consumption increases dynamically
as data is written to the virtual disk.

This approach improves initial storage utilization
and preserves host storage for additional virtual
machines.

However, available host storage must be monitored
to prevent storage exhaustion as the virtual
disk grows.

#### Multiple-File Storage Format

The virtual disk was configured to be stored across
multiple VMDK files rather than a single large
disk file.

VMware manages these files collectively while
presenting a single logical virtual disk to the
guest operating system.

This configuration can facilitate virtual disk
file management and portability.

### 5.7 Why 4 GB of RAM?

The virtual machine was allocated 4 GB (4096 MB)
of RAM based on the anticipated server workload,
guest operating system requirements, and available
physical host resources.

The VMware configuration interface displayed a
recommended memory allocation of 2 GB. However,
4 GB was selected to provide additional capacity
for:

- Windows Server 2022 Desktop Experience.
- Active Directory Domain Services.
- DNS Server.
- Group Policy administration.
- File sharing and access control.
- Background operating system services.

The allocation represents 25% of the host's
16 GB physical memory.

This preserves resources for the host operating
system and future deployment of additional
virtual machines.

Memory utilization will be monitored and adjusted
based on observed workload requirements.

### 5.8 Why Two Virtual CPUs (vCPUs)?

The DC01 virtual machine was configured with one
virtual CPU socket and two cores per socket,
providing a total of two virtual CPUs.

Total vCPUs = Virtual CPU Sockets × Cores per Socket

Total vCPUs = 1 × 2 = 2

Two vCPUs provide a reasonable starting allocation
for small-scale workloads such as:

- Windows Server operating system services.
- Active Directory authentication.
- Directory service operations.
- DNS query processing.
- Group Policy administration.
- File sharing and access control operations.

This configuration balances guest processing
requirements with host resource availability
and avoids unnecessary CPU overprovisioning.

Virtual CPUs are scheduled on the host's logical
processors and do not represent permanently
dedicated physical CPU cores.

CPU utilization will be monitored as the lab
expands.

### 5.9 Why Disable Optional Guest Virtualization Features?

Nested virtualization, virtual CPU performance
counters, and virtual IOMMU were left disabled.

These features are not required for the current
Active Directory IAM implementation.

Disabling nested virtualization does not mean
that VMware Workstation Pro itself operates
without hardware-assisted virtualization.

### 5.10 Why Use a SATA Virtual CD/DVD Drive?

The virtual SATA CD/DVD device was used to attach
the Windows Server 2022 installation ISO.

The CD/DVD device and the NVMe virtual hard disk
serve different purposes:

- SATA CD/DVD: Operating system installation media.
- NVMe virtual disk: Persistent operating system
  installation, server configuration, and data storage.

After operating system installation, Windows Server
boots from the virtual hard disk rather than
requiring the installation ISO.

## 6. Technical Challenges and Troubleshooting

### Issue 01 — VMware Executable Error

**Problem:** VMware Workstation reported that it
was unable to locate vmware-vmx.exe.

**Troubleshooting:**

- Identified the VMware executable error.
- Performed a VMware Workstation repair installation.

**Result:** Restored virtual machine functionality.

### Issue 02 — Virtual Machine Boot Failure

**Problem:** The virtual machine encountered an EFI
network boot timeout instead of loading the Windows
Server installation media.

**Troubleshooting:**

- Verified the Windows Server ISO attachment.
- Verified the virtual CD/DVD configuration.
- Examined the EFI boot menu.
- Selected the VMware virtual SATA CD-ROM device.

**Result:** Successfully booted the Windows Server
installation environment.

### Issue 03 — Virtual Machine Freezing

**Problem:** The virtual machine experienced
freezing during startup and operating system
configuration.

**Troubleshooting:**

- Reviewed Windows virtualization features.
- Examined hypervisor compatibility.
- Disabled Windows Hypervisor Platform during
  troubleshooting.
- Restarted the host and virtual machine as required.

**Result:** Restored virtual machine operation.

### Issue 04 — Host Storage and OneDrive Synchronization

**Problem:** The virtual machine was stored inside
a OneDrive-synchronized Documents directory.
OneDrive synchronization errors and limited
available host storage were observed.

**Investigation:**

- Examined the virtual machine storage location.
- Reviewed virtual disk provisioning.
- Identified the virtual disk's multiple-file structure.
- Examined available storage on the host.
- Identified an alternative local storage location.

**Proposed Remediation:**

- Gracefully shut down the virtual machine.
- Copy the complete virtual machine directory
  to a dedicated local storage location.
- Validate the virtual machine from the new location.
- Preserve the original files until validation
  is successful.

**Status:** Migration completion and validation
have not yet been confirmed.

## 7. Implementation Validation

| Validation Activity | Status |
|---|---|
| Windows Server 2022 installation | Successful |
| Virtual machine boot | Successful |
| Administrator login | Successful |
| Server Manager accessibility | Successful |
| VMware Tools installation | Successful |
| RAM allocation verification | Verified |
| CPU topology verification | Verified |
| Virtual disk capacity verification | Verified |
| NVMe interface verification | Verified |
| Thin provisioning verification | Verified |
| Multiple-file disk format verification | Verified |
| NAT adapter configuration | Verified |
| Current firmware settings recheck | Pending |
| Detailed CD/DVD configuration recheck | Pending |
| Virtual machine storage migration | Pending confirmation |

## 8. Cybersecurity Significance

Virtualization provides a controlled environment
for developing and testing cybersecurity infrastructure.

This phase establishes the foundation for:

- Enterprise identity infrastructure.
- Centralized authentication and authorization.
- Directory services.
- Role-Based Access Control.
- Security policy administration.
- Network security configuration.
- Security testing and troubleshooting.

The resource allocation and configuration decisions
also demonstrate infrastructure planning and
consideration of operational availability.

## 9. Skills Developed

- VMware Workstation Pro administration.
- Virtual machine provisioning.
- Windows Server installation and administration.
- Virtual CPU and memory allocation.
- Virtual storage provisioning.
- Virtual networking fundamentals.
- UEFI boot troubleshooting.
- Hypervisor troubleshooting.
- Infrastructure resource planning.
- Technical documentation.

## 10. Implementation Evidence

Configuration screenshots will be added progressively
to demonstrate practical implementation.

| Evidence | Status |
|---|---|
| Memory allocation | Published|
| Processor configuration | Published |
| NVMe virtual disk configuration | Published |
| CD/DVD configuration | Published |
| NAT network adapter configuration | Pending |
| UEFI firmware configuration | Pending |
| Windows Server desktop | Pending |
| Server Manager dashboard | Pending |

Personal directory paths and other sensitive
information will be redacted before publication.

### 10.1 Virtual Machine Memory Allocation

The screenshot below verifies the allocation of
4 GB (4096 MB) of RAM to the Windows Server 2022
virtual machine in VMware Workstation Pro.

![Virtual Machine Memory Allocation](screenshots/01-memory-allocation.png)

**Figure 1:** Verified memory allocation of 4 GB
for the DC01 virtual machine.

### 10.2 Virtual Machine Processor Configuration

Configured the virtual machine with one virtual processor
socket and two cores, providing a total of two virtual
CPUs (vCPUs).

This configuration was selected to support Windows Server
2022, Active Directory Domain Services (AD DS), DNS, and
identity and access management operations while maintaining
efficient utilization of the physical host's CPU resources.

Nested virtualization, virtual CPU performance counters,
and virtual IOMMU were left disabled because they were
not required for the intended IAM lab operations.

![Virtual Machine Processor Configuration](screenshots/02-processor-configuration.png)


### 10.2 Virtual Machine Processor Configuration

Configured the virtual machine with one virtual processor
socket and two cores, providing a total of two virtual
CPUs (vCPUs).

This configuration was selected to support Windows Server
2022, Active Directory Domain Services (AD DS), DNS, and
identity and access management operations while maintaining
efficient utilization of the physical host's CPU resources.

Nested virtualization, virtual CPU performance counters,
and virtual IOMMU were left disabled because they were
not required for the intended IAM lab operations.

![Virtual Machine Processor Configuration](screenshots/02-processor-configuration.png)

**Figure 2:** Virtual machine processor configuration showing
one virtual processor socket and two virtual cores.

### 10.3 NVMe Virtual Disk Configuration

Configured a 60 GB virtual disk using the NVMe storage
interface to support Windows Server 2022, Active Directory
Domain Services (AD DS), DNS, and IAM lab operations.

Dynamic storage allocation was selected to optimize
physical host storage utilization by allowing the virtual
disk to grow as data is written rather than allocating
the entire 60 GB upfront.

The virtual disk was configured using VMware's Virtual
Machine Disk (VMDK) format and split into multiple files
for easier storage management and portability.

![NVMe Virtual Disk Configuration](screenshots/03-virtual-disk-configuration.png)

**Figure 3:** NVMe virtual disk configuration showing
the allocated storage capacity and disk properties.

### 10.4 Virtual CD/DVD Configuration

Configured a virtual CD/DVD drive using the SATA interface
to mount the Windows Server 2022 Evaluation ISO as
bootable installation media.

This configuration enabled operating system installation
directly from an ISO image without requiring a physical
optical drive.

Following successful operating system installation, the
virtual CD/DVD drive was disconnected, and the Connect
at Power On option was disabled to prevent unintended
booting from the installation media.

The ISO image remains configured for future maintenance,
recovery, or operating system reinstallation if required.

![Virtual CD/DVD Configuration](screenshots/04-cd-dvd-configuration.png)

**Figure 4:** Virtual SATA CD/DVD configuration showing
ISO-based installation media and disabled automatic
connection at startup.




## 11. Implementation Outcome

Successfully established a Windows Server 2022
virtual environment using VMware Workstation Pro.

The virtual machine provides the infrastructure
required for static IP addressing, DNS configuration,
Active Directory Domain Services, centralized identity
administration, and access control implementation.

The environment will continue to evolve based on
security requirements, workload demands, and
available physical host resources.

## 12. Next Phase

Phase 02 — Virtual Networking, Static IP Addressing,
and DNS Configuration.

---

[Return to Main Project](../README.md)
