# Tutorial: Building an SRPM and RPM for zlib on Fedora

This tutorial guides you through creating a Source RPM (SRPM) and binary RPM for `zlib`, a popular compression library, on a Fedora system. By the end, you’ll have packaged `zlib` version 1.3.1 into installable RPMs, including runtime and development files.

## Prerequisites
- A Fedora system (e.g., Fedora 41, as of February 27, 2025).
- Basic familiarity with the terminal.

## Step 1: Set Up Your Build Environment
RPM building requires specific tools and a directory structure. Let’s set them up.

1. **Install Required Tools**:
   Open a terminal and install the necessary packages:
   ```bash
   sudo dnf install rpm-build rpmdevtools gcc make
   ```
   - `rpm-build`: Core RPM building tools.
   - `rpmdevtools`: Helpers for creating spec files and directories.
   - `gcc` and `make`: Needed to compile `zlib`.

2. **Create the RPM Build Directory Structure**:
   Run this command to set up standard directories in your home folder:
   ```bash
   rpmdev-setuptree
   ```
   This creates `~/rpmbuild/` with subdirectories:
   - `SOURCES/`: For source files (e.g., tarballs).
   - `SPECS/`: For the spec file.
   - `BUILD/`, `RPMS/`, `SRPMS/`: For build outputs.

## Step 2: Download the zlib Source Code
We need the `zlib` source tarball to package.

1. **Download the Tarball**:
   Get `zlib-1.3.1` (the latest stable version as of this tutorial) from the official site:
   ```bash
   wget http://zlib.net/zlib-1.3.1.tar.gz -P ~/rpmbuild/SOURCES/
   ```
   - This places `zlib-1.3.1.tar.gz` in `~/rpmbuild/SOURCES/`.
   - If a newer version exists, adjust the filename (e.g., `zlib-1.3.2.tar.gz`).

2. **Verify the Download**:
   Ensure it’s there:
   ```bash
   ls ~/rpmbuild/SOURCES/zlib-1.3.1.tar.gz
   ```

## Step 3: Create the Spec File
The spec file tells RPM how to build and package `zlib`. We’ll create one that splits `zlib` into runtime (`zlib`) and development (`zlib-devel`) packages, following Fedora conventions.

1. **Generate a Spec File Template**:
   Navigate to the `SPECS` directory and create a new spec file:
   ```bash
   cd ~/rpmbuild/SPECS
   rpmdev-newspec zlib.spec
   ```

2. **Edit the Spec File**:
   Open `zlib.spec` in a text editor (e.g., `nano zlib.spec` or `vim zlib.spec`) and replace its contents with this:
   ```spec
   Name:           zlib
   Version:        1.3.1
   Release:        1%{?dist}
   Summary:        Compression library
   License:        Zlib
   URL:            http://zlib.net/
   Source0:        http://zlib.net/zlib-%{version}.tar.gz
   BuildRequires:  gcc
   BuildRequires:  make

   %description
   zlib is a general-purpose, patent-free compression library that provides in-memory compression and decompression functions.

   %package devel
   Summary:        Development files for zlib
   Requires:       %{name}%{?_isa} = %{version}-%{release}

   %description devel
   This package contains the header files and libraries needed to develop programs that use the zlib compression library.

   %prep
   %setup -q

   %build
   ./configure --prefix=/usr
   make %{?_smp_mflags}

   %install
   rm -rf %{buildroot}
   make install DESTDIR=%{buildroot}
   # Compress the man page (Fedora convention)
   gzip %{buildroot}/usr/share/man/man3/zlib.3

   %files
   %license README
   /usr/lib/libz.so.1*

   %files devel
   /usr/lib/libz.a
   /usr/lib/libz.so
   /usr/lib/pkgconfig/zlib.pc
   /usr/include/zlib.h
   /usr/include/zconf.h
   /usr/share/man/man3/zlib.3.gz

   %changelog
   * Thu Feb 27 2025 Your Name <you@example.com> - 1.3.1-1
   - Initial package release
   ```
   - **Key Sections**:
     - `Name`, `Version`, `Release`: Define the package details.
     - `Source0`: Points to the tarball.
     - `%prep`: Unpacks the source.
     - `%build`: Configures and compiles `zlib`.
     - `%install`: Installs files into a temporary directory (`buildroot`).
     - `%files`: Lists files for each package (`zlib` for runtime, `zlib-devel` for development).

