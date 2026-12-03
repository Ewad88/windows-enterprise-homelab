# Active Directory Service Discovery

## Overview

This lab investigates the network service discovery and authentication mechanisms supporting the Active Directory environment hosted on ARGUS.

Building upon the established network infrastructure and connectivity baselines, this investigation examines DNS service records, domain controller discovery, Kerberos authentication, Service Principal Names (SPNs), and Windows Security event correlation.

The objective is to understand how enterprise clients locate Active Directory services, obtain authentication credentials, and interact with domain infrastructure while developing the ability to validate these processes through observable system evidence.

## Objectives

- Validate DNS hostname resolution and LDAP transport-layer connectivity.
- Examine Active Directory DNS service (SRV) records.
- Investigate domain controller discovery from a domain-joined workstation.
- Examine the Kerberos ticket cache associated with a domain user.
- Correlate client-side Kerberos tickets with domain controller security events.
- Investigate Service Principal Name registration and ownership.
- Validate the absence of duplicate SPNs within the investigated domain.
- Identify security considerations associated with enterprise service discovery and authentication.

## Lab Environment

| Component | Configuration |
| --- | --- |
| Hypervisor | Microsoft Hyper-V |
| Host | ARGUS |
| Domain Controller | DC01 |
| Client Workstation | CLIENT01 |
| Active Directory Domain | corp.example.com |
| NetBIOS Domain | CORP |
| Kerberos Realm | CORP.EXAMPLE.COM |
| Virtual Switch | LAB-Internal |
| Network | 10.50.10.0/24 |
| Domain Controller Address | 10.50.10.10 |
| Client Address | 10.50.10.20 |
| Client DNS Server | 10.50.10.10 |
| Test User | CORP\amorgan |

The underlying network configuration and connectivity investigations are documented in:

- [Network Infrastructure Baseline](01-network-infrastructure-baseline.md)
- [Network Connectivity and Diagnostics](02-network-connectivity-and-diagnostics.md)

## Active Directory Network Services

Active Directory relies on multiple network protocols and supporting services rather than a single communication mechanism.

The following services are central to this investigation:

| Service | Protocol | Standard Port | Primary Function |
| --- | --- | --- | --- |
| DNS | TCP/UDP | 53 | Hostname resolution and service discovery |
| Kerberos | TCP/UDP | 88 | Authentication and ticket issuance |
| LDAP | TCP | 389 | Directory access |
| CLDAP | UDP | 389 | Connectionless LDAP, including DC Locator queries |

These ports represent relevant services within the scope of this investigation rather than a comprehensive Active Directory firewall requirements list.

### Functional Relationships

The technologies address distinct but complementary questions:

| Technology | Functional Question |
| --- | --- |
| DNS | Where is the requested host or service? |
| DC Locator | Which domain controller can satisfy the client's requirements? |
| Kerberos | Can the requesting principal prove its identity and obtain service credentials? |
| LDAP | What directory information can the requesting principal access or modify? |
| SPN | Which security principal represents the requested service? |
| Security Auditing | What recorded evidence supports the observed authentication activity? |

These mechanisms work together to support enterprise identity management and resource access.

## DNS Resolution and LDAP Connectivity

### Diagnostic Question

Can ARGUS resolve the domain controller's hostname and establish a TCP connection to its LDAP endpoint?

The following commands were executed from ARGUS:

```powershell
Test-NetConnection -ComputerName 10.50.10.10 -Port 389
```

```powershell
Resolve-DnsName -Name dc01.corp.example.com -Server 10.50.10.10
```

The investigation returned the following results:

| Validation | Observed Result |
| --- | --- |
| LDAP TCP Endpoint | 10.50.10.10:389 |
| TCP Connection | Successful |
| Source Address | 10.50.10.1 |
| Source Interface | vEthernet (LAB-Internal) |
| DNS Record Type | A |
| Resolved Hostname | dc01.corp.example.com |
| Resolved Address | 10.50.10.10 |
| DNS Record TTL | 3600 seconds |

