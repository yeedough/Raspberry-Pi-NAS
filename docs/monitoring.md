# NAS-PI monitoring

Updated 2 December 2026. Uptime Kuma 2.5.13 runs on the Pi alongside the existing applications. Its dashboard is on private Tailscale HTTPS port 9443, requires Tailscale, and has a separate login saved in the private local `MONITORING_LOGIN.txt`. The dashboard is not published through Funnel. The public homepage remains on port 8443.

## Checks and email

| Check | How it works |
| --- | --- |
| Jellyfin | HTTP GET to its `/health` endpoint every minute |
| Nextcloud | HTTP GET to `/status.php` every minute; this checks HTTP availability, not a user login or database transaction |
| Public homepage | HTTPS GET through the Pi's Tailscale hostname every minute; TLS certificates are verified |
| Primary and backup HDD SMART | A local collector reads SMART data every 15 minutes and pushes a summary to Kuma |
| Storage mount guards | Checks exact HDD filesystem UUIDs, ext4, read/write mount state and a flushed temporary write |
| Daily backup freshness | Checks the backup service result and that the latest `nas-config` snapshot is less than 30 hours old |
| Printer monitor service | Checks that `nas-printers` is active and its status file was updated within three minutes; a printer being switched off is normal |

`nas-health.timer` runs `/usr/local/sbin/nas-health`. Push monitors expect reports within 20 minutes. All monitors use two retries before alerting, so a failure notification is not immediate. Health state and SMART baselines are saved privately in `/var/lib/nas-infra/health.json`. Collector delivery errors are recorded in the system journal and cause its service to fail; missed reports are also detected by Kuma.

Gmail SMTP uses port 465 with TLS and certificate verification. The app password and recipient are stored in Kuma's private database, not in public website files or source code. The notification is attached to all eight monitors and is the default for future monitors. Gmail accepted the test message on 2 December 2026; acceptance does not prove inbox placement. The temporary SMTP transfer file was deleted from the Pi. The user's local `ALERTS_LOGIN.txt` remains private and is excluded from Git.

Both smartd and the collector inspect disk health. smartd explicitly tracks both stable disk identities and schedules short self-tests on Sundays at 02:00 and 03:00, Europe/Istanbul. It logs temperature changes and warnings. The collector reports failed SMART health, reallocated/pending/uncorrectable sectors, temperature at least 55 C, failed recent self-tests, and increases in timeout/CRC counters. Historical counter values establish the initial baseline rather than automatically declaring a disk failed. Standby checks do not deliberately spin a disk up: the collector retains the last verified result for at most seven days. The storage write checks may nevertheless wake a disk.

Both drives passed short self-tests during installation. At the initial collector run the primary HDD was 50 C and the backup HDD 33 C. No reallocated, pending or uncorrectable sectors were reported. The primary's historical command timeouts and backup's historical CRC/reallocation-event counts require trend monitoring, not an assumption of current failure.

## Deployment and commands

Compose is `/opt/nas-infra/compose.yaml`; Kuma data is `/var/lib/nas-infra/kuma`. Host networking lets Kuma reach the local Tailscale listener; `UPTIME_KUMA_HOST=127.0.0.1` restricts the web listener to localhost. Tailscale Serve proxies private port 9443 to localhost 3001. A Docker bridge originally could not reach the Tailscale endpoint and returned connection refused; host networking resolved that without disabling TLS verification.

```sh
sudo docker compose -f /opt/nas-infra/compose.yaml ps
sudo systemctl status smartmontools nas-health.timer
sudo systemctl start nas-health.service
sudo journalctl -u nas-health.service -n 30
sudo tailscale serve status
```

The configured Docker memory cap is not enforced: the running kernel reports no memory-limit support. CPU quota and bounded Docker logs are configured. No kernel command-line change or reboot was made for this installation.

Setup helpers in this folder take secrets from private files/stdin. `setup-kuma.cjs` creates missing checks and requires `conditions: []` with this Kuma version. `configure-email.py` validates Gmail settings, tests SMTP, then creates or updates the named notification through Kuma's authenticated API. Rerunning it sends another test email. Push tokens are credentials and must never be published.

## Local backup and recovery

The existing daily 04:00 encrypted Restic backup now calls `/usr/local/sbin/nas-backup-extra` before application downtime. It includes monitoring configuration and credentials, printer credentials, homepage source, relevant systemd units, smartd configuration, the Kuma database and leaderboard. The two SQLite databases use the online backup API followed by `PRAGMA integrity_check`; copying live SQLite files alone could miss WAL transactions. Existing Nextcloud/Jellyfin consistency steps and retention (7 daily and 4 weekly) remain in place.

Restic contains the databases beneath `/var/lib/nas-backup/staging/var/lib/nas-infra/kuma/kuma.db` and `/var/lib/nas-backup/staging/var/lib/nas-homepage/scores.sqlite3`. Restore to a temporary directory first. Stop Kuma before replacing its database; stop `nas-homepage` before replacing the leaderboard. Restore the matching configuration and units, preserve private directory permissions, and restore leaderboard ownership to `nas-homepage:nas-homepage`. Do not overwrite a live SQLite database or leave stale WAL/SHM sidecars from a different database alongside a restored copy. Restart services, run integrity checks, and confirm dashboard checks and the leaderboard. Existing full NAS recovery instructions remain in `/mnt/backup/RESTORE.txt`.

The encrypted repository contains secrets; keep its password/recovery key separately protected. An extra USB disk attached to this Pi is still a local backup. Off-site backup was explicitly deferred; the measured pre-monitoring repository was 315 MiB with approximately 842 MiB of restore data, excluding movies and other personal folders.

The expanded backup completed successfully on 2 December 2026. Kuma and leaderboard databases were restored from Restic into private temporary files; both passed SQLite integrity checks, and the restored Kuma database contained all eight monitors and their notification assignments. Temporary restore files were removed. Nextcloud and Jellyfin resumed after the backup.

## Limits and deferred work

- Kuma running on this Pi cannot send an email if the Pi loses power or its internet connection fails. The same-host HTTPS check does not independently test the public Funnel route from the internet. External monitoring would be needed for those failures.
- An HTTP 200 check does not prove every application feature works. Backup freshness does not replace repository checks or restore tests.
- Planned Nextcloud/Jellyfin backup downtime can produce notifications if it exceeds the retry window.
- Gmail delivery depends on Google and the network. Changing the Google account password can revoke its app passwords.
- WhatsApp alerts are not configured; they need a separate provider/account setup.
- Pi-hole was stopped and its restart policy disabled after the user's deferral. Its image and inactive data remain, but it is absent from the active Compose file; no router/client DNS changes were made.
- Off-site backup and Ender 3/Klipper integration are deferred at the user's request.

