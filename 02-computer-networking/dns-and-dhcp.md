# DNS and DHCP

## Overview

DNS and DHCP are core network services used by most IP networks.

- **DNS (Domain Name System)** translates names such as `example.com` into records that clients can use, including IP addresses.
- **DHCP (Dynamic Host Configuration Protocol)** automatically provides clients with IP configuration such as an address, subnet mask or prefix, default gateway and DNS servers.

They solve different problems but commonly work together when a device joins a network and accesses a service by name.

## DNS

People use names because they are easier to remember than IP addresses. DNS allows a client to look up information associated with a domain name.

Common DNS record types:

| Record | Purpose |
|---|---|
| A | Maps a name to an IPv4 address |
| AAAA | Maps a name to an IPv6 address |
| CNAME | Creates an alias to another DNS name |
| MX | Identifies mail exchange servers |
| NS | Identifies authoritative name servers |
| TXT | Stores text data, often used for verification and email security policies |
| PTR | Supports reverse lookups from an IP address to a name |

DNS lookups can involve a local cache, a recursive resolver and authoritative DNS servers.

## Testing DNS

On Linux:

```bash
resolvectl status
resolvectl query example.com
```

If `dig` is installed:

```bash
dig example.com
dig A example.com
```

On macOS:

```bash
scutil --dns
nslookup example.com
```

A successful DNS lookup proves that a name was resolved by the queried resolver. It does not prove that the destination application is reachable.

## DHCP

DHCP allows a client to obtain network configuration without requiring an administrator to manually configure every device.

A common DHCPv4 exchange is known as DORA:

1. **Discover:** The client broadcasts to find DHCP servers.
2. **Offer:** A server offers an address and configuration.
3. **Request:** The client requests the offered configuration.
4. **Acknowledgement:** The server confirms the lease.

DHCP leases are time-limited and may be renewed.

## Common DHCP Options

A DHCP server may provide:

- Client IP address.
- Subnet mask or prefix information.
- Default gateway.
- DNS resolver addresses.
- Lease duration.
- Other network-specific options.

The exact options depend on the network and DHCP server configuration.

## Inspecting Client Configuration

On Linux:

```bash
ip address
ip route
resolvectl status
```

On macOS:

```bash
ipconfig getifaddr en0
route -n get default
scutil --dns
```

The interface name may differ by device or connection type.

## Troubleshooting DNS and DHCP

| Symptom | Possible area to investigate |
|---|---|
| Device has no IPv4 address or an unexpected self-assigned address | DHCP availability, link, VLAN or wireless connection |
| Device has an IP address but cannot reach other networks | Default gateway and routing |
| Device can reach an IP address but not a domain name | DNS resolver, DNS configuration or name records |
| Some names resolve but others do not | Specific DNS records, resolver behavior or caching |
| Address changes unexpectedly | DHCP lease and reservation configuration |

Do not assume DNS is the cause of every connectivity issue. Test each layer separately.

## Practical Exercise

In a lab network:

1. Inspect the client's IP address, route and DNS configuration.
2. Identify which address is the default gateway.
3. Identify the DNS resolver configured on the client.
4. Query a domain name.
5. Explain the difference between the DNS resolver and the default gateway.

## Security Considerations

- Use trusted DNS resolvers and protect DNS infrastructure.
- Restrict who can administer DHCP and DNS servers.
- Avoid unauthorized DHCP servers on managed networks.
- Monitor unexpected DNS configuration changes.
- Remember that DNS resolution alone does not authenticate a destination or guarantee a secure connection.