![LDAP connectivity and DNS hostname resolution](../../screenshots/networking/09-ldap-connectivity-and-dns-resolution.png)

*Figure 1: Successful TCP connectivity to the LDAP endpoint and DNS A record resolution for DC01.*

The results establish transport-layer connectivity to the LDAP endpoint and successful hostname resolution using the DNS server hosted on DC01.

A successful TCP connection does not independently establish successful LDAP authentication or directory access.

**OSI Context:** Layer 4 (Transport) and Layer 7 (Application).

## Active Directory DNS Service Records

### Diagnostic Question

How does a domain client discover the location of Active Directory services without being manually configured with every service endpoint?

DNS A records associate hostnames with IPv4 addresses.

DNS SRV records provide additional service discovery information, including the hostname and port associated with a particular service.

This allows clients to discover services dynamically rather than relying exclusively on hardcoded server addresses.

### LDAP Service Discovery

The following DNS query was executed from ARGUS:

```powershell
Resolve-DnsName -Name _ldap._tcp.dc._msdcs.corp.example.com -Type SRV -Server 10.50.10.10 | Format-List
```

The requested record identifies LDAP service endpoints associated with domain controllers in the Active Directory domain.

The DNS name contains several meaningful components:

| Component | Function |
| --- | --- |
| _ldap | Requested service |
| _tcp | Transport protocol |
| dc | Domain controller designation |
| _msdcs | Microsoft-specific domain controller service namespace |
| corp.example.com | Active Directory domain |

The underscore-prefixed service and protocol labels distinguish service discovery records from ordinary hostname records.

### Kerberos Service Discovery

The Kerberos service record was investigated using:

```powershell
Resolve-DnsName -Name _kerberos._tcp.corp.example.com -Type SRV -Server 10.50.10.10 | Format-List
```

This query identifies the Kerberos service endpoint available within the domain.

### SRV Record Interpretation

The following properties were observed:

| Property | LDAP SRV Record | Kerberos SRV Record |
| --- | --- | --- |
| Record Type | SRV | SRV |
| Name Target | dc01.corp.example.com | dc01.corp.example.com |
| Port | 389 | 88 |
| Priority | 0 | 0 |
| Weight | 100 | 100 |
| TTL | 600 seconds | 600 seconds |

![Active Directory LDAP and Kerberos DNS service records](../../screenshots/networking/10-ad-dns-srv-record-discovery.png)

*Figure 2: DNS SRV record discovery identifying LDAP and Kerberos service endpoints hosted on DC01.*

The relevant SRV record properties serve distinct purposes:

| Property | Interpretation |
| --- | --- |
| NameTarget | Hostname providing the requested service |
| Port | Transport-layer port associated with the service |
| Priority | Preference among available service targets; lower values are preferred |
| Weight | Relative selection weighting among targets with equal priority |
| TTL | Duration for which the DNS record may be cached |

Both responses also included an additional A record resolving `dc01.corp.example.com` to `10.50.10.10`, with a TTL of 3600 seconds.

Providing the associated address record can reduce the need for a separate hostname resolution query.

The presence of a single domain controller limits the practical significance of priority and weight in the current environment. These properties become particularly relevant when multiple servers provide the same service.

Successful SRV record resolution establishes that the expected service discovery records are available. It does not independently establish that the advertised services are operational.

### Service Discovery Scope

Active Directory registers multiple DNS SRV records to support different service discovery requirements.

The inclusion of the `dc._msdcs` namespace is not a protocol-specific requirement for LDAP or Kerberos. Both services can be discovered using domain-level and domain controller-specific SRV records.

To validate this distinction, two additional DNS queries were executed from ARGUS:

```powershell
Resolve-DnsName -Name _ldap._tcp.corp.example.com -Type SRV -Server 10.50.10.10 | Format-List
```

```powershell
Resolve-DnsName -Name _kerberos._tcp.dc._msdcs.corp.example.com -Type SRV -Server 10.50.10.10 | Format-List
```

