# Windows Enterprise Homelab

A hands-on Windows enterprise infrastructure and security administration lab built using Microsoft Hyper-V, Windows Server 2025, and Active Directory Domain Services.

## Project Overview

This project simulates a small enterprise Windows environment for developing practical skills in:

- Windows Server administration
- Active Directory and identity management
- Enterprise network infrastructure and segmentation
- DNS, LDAP, and Kerberos service discovery
- OSI-based network diagnostics and troubleshooting
- PowerShell administration and automation
- Security hardening and access control
- Security monitoring and event log correlation
- Backup and disaster recovery
- Controlled configuration changes and rollback validation
- Technical troubleshooting and incident documentation

The environment is hosted on a dedicated Windows 11 Pro workstation named **ARGUS**.

The goal is to build, secure, document, and maintain an enterprise-style environment using repeatable administrative procedures and security best practices.

## Infrastructure

| Component | Configuration |
|-----------|---------------|
| Hyper-V Host | ARGUS |
| Host Operating System | Windows 11 Pro |
| Processor | AMD Ryzen 9 9955HX |
| Memory | 64 GB RAM |
| Virtualization Platform | Microsoft Hyper-V |
| Domain Controller | DC01 - Windows Server 2025 Standard Evaluation |
| Domain-Joined Client | CLIENT01 - Windows 11 Enterprise Evaluation |
| Active Directory Domain | corp.example.com |
| Domain NetBIOS Name | CORP |
| Hyper-V Virtual Switch | LAB-Internal (Internal) |
| Recovery Test Switch | RECOVERY-PRIVATE (Private) |
| Host Lab IP | 10.50.10.1/24 |
| Domain Controller IP | 10.50.10.10/24 |
| Domain-Joined Client IP | 10.50.10.20/24 |
| Enterprise Lab Subnet | 10.50.10.0/24 |


The primary lab uses a Hyper-V internal virtual switch for communication between ARGUS and the domain environment.

DC01 and CLIENT01 reside on the dedicated 10.50.10.0/24 lab subnet. The lab network operates separately from the physical network and the Windows-managed Hyper-V Default Switch.

Network segmentation, IPv4 routing restrictions, and host firewall behavior have been investigated and functionally validated within the documented scope.

A separate private Hyper-V switch, RECOVERY-PRIVATE, supports isolated virtual machine recovery testing without connecting restored domain controllers to the original lab network.

### Storage Architecture

| Volume | Purpose |
|--------|---------|
| C: | Windows host operating system, applications, and project repositories |
| D: | Hyper-V virtual machines, virtual hard disks, and recovery test storage |
| E: | External Seagate USB SSD - BitLocker-encrypted offline backup storage |

The external backup drive is disconnected when not actively performing backup or recovery operations.

## Active Directory Environment

The domain controller DC01 provides:

- Active Directory Domain Services (AD DS)
- DNS services
- LDAP-based directory services
- Kerberos authentication infrastructure
- Global Catalog functionality

### Organizational Unit Structure

The Active Directory structure separates users, computers, groups, and service accounts.

```text
corp.example.com
├── Domain Controllers
└── CORP
    ├── Users
    │   ├── IT
    │   ├── HR
    │   ├── Finance
    │   └── Operations
    ├── Workstations
    ├── Servers
    ├── Groups
    └── ServiceAccounts
```

### Departmental Security Groups

Four Global Security groups have been created:

| Security Group | Department |
|----------------|------------|
| GG_IT_Users | IT |
| GG_HR_Users | Human Resources |
| GG_Finance_Users | Finance |
| GG_Operations_Users | Operations |

Four fictional employee accounts have been provisioned and assigned to their respective departmental security groups.

## Network Infrastructure and Diagnostics

The enterprise lab incorporates dedicated virtual networking, static IPv4 addressing, Active Directory-integrated DNS, and host-level traffic filtering.

A four-part networking investigation establishes the infrastructure baseline, examines network communication and enterprise service discovery, and validates selected network isolation and firewall controls.

### Network Architecture

