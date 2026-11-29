# Applications and access

Documented state as of 2026-11-29. No new live service check was performed for this update.

## Jellyfin

Jellyfin is running. Protected startup and a reboot test passed.

- Compose file: `/home/yeat/docker/jellyfin/compose.yaml`.
- Host media: `/mnt/storage/jellyfin/media`, mounted read-only as `/media`.
- Persistent settings and cache are under `/mnt/storage/jellyfin`.
- Local playback was tested during initial setup; Direct Play versus transcoding remains unverified.
- Jellyfin settings and database are backed up; movies are excluded.

Use the private connection notes for the web address. See [storage protection](storage-protection.md) for service commands.

## Nextcloud

Nextcloud 34.0.6 is installed with PostgreSQL and Redis. Data resides on the primary HDD. HTTPS access uses the NAS Tailscale hostname and requires Tailscale access.

Both startup storage checks and periodic checks are installed. Simulated missing storage successfully stopped Nextcloud.

Nextcloud is taken offline during its consistent backup, which includes application/data files and a SQL export. File restoration and SQL import with user/file metadata passed testing. See [backups and recovery](backups.md).

Remaining work:

1. Test Nextcloud after a planned reboot.
2. Configure client syncing.

The public documentation intentionally omits credentials and the private Tailscale hostname. Use local connection notes for those details.

## Network and hardware context

SSH and Tailscale are documented as working. Earlier documentation records Wi-Fi networking; wired Gigabit migration remains pending. Do not infer that off-site access or every client has been tested simply because Tailscale is running.

The NAS is a Raspberry Pi 5 with 8 GB RAM, Debian 13 ARM64 and a 64 GB microSD for the OS and Docker engine. Application data belongs on the primary HDD.

[Back to README](../README.md)
