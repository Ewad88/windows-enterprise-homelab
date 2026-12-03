# Network Connectivity and Diagnostics

## Overview

This lab investigates network connectivity between the ARGUS Hyper-V host and the DC01 domain controller within the isolated enterprise lab environment.

Building upon the established network infrastructure baseline, this investigation examines IPv4 route selection, Address Resolution Protocol (ARP), neighbor cache behavior, ICMP reachability, and TCP service connectivity.

The objective is to develop a systematic troubleshooting methodology that distinguishes between network configuration, address resolution, host reachability, and application service availability.

## Objectives

- Examine IPv4 route selection and directly connected network communication.
- Investigate ARP and IPv4 neighbor cache behavior.
- Observe neighbor state transitions as virtual machine availability changes.
- Validate host reachability using ICMP.
- Validate TCP connectivity to an Active Directory service port.
- Verify DNS hostname resolution.
- Correlate diagnostic results with the OSI reference model.
- Establish a repeatable, evidence-based network troubleshooting methodology.

## Lab Environment

| Component | Configuration |
| --- | --- |
| Hypervisor | Microsoft Hyper-V |
| Host | ARGUS |
| Domain Controller | DC01 |
| Domain | corp.example.com |
| Virtual Switch | LAB-Internal |
| Switch Type | Internal |
| Network | 10.50.10.0/24 |
| ARGUS Lab Interface | 10.50.10.1 |
| DC01 | 10.50.10.10 |
| CLIENT01 | 10.50.10.20 |

The network infrastructure and virtual switch configuration are documented in the [Network Infrastructure Baseline](01-network-infrastructure-baseline.md).

## IPv4 Route Selection

### Diagnostic Question

Which network interface and route will ARGUS select when communicating with DC01?

Before investigating host reachability, it is important to establish whether the operating system has an appropriate route to the destination.

### Route Investigation

The following PowerShell command was executed on ARGUS:

```powershell
Find-NetRoute -RemoteIPAddress 10.50.10.10
```

Unlike a complete routing table inventory, `Find-NetRoute` identifies the preferred local IP address and route for reaching a specified remote destination.

The investigation returned the following relevant properties:

| Property | Observed Value |
| --- | --- |
| Source IP Address | 10.50.10.1 |
| Destination IP Address | 10.50.10.10 |
| Interface Alias | vEthernet (LAB-Internal) |
| Interface Index | 14 |
| Destination Prefix | 10.50.10.0/24 |
| Next Hop | 0.0.0.0 |
| Route Metric | 256 |
| Interface Metric | 15 |
| Combined Metric | 271 |

The selected route confirms that DC01 belongs to a directly connected IPv4 network.

A next-hop value of `0.0.0.0` indicates that an intermediate router is not required for this route.

### On-Link and Default Routes

Although both use the address notation `0.0.0.0`, an on-link next-hop value and a default destination prefix represent different routing concepts.

| Routing Property | Value | Interpretation |
| --- | --- | --- |
| DestinationPrefix | 10.50.10.0/24 | Matches destinations within the lab subnet |
| NextHop | 0.0.0.0 | Direct delivery through the associated interface |
| DestinationPrefix | 0.0.0.0/0 | Matches any IPv4 destination as a fallback |

Windows uses longest prefix matching when selecting an applicable route.

For example, traffic destined for `10.50.10.10` matches the directly connected `10.50.10.0/24` network more specifically than a default route.

Route and interface metrics are used to determine preference between otherwise eligible routes of equal prefix length.

Successful route selection does not independently establish that the destination is powered on, reachable, or accepting network connections.

**OSI Context:** Layer 3 — Network.

## Address Resolution Protocol

### Diagnostic Question

How does ARGUS determine the Layer 2 destination address required to communicate with DC01?

IPv4 addressing identifies the logical destination of network traffic. Ethernet communication additionally requires an appropriate destination MAC address.

For directly connected IPv4 hosts, ARP provides the mechanism for resolving an IPv4 address to a corresponding MAC address.

### Neighbor Cache Investigation

The IPv4 neighbor cache on ARGUS was examined using:

```powershell
Get-NetNeighbor -AddressFamily IPv4 -InterfaceIndex 14
```

The command was restricted to interface index 14, corresponding to the LAB-Internal virtual Ethernet adapter.

This prevented unrelated physical and virtual network interfaces from introducing unnecessary information into the investigation.

With DC01 powered off, its IPv4 neighbor entry was observed in an `Unreachable` state with an all-zero link-layer address.

DC01 was subsequently started using:

```powershell
Start-VM -Name DC01
```

The virtual machine state was verified using:

```powershell
Get-VM -Name DC01 | Select-Object Name, State
```

Following startup, the IPv4 neighbor cache was examined again.

DC01 was now associated with a valid MAC address, and its neighbor entry was observed in a `Stale` state.

