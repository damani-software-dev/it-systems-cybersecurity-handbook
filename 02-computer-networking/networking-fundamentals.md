# Networking Fundamentals

## Overview

A computer network is a group of devices connected so they can exchange data and share resources. Devices communicate using agreed rules called protocols.

Networks allow computers, servers, printers, phones and other systems to communicate locally and across larger interconnected networks.

## Why Networks Matter

In an organization, networks support activities such as:

- Accessing shared files and applications.
- Connecting users to servers.
- Accessing the internet.
- Using printers and other shared devices.
- Communicating between offices and cloud services.

System administrators need to understand how devices are connected, how they receive network settings, and how to investigate connectivity problems.

## Common Network Types

| Type | Meaning | Typical scope |
|---|---|---|
| PAN | Personal Area Network | A person's nearby devices |
| LAN | Local Area Network | Home, office or building |
| WLAN | Wireless LAN | LAN using Wi-Fi |
| WAN | Wide Area Network | Large geographic area or connected sites |

The internet is a global network of interconnected networks.

## Basic Network Components

| Component | Purpose |
|---|---|
| Client | Device or application requesting a service |
| Server | Device or application providing a service |
| Network interface | Hardware or virtual interface used to connect a device |
| Switch | Connects devices within a local Ethernet network |
| Router | Forwards traffic between different IP networks |
| Wireless access point | Connects wireless clients to a network |
| Firewall | Applies rules to allow or block network traffic |
| Modem/ONT | Provides the physical or provider-side connection used for internet access, depending on the service |

A home or small-office router may combine several of these functions in one device.

## Network Communication

For two devices to communicate, several things generally need to be correct:

1. The devices need a working network connection.
2. They need suitable IP configuration.
3. The network needs a path between the source and destination.
4. Required services must be running and listening.
5. Firewalls and access controls must permit the traffic.
6. The application protocols and authentication must work.

Being connected to Wi-Fi does not by itself guarantee that a particular server or application is reachable.

## The Client-Server Model

In a client-server arrangement, a client requests a resource or service and a server responds.

For example, when a Mac connects to an Ubuntu file server using SMB:

- The Mac is the client.
- Ubuntu is the server.
- SMB is the file-sharing protocol.
- The server's IP address identifies the network destination.
- Authentication and permissions determine whether the user can access the share.

## Protocols and Standards

A protocol defines rules for communication. Examples include:

| Protocol | Purpose |
|---|---|
| IP | Addresses and routes packets between networks |
| TCP | Provides a reliable, ordered transport connection |
| UDP | Provides connectionless transport |
| DNS | Resolves domain names to records such as IP addresses |
| DHCP | Assigns network configuration to clients |
| HTTP/HTTPS | Transfers web content and application data |
| SSH | Secure remote command-line access |
| SMB | Network file and printer sharing |

Protocols work together in layers. A single application may rely on several protocols to complete a task.

## The OSI Model

The OSI model is a seven-layer conceptual framework used to discuss network communication and troubleshooting.

| Layer | Name | Examples / focus |
|---|---|---|
| 7 | Application | HTTP, DNS, SMB |
| 6 | Presentation | Data representation, encoding, encryption concepts |
| 5 | Session | Managing communication sessions |
| 4 | Transport | TCP and UDP, ports |
| 3 | Network | IP addressing and routing |
| 2 | Data Link | Ethernet frames, MAC addresses, switching |
| 1 | Physical | Cables, radio signals, connectors and physical interfaces |

The OSI model is a learning and troubleshooting framework. Real network protocols do not always map perfectly to one layer.

## The TCP/IP Model

The TCP/IP model describes networking in a practical Internet protocol stack.

| TCP/IP layer | Main responsibility | Common OSI comparison |
|---|---|---|
| Application | Application protocols and data formats | Layers 5–7 |
| Transport | End-to-end transport using TCP or UDP | Layer 4 |
| Internet | IP addressing and routing | Layer 3 |
| Link | Local network delivery over a network medium | Layers 1–2 |

## Practical Exercise

Use Cisco Packet Tracer to create a small LAN:

1. Add two PCs and one switch.
2. Connect each PC to the switch using copper straight-through connections.
3. Assign each PC an IP address in the same subnet.
4. Test communication using the Packet Tracer command prompt and `ping`.
5. Draw and label the topology.

Do not move on until you can explain the role of each PC, the switch, the network cable and the IP addresses.

## Key Takeaways

- A network enables devices to exchange data.
- Switches connect devices within a LAN; routers connect different IP networks.
- IP addresses identify network interfaces logically.
- Protocols define how communication takes place.
- The OSI and TCP/IP models help organize networking concepts and troubleshoot problems.
