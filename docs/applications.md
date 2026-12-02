# Applications and access

I keep file storage and administration private on Tailscale, with only the homepage exposed through Funnel.

## Jellyfin

Jellyfin stores its settings and cache on the primary HDD. Media lives at `/mnt/storage/jellyfin/media` and is mounted read-only as `/media`.

Startup goes through a systemd storage guard so Jellyfin does not start against a missing or incorrect mount. Protected startup works across a reboot. See [storage protection](storage-protection.md) for service commands.

Local playback works; checking Direct Play versus transcoding is still on my list. Backups include settings and the database, but exclude movies.

## Nextcloud

Nextcloud 34.0.6 uses PostgreSQL and Redis, with application data on the primary HDD. HTTPS access requires Tailscale.

Like Jellyfin, it has startup storage checks and a periodic watcher. Both applications stop when a simulated missing-storage condition is detected.

Nextcloud is taken offline for its backup so the files and SQL export stay consistent. File recovery and SQL import have been tested.

Next up: check startup after a planned reboot and configure client syncing.

## Homepage and printer status

The homepage runs as `nas-homepage` and is published through Tailscale Funnel. It includes a leaderboard and a printer-status view.

The `nas-printers` service starts at boot and reads two printers through Bambu Cloud. The public view is limited to model, state, progress, remaining minutes and freshness. Filenames, serial numbers, credentials and printer controls stay out of that interface.

Monitoring credentials use a root-only file supplied through systemd credentials. Status mapping, stale-data handling and privacy checks are covered; active-print behavior still needs checking.

The homepage and printer-monitoring source are not included in this repository yet.

## Monitoring

Uptime Kuma provides a private dashboard for application, storage, backup and printer-service checks. Email notifications and SMART monitoring are configured. See [monitoring and alerts](monitoring.md) for the checks and their limits.

## Network and storage

The Pi currently uses Wi-Fi; wired Gigabit networking is planned. SSH and private application access use Tailscale. Application data belongs on the primary HDD, while the microSD holds the OS and Docker engine.

[Back to README](../README.md)
