# Network Isolation and Firewall Validation

## Overview

This lab investigates network isolation, IPv4 routing restrictions, and Windows Defender Firewall behavior within the ARGUS Hyper-V enterprise environment.

Building upon the established network infrastructure and connectivity baselines, the investigation examines unsuccessful ICMP communication between DC01 and ARGUS, identifies the contributing firewall policy, and validates the findings through a temporary, narrowly scoped firewall exception.

The investigation also examines external IPv4 connectivity from DC01 to evaluate the routing restrictions associated with the isolated lab network.

The objective is to distinguish between network segmentation, routing limitations, and firewall filtering while demonstrating a controlled troubleshooting and configuration rollback methodology.

## Objectives

- Establish the baseline connectivity behavior between DC01 and ARGUS.
- Examine IPv4 neighbor cache entries associated with unsuccessful communication.
- Investigate effective Windows Defender Firewall rules associated with ICMPv4.
- Implement a temporary, narrowly scoped firewall exception.
- Validate the effect of the firewall exception through functional testing.
- Remove the temporary exception and verify restoration of baseline behavior.
- Investigate external IPv4 connectivity from DC01.
- Distinguish between network-layer routing limitations and firewall filtering.
- Document the security implications and limitations of the observed network isolation.

## Lab Environment

| Component | Configuration |
| --- | --- |
| Hypervisor | Microsoft Hyper-V |
| Host | ARGUS |
| Domain Controller | DC01 |
| Active Directory Domain | corp.example.com |
| Virtual Switch | LAB-Internal |
| Switch Type | Internal |
| Lab Network | 10.50.10.0/24 |
| Host Lab Address | 10.50.10.1 |
| Domain Controller Address | 10.50.10.10 |
| DC01 Default Gateway | Not configured |
| Host Lab Firewall Profile | Public |
| External Test Destination | 1.1.1.1 |

DC01 was running during the investigation. CLIENT01 and the recovery virtual machines remained powered off.

The underlying infrastructure, routing configuration, and previous connectivity investigations are documented in:

- [Network Infrastructure Baseline](01-network-infrastructure-baseline.md)
- [Network Connectivity and Diagnostics](02-network-connectivity-and-diagnostics.md)
- [Active Directory Service Discovery](03-active-directory-service-discovery.md)

## Network Isolation Architecture

### Diagnostic Question

Which mechanisms restrict communication between the lab environment and external networks?

The ARGUS environment incorporates several distinct network control mechanisms.

| Mechanism | Function |
| --- | --- |
| Virtual Switch Segmentation | Establishes separate Layer 2 network segments |
| IPv4 Routing | Determines available paths to destination networks |
| IP Forwarding | Controls whether traffic can be forwarded between interfaces |
| Firewall Filtering | Controls which network traffic is permitted or blocked |
| NAT | Translates network addresses when configured |

These mechanisms address different aspects of network communication and should not be treated as interchangeable.

### Virtual Switch Boundaries

The previously established Hyper-V switch inventory identified three virtual switches.

| Virtual Switch | Type | Purpose |
| --- | --- | --- |
| LAB-Internal | Internal | Enterprise lab communication between virtual machines and ARGUS |
| RECOVERY-PRIVATE | Private | Isolated virtual machine recovery testing |
| Default Switch | Internal | Windows-managed virtual machine connectivity |

No external Hyper-V virtual switches were present during the infrastructure baseline investigation.

DC01 and CLIENT01 are associated with LAB-Internal rather than the Windows-managed Default Switch.

The Internal switch permits communication between connected virtual machines and the management operating system without directly bridging the virtual machines onto the physical network.

An Internal switch does not inherently guarantee complete network isolation because additional host routing, forwarding, NAT, or proxy functionality could provide connectivity beyond the virtual network.

### IPv4 Routing and Forwarding Baseline

Previous investigations established the following relevant configuration properties:

| Property | Observed Result |
| --- | --- |
| DC01 IPv4 Network | 10.50.10.0/24 |
| DC01 Default IPv4 Route | Not present |
| ARGUS IPv4 Forwarding | Disabled on all examined IPv4 interfaces |
| Get-NetNat Inventory | No objects returned |
| LAB-Internal Physical Adapter Binding | None |

