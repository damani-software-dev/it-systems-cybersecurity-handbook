# Firewall and Network Service Administration

## Overview

Servers provide network services such as SSH remote administration and SMB file sharing. A host firewall controls which network traffic is allowed to reach the system.

On Ubuntu, UFW provides a simplified interface for managing the underlying firewall rules.

## Inspect Firewall Status

```bash
sudo ufw status verbose
```

This shows whether UFW is active and lists configured rules.

## Allow Required Services

Examples:

```bash
sudo ufw allow OpenSSH
sudo ufw allow samba
```

These application profiles allow the ports associated with the relevant services. Confirm the available application profiles with:

```bash
sudo ufw app list
```

## Restrict Rules to a Trusted Network

For a server that should accept SSH only from a trusted subnet, a rule can be scoped to that source network. Example only:

```bash
sudo ufw allow from 192.168.64.0/24 to any port 22 proto tcp
```

Use the actual trusted subnet for the environment. Do not copy this lab subnet into another network without checking it.

Likewise, Samba access should generally be restricted to the networks and clients that need file sharing. Avoid exposing file-sharing services to untrusted networks or the public internet.

## Remove a Rule

List rules with numbers:

```bash
sudo ufw status numbered
```

Delete a rule by its displayed number:

```bash
sudo ufw delete <number>
```

Check the numbered list again after deletion because rule numbers can change.

## Inspect Listening Services

Use:

```bash
sudo ss -tulpn
```

This displays listening TCP and UDP sockets, local addresses, ports and associated processes where available.

A listening port is not automatically a vulnerability, but every listener should have a known purpose and appropriate access controls.

## SSH Remote Administration

Connect to a server from a client:

```bash
ssh <username>@<server-address>
```

Example from the lab:

```bash
ssh dam-lab@192.168.64.3
```

The IP address above is specific to the lab and may change.

## Network Service Troubleshooting

For a connection failure, check:

1. Is the server powered on and reachable?
2. Is the client using the correct address and port?
3. Is the relevant service active?
4. Is the service listening on the expected interface and port?
5. Does the firewall permit traffic from the client network?
6. Are authentication and service-level access rules correct?

Useful commands:

```bash
ip address
ip route
systemctl status <service>
sudo ss -tulpn
sudo ufw status verbose
```

## Practical Exercise

Inspect the lab server's listening ports and identify which services use them. Review UFW rules and explain why each allowed service is required. Do not change firewall rules on a remote server without ensuring you will not lock yourself out.

## Security Considerations

- Allow only required inbound traffic.
- Prefer source-network restrictions over broad access rules.
- Do not expose SMB/Samba directly to the internet.
- Review listening ports periodically.
- Keep SSH access limited to authorized users and networks.
- Test firewall changes while a recovery path is available.