| Component | Configuration |
| --- | --- |
| Enterprise Lab Network | 10.50.10.0/24 |
| ARGUS Lab Interface | 10.50.10.1 |
| DC01 | 10.50.10.10 |
| CLIENT01 | 10.50.10.20 |
| Primary Lab DNS Server | DC01 — 10.50.10.10 |
| Primary Virtual Switch | LAB-Internal |
| Recovery Virtual Switch | RECOVERY-PRIVATE |
| DC01 Default IPv4 Route | Not present |
| ARGUS IPv4 Forwarding | Disabled on all examined IPv4 interfaces |

The enterprise lab and recovery environments use separate Hyper-V virtual switches to maintain distinct network segments.

The Windows-managed Default Switch operates separately from the enterprise lab network.

### Networking Lab Documentation

| Lab | Investigation |
| --- | --- |
| [Lab 01 — Network Infrastructure Baseline](docs/05-Networking/01-network-infrastructure-baseline.md) | Hyper-V switch inventory, network adapters, IPv4 addressing, MAC address allocation, VLAN configuration, routing, and IP forwarding |
| [Lab 02 — Network Connectivity and Diagnostics](docs/05-Networking/02-network-connectivity-and-diagnostics.md) | Route selection, ARP neighbor discovery, neighbor state transitions, ICMP connectivity, TCP service validation, and DNS resolution |
| [Lab 03 — Active Directory Service Discovery](docs/05-Networking/03-active-directory-service-discovery.md) | DNS SRV records, domain controller discovery, LDAP connectivity, Kerberos authentication, security event correlation, and SPN validation |
| [Lab 04 — Network Isolation and Firewall Validation](docs/05-Networking/04-network-isolation-and-firewall-validation.md) | Network segmentation, effective firewall policy, controlled ICMPv4 exception testing, rollback validation, and external IPv4 connectivity restrictions |

### Validated Networking Capabilities

The networking investigations established practical experience in:

- Hyper-V virtual switch and network adapter administration.
- IPv4 addressing, subnet interpretation, and route selection.
- MAC address allocation and ARP neighbor cache interpretation.
- Differentiating network connectivity from application service availability.
- Active Directory DNS A and SRV record discovery.
- Domain controller discovery and site-awareness fundamentals.
- Kerberos ticket cache inspection and authentication event correlation.
- Service Principal Name registration and duplicate SPN validation.
- Effective Windows Defender Firewall policy investigation.
- Narrowly scoped firewall exception testing and configuration rollback.
- OSI-based diagnostic reasoning and evidence-based troubleshooting.

### Network Isolation Validation

A controlled firewall investigation demonstrated that unsuccessful ICMP communication between DC01 and ARGUS was attributable to host firewall filtering rather than the absence of a local network route.

A temporary, narrowly scoped inbound ICMPv4 exception restored connectivity. Removing the exception restored the original connectivity behavior.

External IPv4 connectivity testing from DC01 returned local transmit failure messages consistent with the absence of an applicable destination route.

No permanent firewall exception was retained.

These investigations establish specific connectivity restrictions under the tested configuration rather than comprehensive proof of network isolation across all protocols and communication paths.

## Security Implementation

The lab incorporates security controls designed to support least privilege, data protection, administrative accountability, and separation of production-like infrastructure from recovery testing.

Implemented security measures include:

- Separation of standard-user and privileged administrator accounts on ARGUS.
- Disabled built-in Windows Administrator account.
- Windows Hello PIN authentication for daily host access.
- Windows Defender Firewall policy restricting inbound host connectivity.
- Functionally validated, narrowly scoped firewall exception and rollback procedures.
- Dedicated Hyper-V network segmentation for Active Directory infrastructure.
- Validated IPv4 routing restrictions and host IP forwarding configuration.
- Dedicated private virtual networking for recovery testing.
- SSH key-based authentication for GitHub.
- NTFS repository ownership and permission management.
- BitLocker encryption for the ARGUS host storage and external backup drive.
- Offline backup storage disconnected when not in use.

### Group Policy — Workstation Security Baseline

A custom Active Directory Group Policy Object (`GPO-Workstation-Security-Baseline`) has been deployed to the `CORP/Workstations` organizational unit.

The workstation security baseline currently includes:

- **Interactive Session Security:** Enforces a 900-second (15-minute) inactivity timeout to automatically lock unattended workstations.
- **Windows Defender Firewall:** Enables the Domain Profile firewall with inbound connections blocked by default and outbound connections allowed.
- **Windows Security Auditing:** Enables successful process creation auditing (Event ID 4688), including command-line arguments, to improve endpoint visibility and security investigations.

