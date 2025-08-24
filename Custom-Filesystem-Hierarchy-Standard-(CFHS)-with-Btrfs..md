## Overview

This document details the implementation of the Custom Filesystem Hierarchy Standard (CFHS) on a fresh Hultrix build, using Btrfs subvolumes as the primary structure and optionally integrating Btrfs’s built-in RAID for enhanced reliability and performance. CFHS redefines the traditional Linux filesystem for security, maintainability, and user experience, and Btrfs subvolumes replace physical partitions with dynamic, flexible namespaces. RAID adds an optional layer of redundancy or speed, making this a "killer" setup for a new install on an NVMe system with 16GB RAM.

### CFHS Goals
- **Security**: Isolate system files in a read-only `/system`.
- **Maintainability**: Separate apps (`/apps`) and user data (`/home`) with atomic updates.
- **User Experience**: Enable experimentation with dynamic layouts and tagged files.

### Why Btrfs?
Btrfs offers subvolumes, snapshots, compression, and RAID, aligning perfectly with CFHS’s vision. Subvolumes provide flexibility without repartitioning, while RAID (optional) enhances resilience—ideal for a custom Hultrix build.

## System Requirements
- **Hardware**: NVMe drive (e.g., `/dev/nvme0n1`), 16GB RAM; optional second NVMe (e.g., `/dev/nvme1n1`) for RAID.
- **Base**: LFS 11.3 or later.
- **Tools**: `btrfs-progs` for subvolume and RAID management.
- **Kernel**: Linux 5.10+ with Btrfs support (`CONFIG_BTRFS_FS=y`).

## Partition Layout
### Base Layout (Single Drive)
For a new install on one NVMe:

| Partition       | Filesystem | Size       | Mount Point | CFHS Role         |
|-----------------|------------|------------|-------------|-------------------|
| `/dev/nvme0n1p1`| vfat       | 300MB      | `/boot/efi` | EFI boot          |
| `/dev/nvme0n1p2`| ext4       | 1GB        | `/boot`     | Bootloader files  |
| `/dev/nvme0n1p3`| Btrfs      | Remaining  | Multiple    | CFHS subvolumes   |

### RAID Option (Two Drives)
For RAID, add a second NVMe (e.g., `/dev/nvme1n1`):

| Partition       | Filesystem | Size       | Mount Point | CFHS Role         |
|-----------------|------------|------------|-------------|-------------------|
| `/dev/nvme0n1p1`| vfat       | 300MB      | `/boot/efi` | EFI boot          |
| `/dev/nvme0n1p2`| ext4       | 1GB        | `/boot`     | Bootloader files  |
| `/dev/nvme0n1p3`| Btrfs      | Remaining  | Multiple    | CFHS subvolumes (RAID) |
| `/dev/nvme1n1p1`| Btrfs      | Remaining  | Multiple    | CFHS subvolumes (RAID) |

- **Rationale**: `/boot/efi` and `/boot` remain separate for UEFI and simplicity. `/dev/nvme0n1p3` (and optionally `/dev/nvme1n1p1`) hosts CFHS subvolumes, with RAID adding redundancy or performance.

## CFHS Directory Structure with Btrfs Subvolumes
Subvolumes on `/dev/nvme0n1p3` (and `/dev/nvme1n1p1` with RAID):

```
/                            # Root, mounts /system subvolume
|-- apps                    # Global apps (subvolume: @apps)
|-- system                  # Core system (subvolume: @system, read-only)
|   |-- bin                 # System binaries
|   |-- boot                # Symlink to /boot
|   |-- dev                 # Device files (populated at boot)
|   |-- etc                 # System-wide configs
|   |-- lib                 # Essential libraries
|   |-- sbin                # System admin binaries
|   |-- var                 # Variable data (logs, runtime)
|-- home                    # User dirs (subvolume: @home)
|   |-- username            # Per-user directory
|       |-- Applications    # Local apps
|       |-- Documents       # User documents
|-- net                     # Network services (subvolume: @net)
|-- mnt                     # Mount points (directory in /system)
```

## Btrfs Features Enhancing CFHS
Btrfs powers CFHS with these killer features:

1. **Subvolumes**
   - **Benefit**: Dynamic space sharing, separate mounts.
   - **CFHS Use**: `@system`, `@apps`, `@home`, `@net` on one filesystem.