The combined investigation established the following results:

| SRV Record | Target | Port | Result |
| --- | --- | --- | --- |
| _ldap._tcp.corp.example.com | dc01.corp.example.com | 389 | Pass |
| _ldap._tcp.dc._msdcs.corp.example.com | dc01.corp.example.com | 389 | Pass |
| _kerberos._tcp.corp.example.com | dc01.corp.example.com | 88 | Pass |
| _kerberos._tcp.dc._msdcs.corp.example.com | dc01.corp.example.com | 88 | Pass |

All four records returned a priority of 0, a weight of 100, and a TTL of 600 seconds.

The `dc` label identifies domain controllers as a category of service providers rather than identifying a specific domain controller hostname.

In environments containing multiple domain controllers, SRV records can advertise multiple service targets, allowing clients to discover infrastructure without requiring prior knowledge of individual server hostnames.

All four investigated records returned DC01 because the current lab contains a single domain controller.

Multi-domain-controller service selection was not tested.

No DNS configuration changes were required during this additional investigation.

**OSI Context:** Layer 7 — Application.

## Domain Controller Discovery

### Diagnostic Question

Can CLIENT01 locate a domain controller and identify its advertised capabilities using the configured domain infrastructure?

### Client Network Configuration

The network configuration was examined from CLIENT01:

```powershell
Get-NetIPConfiguration
```

The following relevant properties were observed:

| Property | Observed Value |
| --- | --- |
| Interface Alias | Ethernet |
| Interface Index | 10 |
| IPv4 Address | 10.50.10.20 |
| DNS Server | 10.50.10.10 |
| Network Profile Name | corp.example.com |
| Default Gateway | Not configured |

The configured DNS server directs CLIENT01 toward the DNS infrastructure hosted on DC01.

A default gateway is not required for communication between CLIENT01 and DC01 because both systems reside on the same directly connected subnet.

### Domain Controller Locator

Domain controller discovery was investigated using:

```powershell
nltest /dsgetdc:corp.example.com
```

The command returned the following relevant information:

| Property | Observed Value |
| --- | --- |
| Domain Controller | DC01.corp.example.com |
| Address | 10.50.10.10 |
| Domain | corp.example.com |
| Forest | corp.example.com |
| DC Site | Default-First-Site-Name |
| Client Site | Default-First-Site-Name |
| Command Result | Successful |

![Client network configuration and domain controller discovery](../../screenshots/networking/11-client-domain-controller-discovery.png)

*Figure 3: CLIENT01 network configuration and successful discovery of DC01 as a domain controller for corp.example.com.*

The returned domain controller flags identified several advertised capabilities.

| Flag | Interpretation |
| --- | --- |
| PDC | Primary Domain Controller emulator role |
| GC | Global Catalog |
| DS | Active Directory Domain Services |
| LDAP | LDAP directory service |
| KDC | Kerberos Key Distribution Center |
| WRITABLE | Writable domain controller |
| DNS_DC | Domain controller name returned in DNS format |
| DNS_DOMAIN | Domain name returned in DNS format |
| DNS_FOREST | Forest name returned in DNS format |
| CLOSE_SITE | Domain controller located in the client's site |
| WS | Active Directory Web Services |

The results establish that CLIENT01 successfully identified DC01 and obtained information about its advertised directory and authentication capabilities.

Domain controller discovery can involve DNS service discovery, LDAP-based locator queries, site awareness, and cached discovery information.

The investigation did not capture the underlying protocol exchanges or force an uncached discovery operation.

The matching site names also do not independently establish that an explicit Active Directory subnet object has been configured.

**OSI Context:** Layer 7 — Application.

## Kerberos Authentication

### Diagnostic Question

What authentication credentials are available to a domain user after signing in to CLIENT01?

Kerberos is a ticket-based authentication protocol that allows security principals to obtain credentials for accessing network services.

In an Active Directory environment, the domain controller provides Key Distribution Center (KDC) functionality.

