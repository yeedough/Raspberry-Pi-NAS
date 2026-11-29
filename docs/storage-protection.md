# Storage protection and service management

Status evidence: progress notes dated 2026-11-29 and the previous README. The installed scripts and unit files were not re-read from the NAS during this documentation update.

## What the guards protect

Application directories reside on the primary HDD. A directory can still exist when its intended disk is absent, so checking only that a path exists is insufficient. Startup guards check drive identity and write access before allowing the applications to start.

Both Jellyfin and Nextcloud have UUID/write-check startup guards and periodic storage checks. Simulated missing storage successfully stopped both applications.

The original Jellyfin implementation is documented as checking the exact mount, expected UUID, ext4 filesystem, and a temporary write followed by fsync. Its systemd service depends on Docker, network readiness and the HDD mount, and stops with mount loss. A periodic watcher checks approximately once a minute.

## Recorded Jellyfin components

| Installed path | Purpose |
| --- | --- |
| `/usr/local/sbin/nas-storage-check` | Validate storage before startup |
| `/etc/systemd/system/nas-jellyfin.service` | Manage protected Compose startup and shutdown |
| `/usr/local/sbin/nas-storage-watch` | Stop Jellyfin when the check fails |
| `/etc/systemd/system/nas-storage-watch.service` | Run the periodic check |
| `/etc/systemd/system/nas-storage-watch.timer` | Schedule the periodic check |

The original Jellyfin service and timer are documented as enabled at boot. Docker restart policy is `no`, and Compose bind mounts use `create_host_path: false`. These settings support keeping startup under systemd control and avoiding automatic creation of missing host directories.

The latest notes confirm equivalent startup and periodic protection for Nextcloud, but do not give its watcher implementation or timer names. Inspect installed units before assuming those details.

## Manage applications

Run on the Pi:

```bash
sudo systemctl status nas-jellyfin nas-nextcloud
sudo systemctl start nas-jellyfin
sudo systemctl stop nas-jellyfin
sudo systemctl start nas-nextcloud
sudo systemctl stop nas-nextcloud
```

Start services through systemd so their guards run. If a storage check stopped an application, investigate the storage problem before restarting.

Read-only inspection:

```bash
sudo systemctl cat nas-jellyfin nas-nextcloud
sudo systemctl status nas-storage-watch.timer
sudo journalctl -u nas-jellyfin -u nas-nextcloud -b --no-pager
findmnt /mnt/storage
```

## Completed tests

- Original isolated mount-namespace tests rejected missing, incorrect and read-only mounts.
- Simulated missing storage stopped both applications.
- Jellyfin protected startup passed a reboot test.

## Remaining limits

Nextcloud still needs its planned reboot test. Physical USB failure behavior remains unverified. Periodic checks have a detection delay, and blocked kernel I/O can delay shutdown. These guards do not replace backups or resolve the underlying USB reliability issue.

[Back to README](../README.md)
