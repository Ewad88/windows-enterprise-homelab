# Network Infrastructure Baseline

## Overview

This lab establishes and validates the network infrastructure baseline of the ARGUS Windows enterprise homelab.

The environment utilizes Microsoft Hyper-V virtual networking to provide a dedicated Active Directory network, separate recovery infrastructure, and controlled separation from the physical host network.

The objective is to understand and document the underlying network architecture before performing higher-layer connectivity, service discovery, authentication, and security validation.

**Lab period:** November 25 – December 2, 2026

## Objectives

- Inventory physical and virtual network adapters.
- Identify Hyper-V virtual switch types and VM associations.
- Validate IPv4 addressing and subnet boundaries.
- Examine dynamic MAC address allocation.
- Verify virtual machine VLAN configuration.
- Inspect host IPv4 forwarding and NAT configuration.
- Validate the domain controller IPv4 routing table.
- Establish a repeatable network infrastructure baseline.

## Environment

| Component | Configuration |
| --- | --- |
| Hypervisor | Microsoft Hyper-V |
| Physical host | ARGUS |
| Host operating system | Windows 11 Pro |
| Domain controller | DC01 |
| Client workstation | CLIENT01 |
| Active Directory domain | corp.example.com |
| NetBIOS domain | CORP |
| Lab subnet | 10.50.10.0/24 |
| Management shell | PowerShell |

## Hyper-V Network Architecture

Hyper-V provides three primary virtual switch types:

| Switch Type | Communication Scope |
| --- | --- |
| External | Virtual machines, physical host when configured, and external physical network |
| Internal | Virtual machines and the physical host |
| Private | Virtual machines connected to the same private switch |

The ARGUS environment utilizes separate virtual switches to establish distinct Layer 2 network segments.

### Virtual Switch Inventory

The following command was executed on ARGUS:

```powershell
Get-VMSwitch
```

The virtual switch inventory identified the following configuration:

| Virtual Switch | Type | Purpose |
| --- | --- | --- |
| LAB-Internal | Internal | Enterprise domain network |
| RECOVERY-PRIVATE | Private | Isolated VM recovery testing |
| Default Switch | Internal | Windows-managed virtual networking |

No external Hyper-V virtual switches were identified.

Virtual network adapter associations were examined using:

```powershell
Get-VMNetworkAdapter -All
```

### Observed Network Associations

| System | Virtual Switch |
| --- | --- |
| ARGUS management adapter | LAB-Internal |
| ARGUS Default Switch adapter | Default Switch |
| DC01 | LAB-Internal |
| CLIENT01 | LAB-Internal |
| DC01-RECOVERY | RECOVERY-PRIVATE |
| CLIENT01-RECOVERY | Disconnected |

Neither production lab virtual machine was connected to the Default Switch.

![Hyper-V switch and adapter inventory](../../screenshots/networking/01-hyperv-switch-and-adapter-inventory.png)

*Figure 1: Hyper-V virtual switch inventory and virtual machine network adapter associations.*

## Host Network Adapter Inventory

**OSI context:** Layers 1 and 2 — Physical and Data Link

Physical and virtual network adapters were enumerated on ARGUS using:

```powershell
Get-NetAdapter
```

The inventory identified three active network adapters:

| Interface | Type | Status |
| --- | --- | --- |
| vEthernet (LAB-Internal) | Virtual Ethernet | Up |
| vEthernet (Default Switch) | Virtual Ethernet | Up |
| Wi-Fi 2 | Physical wireless | Up |

The remaining physical Ethernet and Bluetooth network adapters were disconnected.

Both Hyper-V virtual Ethernet adapters reported a nominal link speed of 10 Gbps. This represents the virtual adapter link speed rather than measured physical network throughput.

![Host network adapter inventory](../../screenshots/networking/02-host-network-adapter-inventory.png)

*Figure 2: ARGUS physical and virtual network adapter inventory.*

## IPv4 Addressing and Subnet Configuration

**OSI context:** Layer 3 — Network

Host IP configuration was examined using:

```powershell
Get-NetIPConfiguration
```