The KDC performs two principal authentication functions:

| Component | Function |
| --- | --- |
| Authentication Service (AS) | Issues Ticket Granting Tickets |
| Ticket Granting Service (TGS) | Issues service tickets |

### Conceptual Authentication Process

The following represents a simplified Kerberos authentication sequence:

```text
CLIENT01 / CORP\amorgan
          |
          | Authentication request (AS-REQ)
          v
DC01 / Authentication Service
          |
          | Authentication response (AS-REP)
          | Ticket Granting Ticket (TGT)
          v
CLIENT01 Ticket Cache
          |
          | Service ticket request (TGS-REQ)
          | Uses existing TGT
          v
DC01 / Ticket Granting Service
          |
          | Service ticket response (TGS-REP)
          v
CLIENT01 Ticket Cache
          |
          | Presents service ticket
          v
Requested Network Service
```

The Ticket Granting Ticket allows the client to request additional service tickets without repeatedly submitting the user's password to individual network services.

Service tickets are issued for particular service identities and are subsequently presented when accessing the associated services.

This sequence is a conceptual representation of Kerberos operation rather than a captured record of the exact authentication exchange.

## Kerberos Ticket Cache Investigation

### Diagnostic Question

Which Kerberos tickets were issued to the authenticated domain user, and what do their properties reveal?

The following command was executed from a standard, non-elevated session on CLIENT01 while signed in as `CORP\amorgan`:

```powershell
klist
```

The investigation identified three cached Kerberos tickets.

![Kerberos ticket cache for the authenticated domain user](../../screenshots/networking/12-kerberos-ticket-cache.png)

*Figure 4: CLIENT01 Kerberos ticket cache containing a Ticket Granting Ticket and two LDAP service tickets for CORP\amorgan.*

### Cached Ticket Inventory

| Ticket | Service Principal | Classification |
| --- | --- | --- |
| 0 | krbtgt/CORP.EXAMPLE.COM | Ticket Granting Ticket |
| 1 | ldap/dc01.corp.example.com | LDAP service ticket |
| 2 | LDAP/DC01.corp.example.com/corp.example.com | LDAP service ticket |

All three tickets were associated with the authenticated domain user and the `CORP.EXAMPLE.COM` Kerberos realm.

The `krbtgt` service represents the Ticket Granting Service identity within the domain.

The LDAP tickets identify services associated with the domain controller.

### Ticket Encryption

The cached tickets reported the following encryption properties:

| Property | Observed Value |
| --- | --- |
| Ticket Encryption Type | AES-256-CTS-HMAC-SHA1-96 |
| Session Key Type | AES-256-CTS-HMAC-SHA1-96 |

The observed encryption types establish that AES-256-based Kerberos encryption was used for the examined tickets and session keys.

This does not independently establish that weaker encryption types are disabled throughout the domain.

### Ticket Lifetime

The Ticket Granting Ticket contained the following timestamps:

| Property | Observed Value |
| --- | --- |
| Start Time | 2026-11-25 16:33:38 |
| End Time | 2026-11-26 02:33:38 |
| Renew Time | 2026-12-02 16:33:38 |
| Initial Lifetime | 10 hours |
| Renewal Window | 7 days |

These values are consistent with common default Active Directory Kerberos ticket lifetime settings.

The effective Kerberos policy configuration was not independently examined during this investigation.

### Ticket Flags

Several relevant ticket flags were observed:

| Flag | Interpretation |
| --- | --- |
| forwardable | Ticket permits forwarding under applicable Kerberos rules |
| renewable | Ticket may be renewed within its permitted renewal window |
| initial | Ticket was issued through the initial authentication exchange |
| pre_authent | Kerberos pre-authentication was performed |
| name_canonicalize | Kerberos principal name canonicalization was requested or indicated |
| ok_as_delegate | KDC indicates that the service is considered suitable for delegation |

The presence of delegation-related ticket flags does not independently establish that delegation occurred.