The absence of objects returned by `Get-NetNat` establishes that no NAT objects were visible through that command at the time of execution.

It does not independently establish that all forms of NAT or Windows-managed network translation are absent from the host.

The Windows-managed Default Switch operates separately from LAB-Internal and can provide managed connectivity to virtual machines connected to it.

These findings establish the configuration baseline for the subsequent functional isolation tests.

**OSI Context:** Layer 2 (Data Link) and Layer 3 (Network).

## Baseline ICMP Connectivity

### Diagnostic Question

Can DC01 successfully communicate with the ARGUS management operating system using ICMPv4 Echo Requests?

The following command was executed from DC01:

```powershell
ping 10.50.10.1
```

The command returned four unsuccessful Echo Requests.

```text
Request timed out.
Request timed out.
Request timed out.
Request timed out.
```

The resulting packet statistics were:

| Property | Observed Result |
| --- | --- |
| Destination | 10.50.10.1 |
| Packets Sent | 4 |
| Packets Received | 0 |
| Packets Lost | 4 |
| Packet Loss | 100% |

The unsuccessful ping establishes that DC01 did not receive ICMP Echo Replies from ARGUS during the test.

It does not independently establish that ARGUS is offline or that all communication between the systems is unavailable.

Both systems reside on the same directly connected IPv4 subnet, and previous investigations established successful communication from ARGUS to DC01.

The observed behavior therefore required further investigation rather than an immediate conclusion that the virtual network was unavailable.

## IPv4 Neighbor Cache Investigation

### Diagnostic Question

Does DC01 have an existing link-layer address association for the ARGUS lab interface?

The following command was executed from DC01:

```powershell
Get-NetNeighbor -IPAddress 10.50.10.1
```

The relevant neighbor entry contained the following properties:

| Property | Observed Result |
| --- | --- |
| IPAddress | 10.50.10.1 |
| InterfaceIndex | 4 |
| LinkLayerAddress | Resolved Ethernet MAC address |
| State | Stale |
| PolicyStore | ActiveStore |

The neighbor cache contained a resolved link-layer address associated with the ARGUS lab interface.

The `Stale` state indicates that a previously established address association exists but that recent reachability confirmation is unavailable.

This observation is consistent with previous address resolution between the systems.

However, the presence of a cached MAC address does not independently establish current bidirectional connectivity or successful delivery of the unsuccessful ICMP Echo Requests.

The underlying ARP exchanges were not captured during this investigation.

### Diagnostic Interpretation

The combined observations established the following:

- DC01 and ARGUS reside on the same IPv4 subnet.
- DC01 has an on-link route covering the ARGUS lab address.
- DC01 has an existing neighbor cache entry for ARGUS.
- ICMP Echo Replies were not received.

A missing default gateway is not required to explain communication failure between these directly connected systems.

These findings justified investigating host-level traffic filtering as a potential contributing factor.

**OSI Context:** Layer 2 address resolution and Layer 3 connectivity.

## Windows Defender Firewall Investigation

### Diagnostic Question

Does the effective firewall policy on ARGUS permit inbound ICMPv4 Echo Requests?

Windows Defender Firewall maintains rule properties and associated filter objects that collectively determine how network traffic is evaluated.

The following command was executed from an elevated PowerShell session on ARGUS:

```powershell
Get-NetFirewallPortFilter -PolicyStore ActiveStore | Where-Object Protocol -eq ICMPv4 | Get-NetFirewallRule | Format-Table DisplayName, Enabled, Profile, Direction, Action
```

The command examines effective firewall protocol filters, identifies filters associated with ICMPv4, retrieves their corresponding firewall rules, and displays relevant rule properties.

### PowerShell Pipeline Interpretation