Additional IPv4 address properties were inspected using:

```powershell
Get-NetIPAddress -AddressFamily IPv4
```

### Enterprise Lab Addressing

| System | IPv4 Address | Prefix |
| --- | --- | --- |
| ARGUS LAB-Internal | 10.50.10.1 | /24 |
| DC01 | 10.50.10.10 | /24 |
| CLIENT01 | 10.50.10.20 | /24 |

### Subnet Characteristics

| Property | Value |
| --- | --- |
| Network address | 10.50.10.0 |
| Subnet mask | 255.255.255.0 |
| CIDR prefix | /24 |
| First usable address | 10.50.10.1 |
| Last usable address | 10.50.10.254 |
| Broadcast address | 10.50.10.255 |
| Total addresses | 256 |
| Usable host addresses | 254 |

The enterprise lab uses static IPv4 addressing to provide predictable infrastructure and service availability.

The LAB-Internal host adapter does not have a configured default gateway. The physical host maintains its external network connectivity through a separate wireless interface.

DC01 and CLIENT01 operate within the dedicated lab subnet without configured default gateways.

![Host IP configuration](../../screenshots/networking/03-host-ip-configuration.png)

*Figure 3: Host IPv4 addressing and network interface configuration.*

## Hyper-V MAC Address Allocation

**OSI context:** Layer 2 — Data Link

Media Access Control (MAC) addresses identify network interfaces within a Layer 2 network segment.

Hyper-V maintains a configurable MAC address allocation pool for dynamically assigned virtual network adapters.

The allocation range was inspected using:

```powershell
Get-VMHost | Format-List MacAddressMinimum, MacAddressMaximum
```

The configured allocation range contained 256 possible MAC addresses.

The observed addresses utilized the Microsoft organizationally unique identifier (OUI):

```text
00-15-5D
```

Virtual network adapter allocation settings were examined using:

```powershell
Get-VMNetworkAdapter -All |
    Format-Table VMName, Name, MacAddress, DynamicMacAddressEnabled
```

All four virtual machine network adapters were configured for dynamic MAC address allocation.

The management operating system adapters were also included in the inventory, although their dynamic allocation property was not populated in the displayed output.

![Hyper-V MAC address allocation](../../screenshots/networking/04-hyperv-mac-address-allocation.png)

*Figure 4: Hyper-V dynamic MAC address allocation range and adapter assignments.*

## VLAN Configuration

**OSI context:** Layer 2 — Data Link

Virtual Local Area Networks (VLANs) provide logical segmentation within a switching infrastructure.

Virtual machine VLAN configuration was examined using:

```powershell
Get-VMNetworkAdapterVlan -VMName *
```

All four virtual machine network adapters reported an untagged configuration.

The current lab architecture achieves Layer 2 separation through distinct Hyper-V virtual switches rather than VLAN tagging.

This provides a straightforward baseline for future network segmentation exercises.

## IPv4 Forwarding and NAT

**OSI context:** Layer 3 — Network

A host connected to multiple network segments does not automatically function as a router between those segments.

IPv4 forwarding configuration was inspected on ARGUS using:

```powershell
Get-NetIPInterface -AddressFamily IPv4 |
    Format-Table InterfaceIndex, InterfaceAlias, ConnectionState, Forwarding
```

IPv4 forwarding was disabled on all eleven enumerated interfaces.

This included the LAB-Internal, Default Switch, and physical wireless interfaces.

![Hyper-V VLAN and IPv4 forwarding validation](../../screenshots/networking/05-hyperv-vlan-and-ip-forwarding-validation.png)

*Figure 5: Virtual machine VLAN configuration and host IPv4 forwarding validation.*

Explicit Windows NAT objects were examined using:

```powershell
Get-NetNat
```

The command returned no NAT objects.

This observation does not establish the absence of all NAT functionality. Windows-managed networking, including the Hyper-V Default Switch, can provide NAT functionality that is not represented by the returned objects.

No production lab virtual machines were associated with the Default Switch.

## Routing Table Analysis