The ticket cache provides client-side evidence of issued authentication credentials but does not independently establish that every cached service ticket was subsequently presented to or accepted by its associated service.

**OSI Context:** Layer 7 — Application.

## Kerberos Security Event Correlation

### Diagnostic Question

Can the authentication credentials observed on CLIENT01 be correlated with ticket issuance events recorded by DC01?

Windows Security auditing provides server-side evidence of Kerberos authentication activity.

Two event identifiers were examined during this investigation:

| Event ID | Description |
| --- | --- |
| 4768 | A Kerberos authentication ticket (TGT) was requested |
| 4769 | A Kerberos service ticket was requested |

The investigations were performed from an elevated PowerShell session on DC01.

### Event 4768 — Ticket Granting Ticket Requests

Recent Kerberos authentication ticket events were retrieved using:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4768} -MaxEvents 5 | Format-List TimeCreated, Id, Message
```

The following relevant events were observed on November 25, 2026:

| Time | Account | Source Address | Result |
| --- | --- | --- | --- |
| 16:32:17 | CLIENT01$ | 10.50.10.20 | Success |
| 16:32:18 | CLIENT01$ | 10.50.10.20 | Success |
| 16:33:21 | amorgan | 10.50.10.20 | Success |
| 16:33:38 | amorgan | 10.50.10.20 | Success |
| 16:55:53 | Administrator | ::1 | Success |

The dollar sign suffix identifies `CLIENT01$` as an Active Directory computer account.

The observed sequence demonstrates that computer accounts and user accounts operate as distinct security principals and can independently obtain Kerberos authentication credentials.

The computer account events are consistent with authentication activity associated with workstation startup. The precise reason for multiple requests was not independently established.

### Source Address Interpretation

The CLIENT01 source address appeared in the event log using IPv4-mapped IPv6 notation:

```text
::ffff:10.50.10.20
```

This represents the IPv4 address `10.50.10.20` in an IPv6-compatible address format.

The Administrator event originated from:

```text
::1
```

This is the IPv6 loopback address and indicates locally originating authentication activity on DC01.

The event summary tables use normalized IPv4 notation for CLIENT01.

### Authentication Event Properties

The examined events reported the following relevant properties:

| Property | Observed Value | Interpretation |
| --- | --- | --- |
| Service Name | krbtgt | Ticket Granting Service |
| Result Code | 0x0 | Successful operation |
| Ticket Encryption Type | 0x12 | AES-256 |
| Session Key Encryption Type | 0x12 | AES-256 |
| Pre-Authentication Type | 2 | Encrypted timestamp |
| Pre-Authentication Encryption Type | 0x12 | AES-256 |

Kerberos pre-authentication using an encrypted timestamp provides evidence that the requesting principal possesses the appropriate authentication key.

The authentication events also contained information about supported and advertised encryption types.

An encryption type appearing in an advertised or supported encryption list does not establish that it was selected for the observed authentication exchange.

### Client and Server Timestamp Correlation

A particularly significant observation was the exact timestamp correspondence between the CLIENT01 ticket cache and the DC01 Security event log.

| Evidence Source | Observation |
| --- | --- |
| CLIENT01 klist | TGT start time: 16:33:38 |
| DC01 Event 4768 | Successful TGT request: 16:33:38 |
| Account | amorgan |
| Client Address | 10.50.10.20 |
| Encryption | AES-256 |

The matching account, timestamp, client address, and encryption properties provide strong evidence correlating the cached Ticket Granting Ticket with the authentication activity recorded by DC01.

### Event 4769 — Service Ticket Requests

The investigation was subsequently expanded to Kerberos service ticket requests occurring during the relevant authentication window.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4769; StartTime=[datetime]'2026-11-25 16:33:00'; EndTime=[datetime]'2026-11-25 16:39:00'} | Format-List TimeCreated, Id, Message
```

Restricting the investigation to a defined time window reduces unrelated authentication activity and facilitates correlation with previously observed ticket timestamps.