| Pipeline Component | Function |
| --- | --- |
| Get-NetFirewallPortFilter | Retrieves firewall protocol and port filter objects |
| -PolicyStore ActiveStore | Examines the currently effective policy store |
| Where-Object Protocol -eq ICMPv4 | Selects filters associated with ICMPv4 |
| Get-NetFirewallRule | Retrieves the associated firewall rule objects |
| Format-Table | Displays selected properties in a tabular format |

The pipeline demonstrates the relationship between firewall rule objects and their associated filter objects.

Protocol information is examined through the filter objects rather than relying exclusively on the firewall rule display names.

### Observed Firewall Rules

![Effective ICMPv4 firewall rule investigation on ARGUS](../../screenshots/networking/15-icmpv4-firewall-rule-investigation.png)

*Figure 1: Effective Windows Defender Firewall rules associated with ICMPv4, including disabled Echo Request rules.*

The investigation identified an enabled inbound Core Networking rule associated with ICMPv4 Destination Unreachable — Fragmentation Needed traffic.

The displayed ICMPv4 Echo Request rules were disabled.

This distinction is important because ICMP supports multiple message types rather than exclusively providing ping functionality.

| ICMPv4 Message | Type | Function |
| --- | --- | --- |
| Echo Reply | 0 | Response to an Echo Request |
| Destination Unreachable | 3 | Reports certain delivery failures |
| Echo Request | 8 | Requests an Echo Reply |
| Time Exceeded | 11 | Reports expiration of packet lifetime or related conditions |

The enabled Destination Unreachable rule does not independently permit inbound Echo Requests.

ICMP does not use TCP or UDP port numbers. ICMP filtering can instead distinguish between protocol message types and codes.

### Diagnostic Hypothesis

The observed connectivity failure was consistent with inbound ICMPv4 Echo Requests being blocked by Windows Defender Firewall on ARGUS.

A controlled firewall exception was selected to test this hypothesis without disabling the firewall or broadly modifying the existing security policy.

The firewall rule inventory provided supporting evidence for the hypothesis. Functional testing was required to establish the effect of the proposed exception.

**OSI Context:** Layer 3 protocol filtering.

## Controlled Firewall Exception

### Diagnostic Question

Does permitting narrowly scoped inbound ICMPv4 Echo Requests restore communication from DC01 to ARGUS?

A temporary firewall exception was created on ARGUS to permit the specific traffic required for the validation test.

### Change Scope

| Rule Property | Configuration |
| --- | --- |
| Display Name | LAB - Temporary ICMPv4 Validation |
| Direction | Inbound |
| Action | Allow |
| Protocol | ICMPv4 |
| ICMP Type | 8 — Echo Request |
| Firewall Profile | Public |
| Interface | vEthernet (LAB-Internal) |
| Local Address | 10.50.10.1 |
| Remote Address | 10.50.10.10 |

The exception was deliberately restricted to the lab interface, the relevant firewall profile, the ARGUS lab address, the DC01 source address, and the required ICMP message type.

The firewall remained enabled throughout the investigation.

### Temporary Rule Creation

The temporary exception was created using `New-NetFirewallRule` with the following configuration:

```powershell
New-NetFirewallRule -DisplayName "LAB - Temporary ICMPv4 Validation" -Direction Inbound -Action Allow -Protocol ICMPv4 -IcmpType 8 -Profile Public -InterfaceAlias "vEthernet (LAB-Internal)" -LocalAddress 10.50.10.1 -RemoteAddress 10.50.10.10
```

The resulting firewall rule reported the following relevant properties:

| Property | Observed Result |
| --- | --- |
| Enabled | True |
| Profile | Public |
| Direction | Inbound |
| Action | Allow |
| PrimaryStatus | OK |
| PolicyStoreSource | PersistentStore |
| PolicyStoreSourceType | Local |

The rule was created in the local persistent policy store.

Although intended for temporary validation, the rule would remain configured until explicitly removed.

This distinction reinforces the importance of a documented rollback procedure when introducing diagnostic firewall exceptions.

### Firewall Exception Validation

Following creation of the temporary exception, the connectivity test was repeated from DC01:

```powershell
ping 10.50.10.1
```

The repeated test returned four successful Echo Replies.