**OSI context:** Layer 3 — Network

Routing tables determine how an operating system selects an interface and next hop for a destination IP address.

The following command was executed on ARGUS and DC01:

```powershell
Get-NetRoute -AddressFamily IPv4
```

### Route Selection

Windows evaluates the most specific matching destination prefix before comparing route costs among otherwise eligible routes of equal prefix length.

Relevant routing properties include:

| Property | Purpose |
| --- | --- |
| DestinationPrefix | Destination network and prefix length |
| NextHop | Next router or on-link destination |
| InterfaceIndex | Associated network interface |
| RouteMetric | Route-specific cost |
| InterfaceMetric | Interface-specific cost |

The host route selection for DC01 was examined using:

```powershell
Find-NetRoute -RemoteIPAddress 10.50.10.10
```

ARGUS selected the LAB-Internal interface with source address `10.50.10.1` and destination prefix `10.50.10.0/24`.

The next-hop value of `0.0.0.0` indicated that the destination was on-link and did not require an intermediate router.

### Domain Controller Routing Baseline

DC01 contained the following IPv4 route categories:

| Destination Prefix | Purpose |
| --- | --- |
| 10.50.10.0/24 | Directly connected lab subnet |
| 10.50.10.10/32 | Local host address |
| 10.50.10.255/32 | Subnet broadcast |
| 127.0.0.0/8 | Loopback network |
| 127.0.0.1/32 | Local loopback address |
| 127.255.255.255/32 | Loopback broadcast route |
| 224.0.0.0/4 | Multicast |
| 255.255.255.255/32 | Limited broadcast |

The routing table did not contain a default route (`0.0.0.0/0`) or a route to external unicast networks.

All displayed next-hop values were `0.0.0.0`.

![DC01 IPv4 routing baseline](../../screenshots/networking/08-dc01-ipv4-routing-baseline.png)

*Figure 6: DC01 IPv4 routing table showing directly connected routes and the absence of a default route.*

## Security Implications

The observed configuration supports the intended separation of the enterprise lab from external networks through:

- Dedicated internal virtual switching.
- Separate private recovery infrastructure.
- Static and predictable lab addressing.
- Absence of external Hyper-V virtual switches.
- Disabled host IPv4 forwarding.
- Absence of a default IPv4 route on DC01.
- No production lab VM association with the Default Switch.

An internal virtual switch permits communication between the host and attached virtual machines. It does not independently establish a firewall boundary between those systems.

Functional connectivity, firewall enforcement, and external connectivity restrictions are evaluated separately in subsequent labs.

## Validation Results

| Validation | Result |
| --- | --- |
| Hyper-V switch inventory | Completed |
| VM network associations | Verified |
| Physical and virtual adapter inventory | Completed |
| Lab IPv4 addressing | Verified |
| Dynamic VM MAC allocation | Verified |
| VM VLAN configuration | Untagged |
| Host IPv4 forwarding | Disabled |
| Explicit Windows NAT objects | None returned |
| DC01 default IPv4 route | Absent |
| Infrastructure baseline | Established |

## Scope and Limitations

This lab represents a point-in-time configuration assessment.

The absence of an external virtual switch, explicit NAT objects, or a default IPv4 route does not independently prove complete network isolation.

IPv6 forwarding, alternative proxy mechanisms, and all potential host-mediated communication paths were not exhaustively evaluated.

No persistent network configuration changes were required to establish this baseline.

## Documentation and Evidence Handling

Environment-specific identifiers and personal network information have been intentionally redacted from screenshots using solid red overlays.

Diagnostic commands, relevant configuration properties, and validation results have been preserved.

## Conclusion

The ARGUS network infrastructure baseline was successfully established through systematic inspection of virtual switches, network adapters, IPv4 addressing, MAC address allocation, VLAN configuration, forwarding settings, and routing tables.

This baseline provides a documented reference for subsequent troubleshooting, security validation, infrastructure expansion, and recovery operations.

Understanding the underlying network configuration allows future diagnostic investigations to distinguish infrastructure faults from transport, application, authentication, and security policy issues.