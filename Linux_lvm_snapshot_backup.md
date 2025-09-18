# LVM Snapshot Backup & Recovery — Step-by-step

**Target**: On-prem Linux server using LVM. Two physical disks (example: `/dev/sda` — 500 GB, `/dev/sdb` — 2 TB) combined so `/` shows ~2.3 TB. You want to create LVM snapshots, store snapshot backups in a directory on the same disks, and be able to recover the system.

> ⚠️ Important safety note
> - Storing snapshots/backups **on the same physical disks** as the origin is a single point of failure: if the disk(s) die or the controller fails, both original and backups are lost. For real disaster recovery, copy snapshots to an external disk or to a NAS/offsite storage.
> - The steps below are *powerful* and can destroy data if mistyped. Replace `vg0`, `root`, `/dev/sda`, `/dev/sdb`, and `/backup` with names used on your system.

-----

## Quick overview (what you'll accomplish)
1. Inspect LVM layout and free space.
2. (If needed) create extra space for snapshots on the same disks (image-as-PV via loopback) — **optional** but shown.
3. Create an LVM snapshot of the root LV.
4. Mount the snapshot read-only and copy its contents into a directory (e.g., `/backup/snapshots/` on same disks).
5. Clean up the snapshot LV.
6. Recover either by merging the snapshot back into the origin (block-level restore) or by restoring from the copied files (rsync restore).

-----

## Table of contents
- Prerequisites / assumptions
- 0. Identify your LVM layout
- 1. Prepare a directory to store snapshot copies
- 2. Ensure the VG has free space (or create loopback PV)
- 3. Create an LVM snapshot
- 4. Mount snapshot and copy files to directory (rsync)
- 5. Verify, unmount, and clean snapshot
- 6. Recover (two methods)
  - A. Merge snapshot (block-level) — fastest, requires snapshot LV still present
  - B. Restore from rsync copy (file-level)
- 7. Automation (script + cron) and retention
- 8. Tips, sizing & troubleshooting
- Appendix: useful commands & examples

-----

## Prerequisites / assumptions
- You have `root` or `sudo` access.
- LVM is used: Volume Group name is `vg0` and root LV name is `root` (adjust names as needed).
- Your root filesystem is an LVM LV: `/dev/vg0/root` mounted as `/`.
- There is a directory where you want to keep backup copies (e.g., `/backup`).

If any of the above names differ, run the discovery commands in step 0 and substitute actual names.

-----

## 0) Identify your current LVM layout

Run these commands and note the VG name (eg `vg0`), root LV path and free space:

```bash
# block layout and mount points
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT

# LVM: physical volumes, volume groups, logical volumes
sudo pvs
sudo vgs
sudo lvs -a -o +devices

# root filesystem usage
df -hT /
```

Example output snippets you should pay attention to:
- `vgs` will show `VG` name and `VFree` (free space in VG).
- `lvs` will show your root LV path like `/dev/vg0/root` and size.

-----

## 1) Prepare a directory to store snapshot copies

Create a directory for backups on the same disks (example: `/backup`), make sure it has enough free space.

```bash
sudo mkdir -p /backup/snapshots
sudo chown root:root /backup
sudo chmod 700 /backup
```

> Note: Storing backups on the same disks means if the physical disk fails both original and backup can be lost. Consider copying this directory to an external drive or a NAS.

-----

## 2) Ensure your VG has free space for snapshots

LVM snapshots need space inside the VG to store copy-on-write data. Check VG free:

```bash
sudo vgdisplay vg0 | egrep "Free  PE|Free  space|VG Size"
# or a friendly table view
sudo vgs --units G -o vg_name,vg_size,vg_free
```

If `VG Free` is sufficient (choose snapshot size accordingly), proceed. If not, three options:

### Option A — Add a new physical disk and `vgextend` (recommended)
Add a physical disk (e.g., `/dev/sdc`), then:
```bash
sudo pvcreate /dev/sdc
sudo vgextend vg0 /dev/sdc
```

### Option B — Shrink an LV (dangerous / advanced)
Shrinking filesystems and LVs is risky. Only consider if you know what you're doing and you have backups.

### Option C — Create a loopback file on your filesystem and use it as a PV (quick but still on same disk)
This creates a file (backed by the same disk), attaches it as a loop device, and uses it to extend the VG. **This is still a single-disk solution (not fault tolerant), but it is practical if you cannot add hardware.**

```bash
# create a 200G file for PV (adjust size as needed)
sudo fallocate -l 200G /backup/lvm-pvfile.img
sudo losetup -fP /backup/lvm-pvfile.img
# find the loop device (eg /dev/loop0)
sudo losetup -a
# initialize and add to vg
sudo pvcreate /dev/loop0
sudo vgextend vg0 /dev/loop0
```

