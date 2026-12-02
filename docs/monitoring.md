# Monitoring and alerts

I use Uptime Kuma 2.5.13 for service checks and email alerts, with smartd and a local collector watching the disks.

The dashboard is private on Tailscale HTTPS port 9443 and has its own login. It is not published through Funnel.

## Health checks

| Check | How it works |
| --- | --- |
| Jellyfin | HTTP GET to `/health` every minute |
| Nextcloud | HTTP GET to `/status.php` every minute |
| Homepage | HTTPS GET through the Pi's Tailscale hostname every minute, with certificate verification |
| Primary HDD SMART | Local SMART collector every 15 minutes |
| Backup HDD SMART | Local SMART collector every 15 minutes |
| Storage mounts | Expected filesystem UUIDs, ext4, read/write state and a flushed temporary write |
| Backup freshness | Successful backup service result and a `nas-config` snapshot less than 30 hours old |
| Printer monitor | Active `nas-printers` service and a status file updated within three minutes |

A printer being switched off is normal; the printer check watches the monitoring service itself.

`nas-health.timer` runs `/usr/local/sbin/nas-health`. Push monitors expect a report within 20 minutes, and all monitors use two retries before alerting. Collector delivery errors go to the system journal and fail the collector service; Kuma also detects missed reports.

## Email alerts

Gmail SMTP uses TLS on port 465 with certificate verification. Notifications are attached to all eight monitors and enabled by default for future monitors.

The SMTP test was accepted by Gmail. Inbox delivery still depends on the mail provider and network. Credentials and the recipient address stay in Kuma's private database.

## Disk health

smartd follows stable disk identities and schedules short self-tests on Sundays at 02:00 and 03:00, Europe/Istanbul.

The collector watches for:

- Failed SMART health or recent self-tests.
- Reallocated, pending or uncorrectable sectors.
- Temperatures of 55 C or higher.
- Increases in timeout and CRC counters.

Historical counters form a baseline so old errors do not automatically trigger a new failure. State and baselines live in `/var/lib/nas-infra/health.json`.

SMART checks avoid deliberately waking standby disks and retain the last verified result for up to seven days. Storage write checks can still wake a disk.

Both drives passed short self-tests. Earlier timeout and CRC-related counters make trend monitoring useful even when the current health check passes.

## Deployment

Compose configuration lives at `/opt/nas-infra/compose.yaml`, with Kuma data at `/var/lib/nas-infra/kuma`.

Kuma uses host networking to reach the local Tailscale listener. `UPTIME_KUMA_HOST=127.0.0.1` keeps its web listener on localhost, and Tailscale Serve proxies private port 9443 to localhost 3001. This avoids the connection problem encountered with bridge networking while preserving TLS verification.

CPU quota and bounded Docker logs are configured. The kernel does not support the configured Docker memory limit, so that cap is not enforced.

Useful commands on the Pi:

```sh
sudo docker compose -f /opt/nas-infra/compose.yaml ps
sudo systemctl status smartmontools nas-health.timer
sudo systemctl start nas-health.service
sudo journalctl -u nas-health.service -n 30
sudo tailscale serve status
```

## Local backup and recovery

The daily encrypted Restic backup runs `/usr/local/sbin/nas-backup-extra` before application downtime. It captures monitoring and printer configuration, homepage source, relevant systemd units, smartd configuration and consistent Kuma/leaderboard database snapshots.

Both SQLite databases use the online backup API followed by `PRAGMA integrity_check`, avoiding an incomplete copy of live WAL-backed data.

The database paths inside the backup are:

- `/var/lib/nas-backup/staging/var/lib/nas-infra/kuma/kuma.db`
- `/var/lib/nas-backup/staging/var/lib/nas-homepage/scores.sqlite3`

Restore into a temporary directory first. Stop Kuma before replacing its database, and stop `nas-homepage` before replacing the leaderboard. Restore matching configuration and units, preserve private directory permissions and restore leaderboard ownership to `nas-homepage:nas-homepage`.

Do not overwrite a live SQLite database or leave WAL/SHM sidecars from a different database alongside a restored copy. After restarting, check database integrity, dashboard monitors and the leaderboard.

Restored copies of both databases passed integrity checks, including Kuma's eight monitors and notification assignments. See [backups and recovery](backups.md) for coverage, retention and the wider recovery plan.

## Limits and plans

- Monitoring on the Pi cannot send an alert when the Pi loses power or internet access. An external monitor would cover that gap.
- The same-host HTTPS check does not test the public Funnel route independently from the internet.
- HTTP availability does not prove a login, database transaction or every application feature works.
- Backup freshness is useful, but does not replace repository checks or recovery drills.
- Planned application downtime during backups can trigger alerts if it exceeds the retry window.
- Gmail app passwords may be revoked when the account password changes.
- WhatsApp alerts need a separate provider/account setup and are not configured.
- Pi-hole is stopped and excluded from the active Compose setup. It is on hold, along with off-site backup and Ender 3/Klipper integration.

[Back to README](../README.md)

## Backup HDD SMART alert investigation — 2 December 2026

At 05:31 Europe/Istanbul the collector could not read SMART health; Kuma marked the check down at 05:33. Direct diagnostics showed SMART PASSED, zero reallocated/pending/uncorrectable sectors, an earlier passed short self-test and unchanged historical counters. No recent USB or disk I/O errors were found in the inspected kernel logs.

The collector's sleep handling was defective: smartctl exit code 2 also represents an open/identify failure, and the code required an optional JSON power_mode field. It now requests the documented distinct standby exit code 3. Only that code retains a recent verified health result; genuine read errors and missing/stale baselines still fail. Five regression tests passed and the live monitor recovered at 05:40, reporting 35 C. The original raw response was not retained, so standby is the likely trigger, not conclusively proven. The corrected sleep path was tested with simulated responses; natural standby has not yet been observed after this patch.
