# Linux System Troubleshooting

## Overview

System troubleshooting is a structured process for identifying the cause of a fault, applying a controlled correction and verifying that the system works as expected.

Avoid making several unrelated changes at once. Record the original symptom and the result of each test.

## A Practical Troubleshooting Method

1. **Define the symptom.** Record what failed, when it started and which users or services are affected.
2. **Check the basics.** Confirm power, network connectivity, available storage and system time where relevant.
3. **Inspect the affected component.** Check service status, configuration, permissions or network listeners.
4. **Review logs.** Look for errors around the time the issue occurred.
5. **Form a likely cause.** Use evidence rather than changing settings at random.
6. **Make one controlled change.** Understand the impact and keep a recovery path.
7. **Retest.** Confirm the original failure is resolved and related functionality still works.
8. **Document the outcome.** Record the cause, correction and verification.

## System Information

```bash
hostnamectl
uname -a
uptime
free -h
df -h
lsblk
```

These commands provide information about the host, kernel, uptime, memory, filesystem usage and block devices.

## Service Problems

```bash
systemctl status <service>
journalctl -u <service> --since today
```

Check whether the service is active, inspect its recent logs and review its configuration before restarting it.

## Permission Problems

```bash
id <username>
ls -ld <path>
namei -l <path>
getfacl <path>
```

Check the user's groups, permissions on the target and every parent directory, and any ACL entries.

## Network Problems

```bash
ip address
ip route
resolvectl status
sudo ss -tulpn
sudo ufw status verbose
```

These help inspect interface addressing, routes, DNS resolver state, listening sockets and firewall rules.

## Logs

The systemd journal can be queried with:

```bash
journalctl -b
journalctl -p warning
journalctl -u <service>
```

Use time filters when narrowing down an incident. Logs may contain usernames, addresses or other sensitive data; redact them before sharing publicly.

## Examples from the Lab

### Samba access denied

The share configuration referenced group names that did not exactly match the Linux group names. Linux group names are case-sensitive. The configuration was corrected, checked with `testparm -s`, and the Samba service was restarted. Authorized access then worked.

### System clock incorrect

The Ubuntu Server clock was significantly behind. The Chrony service and tracking status were inspected, and the clock was corrected using `sudo chronyc makestep`. The time was checked again afterward.

These are examples of the troubleshooting process, not universal fixes. Always diagnose the current system before applying a correction.

## Troubleshooting Record Template

For a significant issue, record:

- **Date/time:**
- **System or service:**
- **Observed symptom:**
- **Users or systems affected:**
- **Checks performed:**
- **Evidence/log messages:**
- **Root cause:**
- **Change made:**
- **Verification:**
- **Follow-up action:**

## Security Considerations

- Do not publish unredacted logs or configuration files containing secrets.
- Avoid disabling security controls simply to make a test pass.
- Preserve evidence before making changes during a suspected security incident.
- Escalate incidents that exceed your authorization or experience.
