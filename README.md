# Raspberry Pi NAS

Personal NAS built around a Raspberry Pi 5 (8 GB), running Debian 13 ARM64.

Documentation updated: **2026-12-02**

## Current status

| Component | Documented status |
| --- | --- |
| SSH and Tailscale | Working |
| Primary storage | 1 TB Seagate HDD, ext4, mounted at `/mnt/storage` |
| Backup storage | 500 GB Hitachi HDD, ext4, mounted at `/mnt/backup` |
| Jellyfin | Running; protected startup and reboot test passed |
| Nextcloud 34.0.6 | Installed with PostgreSQL and Redis; data on the primary HDD; HTTPS access requires Tailscale |
| Public homepage | Served through Tailscale Funnel; Nextcloud remains private |
| Printer monitoring | Two printers monitored through Bambu Cloud; service enabled at boot; both reported idle during verification |
| Storage protection | Startup drive-identity/write checks and periodic storage checks for both applications; simulated missing storage stopped both |
| Backups | Daily at 04:00 Europe/Istanbul; 7 daily + 4 weekly snapshots; file, SQL, Kuma and leaderboard restore checks passed |
| Monitoring | Uptime Kuma: eight checks with Gmail alerts; dashboard restricted to Tailscale |
| Disk health | Both HDDs monitored by smartd; short self-tests passed; weekly tests scheduled |

## Documentation

- [USB storage and UAS workaround](docs/usb-storage.md): why the workaround exists, what the kernel option means, how to inspect the active driver, and remaining reliability concerns.
- [Storage protection and service management](docs/storage-protection.md): startup guards, periodic checks, systemd commands and test coverage.
- [Applications and access](docs/applications.md): Jellyfin, Nextcloud, data placement and network context.
- [Backups and recovery](docs/backups.md): schedule, retention, included/excluded data, consistency, restore evidence and the local recovery runbook.

- [Monitoring and alerts](docs/monitoring.md): health checks, Gmail notifications, SMART schedules, dashboard access, backup recovery and deferred work.

## Important limits

Both disks are directly USB-connected. The UAS workaround is active, but one reset occurred when the backup disk was connected. Sustained USB and power reliability remains unverified.

Nextcloud is offline during its consistent backup. Backups include Jellyfin settings/database, NAS configuration, Nextcloud application/data plus SQL export, monitoring configuration, homepage/printer configuration, and consistent Kuma/leaderboard database snapshots; movies and other personal directories are excluded. Off-site backup and Pi-hole are deferred by request. WhatsApp alerts remain unconfigured.

## Next steps

1. Test Nextcloud after a planned reboot.
2. Configure Nextcloud client syncing.
3. Verify long-term USB and power reliability with both drives connected.
4. Revisit off-site backup when a destination is chosen.
5. Validate printer status during an active print.
6. Complete earlier outstanding checks for Jellyfin Direct Play and wired Gigabit networking.

