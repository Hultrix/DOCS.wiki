# Filesystem & Application Sandbox Design

Hultrix OS is a container-native Linux operating system that rethinks the traditional Unix hierarchy.
Its design goals are:

* **Security** → apps are sandboxed from the system, the user, and each other.
* **Simplicity** → clean separation of system, apps, services, and user data.
* **Portability** → apps are packaged as self-contained bundles managed by the package manager.
* **Efficiency** → shared system libraries in `/system/lib`, with per-app overrides when needed.
* **Performance** → apps cache their extracted rootfs in `/tmp` for fast startup.

---

## 🔹 Core Filesystem Layout

```
/                         # Root namespace, mounts system & services
|-- system                # Core system (read-only, @system subvolume)
|   |-- bin               # Essential user binaries
|   |-- sbin              # System management binaries
|   |-- lib               # Shared libraries (musl, libc++, Mesa, Wayland, etc.)
|   |-- etc               # Core configs (network, init, services)
|   |-- dev               # Device namespace (populated dynamically)
|   |-- var               # Logs, caches, spools
|   |-- tmp               # Ephemeral temp space
|
|-- home                  # User directories (@home subvolume)
|   |-- <username>        # Each user gets isolated namespace
|       |-- Applications  # Installed apps (per-user, same format as /apps)
|       |-- Documents     # User files
|       |-- Config        # User configs (no dotfile clutter)
|       |-- Cache         # User cache/temp
|
|-- apps                  # Global apps (@apps subvolume, system-managed)
|   |-- <appname>         # Self-contained sandboxed app bundle
|
|-- net                   # Network namespace/services (@net)
|   |-- dns
|   |-- sockets
|   |-- interfaces
|
|-- srv                   # Exported services (Plan 9 style)
|   |-- display           # Display service (Wayland or custom compositor)
|   |-- input             # Input events (keyboard, touch, etc.)
|   |-- fs                # Remote or virtual filesystems
|
|-- mnt                   # Temporary mounts (USB, SD card, external FS)
|
|-- boot                  # Kernel + initramfs + bootloader assets
```

---



## 🔹 Application Bundles (`/apps/<appname>`)

Every application is installed as a **sandboxed bundle**, enforced by the package manager.
This ensures apps remain isolated, portable, and reproducible.

### 📂 Bundle Format

```
/apps/<appname>/
├── rootfs/                # Root filesystem for this app
│   └── bin/<appname>      # Entrypoint binary (must match app name)
│
├── app_meta.json          # Metadata (name, version, type=cli/gui, exec)
│
├── profiles/              # Sandbox/security rules (optional overrides)
│   ├── lxc_base.conf
│   ├── seccomp_cli.policy
│   └── seccomp_gui.policy
│
├── launcher/              # Optional app-specific launcher source
│   └── lxc_app_launcher.c
│
└── tools/                 # Packaging/build helpers
    └── package_app.sh
```

---

## 🔹 Runtime Model

When a user runs `<appname>`:

1. **Cache check**

   * Launcher looks for a cached extracted rootfs in:

     ```
     /tmp/<appname>-cache/rootfs/
     ```
   * If present and up-to-date, reuse it.
   * If missing, corrupted, or outdated, re-extract from the embedded bundle.

2. **Container startup**

   * LXC is invoked with:

     ```
     lxc.rootfs.path = /tmp/<appname>-cache/rootfs
     ```
   * Sandbox profiles applied:

     * Seccomp filters (CLI or GUI).
     * Capabilities dropped.
     * Devices blocked.
     * Networking disabled unless requested.

3. **System library mount**

   * `/system/lib` is mounted inside the container as **read-only**.
   * Apps use shared system libraries by default.

4. **App execution**

   * Entrypoint `/bin/<appname>` runs inside the container.

5. **Cleanup policy**

   * Cache persists across runs for performance.
   * System may periodically clear stale `/tmp` entries.
   * On deletion, the app re-extracts automatically.

---

## 🔹 Security Model

* **Namespaces** → PID, mount, UTS, user
* **Capabilities** → dangerous caps (`sys_admin`, `ptrace`, `bpf`) removed
* **Devices** → denied except safe defaults (`/dev/null`, `/dev/urandom`)
* **Networking** → off by default
* **Seccomp** → filtered syscalls per app type

This ensures:

* System is safe from apps
* Users are safe from apps
* Apps are safe from each other

---

## 🔹 Library Strategy

* **Default**: apps dynamically link against `/system/lib` (stable ABI contract).
* **Versioning**: if ABI must change, new versions go under `/system/lib/vN/`.
* **Per-app overrides**: apps may ship private libs inside `rootfs/lib/`, which take precedence inside their sandbox.

✅ This means apps are small by default but can opt-in to carrying specific versions if needed — without polluting the system or other apps.

---

## 🔹 Package Manager Integration

* Developers upload apps in the bundle format.
* Package manager validates:

  * `rootfs/bin/<appname>` exists
  * `app_meta.json` is valid
  * Optional profiles/launcher/tools are included if needed
* Installed globally under `/apps/<appname>` or per-user under `/home/<user>/Applications/<appname>`.
* Apps are always sandboxed at runtime.

---

## 🔹 Philosophy

* **Immutable system** → `/system` is read-only and atomically updatable.
* **Sandbox-native apps** → every app runs in a container, no exceptions.
* **Service-oriented OS** → `/srv` exposes display/input/fs as first-class services.
* **User simplicity** → no dotfile clutter; clear separation of docs, configs, and cache.
* **Efficient & safe** → shared system libs with per-app overrides; cached rootfs for speed.

---

## 🔹 Runtime Flow Diagram

```mermaid
flowchart TD

A[Packaged App in /apps/<appname>] --> B{Cache exists?}
B -- No --> C[Extract rootfs.tar.xz to /tmp/<appname>-cache/rootfs]
B -- Yes --> D[Reuse cached rootfs in /tmp]

C --> E[Start LXC container]
D --> E[Start LXC container]

E --> F[Mount system libraries]
E --> G[Apply seccomp + drop capabilities]

F --> X[→ Intermediate convergence node]  
G --> X[→]

X --> H[Run /bin/<appname> inside container]
H --> I[App executes sandboxed]
```

---

## 🔹 Summary

BloxelMorph OS defines a new approach to Linux:

* Immutable base system
* Apps as sandboxed, self-contained bundles
* Shared stable system libraries (`/system/lib`)
* Per-app library overrides allowed in sandbox
* Caching in `/tmp` for fast startup
* LXC + seccomp for robust isolation

This design is not just “like Flatpak” — it is **cleaner, more integrated, and more secure**, because sandboxing and app format are built directly into the filesystem hierarchy.

---

👉 Do you want me to also draft an **Android-style stack diagram** (Kernel → /system → /apps → /srv → User layer) so you can show how everything layers, similar to the `android-stack.png` you mentioned earlier?

