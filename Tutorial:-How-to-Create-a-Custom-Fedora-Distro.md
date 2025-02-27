This tutorial will guide you through creating a custom Fedora-based Linux distribution called "Hultrix." You'll build a custom RPM package, set up a repository, create a Kickstart file for installation, and generate a bootable ISO using Fedora's tools. The process assumes you're running Fedora 41 on an x86_64 system with internet access.

#### Prerequisites
- A Fedora 41 system (or compatible environment).
- Basic familiarity with the command line and RPM packaging.
- Approximately 10-15 GB of free disk space.
- Root access (for installing tools and building the ISO).

#### Step 1: Set Up Your Environment
Start by creating a working directory and installing the necessary tools. These tools include `mock` for building RPMs in a clean environment, `lorax` for creating the ISO, and `rpm-build` for package creation.

Run these commands:
```bash
WORK_DIR=~/hultrix_v1
mkdir -p "$WORK_DIR/rpmbuild/SPECS" "$WORK_DIR/rpmbuild/SOURCES" "$WORK_DIR/repo"
sudo dnf install -y mock lorax git rpm-build
```
- `WORK_DIR` is where all your files will live.
- `sudo` is needed here because installing system packages requires root privileges.

#### Step 2: Fetch Fedora Release Package
You'll base your custom distro on Fedora's release package. Download the Fedora 41 release SRPM (source RPM) and extract it.

```bash
cd "$WORK_DIR"
wget -O fedora-release-41-30.src.rpm https://kojipkgs.fedoraproject.org/packages/fedora-release/41/30/src/fedora-release-41-30.src.rpm
rpm2cpio fedora-release-41-30.src.rpm | cpio -idmv
```
- `wget` grabs the SRPM from Fedora’s Koji build system.
- `rpm2cpio | cpio` extracts the contents so you can modify them.

#### Step 3: Create a Custom Release Package
Now, craft a new RPM spec file for "Hultrix." This defines your distro’s identity.

```bash
cat > "$WORK_DIR/rpmbuild/SPECS/hultrix-release.spec" << 'EOF'
Name: hultrix-release
Version: 41
Release: 30%{?dist}
Summary: Hultrix release files
License: MIT
Source0: hultrix-release-41-30.tar.gz
%define debug_package %{nil}
%description
Hultrix system identification files.
%prep
%setup -q -n hultrix-release-41-30
%install
mkdir -p %{buildroot}/etc
echo "Hultrix release 41" > %{buildroot}/etc/system-release
echo "cpe:/o:hultrix:hultrix:41" > %{buildroot}/etc/system-release-cpe
%files
/etc/system-release
/etc/system-release-cpe
%changelog
* Fri Feb 21 2025 Steven Starr - 41-30
- Initial Hultrix release
EOF
```
- This spec file creates a simple package that identifies the system as "Hultrix release 41."

Next, prepare a source tarball:
```bash
mkdir -p hultrix-release-41-30
echo "Hultrix release 41" > hultrix-release-41-30/system-release
echo "cpe:/o:hultrix:hultrix:41" > hultrix-release-41-30/system-release-cpe
tar -czf hultrix-release-41-30.tar.gz hultrix-release-41-30
rm -rf hultrix-release-41-30
mv hultrix-release-41-30.tar.gz "$WORK_DIR/rpmbuild/SOURCES/"
```
- The tarball contains the files your RPM will install.

#### Step 4: Build the Custom RPM
Use `mock` to build your RPM in a clean Fedora 41 environment.

```bash
mock -r fedora-41-x86_64 --buildsrpm --spec "$WORK_DIR/rpmbuild/SPECS/hultrix-release.spec" --sources "$WORK_DIR/rpmbuild/SOURCES/" --resultdir "$WORK_DIR/rpmbuild/results"
mock -r fedora-41-x86_64 --rebuild "$WORK_DIR/rpmbuild/results/hultrix-release-41-30.fc41.src.rpm" --resultdir "$WORK_DIR/rpmbuild/results"
cp "$WORK_DIR/rpmbuild/results/hultrix-release-"*.rpm "$WORK_DIR/repo/"
```
- `--buildsrpm` creates a source RPM from your spec.
- `--rebuild` builds the binary RPM.
- The resulting RPMs are copied to your local repo.

#### Step 5: Add Dependencies
To make your distro functional, include `vim` and `anaconda` (the Fedora installer). Fetch and build their SRPMs.

```bash
wget -O vim-9.1.1122-1.fc41.src.rpm https://kojipkgs.fedoraproject.org/packages/vim/9.1.1122/1.fc41/src/vim-9.1.1122-1.fc41.src.rpm
wget -O anaconda-41.35-1.fc41.src.rpm https://kojipkgs.fedoraproject.org/packages/anaconda/41.35/1.fc41/src/anaconda-41.35-1.fc41.src.rpm
mock -r fedora-41-x86_64 --rebuild vim-9.1.1122-1.fc41.src.rpm --resultdir "$WORK_DIR/rpmbuild/results"
mock -r fedora-41-x86_64 --rebuild anaconda-41.35-1.fc41.src.rpm --resultdir "$WORK_DIR/rpmbuild/results"
cp "$WORK_DIR/rpmbuild/results/vim-"*.rpm "$WORK_DIR/rpmbuild/results/anaconda-"*.rpm "$WORK_DIR/repo/"
cd "$WORK_DIR/repo" && createrepo .
```
- `createrepo` generates metadata so your repo can be used during installation.

#### Step 6: Create a Kickstart File
The Kickstart file defines how your distro installs.

```bash
cat > "$WORK_DIR/hultrix.ks" << 'EOF'
install
cdrom
lang en_US.UTF-8
keyboard us
timezone UTC
rootpw --plaintext hultrix
bootloader --location=mbr
network --bootproto=dhcp --device=ens3
zerombr
clearpart --all --initlabel
autopart
graphical
repo --name="hultrix" --baseurl=file://$HOME/hultrix_v1/repo/
repo --name="fedora" --baseurl=https://dl.fedoraproject.org/pub/fedora/linux/releases/41/Everything/x86_64/os/
%packages
@core
@standard
anaconda
hultrix-release
vim
-firewalld
%end
EOF
```
- This sets up a basic graphical install with your custom packages and excludes `firewalld`.

#### Step 7: Build the ISO
Use `lorax` to create a bootable ISO. This step requires root privileges.

```bash
rm -rf "$WORK_DIR/iso"
sudo lorax -p "Hultrix" -v 1.0 -r 1 --source "file://$HOME/hultrix_v1/repo/" --source https://dl.fedoraproject.org/pub/fedora/linux/releases/41/Everything/x86_64/os/ --skip-branding "$WORK_DIR/iso"
```
- `-p` sets the product name, `-v` and `-r` set version and release, and `--source` specifies package repositories.

#### Step 8: Test the ISO
Test your ISO using QEMU to ensure it boots and installs correctly.

```bash
qemu-system-x86_64 -cdrom "$WORK_DIR/iso/images/boot.iso" -m 2048
```
- `-m 2048` allocates 2 GB of RAM to the virtual machine.

#### Step 9: Verify and Distribute
If QEMU boots to the Anaconda installer and installs successfully, your ISO is ready! Find it at `$WORK_DIR/iso/images/boot.iso`. You can burn it to a USB drive or share it as a file.

#### Customization Tips
- **Add Packages**: Edit the `%packages` section in `hultrix.ks` to include more software.
- **Branding**: Modify the `lorax` command to include custom branding (remove `--skip-branding`).
- **Versioning**: Update `Version` and `Release` in the spec file and Kickstart for new releases.