| Property | Observed Result |
| --- | --- |
| Destination | 10.50.10.1 |
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |
| Reply Size | 32 bytes |
| Response Time | Less than 1 ms |
| TTL | 128 |

![Successful ICMPv4 connectivity following temporary firewall exception](../../screenshots/networking/16-icmpv4-firewall-exception-validation.png)

*Figure 2: Baseline ICMP failure, neighbor cache inspection, and successful connectivity following creation of the temporary firewall exception.*

The transition from unsuccessful to successful ICMP communication provides strong evidence that the firewall policy was responsible for the original observed connectivity behavior.

No changes to the virtual switch configuration, IPv4 addressing, or routing configuration were required to restore ICMP communication.

The successful response time and TTL are consistent with communication across the directly connected virtual network.

These values do not independently establish the exact packet path or number of traversed devices.

## Firewall Rollback and Revalidation

### Diagnostic Question

Does removing the temporary firewall exception restore the original connectivity behavior?

The temporary firewall rule was removed from ARGUS using:

```powershell
Remove-NetFirewallRule -DisplayName "LAB - Temporary ICMPv4 Validation"
```

Following removal of the exception, the connectivity test was repeated from DC01:

```powershell
ping 10.50.10.1
```

The test again returned four unsuccessful Echo Requests with 100% packet loss.

![ICMPv4 connectivity failure following firewall exception removal](../../screenshots/networking/17-icmpv4-firewall-rollback-validation.png)

*Figure 3: Restoration of baseline ICMPv4 connectivity behavior following removal of the temporary firewall exception.*

### Before, During, and After Comparison

| Investigation Stage | Temporary Rule | Replies Received | Packet Loss |
| --- | --- | --- | --- |
| Baseline | Absent | 0 of 4 | 100% |
| Controlled Exception | Present | 4 of 4 | 0% |
| Rollback | Removed | 0 of 4 | 100% |

The before, during, and after results establish a repeatable relationship between the temporary firewall exception and the observed ICMP connectivity behavior.

The return to baseline behavior following removal of the exception strengthens the original diagnostic hypothesis.

No permanent firewall exception was retained.

The investigation validated restoration of the tested ICMP behavior rather than performing a comprehensive comparison of every firewall configuration property.

## External IPv4 Connectivity Validation

### Diagnostic Question

Can DC01 reach an external IPv4 destination using its existing network and routing configuration?

The following command was executed from DC01:

```powershell
ping 1.1.1.1
```

The command returned:

```text
PING: transmit failed. General failure.
PING: transmit failed. General failure.
PING: transmit failed. General failure.
PING: transmit failed. General failure.
```

The resulting packet statistics were:

| Property | Observed Result |
| --- | --- |
| Destination | 1.1.1.1 |
| Packets Sent | 4 |
| Packets Received | 0 |
| Packets Lost | 4 |
| Packet Loss | 100% |
| Error | Transmit failed. General failure. |

![Unsuccessful external IPv4 connectivity from DC01](../../screenshots/networking/18-dc01-external-connectivity-validation.png)

*Figure 4: Unsuccessful external IPv4 connectivity test from DC01 returning local transmit failure messages.*

### Routing Table Correlation

The DC01 IPv4 routing table was previously examined using:

```powershell
Get-NetRoute -AddressFamily IPv4
```

The routing table contained directly connected network routes, local host routes, loopback routes, multicast routes, and broadcast routes.

No default IPv4 route was present.

The destination `1.1.1.1` does not belong to the directly connected lab network or any other observed destination prefix in the DC01 IPv4 routing table.

Consequently, the observed routing configuration did not provide an applicable IPv4 route to the external test destination.

The transmit failure messages are consistent with this routing limitation.

The use of a literal IPv4 destination also removes DNS hostname resolution as a dependency of this particular test.

No packet capture was performed to independently establish whether any traffic associated with the attempted communication reached a network interface.

### Comparison of Connectivity Failures

The two unsuccessful connectivity tests produced different error messages and were associated with different underlying conditions.

