# Windows Network Diagnostics — Quick Reference

A question-driven reference for Windows and PowerShell troubleshooting. Choose tests based on symptoms rather than running every command in order. Commands below are read-only diagnostics; examples use the ARGUS lab.

## OSI model — quick reference

| Layer | Name | Practical context |
|---|---|---|
| 7 | Application | DNS, HTTP, LDAP, SMB, Kerberos |
| 6 | Presentation | Data encoding, serialization, encryption concepts |
| 5 | Session | Establishing, maintaining and ending logical sessions |
| 4 | Transport | TCP, UDP, ports, connection establishment |
| 3 | Network | IP addresses, subnets, routing, ICMP |
| 2 | Data Link | Ethernet frames, MAC addresses, switches, VLANs |
| 1 | Physical | Cables, radio signals, physical link |

Mnemonic (Layer 7 to Layer 1): **All People Seem To Need Data Processing.**

Layer labels below identify the primary diagnostic context, not an exclusive classification. Real TCP/IP implementations do not always map neatly to the OSI model, particularly layers 5–7. ARP bridges L2/L3; IPv6 Neighbor Discovery uses ICMPv6 at L3 to resolve link-layer addresses. Firewall policy and network profiles are cross-layer concerns.

## Core diagnostic commands

| Question | Command | OSI context |
|---|---|---|
| Is my adapter connected? | `Get-NetAdapter` | L1/L2 — Physical / Data Link |
| What are my IP, gateway and DNS settings? | `Get-NetIPConfiguration` | L3 — Network (also DNS settings, L7) |
| What routes are available? | `Get-NetRoute -AddressFamily IPv4` | L3 — Network |
| Which route will Windows select? | `Find-NetRoute -RemoteIPAddress 1.1.1.1` | L3 — Network |
| Is the local neighbor's MAC address known? | `Get-NetNeighbor -IPAddress 10.50.10.10` | L2/L3 — Address resolution |
| Can I exchange ICMP Echo messages? | `ping 10.50.10.10` | L3 — Network |
| Can I resolve a hostname? | `Resolve-DnsName dc01.corp.example.com` | L7 — Application |
| Can I establish a TCP connection? | `Test-NetConnection 10.50.10.10 -Port 389` | L4 — Transport |
| Which routing hops respond? | `tracert 1.1.1.1` | L3 — Network |
| Which firewall profile applies? | `Get-NetConnectionProfile` | Cross-layer — Security context |
| What is the effective firewall policy? | `Get-NetFirewallProfile -PolicyStore ActiveStore` | Cross-layer — Security policy |

## Troubleshooting workflow

| Symptom | Next investigation | OSI context |
|---|---|---|
| Adapter disconnected | Adapter, cable or virtual switch | L1/L2 |
| Unexpected 169.254.x.x address | DHCP or IP configuration | L3/L7 (IP / DHCP) |
| Local neighbor unresolved | ARP, adapter, switch, VLAN, destination availability | L2/L3 |
| Ping times out but MAC is known | Firewall, destination availability, IP connectivity | L2/L3; firewall policy |
| Ping reports General failure | Local networking stack, routing, local policy | L3; local policy |
| Local network works but internet fails | Default gateway, routing, upstream connectivity | L3 |
| IP works but hostname fails | DNS | L7 |
| Ping works but application fails | Service port, firewall, application | L4/L7; firewall policy |
| TCP connects but access denied | Authentication, authorization, application policy | L7 / application security |

These are diagnostic leads, not definitive diagnoses. Ping failure does not establish that a host is offline; test the actual service when appropriate.

## Neighbor discovery

`Get-NetNeighbor` displays cached IPv4 ARP and IPv6 Neighbor Discovery mappings. For off-subnet destinations, inspect the local next-hop router rather than the remote host's MAC address.

| State | Meaning |
|---|---|
| Reachable | Recently confirmed reachable |
| Stale | Known mapping; reachability not recently confirmed |
| Delay | Waiting briefly before actively probing |
| Probe | Actively checking reachability |
| Incomplete | Address resolution in progress |
| Unreachable | Resolution or reachability failed |
| Permanent | Entry does not age out normally |

Stale is normal and does not prove current connectivity.

**OSI context:** L2/L3 boundary. IP identifies the destination or next hop; the link-layer address identifies where to deliver the local frame.

## Common enterprise service ports

| Service | Default port | Transport | OSI context |
|---|---:|---|---|
| SSH | 22 | TCP | L7 |
| DNS | 53 | TCP/UDP | L7 |
| DHCPv4 | 67/68 | UDP | L7 |
| HTTP | 80 | TCP | L7 |
| Kerberos | 88 | TCP/UDP | L7 |
| NTP | 123 | UDP | L7 |
| LDAP | 389 | TCP; UDP for connectionless LDAP | L7 |
| HTTPS | 443 | TCP; UDP for HTTP/3 | L7 |
| SMB | 445 | TCP | L7 |
| LDAPS | 636 | TCP | L7 |
| Global Catalog | 3268 | TCP | L7 |
| RDP | 3389 | TCP/UDP | L7 |
| WinRM HTTP | 5985 | TCP | L7 |
| WinRM HTTPS | 5986 | TCP | L7 |

`Test-NetConnection -Port` tests TCP (L4), not UDP or application-level functionality (L7). The services above are application-layer protocols or services; their listed ports are transport-layer identifiers. Ports may be customized.

## Lab example — asymmetric ping

DC01 (10.50.10.10) could not ping ARGUS (10.50.10.1), despite a correct cached MAC mapping. ARGUS used the Public firewall profile with default inbound Block. A temporary inbound ICMPv4 Echo Request exception restricted to DC01, the host address and LAB-Internal restored ping. Removing the rule caused ping to fail again. This strongly supports inbound firewall filtering as the cause. The original policy was restored.

OSI reasoning: the cached MAC mapping supported L2/L3 address resolution; the failed ICMP test concerned L3; the scoped firewall exception tested security policy affecting L3 traffic. The successful retest and failed rollback test provided stronger evidence than the cache alone.

## Diagnostic habits

- Configuration (L3): Who am I?
- Routing (L3): Which way do I go?
- Neighbor discovery (L2/L3): Who do I hand the frame to?
- Connectivity (L3/L4): Can I communicate?
- DNS (L7): Where is the named service?
- Security policy (cross-layer): Is this traffic permitted?

Establish a baseline, change one variable at a time, retest, and roll back temporary changes. Record what the evidence supports and what remains unverified. Do not disable an entire firewall to test a single service.