# Restic

Category: Backups and system operations

## Purpose

BSD-2-Clause-licensed backup program for encrypted, deduplicated snapshots on Windows, Linux, and macOS. It supports local, SFTP, S3-compatible, and other storage backends.

## Best for

- Backing up Docker application files and database dumps to an off-server repository.
- A cross-platform, command-line backup tool with multiple storage options.

## Constraints and risks

- Losing the repository password means losing access to the backups; keep a recoverable copy separate from the server.
- A file backup of a running database is not automatically application-consistent. Use the database's supported backup method and coordinate database and file snapshots when consistency between them matters.
- Encryption does not prevent a compromised credential from deleting backups; restrict access and consider independently protected or immutable copies.
- Verify current releases, backend costs, retention, permissions, and recovery requirements before relying on it. Repository checks are not a substitute for testing an application restore.

## Alternatives

- [BorgBackup](borgbackup.md) is another encrypted, deduplicated backup option, particularly relevant to Linux and SSH storage.

## Deployment and operations

- Inventory each application's Docker volumes, bind mounts, configuration, secrets and database; container images alone do not contain all persistent data.
- For PostgreSQL, evaluate a consistent `pg_dump` or another supported database backup, including required roles and application-specific restore dependencies. Protect any temporary dump files.
- Back up to a separate location; schedule backups, set retention, and alert on failure. Protect storage credentials and repository passwords separately.
- Periodically check repository integrity and restore into an isolated environment; verify both database and application files. A full `restic check --read-data` reads all repository data and can incur bandwidth or retrieval costs.
- Before changing retention or repairing a damaged repository, review the official instructions and preserve a separate copy for rollback where possible.

## Sources

- [Restic repository, license and supported backends](https://github.com/restic/restic)
- [Restic repository maintenance](https://restic.readthedocs.io/en/stable/045_working_with_repos.html)
- [Restic troubleshooting and integrity checks](https://restic.readthedocs.io/en/stable/077_troubleshooting.html)
- [Docker volumes](https://docs.docker.com/engine/storage/volumes/)
- [PostgreSQL SQL dumps](https://www.postgresql.org/docs/current/backup-dump.html)

## Last reviewed

2026-10-17