| Property | Local Connectivity Test | External Connectivity Test |
| --- | --- | --- |
| Destination | 10.50.10.1 | 1.1.1.1 |
| Destination Scope | Directly connected subnet | External IPv4 address |
| Applicable Route | Present | Not present |
| Error | Request timed out | Transmit failed. General failure. |
| Supporting Evidence | Firewall exception and rollback | IPv4 routing table |
| Diagnostic Finding | Host firewall filtering | Consistent with missing applicable route |

The distinction demonstrates why unsuccessful ping results must be interpreted alongside network configuration, routing information, and firewall policy.

A timeout indicates that an expected response was not received within the permitted interval.

A transmit failure indicates that the local system reported a problem attempting to transmit the requested traffic.

Neither error message independently identifies every possible underlying cause.

In this investigation, the supporting configuration evidence and controlled firewall test allowed the two failure conditions to be distinguished.

**OSI Context:** Layer 3 — Network.

## Security Considerations

### Network Segmentation

Separating virtual machines into distinct virtual switch environments reduces unintended connectivity between lab workloads, recovery systems, and other network segments.

The LAB-Internal and RECOVERY-PRIVATE switches serve different operational purposes.

Maintaining these boundaries is particularly important during recovery testing, where duplicate system identities or restored domain controllers could introduce conflicts if connected to the production lab network.

Virtual switch segmentation should be evaluated alongside routing, forwarding, firewall policy, and other potential communication paths.

### Least Privilege Firewall Configuration

The temporary firewall exception demonstrates the application of least privilege to network traffic filtering.

Rather than disabling Windows Defender Firewall or permitting unrestricted ICMP traffic, the exception was limited to the specific communication required for the investigation.

The restrictions included:

- Inbound traffic only.
- ICMPv4 Echo Requests only.
- The LAB-Internal host interface.
- The Public firewall profile.
- The DC01 source IPv4 address.
- The ARGUS lab destination IPv4 address.

This approach minimizes unnecessary exposure while allowing a specific diagnostic hypothesis to be tested.

### Firewall Profiles

Windows Defender Firewall supports Domain, Private, and Public profiles.

The applicable profile is determined by the network classification of the relevant connection.

The ARGUS lab interface used the Public profile during the investigation.

A virtual switch being internal does not inherently mean that Windows classifies the associated connection using the Private firewall profile.

Hyper-V switch types and Windows Defender Firewall profiles represent separate configuration concepts.

### ICMP Filtering

ICMP supports essential network diagnostic and control functions.

Blocking Echo Requests can limit some forms of basic host discovery but does not establish that a system is unreachable through other protocols.

Other ICMP message types support important network operations, including error reporting and Path MTU Discovery.

Firewall policy should therefore distinguish between required and unnecessary ICMP traffic rather than treating all ICMP messages as equivalent.

### Routing Restrictions

The absence of a default route limits communication with destinations that do not match another available routing table entry.

However, the absence of a default route is not equivalent to a firewall policy.

Additional static routes, forwarding configuration, NAT, or other communication mechanisms could alter the effective connectivity of the environment.

The observed routing restrictions must therefore be interpreted within the scope of the current configuration.

### Controlled Change Management

Temporary diagnostic changes can introduce unintended persistent exposure if they are not removed after testing.

The firewall investigation demonstrates several important operational practices:

- Establish and document baseline behavior before making changes.
- Define the expected result of the proposed change.
- Restrict the change to the minimum required scope.
- Validate the resulting behavior.
- Remove temporary configuration changes.
- Repeat the original test to verify rollback.

These practices support repeatable troubleshooting, reduce configuration drift, and improve confidence in diagnostic conclusions.

## Diagnostic Methodology

The investigation establishes a structured approach to differentiating network connectivity failures.

