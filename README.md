# Raspberry Pi NAS

Personal NAS built around a Raspberry Pi 5 (8 GB), running Debian 13 ARM64.

Documentation updated **2026-12-01**, based on progress notes through **2026-11-30** and earlier repository documentation. No new live check of the Pi was performed for this update.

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
| Backups | Daily at 04:00 Europe/Istanbul; 7 daily + 4 weekly snapshots; file and SQL restore tests passed |

## Documentation

- [USB storage and UAS workaround](docs/usb-storage.md): why the workaround exists, what the kernel option means, how to inspect the active driver, and remaining reliability concerns.
- [Storage protection and service management](docs/storage-protection.md): startup guards, periodic checks, systemd commands and test coverage.
- [Applications and access](docs/applications.md): Jellyfin, Nextcloud, data placement and network context.
- [Backups and recovery](docs/backups.md): schedule, retention, included/excluded data, consistency, restore evidence and the local recovery runbook.

## Latest update: homepage and printer monitoring

The homepage and printer-monitoring services are documented as deployed. Public printer status is limited to model, state, progress, remaining minutes and freshness. Printer controls, serial numbers, filenames and credentials are not exposed by the status interface.

Status mapping, stale-data handling and privacy tests passed. Active printing has not yet been observed during validation. Homepage and monitoring source remain local and have not been published to this repository; this update documents their status only.

## Important limits

Both disks are directly USB-connected. The UAS workaround is active, but one reset occurred when the backup disk was connected. Sustained USB and power reliability remains unverified.

Nextcloud is offline during its consistent backup. Backups include Jellyfin settings/database, NAS configuration, and Nextcloud application/data plus SQL export; movies and other personal directories are excluded. An off-site backup remains pending.

## Next steps

1. Test Nextcloud after a planned reboot.
2. Configure Nextcloud client syncing.
3. Verify long-term USB and power reliability with both drives connected.
4. Add an off-site backup.
5. Validate printer status during an active print.
6. Complete earlier outstanding checks for Jellyfin Direct Play, SMART pass-through compatibility and wired Gigabit networking.

Keep credentials, private keys and access tokens out of this repository. Connection credentials remain in private local notes.

