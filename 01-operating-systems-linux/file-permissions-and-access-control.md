# Linux File Permissions and Access Control

## Overview

Linux filesystem permissions determine who can read, modify, execute or traverse files and directories. Ownership, groups, permission bits and optional Access Control Lists (ACLs) are used together to control access.

## Ownership

Each filesystem object has an owning user and an owning group.

Inspect ownership and permissions:

```bash
ls -ld <path>
ls -l <path>
```

Change ownership:

```bash
sudo chown <user>:<group> <path>
```

Apply ownership recursively only when the full directory tree has been reviewed:

```bash
sudo chown -R <user>:<group> <directory>
```

## Permission Types

| Permission | On a file | On a directory |
|---|---|---|
| Read (`r`) | Read contents | List names in the directory |
| Write (`w`) | Modify contents | Create, remove or rename entries, subject to other controls |
| Execute (`x`) | Execute the file if it is a suitable executable | Traverse/search the directory |

Permissions are represented for three classes:

- Owner (`u`)
- Group (`g`)
- Others (`o`)

## Numeric Permission Modes

The values are additive: read = 4, write = 2, execute = 1.

| Digit | Permission |
|---|---|
| 0 | No permissions |
| 1 | Execute |
| 2 | Write |
| 3 | Write and execute |
| 4 | Read |
| 5 | Read and execute |
| 6 | Read and write |
| 7 | Read, write and execute |

For example, `750` means owner = 7 (rwx), group = 5 (r-x), others = 0 (---).

Apply permissions:

```bash
chmod 750 <path>
chmod 640 <file>
```

Use modes appropriate to the data and the required access. A directory usually needs execute permission for users to traverse it.

## Special Permission Bits

### Setgid on a directory

The setgid bit on a directory causes newly created items within it to inherit the directory's group on typical Linux filesystems.

Example:

```bash
sudo chmod 2770 <directory>
```

This is useful for team directories where files should remain associated with a shared group.

### Sticky bit on a directory

The sticky bit restricts deletion or renaming of entries in a shared writable directory: typically, only the entry's owner, the directory owner or a privileged user can remove or rename an entry.

Example:

```bash
sudo chmod 3770 <directory>
```

Here, the leading `3` enables setgid and sticky bit together. The sticky bit does not prevent an authorized user from modifying another user's file if the file's own permissions allow it.

## Access Control Lists

ACLs provide more detailed permissions for named users and groups beyond the standard owner/group/other model.

Inspect ACLs:

```bash
getfacl <path>
```

Set an ACL for a user:

```bash
sudo setfacl -m u:<username>:rwx <path>
```

Remove a named user's ACL entry:

```bash
sudo setfacl -x u:<username> <path>
```

ACL masks and default ACLs can affect effective permissions. Inspect the output of `getfacl` rather than assuming the displayed entry is the effective access.

## Default Permissions and umask

The process umask removes permission bits from the default permissions requested when a new file or directory is created.

Inspect the current umask:

```bash
umask
```

The final permissions also depend on the application creating the object and the filesystem or service configuration.

## Verification Workflow

1. Inspect the path using `ls -ld <path>`.
2. Check the user's groups using `id <username>`.
3. Inspect ACLs using `getfacl <path>`, if ACLs are in use.
4. Test access as the intended user in a lab.
5. Recheck ownership and permissions on newly created files.

## Practical Exercise

Create a test directory owned by a test group. Set group ownership and mode `2770`, create a file as a group member, and inspect whether the new file inherited the directory's group. In a separate shared directory, test the sticky bit using two non-privileged test users.

## Security Considerations

- Avoid broad permissions such as `777` as a shortcut for fixing access problems.
- Remember that directory write permission controls creating and removing entries.
- Review parent-directory traversal permissions as well as the target file.
- Check ACLs when ordinary mode bits do not explain access behavior.
- Test as the intended account; testing only as root can hide permission problems.