Policy deployment and enforcement were validated on CLIENT01 using Group Policy refreshes, effective policy inspection, Windows Registry queries, and controlled functional testing.

Security auditing validation also included correlating successful logon events (4624), special privilege assignment events (4672), and process creation events (4688) using a shared Windows Logon ID.

### Group Policy Lab Documentation

| Lab | Investigation |
| --- | --- |
| [Lab 01 — Workstation Security Baseline](docs/03-GroupPolicy/01-workstation-security-baseline.md) | Group Policy creation, organizational unit targeting, interactive session security, inactivity timeout enforcement, and functional validation |
| [Lab 02 — Windows Defender Firewall](docs/03-GroupPolicy/02-windows-defender-firewall.md) | Domain Profile firewall configuration, inbound and outbound connection policies, effective policy inspection, and Registry validation |
| [Lab 03 — Windows Security Auditing](docs/03-GroupPolicy/03-windows-security-auditing.md) | Advanced audit policy configuration, process creation auditing, command-line logging, and security event correlation using Windows Logon IDs |

### Administrative Account Separation

| Account | Role |
|---------|------|
| ARGUS\edwad | Standard daily-use account |
| ARGUS\LabAdmin | Dedicated local administrator |
| Built-in Administrator | Disabled |

This configuration follows the principle of least privilege by separating everyday activities from privileged system administration.

## Backup and Recovery

The lab implements a PowerShell-based Hyper-V backup workflow using a dedicated 2 TB external Seagate USB SSD protected by BitLocker XTS-AES-256 encryption.

The backup process includes:

- Offline exports of DC01 and CLIENT01.
- Backup destination identity and storage health verification.
- BitLocker protection and available-space checks.
- Virtual machine state validation.
- Timestamped backup directories and persistent logging.
- Exported VHDX validation using Hyper-V PowerShell cmdlets.
- Local configuration separation to prevent machine-specific settings from being committed to GitHub.

Backups are stored beneath:

```text
E:\Hyper-V-Backups\
```

### Backup Execution Validation

On November 25, 2026, the complete backup workflow was successfully executed using the revised local configuration-loading mechanism.

All automated preflight checks, virtual machine exports, and VHDX validation checks passed. The operation completed in 5 minutes and 30 seconds while preserving the previously recovery-tested backup set.

The new backup establishes a current recovery point incorporating the recently deployed workstation security policies and auditing configuration.

Following validation, the external backup volume was manually locked using BitLocker, safely ejected, and physically disconnected from ARGUS.

Functional recovery from this specific backup set has not yet been tested.

### Recovery Validation

On November 16, 2026, both DC01 and CLIENT01 were successfully restored as independent Hyper-V virtual machines from previously created exports.

CLIENT01 successfully booted and supported offline Windows authentication.

DC01 successfully booted and demonstrated functioning Active Directory Domain Services, DNS, domain controller discovery, and SYSVOL initialization within a dedicated isolated recovery network.

The recovery exercise also demonstrated Active Directory VM-Generation ID safeguards and included troubleshooting of DFS Replication configuration access.

Remaining work: Active Directory-aware system-state backup and recovery testing, investigation of the domain controller's Windows Time advertising warning, and periodic functional recovery testing of subsequent backup sets.

These tests establish VM-level recoverability but do not constitute a complete Active Directory forest disaster-recovery validation.

For implementation details, recovery procedures, test results, and limitations, see the [Hyper-V Backup Automation documentation](scripts/backup/README.md).

## Technical Troubleshooting

The project maintains a dedicated collection of technical
troubleshooting case studies documenting operational issues
encountered during infrastructure administration and maintenance.

Each case study emphasizes systematic diagnostic investigation,
evidence-based root cause analysis, targeted remediation,
functional validation, and documented lessons learned.

### Troubleshooting Case Studies

| Incident | Date | Status |
|---|---|---|
| [WinGet Source Registration Failure — Diagnosis and Recovery](docs/Troubleshooting/01-winget-source-registration.md) | December 1, 2026 | Resolved |

