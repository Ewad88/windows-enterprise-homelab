# Windows Enterprise Homelab

A hands-on Windows enterprise infrastructure and security administration lab built using Microsoft Hyper-V, Windows Server 2025, and Active Directory Domain Services.

## Project Overview

This project simulates a small enterprise Windows environment for developing practical skills in:

- Windows Server administration
- Active Directory and identity management
- Network infrastructure and DNS
- PowerShell automation
- Security hardening and access control
- Security monitoring and event log analysis
- Backup and disaster recovery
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

The primary lab uses an isolated Hyper-V internal virtual switch for communication between ARGUS and the domain environment.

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

## Security Implementation

The lab incorporates security controls designed to support least privilege, data protection, administrative accountability, and separation of production-like infrastructure from recovery testing.

Implemented security measures include:

- Separation of standard-user and privileged administrator accounts on ARGUS.
- Disabled built-in Windows Administrator account.
- Windows Hello PIN authentication for daily host access.
- Windows Defender Firewall rules restricting lab connectivity.
- Isolated Hyper-V networking for Active Directory infrastructure.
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

**Group Policy Lab Documentation:**

- [Lab 01 — Workstation Security Baseline](docs/03-GroupPolicy/01-workstation-security-baseline.md)
- [Lab 02 — Windows Defender Firewall](docs/03-GroupPolicy/02-windows-defender-firewall.md)
- [Lab 03 — Windows Security Auditing](docs/03-GroupPolicy/03-windows-security-auditing.md)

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

### Upcoming Milestones

- [ ] Assess and document physical and virtual network infrastructure.
- [ ] Implement and validate network segmentation and connectivity controls.
- [ ] Develop practical network troubleshooting procedures.
- [ ] Deploy a domain-joined Windows Server member server (FILE01).
- [ ] Configure and validate SMB file sharing and NTFS access controls.
- [ ] Develop reusable PowerShell administration scripts.
- [ ] Expand backup automation to support additional virtual machines.
- [ ] Develop a formal backup retention and rotation policy.
- [ ] Perform periodic functional recovery tests using subsequent backup sets.
- [ ] Investigate and resolve the domain controller's Windows Time advertising warning.
- [ ] Implement additional Active Directory security hardening.
- [ ] Explore centralized log collection and security monitoring.
- [ ] Develop and test Active Directory-aware system-state backup and recovery procedures.

## Repository Structure

```text
windows-enterprise-homelab/
├── docs/
│   ├── 01-Infrastructure/
│   ├── 02-ActiveDirectory/
│   ├── 03-GroupPolicy/
│   ├── 04-ClientDeployment/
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
│   ├── security/
│   └── troubleshooting/
├── .gitignore
├── .gitattributes
└── README.md
```

## Documentation and Security

This repository contains sanitized lab documentation, configuration examples, and PowerShell scripts.

Passwords, private SSH keys, BitLocker recovery keys, virtual machine disks, and other sensitive material are excluded from version control.

All employee identities and organizational details are fictional and intended for educational use.

## Project Status

**Active Development — December 2026**

The core Windows enterprise environment is operational, including the ARGUS Hyper-V host, DC01 domain controller, and domain-joined CLIENT01 workstation.

Foundational Active Directory configuration, departmental security groups, account provisioning, host security controls, encrypted backup storage, and Hyper-V backup automation have been established.

Workstation security policies have been deployed and validated through Active Directory Group Policy, including interactive session security, Windows Defender Firewall configuration, and Windows Security auditing with process creation monitoring and event correlation.

Controlled recovery exercises completed on November 16, 2026, demonstrated successful VM-level restoration of both DC01 and CLIENT01. Recovery findings, troubleshooting procedures, and outstanding limitations are documented in the backup project README.

On November 25, 2026, a subsequent backup execution successfully validated the revised configuration-loading mechanism and established a current recovery point before further infrastructure development.

On December 1, 2026, a user-specific Windows Package Manager source registration failure was diagnosed and resolved on ARGUS. The investigation established a dedicated technical troubleshooting knowledge base and demonstrated targeted application package remediation, functional validation, and controlled application
maintenance decision-making.

Current development focus: Enterprise network infrastructure assessment, network segmentation, connectivity troubleshooting, and infrastructure administration.

Future work will expand into member server deployment, file services and access control, infrastructure health monitoring, backup automation improvements, centralized event collection, and practical cybersecurity monitoring exercises.