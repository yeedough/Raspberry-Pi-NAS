# Backups and recovery

I use encrypted Restic backups on a separate USB disk. The aim is to recover the services and their data without backing up the entire media collection.

## Schedule and retention

- Backup disk: 500 GB Hitachi, ext4, mounted at `/mnt/backup`.
- Restic repository: `/mnt/backup/restic-nas`.
- Daily backup at **04:00 Europe/Istanbul**.
- Retention: **7 daily and 4 weekly snapshots**.

## What's included

- Jellyfin settings and database.
- NAS configuration.
- Nextcloud application, data and SQL export.
- Monitoring, homepage and printer-service configuration, including the credentials needed for recovery.
- Homepage source and relevant systemd units.
- Consistent snapshots of the Uptime Kuma and leaderboard databases.

Movies and other personal directories are excluded. This is a selected-data backup, not a full image of the primary disk. Capacity depends on the selected data and retained versions.

## Keeping the data consistent

Nextcloud is offline during its backup so its files and SQL export describe the same application state.

The extra backup step captures the Kuma and leaderboard SQLite databases through the online backup API, then runs `PRAGMA integrity_check`. Copying live database files alone could miss transactions still in the WAL.

If Nextcloud is down when the backup starts, the job fails because it cannot make a consistent SQL export. After restoring Nextcloud, I can rerun the missed job with `sudo systemctl start nas-backup.service`. The daily schedule stays in place.

I verified this recovery path after a startup failure. The rerun created a new Restic snapshot, the repository check passed, and both applications responded afterward. Backup coverage of the new LAN readiness helper and systemd drop-ins still needs verification.

## Recovery checks

Recovery checks cover an uploaded file, a SQL import containing user/file metadata, and restored copies of the Kuma and leaderboard databases. Both restored SQLite databases passed integrity checks; Kuma's eight monitors and notification assignments were present.

A complete replacement-host recovery is still a separate exercise.

## Restoring

The private recovery runbook on the backup disk contains the full procedure. Keep the repository password and recovery key protected.

Restore to a temporary location first and validate the data before replacing anything live. Stop the affected service before replacing its database, restore matching configuration and permissions, and avoid mixing a restored SQLite database with old WAL/SHM sidecars.

See [monitoring recovery](monitoring.md#local-backup-and-recovery) for the Kuma and leaderboard paths.

## What remains

The backup disk is attached to the same Pi and shares the same physical location. Off-site backup is on hold until I choose a destination.

I also want longer USB and power tests during backup activity. See [USB storage](usb-storage.md) for the earlier reset and driver workaround.

[Back to README](../README.md)