The following events were identified:

| Time | Requesting Account | Target Service Account | Result |
| --- | --- | --- | --- |
| 16:33:21 | amorgan | CLIENT01$ | Success |
| 16:33:38 | amorgan | CLIENT01$ | Success |
| 16:33:38 | amorgan | DC01$ | Success |
| 16:33:54 | CLIENT01$ | DC01$ | Success |
| 16:38:40 | amorgan | DC01$ | Success |

All five events originated from CLIENT01 and reported successful service ticket requests using AES-256 ticket and session key encryption.

### Service Ticket Correlation

The LDAP service tickets observed in the CLIENT01 ticket cache contained the following start times:

| Cached Service Principal | Start Time |
| --- | --- |
| LDAP/DC01.corp.example.com/corp.example.com | 16:33:38 |
| ldap/dc01.corp.example.com | 16:38:40 |

DC01 recorded successful service ticket requests from `amorgan` targeting the `DC01$` account at both corresponding timestamps.

The observed account identities, source address, encryption types, and timestamps are consistent with the LDAP service tickets present in the client ticket cache.

Additionally, three service ticket requests associated with `amorgan` contained matching request ticket hash values.

This is consistent with reuse of the same Ticket Granting Ticket when requesting multiple service tickets.

The raw ticket hash values have been intentionally omitted from the published documentation.

Event 4769 identifies the target service account in the examined records rather than independently identifying the exact requested SPN.

The timestamp correlation therefore provides supporting evidence but does not, by itself, conclusively establish the precise SPN associated with each individual event.

### Authentication Timeline

The combined observations establish the following chronological sequence:

| Time | Evidence | Observed Activity |
| --- | --- | --- |
| 16:32:17–16:32:18 | Event 4768 | CLIENT01 computer account TGT requests |
| 16:33:21 | Events 4768 and 4769 | amorgan TGT and service ticket requests |
| 16:33:38 | Event 4768 and klist | Correlated amorgan TGT issuance |
| 16:33:38 | Event 4769 and klist | Service ticket activity targeting DC01 |
| 16:33:54 | Event 4769 | CLIENT01 computer account service ticket request |
| 16:38:40 | Event 4769 and klist | Additional correlated LDAP service ticket activity |

This investigation demonstrates the value of combining client-side authentication artifacts with centralized security event records.

Neither ticket issuance nor the presence of a cached ticket independently establishes that the requested application service subsequently accepted the ticket.

The security event findings are documented using selected observed properties rather than publishing complete raw event records.

## Service Principal Names

### Diagnostic Question

How does Active Directory associate a requested Kerberos service with the security principal responsible for providing that service?

A Service Principal Name (SPN) is an identifier used to associate a service instance with an Active Directory security principal.

SPNs allow Kerberos clients to request tickets for specific service identities.

A common SPN format is:

```text
service-class/hostname
```

Additional components may be present depending on the service and its registration requirements.

For example:

```text
ldap/dc01.corp.example.com
```

This SPN identifies an LDAP service associated with the hostname `dc01.corp.example.com`.

DNS and SPNs serve related but distinct purposes:

| Mechanism | Function |
| --- | --- |
| DNS A Record | Associates a hostname with an IPv4 address |
| DNS SRV Record | Identifies a service endpoint and port |
| SPN | Associates a service identity with an Active Directory security principal |

DNS identifies where a service can be located. An SPN identifies the security principal associated with that service for Kerberos authentication.

### SPN Registration Inventory

The SPNs registered to the DC01 computer account were examined using:

```powershell
Get-ADComputer -Identity DC01 -Properties ServicePrincipalName | Select-Object -ExpandProperty ServicePrincipalName
```

The command returned 22 registered SPNs across several service classes.

