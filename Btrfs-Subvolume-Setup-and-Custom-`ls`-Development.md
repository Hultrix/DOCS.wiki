This document outlines the process of setting up a Btrfs filesystem on `/dev/sdb` (a thumb drive) with subvolumes treated as partition-like directories, culminating in the creation of a custom `ls` command (`ls_btrfs`). The goal was to create a system where `/dev/sdb` acts as the root (`/`) with `@system` as the root subvolume, and other subvolumes (`@apps`, `@home`, `@mount`, `@net`) as top-level directories, manageable via a tailored `ls` tool.

## Initial Context
- **Date**: April 08, 2025
- **Device**: `/dev/sdb` (thumb drive)
- **Mount Point**: `/mnt/cfhs`
- **Objective**: Use Btrfs subvolumes like partitions, with a custom `ls` to list them and their contents.

## Step 1: Verify and Format `/dev/sdb`
The thumb drive needed to be formatted as Btrfs to support subvolumes.

- **Check Filesystem**:
  ```bash
  lsblk -f | grep sdb
  ```
  - If not Btrfs, format it (erases all data):
    ```bash
    sudo mkfs.btrfs -f /dev/sdb
    ```

- **Outcome**: `/dev/sdb` is now a Btrfs filesystem.

## Step 2: Mount `/dev/sdb`
Mount the root of the Btrfs filesystem to prepare for subvolume creation.

- **Command**:
  ```bash
  sudo mkdir -p /mnt/cfhs
  sudo mount /dev/sdb /mnt/cfhs
  ```

- **Outcome**: `/mnt/cfhs` is the root of the Btrfs filesystem on `/dev/sdb`.

## Step 3: Create Subvolumes
Create subvolumes to match the desired structure: `/` as `@system`, with `@apps`, `@home`, `@mount`, and `@net` as top-level entities.

- **Commands**:
  ```bash
  sudo btrfs subvolume create /mnt/cfhs/@system
  sudo btrfs subvolume create /mnt/cfhs/@apps
  sudo btrfs subvolume create /mnt/cfhs/@home
  sudo btrfs subvolume create /mnt/cfhs/@mount
  sudo btrfs subvolume create /mnt/cfhs/@net
  ```

- **Populate `@system`** (root filesystem contents):
  ```bash
  sudo mkdir -p /mnt/cfhs/@system/{bin,boot,dev,etc,lib,sbin,var}
  ```

- **Outcome**:
  - Subvolumes: `@system`, `@apps`, `@home`, `@mount`, `@net`.
  - `@system` contains essential directories (`bin`, `boot`, etc.).

## Step 4: Set `@system` as Default Subvolume
Make `@system` the default subvolume so it becomes the root when `/dev/sdb` is mounted.

- **Commands**:
  ```bash
  SUBVOL_ID=$(sudo btrfs subvolume list /mnt/cfhs | grep "@system" | awk '{print $2}')
  sudo btrfs subvolume set-default $SUBVOL_ID /mnt/cfhs
  sudo umount /mnt/cfhs
  sudo mount /dev/sdb /mnt/cfhs
  ```

- **Verification**:
  ```bash
  ls -l /mnt/cfhs  # Shows bin, boot, dev, etc.
  sudo btrfs subvolume list /mnt/cfhs
  ```
  - Output:
    ```
    ID 256 gen 13 top level 5 path @system
    ID 257 gen 10 top level 5 path @apps
    ID 258 gen 10 top level 5 path @home
    ID 259 gen 10 top level 5 path @mount
    ID 260 gen 10 top level 5 path @net
    ```

- **Outcome**: `/mnt/cfhs` now mounts `@system` as the root, with its contents (`bin`, `boot`, etc.) directly visible.

## Step 5: Mount Other Subvolumes
Mount the remaining subvolumes as separate “directories” under `/mnt/cfhs`.

- **Commands**:
  ```bash
  sudo mkdir -p /mnt/cfhs/apps /mnt/cfhs/home /mnt/cfhs/mount /mnt/cfhs/net
  sudo mount -o subvol=@apps /dev/sdb /mnt/cfhs/apps
  sudo mount -o subvol=@home /dev/sdb /mnt/cfhs/home
  sudo mount -o subvol=@mount /dev/sdb /mnt/cfhs/mount
  sudo mount -o subvol=@net /dev/sdb /mnt/cfhs/net
  ```

- **Verification**:
  ```bash
  ls /mnt/cfhs
  ```
  - Output: `apps bin boot dev etc home lib mount net sbin var`

- **Outcome**: Subvolumes are accessible as directories under `/mnt/cfhs`, mimicking a partition-like structure.

## Step 6: Desired Structure
The intended filesystem layout:

```
/                            # Root, mounts @system subvolume
|-- apps                    # Global apps (subvolume: @apps)
|-- system                  # Core system (subvolume: @system)
|   |-- bin                 # System binaries
|   |-- boot                # Symlink to /boot
|   |-- dev                 # Device files
|   |-- etc                 # System-wide configs
|   |-- lib                 # Essential libraries
|   |-- sbin                # System admin binaries
|   |-- var                 # Variable data
|-- home                    # User dirs (subvolume: @home)
|-- net                     # Network services (subvolume: @net)
|-- mnt                     # Mount points (subvolume: @mount)
```

- **Adjustment**: Since `@system` is the root (`/`), there’s no `/system` directory—its contents are directly under `/mnt/cfhs`. This matches the goal of `/system` being `/`.

## Step 7: Validation
- **Subvolume List**:
  - Confirmed all subvolumes exist with IDs 256–260, parented by the top-level subvolume (ID 5).
- **Directory Listing**:
  - `/mnt/cfhs` shows `@system`’s contents plus mounted subvolumes, aligning with the structure.

## Next Step: Program Creation
With the Btrfs setup complete, the next task was to create a custom `ls` command (`ls_btrfs`) to:
- List top-level subvolumes (`system apps home mount net`) when run as `ls /` or with no arguments (if in the root).
- List contents of a subvolume (e.g., `bin boot dev etc lib sbin var` for `@system`) when run with a path (e.g., `ls /system`) or from within a subvolume directory.
- Treat `/dev/sdb` as `/` and subvolumes as directories, integrating with Bash for a normal shell experience.