## Step 4: Build the SRPM
The SRPM packages the source code and spec file for distribution.

1. **Generate the SRPM**:
   From the `SPECS` directory, run:
   ```bash
   rpmbuild -bs zlib.spec
   ```
   - `-bs`: Build source package only.
   - Output: You’ll see a message like:
     ```
     Wrote: /home/yourusername/rpmbuild/SRPMS/zlib-1.3.1-1.fc41.src.rpm
     ```

2. **Verify the SRPM**:
   Check it exists:
   ```bash
   ls ~/rpmbuild/SRPMS/zlib-1.3.1-1.fc41.src.rpm
   ```

## Step 5: Build the RPM from the SRPM
Now, use the SRPM to build the binary RPMs.

1. **Build the RPM**:
   ```bash
   rpmbuild --rebuild ~/rpmbuild/SRPMS/zlib-1.3.1-1.fc41.src.rpm
   ```
   - `--rebuild`: Compiles and packages the SRPM into binary RPMs.
   - This will take a minute as it compiles `zlib` and creates the packages.

2. **Check the Output**:
   Once complete, look in `~/rpmbuild/RPMS/x86_64/`:
   ```bash
   ls ~/rpmbuild/RPMS/x86_64/
   ```
   You should see:
   - `zlib-1.3.1-1.fc41.x86_64.rpm` (runtime library)
   - `zlib-devel-1.3.1-1.fc41.x86_64.rpm` (development files)
   - Debug packages (`zlib-debuginfo-*`, `zlib-debugsource-*`).

## Step 6: Test Your RPMs
Let’s install and verify the packages.

1. **Install the RPMs**:
   ```bash
   sudo rpm -ivh ~/rpmbuild/RPMS/x86_64/zlib-1.3.1-1.fc41.x86_64.rpm ~/rpmbuild/RPMS/x86_64/zlib-devel-1.3.1-1.fc41.x86_64.rpm
   ```
   - `-i`: Install.
   - `-v`: Verbose output.
   - `-h`: Show hash marks for progress.

2. **Verify Installed Files**:
   Check what was installed:
   ```bash
   rpm -ql zlib zlib-devel
   ```
   Expected output includes:
   - `zlib`: `/usr/lib/libz.so.1*`, `/usr/share/licenses/zlib/README`
   - `zlib-devel`: `/usr/lib/libz.a`, `/usr/lib/libz.so`, `/usr/lib/pkgconfig/zlib.pc`, `/usr/include/zlib.h`, `/usr/include/zconf.h`, `/usr/share/man/man3/zlib.3.gz`

## Troubleshooting
- **Missing Tarball Error**:
  - If you see `Bad file: .../SOURCES/zlib-1.3.1.tar.gz: No such file or directory`, ensure the tarball is in `~/rpmbuild/SOURCES/`.
  - Redownload if needed: `wget http://zlib.net/zlib-1.3.1.tar.gz -P ~/rpmbuild/SOURCES/`.

- **Unpackaged Files Error**:
  - If the build fails with "Installed (but unpackaged) file(s) found," double-check the `%files` sections match the files installed by `make install`.

- **Permission Issues**:
  - Ensure you have write access to `~/rpmbuild/`: `chmod -R u+w ~/rpmbuild`.

## Conclusion
You’ve successfully built an SRPM and RPM for `zlib`! You now have:
- An SRPM (`zlib-1.3.1-1.fc41.src.rpm`) in `~/rpmbuild/SRPMS/`.
- Binary RPMs (`zlib-1.3.1-1.fc41.x86_64.rpm`, `zlib-devel-1.3.1-1.fc41.x86_64.rpm`) in `~/rpmbuild/RPMS/x86_64/`.

You can share the SRPM with others or install the RPMs on compatible systems. To adapt this for another project, adjust the spec file’s build commands and file lists to match that software’s needs.