| Service Class | Registered SPNs | Associated Function |
| --- | --- | --- |
| LDAP | 8 | Directory services |
| HOST | 5 | Host-associated services |
| TERMSRV | 2 | Remote Desktop Services |
| RestrictedKrbHost | 2 | Restricted host service identities |
| DNS | 1 | DNS service |
| GC | 1 | Global Catalog |
| RPC | 1 | Remote procedure call service identity |
| DFSR | 1 | Distributed File System Replication |
| AD Replication | 1 | Directory replication service identity |
| Total | 22 | |

Both LDAP service identities observed in the CLIENT01 ticket cache were present among the SPNs registered to DC01.

This establishes consistency between the cached service tickets and the service identities registered within Active Directory.

SPN registration does not independently establish that every associated service is currently running or accessible.

### SPN Ownership Validation

The ownership of a specific LDAP SPN was investigated using:

```powershell
setspn -Q ldap/dc01.corp.example.com
```

The query identified the following Active Directory object:

```text
CN=DC01,OU=Domain Controllers,DC=corp,DC=example,DC=com
```

![Active Directory SPN registration and ownership lookup](../../screenshots/networking/13-kerberos-spn-registration-and-lookup.png)

*Figure 5: SPN inventory and LDAP service identity lookup confirming registration to the DC01 computer account.*

The result establishes that the investigated LDAP SPN is registered to the expected domain controller computer account.

This provides additional context for the Kerberos service ticket events identifying `DC01$` as the target service account.

### Duplicate SPN Validation

Kerberos authentication depends on the ability to associate a requested service identity with the appropriate security principal.

Duplicate SPN registrations can introduce ambiguity and contribute to authentication failures.

The following command was executed to investigate duplicate SPNs:

```powershell
setspn -X
```

The investigation returned:

```text
found 0 group of duplicate SPNs.
```

![Duplicate Service Principal Name validation](../../screenshots/networking/14-kerberos-duplicate-spn-validation.png)

*Figure 6: Duplicate SPN investigation returning zero duplicate SPN groups within the domain.*

The result establishes that no duplicate SPN groups were identified within the investigated domain at the time of execution.

The command was executed using its default domain scope rather than an explicitly forest-wide search.

No SPN registrations were added, modified, or removed during this investigation.

## Security Considerations

Active Directory service discovery and authentication mechanisms provide essential enterprise functionality while introducing security dependencies that must be understood and monitored.

### DNS Integrity

Domain clients depend on accurate DNS records to locate directory and authentication services.

Incorrect or maliciously modified DNS records can disrupt service discovery or redirect clients toward unintended endpoints.

Successful DNS resolution alone does not establish the authenticity of the resulting service.

### Kerberos Ticket Security

Kerberos tickets represent authentication credentials and must be protected against unauthorized access and reuse.

Relevant security considerations include:

- Ticket theft and unauthorized ticket reuse.
- Excessive ticket lifetimes.
- Weak or legacy encryption configurations.
- Compromise of service account credentials.
- Inappropriate delegation configurations.

The observed AES-256 encryption provides evidence of the encryption selected for the examined authentication activity rather than a comprehensive assessment of domain-wide Kerberos security.

### SPN Security

SPN registration associates services with Active Directory security principals.

Incorrect registration, duplicate service identities, or compromised service accounts can affect authentication reliability and security.

Service accounts associated with SPNs may also be relevant to Kerberoasting investigations, particularly where account credentials are weak or insufficiently managed.

SPN inventory and ownership validation therefore contribute to both operational troubleshooting and security assessment.

### Authentication Monitoring

Events 4768 and 4769 provide useful visibility into Kerberos authentication activity.

Relevant monitoring considerations include:

- Unexpected authentication source addresses.
- Unusual authentication failure patterns.
- Unexpected service ticket requests.
- Unexpected or legacy encryption types.
- Abnormal service account activity.
- Authentication behavior inconsistent with established baselines.

Individual events must be interpreted within the context of expected account behavior, system configuration, and related authentication evidence.

A successful authentication event does not independently establish that the activity was authorized or benign.

## Diagnostic Methodology

The investigation establishes a structured approach to troubleshooting Active Directory discovery and authentication.