If you use the loopback PV approach, remember the caveat: the backing file resides on the same filesystem as the original data.

-----

## 3) Create an LVM snapshot of the root LV

Choose a snapshot size — it must be large enough to hold changes between snapshot creation and snapshot removal/merge. If your system changes a lot, choose a larger snapshot. As a rough guide: 10–20% of root LV size for moderate change; more if you expect heavy writes.

Example: create a 100G snapshot named `root-snap-YYYYMMDD`:

```bash
SNAP_SIZE=100G
SNAP_NAME=root-snap-$(date +%F_%H%M)
sudo lvcreate -L ${SNAP_SIZE} -s -n ${SNAP_NAME} /dev/vg0/root

# or the long form:
# sudo lvcreate --size 100G --snapshot --name root-snap-2025-09-18 /dev/vg0/root
```

Check it:
```bash
sudo lvs -a -o +devices,lv_size,data_percent
# or
sudo lvdisplay /dev/vg0/${SNAP_NAME}
```

You will now have `/dev/vg0/${SNAP_NAME}` as an LV that represents the point-in-time copy of root.

-----

## 4) Mount the snapshot read-only and copy files to a directory (rsync)

1. Create a mountpoint and mount snapshot read-only:

```bash
sudo mkdir -p /mnt/snapshot
sudo mount -o ro /dev/vg0/${SNAP_NAME} /mnt/snapshot
```

2. rsync the snapshot contents into `/backup/snapshots/<timestamp>/` (example excludes files that should not be copied):

```bash
DEST=/backup/snapshots/$(date +%F_%H%M)
sudo mkdir -p "${DEST}"

sudo rsync -aAXHv --delete \
  --exclude={'/proc/*','/sys/*','/dev/*','/run/*','/tmp/*','/mnt/*','/media/*','/backup/*'} \
  /mnt/snapshot/ "${DEST}/"

# ensure data hits disk
sync
```

Explanation of rsync options:
- `-aAXH` — archive and preserve ACLs, xattrs, devices, hard links where possible.
- `-v` — verbose.
- `--delete` — make DEST mirror the snapshot exactly.
- `--exclude` — exclude pseudo-filesystems and the backup dir itself.

> Tip: If the destination is also on the same root FS, be careful to exclude it (we excluded `/backup/*`) to avoid recursion.

-----

## 5) Verify, unmount and remove the snapshot LV

Quick verification (optional):
```bash
# list files
ls -lah "${DEST}"
# or compare with rsync dry-run / checksums
sudo diff -r --brief /mnt/snapshot "${DEST}"
```

Then unmount and remove the snapshot LV to free space:

```bash
sudo umount /mnt/snapshot
sudo lvremove -f /dev/vg0/${SNAP_NAME}
```

Check VG free again:
```bash
sudo vgs --units G -o vg_name,vg_size,vg_free
```

-----

## 6) Recovering data

You have two main recovery options depending on what you kept around:

### A) Block-level restore: merge the LVM snapshot back into the origin (only if snapshot LV still exists)
This restores the origin LV to the snapshot point-in-time (fastest). If `root` is the origin and you need to restore the running root, you'll have to boot from rescue media first.

**Steps (restoring root from snapshot):**

1. Boot from a rescue/live CD or boot into a rescue/kernel where `root` is not active.
2. Make the VG available and ensure volumes are visible:
```bash
sudo vgchange -ay
```
3. Ensure the origin LV `/dev/vg0/root` is **not** active (unmounted). If it is active, deactivate it:
```bash
sudo lvchange -an /dev/vg0/root
```
4. Merge snapshot into origin:
```bash
sudo lvconvert --merge /dev/vg0/${SNAP_NAME}
```
5. After the merge finishes, the origin LV will reflect the snapshot state. Reboot:
```bash
sudo reboot
```

**Notes & caveats:**
- Merging must be done when the origin LV is inactive.
- If the origin was `root`, you must do this from live/rescue environment.
- `lvconvert --merge` may take some time depending on LV size and IO.


### B) File-level restore: restore files from the rsync backup copy
If you copied snapshot contents to `/backup/snapshots/...`, you can restore files by copying them back. This is more flexible (restore individual files), but slower for whole-system restore.

**Full root restore (example):**