| Diagnostic Area | Command | Question Answered |
| --- | --- | --- |
| Network Configuration | Get-NetIPConfiguration | Is the interface configured as expected? |
| Routing | Get-NetRoute | Does an applicable destination route exist? |
| Route Selection | Find-NetRoute | Which interface and route would be selected? |
| Neighbor Discovery | Get-NetNeighbor | Is a link-layer address association available? |
| ICMP Connectivity | ping | Is an ICMP Echo Reply received? |
| Firewall Protocol Filters | Get-NetFirewallPortFilter | Which filters apply to the investigated protocol? |
| Effective Firewall Rules | Get-NetFirewallRule | Which associated rules are present in the effective policy? |
| Controlled Exception | New-NetFirewallRule | Does permitting the specific traffic change the observed behavior? |
| Rollback | Remove-NetFirewallRule | Can the temporary exception be removed? |
| Functional Revalidation | ping | Has the original connectivity behavior returned? |

The commands address different aspects of network communication and should be selected according to the diagnostic question being investigated.

### Troubleshooting Decision Process

```text
Unsuccessful Connectivity Test
             |
             v
Examine Interface Configuration
             |
             v
Does an Applicable Route Exist?
             |
       +-----+-----+
       |           |
      No          Yes
       |           |
       v           v
Investigate     Examine Next-Hop
Routing         Neighbor Resolution
                   |
                   v
             Examine Firewall
             and Service Policy
                   |
                   v
             Controlled Validation
                   |
                   v
             Rollback and Retest
```

This decision process represents a simplified diagnostic framework rather than an exhaustive troubleshooting procedure.

Additional investigation may be required when symptoms involve remote routing, asymmetric communication, service availability, application behavior, or multiple security controls.

## Validation Summary

| Validation | Result |
| --- | --- |
| Baseline DC01-to-ARGUS ICMP failure reproduced | Pass |
| Existing IPv4 neighbor association identified | Pass |
| Effective ICMPv4 firewall rules examined | Pass |
| Disabled Echo Request rules identified | Pass |
| Narrowly scoped firewall exception created | Pass |
| ICMP connectivity restored during exception | Pass |
| Temporary firewall exception removed | Pass |
| Original ICMP behavior restored | Pass |
| External IPv4 connectivity restriction observed | Pass |
| External transmit failure correlated with routing baseline | Pass |
| Permanent firewall exception retained | None |
| Virtual switch or routing configuration changes | None |

A passing validation indicates that the intended diagnostic observation or expected test result was established.

For isolation and filtering tests, unsuccessful network communication may represent the expected and successful validation outcome.

## Scope and Limitations

This investigation examines selected IPv4 connectivity, routing, and firewall behavior within the ARGUS Hyper-V environment.

The investigation does not include:

- Packet capture of ARP or ICMP protocol exchanges.
- Comprehensive IPv6 connectivity and routing assessment.
- Exhaustive testing of all external IPv4 destinations.
- Comprehensive TCP and UDP egress testing.
- Independent assessment of every NAT, proxy, or Internet Connection Sharing mechanism.
- Complete firewall policy export and configuration comparison.
- Comprehensive validation of all host-accessible services.
- Firewall bypass or network penetration testing.
- Verification of complete isolation across every possible communication path.

Selected infrastructure identifiers have been redacted from the published screenshots.

The observed results establish specific network connectivity restrictions and firewall behavior under the tested configuration.

They do not constitute proof of complete network isolation or a comprehensive network security assessment.

## Conclusion

The investigation successfully distinguished between local firewall filtering and external IPv4 routing limitations within the ARGUS enterprise lab.

Baseline ICMP connectivity from DC01 to ARGUS was unsuccessful despite the presence of a directly connected route and an existing neighbor cache entry.

Investigation of the effective Windows Defender Firewall policy identified disabled ICMPv4 Echo Request rules.

Creation of a narrowly scoped temporary firewall exception restored ICMP connectivity, and subsequent removal of the exception restored the original behavior.

External IPv4 connectivity testing returned local transmit failure messages consistent with the absence of an applicable destination route.

The investigation demonstrates a structured approach to network troubleshooting through baseline establishment, evidence collection, hypothesis development, controlled configuration changes, functional validation, and rollback.

These findings establish a foundation for subsequent enterprise network administration, firewall policy management, security monitoring, and infrastructure troubleshooting.