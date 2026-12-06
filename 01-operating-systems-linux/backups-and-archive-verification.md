# Backups and Archive Verification

## Overview

A backup is a separate copy of data that can be used to recover from deletion, corruption, hardware failure or other incidents.

Creating an archive is one step in a backup process. A reliable backup approach also needs appropriate storage, retention, access protection and restoration testing.

## Creating a Compressed Archive

The `tar` utility can package files and directories into an archive.

Example:

```bash
sudo tar -czpf /tmp/server-backup.tar.gz /srv/company /etc/samba/smb.conf
```

Options used:

- `c`: create a new archive.
- `z`: compress using gzip.
- `p`: preserve permissions where supported and applicable.
- `f`: use the following argument as the archive filename.

Choose the data paths deliberately. Confirm that the destination has enough free space and that the archive will not overwrite an important existing backup.

## Inspecting an Archive

List archive contents:

```bash
tar -tzf /path/to/server-backup.tar.gz
```

Check archive readability and gzip integrity:

```bash
tar -tzf /path/to/server-backup.tar.gz >/dev/null
```

A successful listing is a useful integrity check, but it does not prove that the data can be restored correctly or that the backup contains everything required.

## Transferring an Archive

A file can be copied from a remote Linux server to a client using SCP:

```bash
scp <username>@<server-address>:/path/to/backup.tar.gz <local-destination>/
```

In the lab, the archive was copied from Ubuntu Server to the Mac host. The archive's integrity was then checked on the Mac.

## Restoration Testing

A backup should be tested by restoring it to a safe, separate location in a lab and checking that the expected files, ownership, permissions and application configuration are usable.

Do not extract an archive over live production data as an initial test. Inspect its paths and test restoration in an isolated destination first.

## Backup Planning

A backup plan should define:

- What data and configuration must be backed up.
- How frequently backups are created.
- How many versions are retained.
- Where backups are stored.
- Who can access or delete them.
- How restoration is performed.
- How often restoration is tested.

A copy stored only on the same server is vulnerable to failure or compromise of that server. Consider a separate, access-controlled backup destination.

## Lab Record

In the Ubuntu File Server Project, an archive containing the company data directory and Samba configuration was created, copied to the host Mac and checked using `tar -tzf`.

**Limitation:** A complete restoration test was not performed in that project. The archive integrity check should not be described as a successful recovery test.

## Security Considerations

- Protect backups because they may contain sensitive information.
- Restrict who can read, modify or delete backup files.
- Keep copies separate from the source system.
- Consider encryption when backups leave trusted storage.
- Test restoration regularly and document the result.