![IPv4 neighbor discovery following DC01 startup](../../screenshots/networking/06-ipv4-neighbor-discovery.png)

*Figure 1: IPv4 neighbor discovery and MAC address resolution following DC01 startup.*

The resolved MAC address corresponded to the virtual network adapter assigned to DC01 in Hyper-V.

This establishes consistency between the hypervisor's virtual network adapter inventory and the operating system's IPv4 neighbor cache.

The specific ARP exchange responsible for populating the neighbor entry was not captured.

### Permanent Neighbor Entries

The neighbor cache also contained permanent entries associated with multicast and broadcast addresses.

These entries represent predefined network address mappings rather than individually discovered hosts.

Their presence should not be interpreted as evidence that additional virtual machines or physical devices are connected to LAB-Internal.

**OSI Context:** ARP operates at the boundary between Layer 2 (Data Link) and Layer 3 (Network), resolving logical IPv4 addresses to link-layer addresses.

## Neighbor Cache State Transitions

### Diagnostic Question

Does a populated neighbor cache entry establish that a destination is currently reachable?

A neighbor cache records address mappings and information about their reachability. A previously resolved MAC address does not necessarily indicate that the associated host remains available.

The following neighbor states were observed during the investigation:

| State | Interpretation |
| --- | --- |
| Unreachable | The system considers the neighbor unreachable |
| Stale | A link-layer address is known, but recent reachability has not been confirmed |
| Probe | The system is actively attempting to confirm neighbor reachability |
| Reachable | Recent reachability confirmation has been obtained |
| Permanent | A fixed mapping that does not undergo normal dynamic reachability aging |

### ICMP Reachability Testing

An ICMP Echo Request was initiated from ARGUS to DC01:

```powershell
ping 10.50.10.10
```

The test returned four successful replies with zero packet loss and response times of approximately 1 millisecond or less.

The IPv4 neighbor cache was examined at intervals during repeated connectivity testing.

The investigation captured the following progression:

```text
Stale -> Probe -> Reachable
```

![IPv4 neighbor cache state transitions during connectivity testing](../../screenshots/networking/07-ipv4-neighbor-state-transitions.png)

*Figure 2: Observed IPv4 neighbor cache state transitions during connectivity testing.*

These observations demonstrate that neighbor cache entries are dynamic and that Windows maintains reachability information in addition to IPv4-to-MAC address mappings.

Intermediate states may occur between observations. The captured results represent sampled neighbor cache states rather than a continuous record of every transition.

### ICMP Result Interpretation

| Property | Observed Result |
| --- | --- |
| Destination | 10.50.10.10 |
| Requests Sent | 4 |
| Replies Received | 4 |
| Packet Loss | 0% |
| Response Time | Approximately 1 ms or less |
| Reply TTL | 128 |

The successful replies establish bidirectional IPv4 communication for the tested ICMP traffic between ARGUS and DC01.

The observed latency and TTL are consistent with communication across a directly connected virtual network.

However, TTL and response time alone do not establish the exact network path.

Successful ICMP communication also does not establish that TCP or UDP application services are available.

**OSI Context:** Layer 3 — Network.

## TCP Service Connectivity

### Diagnostic Question

Can ARGUS establish a TCP connection to a specific service hosted by DC01?

Host reachability and service availability are separate diagnostic questions.

A system may respond successfully to ICMP while a particular TCP service is stopped, incorrectly configured, or blocked by a firewall.

To investigate service-level connectivity, the LDAP service port was selected as a known Active Directory endpoint.

The following command was executed from ARGUS:

```powershell
Test-NetConnection -ComputerName 10.50.10.10 -Port 389
```

The investigation returned the following relevant results:

| Property | Observed Value |
| --- | --- |
| Remote Address | 10.50.10.10 |
| Remote Port | 389 |
| Interface Alias | vEthernet (LAB-Internal) |
| Source Address | 10.50.10.1 |
| TcpTestSucceeded | True |

The successful TCP test establishes that ARGUS was able to initiate a TCP connection to port 389 on DC01.

The selected source address and interface were consistent with the earlier route selection investigation.

This result confirms transport-layer connectivity to the tested endpoint. It does not independently validate LDAP authentication, directory queries, authorization, or application-level service functionality.

**OSI Context:** Layer 4 — Transport.

## DNS Hostname Resolution

### Diagnostic Question

Can ARGUS resolve the domain controller's fully qualified domain name using the DNS service hosted on DC01?

Direct IP connectivity establishes communication with a known address, but enterprise services frequently depend on DNS-based hostname resolution and service discovery.

The following DNS query was executed from ARGUS:

```powershell
Resolve-DnsName -Name dc01.corp.example.com -Server 10.50.10.10
```

Specifying the DNS server explicitly ensures that the investigation targets the DNS service hosted on DC01 rather than relying on the host's normal DNS server configuration.

The query returned the following result:

