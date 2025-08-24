## 🔹 Running GUI + Audio Spark apps (Wayland + miniaudio)

When you do `spark run MyApp`, Spark should:

1. **Expose Wayland compositor socket** (for windowing)

   ```bash
   $XDG_RUNTIME_DIR/wayland-0
   ```

   * Mount into container rootfs.
   * Set `WAYLAND_DISPLAY=wayland-0`.

2. **Expose GPU rendering** (for Skia GPU acceleration)

   ```bash
   /dev/dri/renderD128
   ```

   * Gives apps Vulkan/OpenGL acceleration through Mesa/EGL.

3. **Expose audio** (for miniaudio)

   * If miniaudio uses ALSA → expose `/dev/snd/*` into the container.
   * If it uses PipeWire/Pulse → mount `$XDG_RUNTIME_DIR/pipewire-0` or `pulse/native`.

   Example (ALSA):

   ```xml
   <devices>
     <hostdev mode='subsystem' type='char'>
       <source>
         <char>/dev/snd/</char>
       </source>
       <target>
         <char>/dev/snd/</char>
       </target>
     </hostdev>
   </devices>
   ```

4. **Expose input devices** (optional)

   * For keyboard/mouse/gamepad → either rely on Wayland events (normal apps), or mount `/dev/input` if you want raw access (games/emulators).

---

## 🔹 Spark workflow example

```bash
spark new --templet desktop MyApp
# creates C++ Skia+Yoga+miniaudio template

spark build MyApp
# builds a reproducible binary against musl/libc++

spark run MyApp
# Spark launches it inside LXC container
# - Mounts wayland-0
# - Mounts /dev/dri/renderD128
# - Mounts /dev/snd
# - Sets WAYLAND_DISPLAY
```

Result → Your Spark GUI app pops up on the Wayland desktop, fully accelerated (Skia) with working audio (miniaudio).

---

## ✅ Why this is elegant

* **Wayland for graphics** → modern, clean.
* **Skia + Yoga** → your apps have a consistent cross-platform rendering/layout engine.
* **miniaudio** → abstracts host audio, so Spark just needs to expose the devices/sockets.
* **Reproducible rootfs** → every Spark desktop app has the same toolchain + runtime, no dependency hell.

---

⚡ TL;DR:
Spark desktop apps = **Wayland window + Skia renderer + Yoga layout + miniaudio audio** → fully isolated in LXC/QEMU but feels native on the host.

---

