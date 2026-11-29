# Backups and recovery

Documented state as of 2026-11-29. No new backup run or live restore was performed for this documentation update.

## Repository and schedule

- Backup disk: 500 GB Hitachi, ext4, mounted at `/mnt/backup`.
- Restic repository: `/mnt/backup/restic-nas`.
- Schedule: daily at **04:00 Europe/Istanbul**.
- Retention: **7 daily + 4 weekly snapshots**.

The notes record this retention policy, not an independently counted inventory of current snapshots. They do not specify the scheduler unit name or exact retention command.

## Coverage

| Included | Excluded |
| --- | --- |
| Jellyfin settings and database | Movies |
| NAS configuration | Other personal directories |
| Nextcloud application and data | A complete image of the primary disk |
| Nextcloud SQL export | |

This is a selected-data backup. The 500 GB destination cannot be assumed to accommodate a fully occupied 1 TB source; actual backup capacity depends on the selected data and retained versions.

## Consistency

Nextcloud is offline during its consistent backup. The backup includes its files and SQL export, providing both parts needed for recovery. Keeping the application offline during capture prevents application writes from changing its state during that backup window.

The notes do not specify the exact stop/export/copy/restart sequence or Jellyfin database capture procedure. Consult the installed backup implementation before changing that workflow.

## Restore evidence

The documented restore test passed for:

- An uploaded file.
- A SQL import with user and file metadata.

This validates those tested recovery steps. It does not establish that a complete replacement-host restore has been performed.

## Recovery instructions

The local recovery runbook is `/mnt/backup/RESTORE.txt`. The recovery key is also on the backup disk. Use that runbook for the actual restore procedure; this page does not reproduce credentials or invent restore commands.

Before a future recovery drill, inspect the runbook and repository access, select the intended snapshot, and restore into an isolated destination for validation before replacing live data.

## Remaining work

Add an off-site backup. The current backup disk is directly connected to the same Pi, so it remains in the same physical location as the primary disk.

Long-term USB and power reliability still needs testing, including during backup activity. Review [USB storage](usb-storage.md) for the known reset and workaround.

[Back to README](../README.md)