The WinGet investigation demonstrated comparative testing across
user security contexts, application package registration analysis,
diagnostic log interpretation, Registry-based application inventory,
and installer compatibility assessment.

The affected repository functionality was restored without
reinstalling App Installer or removing the existing PowerShell
installation.

## Technical References

The repository maintains reusable technical reference material to support infrastructure administration, troubleshooting, and continued lab development.

Unlike individual lab investigations, these resources consolidate diagnostic concepts, command references, and practical administrative guidance for use across multiple areas of the environment.

| Reference | Description |
| --- | --- |
| [Windows Network Diagnostics — Quick Reference](docs/Reference/network-diagnostics-reference-osi.md) | OSI model, PowerShell diagnostic commands, troubleshooting workflows, neighbor discovery states, enterprise service ports, and evidence-based diagnostic methodology |

Reference material is intended to support question-driven troubleshooting rather than indiscriminate command execution.

## Project Roadmap

### Completed Milestones

- [x] Configure Hyper-V host and isolated networking.
- [x] Deploy Windows Server 2025 domain controller.
- [x] Configure Active Directory and DNS.
- [x] Create organizational units and departmental security groups.
- [x] Provision fictional employee accounts and group memberships.
- [x] Configure dedicated host administrator and standard-user accounts.
- [x] Establish Git and GitHub repository.
- [x] Configure and validate BitLocker encryption on host and backup storage.
- [x] Deploy Windows 11 Enterprise domain-joined client (CLIENT01).
- [x] Develop and document PowerShell based Hyper-V backup automation.
- [x] Validate exported virtual hard disks.
- [x] Successfully perform isolated VM-level recovery tests for DC01 and CLIENT01.
- [x] Document recovery procedures, test results, and limitations.
- [x] Deploy and validate workstation inactivity security policy using Active Directory Group Policy.
- [x] Deploy and validate Windows Defender Firewall Domain Profile settings through Group Policy.
- [x] Configure and validate Windows Security auditing, process creation monitoring, and event correlation.
- [x] Validate a complete backup run using the revised configuration.
- [x] Validate manual BitLocker locking and safe removal of offline backup storage.
- [x] Establish a dedicated technical troubleshooting knowledge base.
- [x] Diagnose, remediate, and document a user-specific WinGet source registration failure.
- [x] Assess and document physical and virtual network infrastructure.
- [x] Establish IPv4 addressing, routing, VLAN, and forwarding baselines.
- [x] Investigate ARP neighbor discovery and reachability state transitions.
- [x] Validate network connectivity and selected enterprise service endpoints.
- [x] Investigate Active Directory DNS SRV records and domain controller discovery.
- [x] Correlate Kerberos ticket cache information with Windows Security events.
- [x] Validate Service Principal Name registration and investigate duplicate SPNs.
- [x] Validate existing network segmentation and selected connectivity restrictions.
- [x] Perform controlled firewall exception testing and rollback validation.
- [x] Develop and document OSI-based network troubleshooting procedures.
- [x] Establish a reusable technical reference collection.

### Upcoming Milestones

- [ ] Deploy a domain-joined Windows Server member server (FILE01).
- [ ] Configure and validate SMB file sharing and NTFS access controls.
- [ ] Establish server resource utilization and infrastructure health baselines.
- [ ] Investigate Windows service health and operational event logs.
- [ ] Develop reusable PowerShell administration scripts and functions.
- [ ] Expand backup automation to support additional virtual machines.
- [ ] Develop structured error handling and validation for administrative automation.
- [ ] Develop a formal backup retention and rotation policy.
- [ ] Perform periodic functional recovery tests using subsequent backup sets.
- [ ] Investigate and resolve the domain controller's Windows Time advertising warning.
- [ ] Implement additional Active Directory security hardening.
- [ ] Explore centralized log collection and security monitoring.
- [ ] Develop and test Active Directory-aware system-state backup and recovery procedures.
- [ ] Explore redundant domain controller deployment, replication, and authentication failover.
- [ ] Conduct independent infrastructure troubleshooting and controlled fault scenarios.

## Repository Structure