| Diagnostic Area | Command | Question Answered |
| --- | --- | --- |
| Client Network Configuration | Get-NetIPConfiguration | Is the client configured to reach domain infrastructure? |
| DNS Hostname Resolution | Resolve-DnsName | Can the domain controller hostname be resolved? |
| Service Connectivity | Test-NetConnection | Can a TCP connection be established to the service endpoint? |
| DNS Service Discovery | Resolve-DnsName -Type SRV | Are the expected service endpoints advertised? |
| Domain Controller Discovery | nltest /dsgetdc | Can the client locate a suitable domain controller? |
| Kerberos Ticket Cache | klist | Which authentication credentials are cached? |
| TGT Auditing | Get-WinEvent, Event 4768 | What TGT request activity was recorded? |
| Service Ticket Auditing | Get-WinEvent, Event 4769 | What service ticket request activity was recorded? |
| SPN Inventory | Get-ADComputer | Which service identities are registered? |
| SPN Ownership | setspn -Q | Which security principal owns the requested SPN? |
| Duplicate SPNs | setspn -X | Are duplicate service identities present within the domain? |

These diagnostic commands address complementary aspects of enterprise authentication.

A successful result at one stage does not independently establish successful operation at every subsequent stage.

Effective troubleshooting requires correlating multiple sources of evidence rather than relying on a single successful command.

## Validation Summary

| Validation | Result |
| --- | --- |
| DNS hostname resolution | Pass |
| LDAP TCP connectivity | Pass |
| LDAP DNS SRV record discovery | Pass |
| Kerberos DNS SRV record discovery | Pass |
| Domain-level LDAP SRV record discovery | Pass |
| DC-specific Kerberos SRV record discovery | Pass |
| CLIENT01 domain controller discovery | Pass |
| Kerberos TGT present in client cache | Pass |
| LDAP service tickets present in client cache | Pass |
| AES-256 encryption observed | Pass |
| TGT request correlated with Event 4768 | Pass |
| Service ticket activity correlated with Event 4769 | Pass |
| Cached LDAP service identities present in SPN inventory | Pass |
| LDAP SPN ownership validated | Pass |
| Duplicate SPN groups detected | None |
| Persistent configuration changes required | None |

## Scope and Limitations

This investigation examines selected Active Directory service discovery and authentication mechanisms within a single-domain, single-domain-controller lab environment.

The investigation does not include:

- Packet capture of DNS, LDAP, or Kerberos protocol exchanges.
- Comprehensive Active Directory service port validation.
- Independent LDAP bind and directory query testing.
- Verification that every issued service ticket was subsequently accepted by its associated service.
- Comprehensive Kerberos encryption policy assessment.
- Effective ticket lifetime policy inspection.
- Delegation configuration assessment.
- Forest-wide duplicate SPN investigation.
- Multi-domain or multi-site authentication testing.
- Comprehensive Active Directory vulnerability assessment.

Selected infrastructure identifiers have been redacted from the published screenshots.

Security event findings are summarized using relevant observed properties while omitting unnecessary identifiers, ticket hashes, and complete raw event records.

The results establish a functional and observable authentication baseline rather than a comprehensive security assessment.

## Conclusion

The investigation successfully validated Active Directory service discovery, domain controller discovery, Kerberos ticket issuance, and Service Principal Name registration within the ARGUS enterprise lab.

DNS service records correctly identified the LDAP and Kerberos endpoints hosted on DC01, and CLIENT01 successfully discovered the domain controller.

Client-side Kerberos ticket cache observations were correlated with domain controller Security events, providing complementary evidence of authentication and service ticket request activity.

SPN registration and ownership investigations further established consistency between the observed LDAP service tickets and the Active Directory security principal associated with those services.

The investigation demonstrates how network connectivity, service discovery, identity management, authentication, and security auditing work together within an enterprise environment.

These findings establish a foundation for subsequent authentication troubleshooting, security monitoring, access control validation, and enterprise infrastructure administration.