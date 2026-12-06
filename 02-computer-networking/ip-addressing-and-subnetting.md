# IP Addressing and Subnetting

## Overview

An IP address is a logical address assigned to a network interface so that it can communicate using the Internet Protocol.

IPv4 addresses are 32 bits long and are commonly written as four decimal octets, for example:

```text
192.168.1.25
```

Each octet represents eight bits and has a decimal range from 0 to 255.

## Network and Host Portions

An IPv4 address is interpreted together with a subnet mask or prefix length.

The prefix identifies how many leading bits represent the network portion. The remaining bits identify addresses within that subnet.

For example:

```text
Address:  192.168.1.25
Prefix:   /24
Mask:     255.255.255.0
Network:  192.168.1.0
```

For a conventional IPv4 /24 subnet, the network address is 192.168.1.0 and the broadcast address is 192.168.1.255. Usable host addresses are typically 192.168.1.1 through 192.168.1.254.

Some special-purpose and point-to-point networks have different usable-address rules, so do not apply the /24 example to every prefix.

## CIDR Prefix Notation

CIDR represents the network prefix using a slash followed by the number of network bits.

| Prefix | Subnet mask |
|---|---|
| /8 | 255.0.0.0 |
| /16 | 255.255.0.0 |
| /24 | 255.255.255.0 |
| /25 | 255.255.255.128 |
| /26 | 255.255.255.192 |
| /27 | 255.255.255.224 |
| /28 | 255.255.255.240 |
| /30 | 255.255.255.252 |

The smaller the prefix number, the larger the IPv4 address block.

## Private IPv4 Address Ranges

These ranges are reserved for private networks and are not globally routed on the public internet:

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

Private networks commonly use Network Address Translation (NAT) when accessing the public internet.

## Default Gateway

A default gateway is the router a host sends traffic to when the destination is not on a directly connected network and no more specific route applies.

Inspect the routing table on Linux:

```bash
ip route
```

A default route is commonly shown beginning with `default via`.

## Static and Dynamic Addressing

- **Static configuration:** An address and related settings are configured manually or reserved for a device.
- **Dynamic configuration:** A service such as DHCP assigns network settings to a client.

A DHCP reservation is commonly used when a device should receive the same address while still using DHCP.

## Inspecting IP Configuration

On Ubuntu/Linux:

```bash
ip address
ip route
```

On macOS:

```bash
ifconfig
route -n get default
```

These commands help inspect interface addresses and routing information.

## Subnetting Fundamentals

Subnetting divides a larger IP network into smaller networks. It helps organize address allocation, control broadcast domains and plan network boundaries.

For ordinary IPv4 subnets, the number of addresses is determined by the number of host bits:

```text
Total addresses = 2^(number of host bits)
```

For many conventional subnets, two addresses are not assigned to hosts: the network address and broadcast address. Special cases such as /31 point-to-point links and /32 host routes have different rules.

## Practical Exercise

Given the network `192.168.10.0/24`:

1. Identify the subnet mask.
2. Identify the network address.
3. Identify the broadcast address.
4. Identify the conventional usable host range.
5. Calculate how many total addresses and conventional usable host addresses are available.

Then repeat with a /26 prefix and explain how many smaller subnets fit into the original /24.

## Key Takeaways

- An IP address identifies a network interface logically.
- A prefix length separates the network and host portions.
- The default gateway provides a route to other networks.
- Private IPv4 addresses are used within private networks.
- Subnetting divides address space into smaller network blocks.