1. Boot from live/rescue media.
2. Mount the root LV to a mountpoint (target):
```bash
sudo vgchange -ay
sudo mount /dev/vg0/root /mnt/target
# if you have a separate /boot, mount it too:
# sudo mount /dev/vg0/boot /mnt/target/boot

# restore files
sudo rsync -aAXHv --delete \
  /backup/snapshots/2025-09-18_1200/ /mnt/target/

# chroot and reinstall bootloader if required
sudo mount --bind /dev /mnt/target/dev
sudo mount --bind /proc /mnt/target/proc
sudo mount --bind /sys /mnt/target/sys
sudo chroot /mnt/target /bin/bash -l
# inside chroot (example for grub systems):
# grub-install /dev/sda
# update-grub
exit
sudo umount /mnt/target/{dev,proc,sys}

# sync and reboot
sync
sudo reboot
```

**Notes:**
- Installing GRUB is distro-specific. If your system uses UEFI, the steps differ (mount the EFI partition and run `grub-install` accordingly).
- Restoring a running root while it is mounted is risky — use rescue media.

-----

## 7) Automation: backup script + retention policy

Below is an example `backup-lvm-snapshot.sh` you can place in `/usr/local/bin/` and run from cron.

```bash
#!/bin/bash
set -euo pipefail
VG=vg0
ORIGIN=root
SNAP_SIZE=100G
BACKUP_BASE=/backup/snapshots
SNAP_NAME=${ORIGIN}-snap-$(date +%F_%H%M)
DEST=${BACKUP_BASE}/$(date +%F_%H%M)

mkdir -p "${BACKUP_BASE}"

# create snapshot
sudo lvcreate -L ${SNAP_SIZE} -s -n ${SNAP_NAME} /dev/${VG}/${ORIGIN}

# mount snapshot read-only
sudo mkdir -p /mnt/snapshot
sudo mount -o ro /dev/${VG}/${SNAP_NAME} /mnt/snapshot

# rsync copy
sudo mkdir -p "${DEST}"
sudo rsync -aAXHv --delete \
  --exclude={'/proc/*','/sys/*','/dev/*','/run/*','/tmp/*','/mnt/*','/media/*','/backup/*'} \
  /mnt/snapshot/ "${DEST}/"

# cleanup
sudo umount /mnt/snapshot
sudo lvremove -f /dev/${VG}/${SNAP_NAME}

# retention: keep last 30 days
find ${BACKUP_BASE} -maxdepth 1 -type d -mtime +30 -exec rm -rf {} \;

exit 0
```

**Cron example** — run daily at 03:00:
```
0 3 * * * /usr/local/bin/backup-lvm-snapshot.sh >> /var/log/lvm-snap-backup.log 2>&1
```

-----

## 8) Tips, sizing & troubleshooting

- **Snapshot size**: If `data_percent` on the snapshot LV approaches 100%, the snapshot is invalid and will fail. Monitor snapshots with `lvs` or `watch lvs`.

```bash
watch -n 5 sudo lvs -a -o +devices,lv_size,data_percent
```

- **Performance**: Snapshots cause extra IO due to copy-on-write. Don’t keep them long.
- **If you run out of VG space**: Either extend the VG (`vgextend` with new PV), or shrink other LVs (risky) or remove old snapshots and free space.
- **If merge fails**: Check `dmesg` and LVM logs in `/var/log/messages` or `journalctl -u lvm2-lvmetad` (depends on distro). Merging may require enough free space to perform operations.
- **Testing**: Always test your restore procedure on a spare VM before using on production physical hardware.

-----

## Appendix: handy commands

```bash
# show PVs, VGs, LVs
sudo pvs
sudo vgs
sudo lvs

# status and metadata
sudo lvdisplay /dev/vg0/root
sudo lvdisplay /dev/vg0/root-snap-2025-09-18_1200

# remove an LV
sudo lvremove -f /dev/vg0/name

# merge a snapshot
sudo lvconvert --merge /dev/vg0/snap_name

# deactivate / activate a LV or VG
sudo lvchange -an /dev/vg0/root   # deactivate
sudo vgchange -ay                # activate all in VG

# create loop PV (if needed)
sudo fallocate -l 200G /backup/lvm-pvfile.img
sudo losetup -fP /backup/lvm-pvfile.img
sudo losetup -a
sudo pvcreate /dev/loop0
sudo vgextend vg0 /dev/loop0
```

-----

## Final recommendations
- Keep at least one copy of critical snapshots off the server (external drive or network share).
- Keep snapshot lifetime short (minutes/hours), and keep copied rsync backups with a retention policy.
- Practice restores regularly.

-----

If you want, I can:
- generate ready-to-run `backup` and `restore` scripts tuned to the actual `vg` and `lv` names on your server (tell me the exact output of `vgs` and `lvs`),
- or produce the same document as a downloadable Markdown or PDF (I'll prepare and provide a download link).

Good luck — and tell me if you want the scripts filled in with the names from your system.
