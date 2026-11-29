# Raspberry Pi NAS

Personal NAS built around a Raspberry Pi 5 (8 GB), running Raspberry Pi OS Lite / Debian 13 ARM64.

## Current status

Last verified: **2026-11-29**.

| Component | Status |
| --- | --- |
| SSH, Docker and Docker Compose | Working |
| Primary HDD | Mounted at `/mnt/storage`; approximately 866 GiB free |
| Jellyfin 12.4.0 | Running; Docker health check and HTTP health endpoint healthy |
| HDD mount protection | Installed and tested for Jellyfin; startup enabled through systemd |
| Tailscale | Installed; service observed active. Off-site access not verified in this session |
| Nextcloud | Not installed; data and database directories prepared |
| Backups | Not configured |

## Hardware and storage

- Raspberry Pi 5, 8 GB RAM; official 27 W power supply.
- 64 GB microSD for the OS and Docker engine.
- Seagate ST1000LM049 1 TB HDD through a UGREEN USB–SATA adapter; ext4, label `NAS_STORAGE`.
- HDD UUID: `59d5e1ef-ce51-426c-a4da-c1f8fbc61062`.
- Hitachi 500 GB HDD reserved for selected backups; not yet prepared.
- Last documented network setup: Wi-Fi, reserved LAN address `192.168.1.30`. Wired Gigabit migration remains planned.
- Powered USB hub setup remains unfinished.

Persistent application data belongs on the HDD:

```text
/mnt/storage/
├── jellyfin/
│   ├── config/
│   ├── cache/
│   └── media/
└── nextcloud/
    ├── data/
    └── database/
```

### USB reliability

The adapter previously suffered UAS timeouts and disconnects, causing filesystem and Jellyfin database errors. The boot option `usb-storage.quirks=174c:1153:u` in `/boot/firmware/cmdline.txt` forces the `usb-storage` driver.

An unmounted read-only filesystem check and an initial 4 GiB write/read test passed after this change. Extended reliability testing and SMART pass-through compatibility remain unresolved.

## Jellyfin

- Web interface: http://192.168.1.30:8096
- Compose file: `/home/yeat/docker/jellyfin/compose.yaml`
- Host media directory: `/mnt/storage/jellyfin/media`, mounted read-only as `/media`.
- Local playback was tested during initial setup; Direct Play versus transcoding remains unverified.

### Protected startup

Use systemd so the storage check runs before startup:

```bash
sudo systemctl start nas-jellyfin
sudo systemctl stop nas-jellyfin
sudo systemctl status nas-jellyfin
curl http://192.168.1.30:8096/health
```

Installed on the NAS:

| File | Purpose |
| --- | --- |
| `/usr/local/sbin/nas-storage-check` | Verify exact mount, UUID, ext4 filesystem and write access with a temporary file and fsync |
| `/etc/systemd/system/nas-jellyfin.service` | Start Compose after Docker, network-online and the HDD mount; stop with mount loss |
| `/usr/local/sbin/nas-storage-watch` | Stop the managed Jellyfin service if the storage check fails |
| `/etc/systemd/system/nas-storage-watch.service` | Run the periodic check |
| `/etc/systemd/system/nas-storage-watch.timer` | Schedule checks approximately every minute |

The service and timer are enabled at boot. Docker's restart policy remains `no`, and Compose bind mounts retain `create_host_path: false`. Start Jellyfin through systemd rather than directly through Docker to apply the startup guard.

**Validation:** isolated mount-namespace tests rejected missing, incorrect and read-only mounts. A simulated missing mount triggered an actual Jellyfin stop; the live HDD stayed mounted. Jellyfin was then restarted through systemd and returned healthy.

**Limits:** reboot behavior and physical USB failure have not been tested. Periodic checks are not instantaneous, and blocked kernel I/O can delay shutdown. After a storage-check shutdown, investigate the drive before manually restarting. Nextcloud will need its own service dependency when installed.

## Next steps

1. Test protected startup after a planned reboot.
2. Verify the backup drive and powered USB setup.
3. Configure versioned backups of important files and application configuration; test restoration. The 500 GB drive cannot cover a full 1 TB source.
4. Deploy Nextcloud with mount protection, consistent file/database backups and HTTPS access.
5. Verify Jellyfin Direct Play, complete longer storage tests and migrate to wired networking.

Keep credentials, private keys and access tokens out of this repository.