```text
windows-enterprise-homelab/
├── docs/
│   ├── 01-Infrastructure/
│   ├── 02-ActiveDirectory/
│   ├── 03-GroupPolicy/
│   ├── 04-ClientDeployment/
│   ├── 05-Networking/
│   │   ├── 01-network-infrastructure-baseline.md
│   │   ├── 02-network-connectivity-and-diagnostics.md
│   │   ├── 03-active-directory-service-discovery.md
│   │   └── 04-network-isolation-and-firewall-validation.md
│   ├── Reference/
│   │   └── network-diagnostics-reference-osi.md
│   └── Troubleshooting/
│       └── 01-winget-source-registration.md
├── scripts/
│   ├── active-directory/
│   ├── backup/
│   │   ├── Backup-HyperVVMs.ps1
│   │   ├── backup-config.example.ps1
│   │   └── README.md
│   └── infrastructure/
├── screenshots/
│   ├── networking/
│   ├── security/
│   └── troubleshooting/
├── .gitignore
├── .gitattributes
├── CONTRIBUTING.md
└── README.md
```

## Documentation and Security

This repository contains sanitized lab documentation, configuration examples, technical reference material, troubleshooting case studies, and PowerShell scripts.

Technical documentation emphasizes:

- Clearly defined investigation objectives and diagnostic questions.
- Recorded infrastructure configuration and environmental context.
- PowerShell command interpretation and observed results.
- Numbered screenshot figures with descriptive captions.
- Evidence-based diagnostic conclusions.
- Explicit validation criteria and scope limitations.
- Controlled configuration changes and rollback verification.
- Relevant security considerations and operational lessons learned.

Selected infrastructure identifiers and sensitive information are redacted from published screenshots using solid red overlays.

Passwords, private SSH keys, BitLocker recovery keys, virtual machine disks, authentication artifacts containing sensitive information, and machine-specific configuration secrets are excluded from version control.

All employee identities and organizational details are fictional and intended for educational use.

The environment is designed for practical infrastructure administration and cybersecurity education. Documented security controls and validation exercises do not constitute formal compliance certification or a comprehensive security assessment.

For repository organization, technical documentation conventions, diagnostic methodology, PowerShell development, screenshot redaction, and version control practices, see the [Repository Contribution and Documentation Standards](CONTRIBUTING.md).

## Project Status

**Active Development — December 2026**

The core Windows enterprise environment is operational, including the ARGUS Hyper-V host, DC01 domain controller, and domain-joined CLIENT01 workstation.

Foundational Active Directory configuration, departmental security groups, account provisioning, host security controls, encrypted backup storage, and Hyper-V backup automation have been established.

Workstation security policies have been deployed and validated through Active Directory Group Policy, including interactive session security, Windows Defender Firewall configuration, and Windows Security auditing with process creation monitoring and event correlation.

Controlled recovery exercises completed on November 16, 2026, demonstrated successful VM-level restoration of both DC01 and CLIENT01. Recovery findings, troubleshooting procedures, and outstanding limitations are documented in the backup project README.

On November 25, 2026, a subsequent backup execution successfully validated the revised configuration-loading mechanism and established a current recovery point before further infrastructure development.

On December 1, 2026, a user-specific Windows Package Manager source registration failure was diagnosed and resolved on ARGUS. The investigation established a dedicated technical troubleshooting knowledge base and demonstrated targeted application package remediation, functional validation, and controlled application
maintenance decision-making.

On December 3, 2026, the foundational enterprise networking investigation and documentation series was completed.

The investigation established physical and virtual network infrastructure baselines, IPv4 routing and neighbor discovery behavior, Active Directory service discovery, Kerberos authentication event correlation, and selected network isolation and firewall controls.

Controlled firewall exception testing demonstrated successful connectivity restoration and subsequent rollback without retaining a permanent diagnostic firewall exception.

A reusable OSI-based Windows network diagnostics reference guide was also established to support continued infrastructure troubleshooting and administration.

**Current development focus:** Enterprise member server deployment, infrastructure operations, file services, access control, and PowerShell administration.

Future work will expand into infrastructure health monitoring, reusable administrative automation, backup workflow improvements, Active Directory redundancy, centralized event collection, and practical cybersecurity monitoring exercises.

The project continues to emphasize repeatable administrative procedures, least privilege, evidence-based troubleshooting, controlled configuration changes, and professional technical documentation.