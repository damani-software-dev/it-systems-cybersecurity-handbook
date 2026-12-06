# Linux Services and systemd

## Overview

A service is a background process that provides a function such as remote login, file sharing, time synchronization or web hosting.

On Ubuntu, systemd is the service manager and init system. The `systemctl` command is commonly used to inspect and control services.

## Inspecting Services

Check a service's current status:

```bash
systemctl status <service>
```

Examples from the file-server lab:

```bash
systemctl status ssh
systemctl status smbd
systemctl status chrony
```

List active service units:

```bash
systemctl list-units --type=service --state=running
```

List installed service unit files and their enablement state:

```bash
systemctl list-unit-files --type=service
```

## Starting, Stopping and Restarting

```bash
sudo systemctl start <service>
sudo systemctl stop <service>
sudo systemctl restart <service>
sudo systemctl reload <service>
```

- **start:** Start the service now.
- **stop:** Stop the service now.
- **restart:** Stop and start the service again.
- **reload:** Ask the service to reload its configuration, if supported.

A reload is not supported by every service. Consult the service documentation before choosing between reload and restart.

## Enablement at Boot

Start a service automatically during system startup:

```bash
sudo systemctl enable <service>
```

Disable automatic startup:

```bash
sudo systemctl disable <service>
```

Enable and start immediately:

```bash
sudo systemctl enable --now <service>
```

Disable and stop immediately:

```bash
sudo systemctl disable --now <service>
```

A service can be running without being enabled at boot, or enabled without currently running. Check both status and enablement when troubleshooting.

## Viewing Service Logs

View recent logs for a service:

```bash
journalctl -u <service>
```

Follow new log entries:

```bash
journalctl -u <service> -f
```

Show logs from the current boot:

```bash
journalctl -b
```

Use logs to identify startup failures, configuration errors, permission problems and other service issues.

## Practical Workflow

When a service is not working:

1. Check its status with `systemctl status`.
2. Read the relevant logs with `journalctl -u`.
3. Inspect the service's configuration.
4. Validate the configuration using the service's own validation tool, if available.
5. Apply the correction.
6. Restart or reload the service as appropriate.
7. Check status and test the service from a client.

For Samba, the configuration can be checked with `testparm -s` before restarting `smbd`.

## Practical Exercise

In a lab, inspect the SSH service. Identify whether it is active and enabled. Review its recent journal entries. Do not stop remote-access services on a server you are connected to unless you have console access or another recovery path.

## Security Considerations

- Run only services that are required.
- Keep service software and configuration maintained.
- Review which network interfaces and addresses a service listens on.
- Restrict access with authentication, firewall rules and service-specific controls.
- Avoid disabling or restarting critical remote services without a recovery plan.
