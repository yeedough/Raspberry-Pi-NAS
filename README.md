# Raspberry Pi NAS

My home NAS, built around a Raspberry Pi 5. I use it for media streaming, private file storage, a small public homepage and printer status monitoring.

This repository documents the setup, the choices behind it and what I want to improve next. Deployment scripts and application source are not included yet.

## The setup

| Hardware | Role |
| --- | --- |
| Raspberry Pi 5, 8 GB RAM | Debian 13 ARM64, Docker and systemd services |
| 64 GB microSD | Operating system and Docker engine |
| 1 TB Seagate HDD | Application data and media, formatted as ext4 |
| 500 GB Hitachi HDD | Local encrypted Restic backups, formatted as ext4 |

Both disks connect over USB. A driver workaround addresses earlier storage timeouts, while startup guards keep applications from writing to the wrong disk when a mount is missing.

## What I've built

- **Media streaming:** Jellyfin, with media mounted read-only and storage checks before startup.
- **Private files:** Nextcloud with PostgreSQL and Redis, accessed over Tailscale HTTPS.
- **Public homepage:** served through Tailscale Funnel, with a leaderboard and limited printer status.
- **Printer monitoring:** two printers connected through Bambu Cloud. The public page shows status without exposing filenames, serial numbers or controls.
- **Backups:** daily encrypted Restic snapshots, keeping seven daily and four weekly copies. These cover application data and configuration, including consistent database snapshots; movies are excluded.
- **Health monitoring:** eight Uptime Kuma checks with email alerts, plus SMART monitoring and weekly disk self-tests. The dashboard stays private on Tailscale.

## How it works

- [Applications and access](docs/applications.md)
- [USB storage and the UAS workaround](docs/usb-storage.md)
- [Storage protection and service management](docs/storage-protection.md)
- [Backups and recovery](docs/backups.md)
- [Monitoring and alerts](docs/monitoring.md)

## What I'm working on next

- Test both applications after reboot with the new LAN readiness check, then set up Nextcloud client syncing.
- Run longer storage and backup tests with both USB disks connected.
- Check the printer status page during an active print.
- Confirm Jellyfin Direct Play and move to wired Gigabit networking.

Off-site backups are on hold until I choose a destination. Pi-hole and Ender 3/Klipper integration are also on hold; WhatsApp alerts are not configured.

## Known limitations

The backup disk lives beside the primary disk, so it does not protect against loss of the whole setup. Backups cover selected data, not a full disk image.

Storage guards reduce the risk of writing to a missing mount, but cannot fix USB or power problems. Long-term reliability still needs testing.

Monitoring runs on the Pi itself. It cannot send an alert if the Pi loses power or internet access, and its local HTTPS check does not independently verify public access from outside the network.