2. **Snapshots**
   - **Benefit**: Atomic updates, rollbacks.
   - **CFHS Use**: Snapshot `@system` for updates.

3. **Read-Only Mounts**
   - **Benefit**: Enforce immutability.
   - **CFHS Use**: Mount `@system` read-only.

4. **RAID (0, 1, 5, 6, 10)**
   - **Benefit**: Redundancy (RAID 1) or speed (RAID 0) without external tools.
   - **CFHS Use**: RAID 1 for `@system` (reliability), RAID 0 for `@apps` (performance), RAID 5 for `@home` (balance).

5. **Compression**
   - **Benefit**: Save space, reduce NVMe wear.
   - **CFHS Use**: Compress `@apps` with `zstd`.

6. **Extended Attributes (xattrs)**
   - **Benefit**: Custom metadata.
   - **CFHS Use**: Tagging (e.g., `user.cfhs.tag=security-critical`).

7. **Checksums and Scrubbing**
   - **Benefit**: Integrity checking.
   - **CFHS Use**: Protect `/system`.

## Hultrix Installation with CFHS and Btrfs

### Step 1: Partitioning
From a live USB (e.g., Fedora Live):

#### Base (Single Drive)
```bash
parted /dev/nvme0n1
  mklabel gpt
  mkpart ESP fat32 1MiB 301MiB
  set 1 esp on
  mkpart boot ext4 301MiB 1301MiB
  mkpart btrfs 1301MiB 100%
  quit

mkfs.vfat -F32 /dev/nvme0n1p1
mkfs.ext4 /dev/nvme0n1p2
mkfs.btrfs /dev/nvme0n1p3
```

#### RAID Option (Two Drives)
```bash
# Partition /dev/nvme0n1
parted /dev/nvme0n1
  mklabel gpt
  mkpart ESP fat32 1MiB 301MiB
  set 1 esp on
  mkpart boot ext4 301MiB 1301MiB
  mkpart btrfs 1301MiB 100%
  quit

# Partition /dev/nvme1n1
parted /dev/nvme1n1
  mklabel gpt
  mkpart btrfs 1MiB 100%
  quit

mkfs.vfat -F32 /dev/nvme0n1p1
mkfs.ext4 /dev/nvme0n1p2
mkfs.btrfs -d raid1 -m raid1 /dev/nvme0n1p3 /dev/nvme1n1p1  # RAID 1 default
```

### Step 2: Create Subvolumes
#### Base
```bash
mount /dev/nvme0n1p3 /mnt/cfhs
btrfs subvolume create /mnt/cfhs/system
btrfs subvolume create /mnt/cfhs/apps
btrfs subvolume create /mnt/cfhs/home
btrfs subvolume create /mnt/cfhs/net
umount /mnt/lfs
```

#### RAID Option
```bash
mount /dev/nvme0n1p3 /mnt/cfhs  # RAID array mounts via either device
btrfs subvolume create /mnt/cfhs/system
btrfs subvolume create /mnt/cfhs/apps
btrfs subvolume create /mnt/cfhs/home
btrfs subvolume create /mnt/cfhs/net
umount /mnt/cfhs
```

### Step 3: Mount for LFS Build
#### Base
```bash
mount -o subvol=system /dev/nvme0n1p3 /mnt/cfhs
mkdir /mnt/cfhs/apps /mnt/cfhs/home /mnt/cfhs/net
mount -o subvol=apps /dev/nvme0n1p3 /mnt/cfhs/apps
mount -o subvol=home /dev/nvme0n1p3 /mnt/cfhs/home
mount -o subvol=net /dev/nvme0n1p3 /mnt/cfhs/net
mkdir -p /mnt/lfs/boot /mnt/cfhs/system/boot/efi
mount /dev/nvme0n1p2 /mnt/cfhs/boot
mount /dev/nvme0n1p1 /mnt/cfhs/system/boot/efi
```

#### RAID Option
Same as Base, using `/dev/nvme0n1p3` (RAID array auto-detected).

### Step 4: Hultrix Build (Chapters 5-8)
- **Chapter 6**: Build temporary tools into `/mnt/cfhs/tools`.
- **Chapter 7**: Chroot into `/mnt/cfhs`.
- **Chapter 8**:
  - Core utils to `/system/bin`, `/system/lib`:
    ```bash
    make install DESTDIR=/mnt/cfhs/system
    ```
  - Apps to `/apps`:
    ```bash
    ./configure --prefix=/apps
    make install DESTDIR=/mnt/cfhs
    ```

