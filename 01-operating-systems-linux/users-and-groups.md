# Linux Users and Groups

## Overview

Linux uses user accounts to identify processes and people accessing a system. Groups collect users so permissions can be assigned to a set of accounts instead of configuring each user individually.

This is useful on multi-user servers where access must be separated by team, role or responsibility.

## Account Types

- **Root:** The superuser account, with broad administrative authority.
- **Regular user:** An account for an individual or service operator with limited privileges.
- **System/service account:** An account commonly used to run a service with restricted permissions.

Do not use the root account for routine work. Use an administrative account with `sudo` when elevated privileges are necessary.

## Inspecting Accounts and Groups

| Command | Purpose |
|---|---|
| `whoami` | Show the current username |
| `id <username>` | Show UID, primary GID and supplementary groups |
| `groups <username>` | Show group memberships |
| `getent passwd <username>` | Look up account information |
| `getent group <group>` | Look up group information |
| `who` | Show users currently logged in |
| `last` | Show recent login records |

Examples:

```bash
id dam-lab
getent group Finance
```

## Creating and Managing Users

Create a user:

```bash
sudo adduser <username>
```

Ubuntu's `adduser` utility interactively creates the account and prompts for a password and optional account details.

Lock and unlock an account:

```bash
sudo passwd -l <username>
sudo passwd -u <username>
```

Delete an account:

```bash
sudo deluser <username>
```

Account deletion is a consequential operation. Check ownership of the user's files and any services or scheduled tasks before removing an account. Do not use a home-directory removal option unless the data has been reviewed and its removal is intended.

## Creating and Managing Groups

Create a group:

```bash
sudo groupadd <groupname>
```

Add an existing user to a supplementary group:

```bash
sudo usermod -aG <groupname> <username>
```

The `-a` option appends the group. Omitting it when using `-G` can replace the user's existing supplementary group list.

Remove a user from a supplementary group:

```bash
sudo gpasswd -d <username> <groupname>
```

Inspect membership:

```bash
getent group <groupname>
id <username>
```

A user may need to start a new login session for updated group membership to apply to their session.

## Primary and Supplementary Groups

A user has one primary group and can belong to multiple supplementary groups.

- The primary group is used as the default group for newly created files when no other group behavior applies.
- Supplementary groups provide additional access through group permissions.

In a departmental file server, an employee might belong to a department group and a general shared-resources group.

## Administrative Access

On Ubuntu, membership in the `sudo` group commonly grants permission to run commands with elevated privileges, subject to sudo policy.

Check membership:

```bash
groups <username>
```

Granting administrative access:

```bash
sudo usermod -aG sudo <username>
```

Only grant this access when there is a clear administrative requirement. Department membership should not automatically imply server-administrator privileges.

## Practical Exercise

In a disposable lab:

1. Create a test group.
2. Create a test user.
3. Add the user to the test group.
4. Verify membership with `id` and `getent group`.
5. Remove the test user from the group.
6. Verify the change.

Use test names and avoid changing production accounts while practicing.

## Security Considerations

- Give each person an individual account; avoid shared human logins.
- Grant only the groups and privileges required for the person's duties.
- Remove or disable access promptly when it is no longer needed.
- Review privileged group membership periodically.
- Never put real passwords in scripts, Git repositories or notes.
