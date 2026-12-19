# Nvidia Driver Install

> **Note:** Post format 2026-12-05. Modular document, independent of the main host playbook. Uses `nvidia-utils-dinit` so the driver stack integrates cleanly with dinit (same pattern as `ufw-dinit`).

## Table of Contents

- [1. Install the Nvidia Driver](#1-install-the-nvidia-driver)
- [2. Hook the Driver into the Initramfs](#2-hook-the-driver-into-the-initramfs)
- [3. Test / Verify](#3-test--verify)

## 1. Install the Nvidia Driver

```bash
sudo pacman -S nvidia-open nvidia-utils-dinit
```

`nvidia-utils-dinit` provides the dinit service integration for the Nvidia stack — without it, display services may not start correctly on dinit systems.

## 2. Hook the Driver into the Initramfs

Prepend the Nvidia modules to `MODULES` so they load early from the initramfs:

```bash
sudo sed -i 's/^MODULES=($.*$)/MODULES=(nvidia nvidia_modeset nvidia_uvm nvidia_drm \1)/' /etc/mkinitcpio.conf
```

> ⚠️ **Warning:** This command is *not* idempotent — running it twice duplicates the module entries in `MODULES`. Check first with:
> ```bash
> grep '^MODULES=' /etc/mkinitcpio.conf
> ```
> If `nvidia` is already listed at the front, skip this step.

Rebuild the initramfs for all presets:

```bash
sudo mkinitcpio -P
```

## 3. Test / Verify

Four checks, all should pass after a reboot (or after regenerating the initramfs):

**1. Driver really installed and bound:**

```bash
pacman -Q nvidia-open nvidia-utils; nvidia-smi
```

Expected: both packages listed with versions, then `nvidia-smi` prints a table showing the GPU(s), driver version, and running processes.

**2. Kernel modesetting must be enabled:**

```bash
cat /sys/module/nvidia_drm/parameters/modeset
```

Expected:

```text
Y
```

**3. DRM connectors are connected and active:**

```bash
for c in /sys/class/drm/card*-*; do echo "$c $(cat $c/status 2>/dev/null)"; done
```

Expected: one line per connector (`card0-DP-1`, `card0-HDMI-A-1`, …) with `connected` and the resolution; unused ports show `disconnected`.

**4. Which GPU is the boot/display adapter:**

```bash
cat /sys/class/drm/card*/device/boot_vga
```

Expected: `1` for the card that is the boot VGA device, `0` for the others — confirms which physical card drives your display.

---

**Verified flow:** install packages → prepend modules → `mkinitcpio -P` → confirm `modeset=Y`, connectors connected, and `nvidia-smi` reports the GPU. If `modeset` prints `N`, add `nvidia_drm.modeset=1` to your kernel command line and reboot.
