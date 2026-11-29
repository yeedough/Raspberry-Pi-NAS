# USB storage and the UAS workaround

Status evidence: NAS progress notes dated 2026-11-29 and the previous repository README. No live hardware check was performed for this documentation update.

## Storage layout

- Primary: Seagate ST1000LM049 1 TB HDD, ext4, mounted at `/mnt/storage`, through a UGREEN USB–SATA adapter.
- Backup: Hitachi 500 GB HDD, ext4, mounted at `/mnt/backup`.
- Both drives are directly USB-connected.
- The Pi uses an official 27 W power supply; sustained reliability with both disks remains to be established.

## Why the workaround exists

The adapter previously experienced UAS timeouts and disconnects, followed by filesystem and Jellyfin database errors. The recorded workaround changes which USB storage driver handles the matching adapter.

The configured kernel command-line option in `/boot/firmware/cmdline.txt` is:

```text
usb-storage.quirks=174c:1153:u
```

The syntax is `vendor-ID:product-ID:flags`. Here, `174c:1153` identifies the USB adapter, and `u` means `IGNORE_UAS`: Linux should not bind the matching device to the `uas` driver. The documented result on this NAS is use of the `usb-storage` driver. This applies to devices matching those IDs, rather than disabling UAS for every USB disk. See the [Linux kernel parameter documentation](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html).

This is a driver compatibility workaround. It does not repair damaged filesystems, fix a faulty cable or establish that power delivery is reliable.

## Read-only verification

Run these on the Pi:

```bash
cat /proc/cmdline
lsusb
lsusb -t
findmnt /mnt/storage
findmnt /mnt/backup
sudo journalctl -k -b --no-pager
```

Check that the running command line contains the quirk, identify the matching adapter using `lsusb`, and inspect its driver in `lsusb -t`. The expected driver for that adapter is `usb-storage`. Map devices carefully; other adapters can legitimately use different drivers.

The boot-file setting describes the next boot configuration; `/proc/cmdline` describes the current boot. This page records an existing setting and does not require another reboot or configuration change.

## Evidence and limits

- An unmounted read-only filesystem check passed.
- An initial 4 GiB write/read test passed after the workaround.
- One reset occurred when the Hitachi backup disk was connected.
- Long-duration testing with both drives, power reliability and SMART pass-through compatibility remain unresolved.

Next validation should cover sustained application and backup activity with both drives attached, reviewing kernel logs for resets, disconnects and I/O errors. A short successful transfer alone does not establish long-term reliability.

[Back to README](../README.md)
