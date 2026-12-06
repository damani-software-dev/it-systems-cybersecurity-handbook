# Package Management and Updates on Ubuntu

## Overview

Ubuntu uses APT to manage software packages. APT retrieves package metadata from configured repositories and installs, updates or removes packages while resolving dependencies.

## Refresh Package Information

```bash
sudo apt update
```

This refreshes the local package index. It does not itself install available package upgrades.

## Inspect Available Upgrades

```bash
apt list --upgradable
```

This displays packages for which newer versions are available in the configured repositories.

## Upgrade Installed Packages

```bash
sudo apt upgrade
```

Review the proposed changes before confirming. On a managed server, schedule updates appropriately and consider service impact and rollback/recovery arrangements.

Simulate an upgrade without applying it:

```bash
sudo apt-get upgrade -s
```

The simulation is useful for reviewing the proposed package changes.

## Install and Remove Software

Install a package:

```bash
sudo apt install <package-name>
```

Remove a package while leaving its system configuration files:

```bash
sudo apt remove <package-name>
```

Remove a package and its package-managed configuration files:

```bash
sudo apt purge <package-name>
```

Remove dependencies that are no longer required:

```bash
sudo apt autoremove
```

Review what will be removed before confirming.

## Search for Packages

```bash
apt search <keyword>
apt show <package-name>
```

Use `apt show` to inspect package details before installation.

## Automatic Security Updates

Ubuntu can use `unattended-upgrades` to install selected updates automatically, depending on its configuration.

Check the service:

```bash
systemctl status unattended-upgrades
```

Inspect the periodic APT configuration:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

A running service alone does not prove that every update category is configured or successfully installed. Review the configuration and logs to confirm behavior.

## Verification and Maintenance

After updates:

1. Review the package manager output for errors.
2. Check whether services require restarting.
3. Check relevant service status.
4. Review system logs if an application behaves unexpectedly.
5. Confirm that critical workloads still function.

## Practical Exercise

On a lab VM, run `sudo apt update`, inspect `apt list --upgradable`, and use `sudo apt-get upgrade -s` to preview changes. Do not proceed with an upgrade if you do not understand the proposed changes.

## Security Considerations

- Install software from trusted repositories.
- Keep the package index and installed packages maintained.
- Review proposed removals and upgrades.
- Understand the configured automatic update policy.
- Keep backups and a recovery plan for important systems.