### Step 5: Configure System
#### /etc/fstab
##### Base
```
/dev/nvme0n1p3  /system  btrfs  subvol=system,ro  0 0
/dev/nvme0n1p3  /apps    btrfs  subvol=apps       0 0
/dev/nvme0n1p3  /home    btrfs  subvol=home       0 0
/dev/nvme0n1p3  /net     btrfs  subvol=net        0 0
/dev/nvme0n1p2  /boot    ext4   defaults          0 1
/dev/nvme0n1p1  /boot/efi vfat  defaults         0 1
tmpfs           /system/dev tmpfs  mode=0755     0 0
```

##### RAID Option
Same as Base (RAID is transparent to mounts).

#### Kernel
- Enable Btrfs (`CONFIG_BTRFS_FS=y`), compile, install to `/boot`.

#### Initramfs
- Mount `/system` as root, then `/apps`, `/home`, `/net` from `/etc/fstab`.
- Populate `/system/dev` with `udev`.

#### GRUB
```bash
grub-install /dev/nvme0n1
echo "linux /boot/vmlinuz root=/dev/nvme0n1p3 rootflags=subvol=system ro" > /boot/grub/grub.cfg
grub-mkconfig -o /boot/grub/grub.cfg
```

### Step 6: Post-Boot Enhancements
#### Base
- **Updates**:
  ```bash
  btrfs subvolume snapshot /system /system-new
  mount -o subvol=system-new,rw /dev/nvme0n1p3 /mnt
  # Update, reboot with /system-new
  ```
- **Compression**:
  ```bash
  mount -o remount,subvol=apps,compress=zstd /dev/nvme0n1p3 /apps
  ```
- **Tagging**:
  ```bash
  setfattr -n user.cfhs.tag -v "security-critical" /apps/app1
  ```

#### RAID Option
- **Set RAID Levels**:
  ```bash
  # RAID 1 for @system (reliability)
  btrfs filesystem balance start -dconvert=raid1 -mconvert=raid1 /system
  # RAID 0 for @apps (speed)
  btrfs filesystem balance start -dconvert=raid0 -mconvert=raid0 /apps
  # RAID 5 for @home (balance, requires 3+ drives)
  btrfs filesystem balance start -dconvert=raid5 -mconvert=raid5 /home
  ```
- **Verify RAID**:
  ```bash
  btrfs filesystem df /
  ```

## Swap Consideration (16GB RAM)
- **Option**: zRAM (8GB) for lightweight swap:
  ```bash
  modprobe zram
  echo 8G > /sys/block/zram0/disksize
  mkswap /dev/zram0
  swapon /dev/zram0
  ```
- **CFHS Fit**: Optional, no subvolume needed; 16GB RAM suffices for most tasks.

## Why This is Killer
- **Seamless**: LFS build with Btrfs subvolumes is straightforward; RAID adds optional robustness.
- **Security**: Read-only `/system`, RAID 1 option, checksums.
- **Flexibility**: Subvolumes and RAID adapt dynamically.
- **User Experience**: Compression, tags, snapshots enhance usability.
- **LFS Edge**: Custom-built for CFHS, no legacy cruft.

## Verification
```bash
btrfs subvolume list /
btrfs filesystem df /  # Check RAID status
```

## Patching the Linux Kernel
```bash
--- /tmp/linux_orig/linux-6.16.3/init/main.c	2025-08-23 07:49:42.000000000 -0700
+++ /home/stevenstarr/Github/OS/linux-6.16.3/init/main.c	2025-08-24 03:40:08.934492090 -0700
@@ -1527,14 +1527,12 @@
 			return 0;
 	}
 
-	if (!try_to_run_init_process("/sbin/init") ||
-	    !try_to_run_init_process("/etc/init") ||
-	    !try_to_run_init_process("/bin/init") ||
-	    !try_to_run_init_process("/bin/sh"))
+	/* CFHS: hard-code init path */
+	if (!try_to_run_init_process("/system/init"))
 		return 0;
 
-	panic("No working init found.  Try passing init= option to kernel. "
-	      "See Linux Documentation/admin-guide/init.rst for guidance.");
+	pr_err("No working /system/init found!\n");
+	return -ENOENT;
 }
 
 /* Open /dev/console, for stdin/stdout/stderr, this should never fail */
```