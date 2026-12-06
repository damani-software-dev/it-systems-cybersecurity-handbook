# Linux Fundamentals and Command Line

## Overview

Linux is an operating system family commonly used for servers, cloud infrastructure, networking appliances and development environments. Linux administration involves managing the operating system, its users, files, services, software and network behavior.

Ubuntu Server is the Linux distribution used in the current lab.

## The Shell and Terminal

A terminal provides an interface for entering commands. A shell interprets those commands and runs programs. Ubuntu commonly uses Bash as its interactive shell.

A command generally has this form:

```bash
command [options] [arguments]
```

For example:

```bash
ls -lah /var/log
```

- `ls` lists directory contents.
- `-l` requests a detailed listing.
- `-a` includes hidden entries.
- `-h` displays file sizes in a human-readable format.
- `/var/log` is the target directory.

## Important Directories

| Directory | Typical purpose |
|---|---|
| `/` | Root of the filesystem hierarchy |
| `/home` | Regular users' home directories |
| `/root` | Root account's home directory |
| `/etc` | System-wide configuration files |
| `/var` | Variable data such as logs and service data |
| `/var/log` | System and application logs |
| `/usr` | User-space programs, libraries and shared data |
| `/tmp` | Temporary files |
| `/srv` | Data served by system services |
| `/dev` | Device files |
| `/proc` | Virtual filesystem exposing process and kernel information |

## Essential Navigation and Inspection Commands

| Command | Purpose |
|---|---|
| `pwd` | Print the current working directory |
| `ls -lah` | List files, including hidden files, in detail |
| `cd /path` | Change directory |
| `cd ..` | Move to the parent directory |
| `mkdir -p /path` | Create a directory and missing parent directories |
| `touch file.txt` | Create an empty file or update its timestamp |
| `cp source destination` | Copy a file or directory |
| `mv source destination` | Move or rename a file or directory |
| `rm file.txt` | Remove a file |
| `cat file.txt` | Print a file's contents |
| `less file.txt` | Read a file interactively |
| `man command` | Open a command's manual page |
| `command --help` | Display command help where supported |

Be careful with destructive commands such as `rm`, especially when using recursive or force options. Confirm the target path before executing them.

## Absolute and Relative Paths

An absolute path starts from the filesystem root, such as `/etc/ssh/sshd_config`.

A relative path is interpreted from the current working directory, such as `documentation/notes.md`.

The special path `~` refers to the current user's home directory.

## Getting Help

Use the manual page for detailed documentation:

```bash
man ls
```

Or request concise command help:

```bash
ls --help
```

## Practical Exercise

1. Run `pwd` to identify your current directory.
2. List its contents with `ls -lah`.
3. Navigate to `/var/log`.
4. Use `less` to inspect a log file you have permission to read.
5. Return to your home directory using `cd ~`.

## Verification

Use `pwd` after navigation to confirm the current directory. Use `ls -ld <path>` to inspect a directory itself rather than its contents.

## Security Notes

- Use the least privilege needed for a task.
- Avoid running commands with `sudo` unless elevated privileges are required.
- Do not execute commands copied from untrusted sources without understanding them.
- Do not expose secrets in terminal screenshots, command history or documentation.
