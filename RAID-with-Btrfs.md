# RAID with Btrfs: Overview
Btrfs has built-in RAID support, allowing you to combine multiple devices into a single filesystem with various RAID profiles (e.g., RAID 0, RAID 1, RAID 10, RAID 5/6). Unlike traditional RAID (e.g., `mdadm`), Btrfs manages RAID at the filesystem level, offering flexibility but with some trade-offs. Here’s how RAID could apply to your setup:

#### RAID Options
1. **RAID 0 (Striping)**:
   - **What It Does**: Splits data across devices for performance (no redundancy).
   - **Devices Needed**: Minimum 2.
   - **Space**: Uses 100% of total capacity (e.g., two 16GB drives = 32GB).
   - **Fit for You**: Boosts speed but risks data loss if one drive fails—not ideal if reliability is a priority for your final system.

2. **RAID 1 (Mirroring)**:
   - **What It Does**: Duplicates data across devices for redundancy (survives one drive failure).
   - **Devices Needed**: Minimum 2.
   - **Space**: Uses 50% of total capacity (e.g., two 16GB drives = 16GB usable).
   - **Fit for You**: Adds reliability, perfect if you want your system (`@system`) and data (`@apps`, etc.) protected against hardware failure.

3. **RAID 10 (Striped Mirrors)**:
   - **What It Does**: Combines striping and mirroring for speed and redundancy.
   - **Devices Needed**: Minimum 4.
   - **Space**: Uses 50% of total capacity (e.g., four 16GB drives = 32GB usable).
   - **Fit for You**: Balances performance and safety but requires more devices—overkill for a thumb drive setup unless you scale up.

4. **RAID 5/6 (Parity)**:
   - **What It Does**: Stripes data with parity for redundancy (RAID 5 survives one failure, RAID 6 survives two).
   - **Devices Needed**: Minimum 3 (RAID 5), 4 (RAID 6).
   - **Space**: Uses `(N-1)/N` (RAID 5) or `(N-2)/N` (RAID 6) of total capacity (e.g., three 16GB drives in RAID 5 = 32GB usable).
   - **Fit for You**: Efficient space use with redundancy, but RAID 5/6 in Btrfs has known stability issues (data loss bugs), so it’s not recommended for critical systems yet.

#### Applying RAID to Your Setup
Your current setup is single-device (`/dev/sdb`), so RAID isn’t active. To add RAID:
- **Add Devices**: You’d need at least one more thumb drive (e.g., `/dev/sdc`) for RAID 1, or more for other profiles.
- **Convert to RAID**: Use Btrfs commands to add devices and rebalance the filesystem into a RAID profile.

### Steps to Add RAID 1 (Example)
RAID 1 is a good fit for reliability on a small scale, so let’s outline how to convert your setup to RAID 1 with a second device (`/dev/sdc`).

1. **Prepare the Second Device**:
   - Ensure `/dev/sdc` is formatted as Btrfs or unformatted (Btrfs will handle it):
     ```bash
     sudo mkfs.btrfs -f /dev/sdc  # Optional, only if needed
     ```

2. **Add the Device to the Filesystem**:
   - Mount `/dev/sdb` if not already mounted:
     ```bash
     sudo mount /dev/sdb /mnt/cfhs
     ```
   - Add `/dev/sdc`:
     ```bash
     sudo btrfs device add /dev/sdc /mnt/cfhs
     ```

3. **Convert to RAID 1**:
   - Rebalance data and metadata to RAID 1:
     ```bash
     sudo btrfs balance start -dconvert=raid1 -mconvert=raid1 /mnt/cfhs
     ```
   - This duplicates all data (including subvolumes) across both devices. It might take time depending on data size.

4. **Verify**:
   ```bash
   sudo btrfs filesystem show /mnt/cfhs
   ```
   - Expected output (example):
     ```
     Label: none  uuid: <uuid>
     Total devices 2 FS bytes used <size>
     devid    1 size 16.00GiB used <size> path /dev/sdb
     devid    2 size 16.00GiB used <size> path /dev/sdc
     ```

5. **Update Mounts**:
   - Remount subvolumes if needed (they should persist):
     ```bash
     sudo mount -o subvol=@apps /dev/sdb /mnt/cfhs/apps
     # Repeat for @home, @mount, @net
     ```
   - Update `/etc/fstab` in your final system:
     ```
     /dev/sdb  /           btrfs  defaults,subvol=@system  0 0
     /dev/sdb  /apps       btrfs  defaults,subvol=@apps    0 0
     # Add for home, mount, net
     ```

### Impact on Your `ls_btrfs`
Your current `ls_btrfs` works with the single-device setup and assumes `/mnt/cfhs` as the root. With RAID:
- **No Code Change Needed**: The program uses `BTRFS_IOC_TREE_SEARCH` to list subvolumes (scoped to `objectid == 5`) and `readdir()` for contents. Since Btrfs RAID presents a single filesystem across devices, it’ll work unchanged—you just mount `/mnt/cfhs` with any device (e.g., `/dev/sdb` or `/dev/sdc`).
- **Behavior**: 
  - `sudo ./ls /`: Still lists `system apps home mount net`.
  - `sudo ./ls /system`: Still lists `bin boot dev etc lib sbin var`.
  - Current directory listing (e.g., `cd /mnt/cfhs; sudo ./ls`) remains the same.

### Considerations for Your Final System
1. **Reliability**:
   - RAID 1 adds redundancy, protecting against a single drive failure—great for a final system where uptime matters.
   - If a drive fails, mount in degraded mode:
     ```bash
     sudo mount -o degraded /dev/sdb /mnt/cfhs
     ```

2. **Performance**:
   - RAID 1 might slightly slow writes (data is duplicated), but reads could improve (Btrfs can read from either device). On thumb drives, I/O latency might still dominate.

3. **Space**:
   - With two 16GB drives in RAID 1, you get 16GB usable (not 32GB), as half is for mirroring.

4. **Btrfs RAID Caveats**:
   - **Stability**: RAID 0 and 1 are stable in Btrfs; RAID 5/6 are risky (data-loss bugs reported as of Linux 5.x/6.x kernels).
   - **Boot**: If `/` is on RAID, ensure your bootloader (e.g., GRUB) supports Btrfs multi-device filesystems. Add `rootflags=degraded` to kernel parameters for safety.

5. **Final System Integration**:
   - Place `ls_btrfs` as `/bin/ls` in `@system`:
     ```bash
     sudo cp ls_btrfs /mnt/cfhs/bin/ls
     sudo chmod +x /mnt/cfhs/bin/ls
     ```
   - Bash will use it naturally if `PATH` includes `/bin`.