| Property | Observed Value |
| --- | --- |
| Name | dc01.corp.example.com |
| Record Type | A |
| TTL | 3600 seconds |
| Section | Answer |
| IPv4 Address | 10.50.10.10 |

![LDAP TCP connectivity and DNS hostname resolution](../../screenshots/networking/09-ldap-connectivity-and-dns-resolution.png)

*Figure 3: Successful TCP connectivity to port 389 and DNS A record resolution for DC01.*

The returned DNS A record correctly associates the domain controller's fully qualified domain name with its configured IPv4 address.

This establishes successful hostname resolution using the explicitly selected DNS server.

Active Directory DNS service records, domain controller discovery, and Kerberos authentication are examined separately in the subsequent Active Directory service discovery investigation.

**OSI Context:** Layer 7 — Application.

## OSI-Based Troubleshooting Methodology

The investigation demonstrates the value of examining network behavior progressively rather than immediately assuming that a connectivity failure originates from an application or firewall.

| Diagnostic Area | OSI Context | Diagnostic Command | Question Answered |
| --- | --- | --- | --- |
| Virtual Network Adapter | Layer 2 | Get-NetAdapter | Is the expected network interface available? |
| IPv4 Configuration | Layer 3 | Get-NetIPConfiguration | Is the interface configured appropriately? |
| Route Selection | Layer 3 | Find-NetRoute | Which route and interface will be selected? |
| Address Resolution | Layers 2–3 | Get-NetNeighbor | Is the destination's link-layer address known? |
| Host Reachability | Layer 3 | ping | Can the destination exchange ICMP traffic? |
| TCP Connectivity | Layer 4 | Test-NetConnection | Can a TCP connection be established to the specified port? |
| Hostname Resolution | Layer 7 | Resolve-DnsName | Can the DNS server resolve the requested hostname? |

These diagnostic commands are complementary rather than interchangeable.

Each examines a different aspect of network communication and contributes evidence toward identifying the source of a connectivity problem.

The following represents a logical troubleshooting progression:

```text
Network Interface
        |
        v
IP Configuration and Route Selection
        |
        v
Link-Layer Address Resolution
        |
        v
IP Reachability
        |
        v
Transport-Layer Connectivity
        |
        v
Application-Layer Validation
```

This progression is a diagnostic framework rather than a mandatory sequence of tests.

For example, an unsuccessful ICMP test does not necessarily prevent successful TCP communication when firewall policy permits the required TCP service but blocks ICMP Echo Requests.

Diagnostic results must therefore be interpreted in the context of the expected network behavior and applicable security policies.

## Security Considerations

Network diagnostic information provides valuable insight into system configuration and service availability.

From a security perspective, the same information may also reveal network topology, host addressing, accessible services, and infrastructure identifiers.

The following considerations apply to this investigation:

- A populated neighbor cache does not establish host identity or trustworthiness.
- ARP does not inherently authenticate IPv4-to-MAC address mappings.
- Successful ICMP communication does not establish that application services are authorized or secure.
- An accessible TCP port does not independently validate application authentication or authorization.
- Successful DNS resolution does not independently establish the authenticity or security of an application endpoint.
- Firewall policies may intentionally restrict diagnostic traffic while permitting required enterprise services.

No persistent network configuration or firewall policy changes were required during this investigation.

Selected infrastructure identifiers have been redacted from the published screenshots while preserving the relevant diagnostic commands, observations, and results.

## Validation Summary

| Validation | Result |
| --- | --- |
| Appropriate IPv4 route selected | Pass |
| Expected source interface selected | Pass |
| DC01 MAC address resolved | Pass |
| Neighbor cache state transitions observed | Pass |
| ICMP communication from ARGUS to DC01 | Pass |
| TCP connectivity to port 389 | Pass |
| DNS A record resolution | Pass |
| Persistent network configuration changes required | None |

## Scope and Limitations

This investigation validates specific IPv4 communication paths and diagnostic observations within the LAB-Internal virtual network.

The investigation does not include:

- Packet capture or protocol-level inspection of ARP exchanges.
- Continuous monitoring of every neighbor cache state transition.
- Comprehensive TCP or UDP port enumeration.
- Application-level LDAP authentication or directory query validation.
- Comprehensive IPv6 connectivity testing.
- Complete firewall policy or network isolation validation.

Successful results apply to the tested source, destination, protocol, and network conditions at the time of the investigation.

## Conclusion

The investigation successfully established network connectivity between ARGUS and DC01 through a combination of route selection analysis, IPv4 neighbor discovery, ICMP testing, TCP connectivity validation, and DNS hostname resolution.

The observed results demonstrate how multiple networking mechanisms contribute to successful enterprise communication.

More importantly, the investigation establishes a structured troubleshooting methodology in which each diagnostic command addresses a specific question and provides evidence that can be correlated with observations from other layers of the network stack.

This methodology provides a foundation for subsequent Active Directory service discovery, authentication analysis, and network security validation.