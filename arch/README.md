# Arch Linux ARM in Termux

[← Back to Root](../#supported-environments)

`arch-sandbox` facilitates the creation of clean, segregated Arch Linux ARM instances within Termux ([and potentially other distributions](#2-using-a-custom-source)), offering a robust set of management tools.

**Content**: [Features](#features) | [Requirements](#requirements) | [Installation](#installation) | [Usage](#usage) | [Implementation Overview](#implementation-overview)

## Features

- **Native Execution**  
  Runs directly on the system without emulation or proot overhead.

- **Independent Environments**  
  Create multiple sandboxes for different projects or experiments.

- **Safe Defaults**  
  The sandbox starts minimal and does not modify the host Termux installation unless explicitly invoked.

- **Seamless Networking**  
  Out-of-the-box internet access. Automatically configures DNS (`resolv.conf`) and network interfaces, so tools like `pacman`, `pip`, and `git` work immediately without manual host patching.

- **Host Access**  
  - **Safe mode (default)**: No access to `/sdcard` or the host Android system.
  - **Unrestricted mode**: Optional flags to map `/sdcard` and `/host_root` for advanced tasks.

- **Optional Systemd Replacement**  
  Provides an optional `--systemd` (`-s`) flag during creation to initialize the pacman keyring, install Python, and configure a patched `systemctl` replacement script for managing services without PID 1.

- **Duplicate, Export, and Import**  
  Allows for easy sandbox duplication, backup (exporting), and environment recovery/sharing (importing), significantly streamlining setup and maintenance.

## Requirements

- Android device with root access.  
  (Magisk or KernelSU recommended; other root solutions may work but are not guaranteed)
- Architecture: ARM64 (aarch64) or ARM (armhf/armv7).
- A working Termux installation.

> [!NOTE]
> 
> For non-root users, consider using [proot-distro](https://github.com/termux/proot-distro) instead.

> [!IMPORTANT]
> 
> **Note on kernel compatibility**
> 
> This project relies on Linux mount namespaces.
> 
> If you encounter the following error when running under `sudo bash`:
> 
> ```
> unshare: Operation not permitted
> ```
> 
> it indicates that mount namespaces are not available to user processes on your device, due to kernel configuration, SELinux policy, or vendor-specific restrictions. In this case, the sandbox cannot function on that device.
> 
> You can also verify compatibility by running this command in `sudo bash`:
> 
> ```bash
> unshare --mount /bin/true
> ```
> 
> If it returns an error, your kernel does not support the required isolation features.

## Installation

### 1. Install basic dependencies

```bash
pkg update
pkg install sudo curl util-linux -y
```

> [!NOTE]
> 
> * `util-linux` provides `unshare`. On some systems it may already be present.
> * `sudo` is used to maintain Termux environment variables (like `$PATH`) while operating with root privileges. Using standard `su` or `su -c` may cause dependency resolution failures.
> * `bsdtar` (from `libarchive`) is optional. If installed, it is preferred for extracting rootfs archives cleanly; otherwise GNU `tar` is used.

### 2. Install the sandbox manager script

> [!WARNING]
> 
> The script must be installed inside the Termux (host) prefix. Do not install it into `/bin`, which is read-only on Android.

```bash
curl -L "https://github.com/788009/termux-sandbox/releases/download/latest/arch-sandbox" -o "$PREFIX/bin/arch-sandbox"
chmod +x "$PREFIX/bin/arch-sandbox"
```

## Usage

**Requires `sudo bash` environment.**

If no name is specified for the `create`, `enter`, and `delete` commands, the actual name used will be `default`.

### View the version

```bash
arch-sandbox version
arch-sandbox --version
```

### Create a sandbox

#### 1. Default creation

When no source is specified, the script automatically downloads the official Arch Linux ARM rootfs matching your device's architecture (`aarch64` or `armv7`).

```bash
arch-sandbox create
# or with name
arch-sandbox create mydevbox
# or with optional systemctl replacement
arch-sandbox create mydevbox -s
```

#### 2. Using a custom rootfs

You can use the `--source` option to provide a local file path or a direct download URL for a custom rootfs archive (must be `.tar.gz`).

```bash
# Using a local file
arch-sandbox create mysandbox --source /path/to/ArchLinuxARM-aarch64-latest.tar.gz
# Using a direct URL
arch-sandbox create mysandbox --source https://example.com/custom_rootfs.tar.gz
```

> [!NOTE]
> 
> **Note on Architectures**
> 
> When using a custom source, ensure the archive is built for the **correct architecture** (`ARMHF`/`ARMV7` or `ARM64`) of your device, as the script will skip the automatic architecture detection.

> [!TIP]
> 
> **Explore More Distributions**
> 
> Although named `arch-sandbox`, **testing with** other Linux rootfs images (such as Debian, Alpine, etc.) via the `--source` flag **is encouraged**. Please open an issue if you encounter any problems or have successful experiences to share.

### Enter a sandbox (two modes)

#### 1. Safe mode (recommended)

By default, the sandbox is isolated. It cannot see your SD card or host system files.

```bash
arch-sandbox enter
# or with name
arch-sandbox enter mysandbox

```

#### 2. Unrestricted mode (advanced)

Use the `-b` or `--bind` flag to mount host directories (`/sdcard` and `/host_root`).

```bash
arch-sandbox enter -b
# or with name
arch-sandbox enter mysandbox -b
```

> [!CAUTION]
> 
> **Warning for Unrestricted Mode**
> 
> When using `-b`, you have **Real Root Access** to your physical file system.
> 
>   * Deleting files in `/sdcard` will permanently delete them from your phone.
>   * Modifying `/host_root` can **BRICK** your device.
> 
> 

> [!WARNING]
> 
> If the sandbox was created without `--systemd` (`-s`), initialize the pacman keyring before using `pacman` inside the sandbox:
> 
> ```bash
> pacman-key --init && pacman-key --populate archlinuxarm
> ```

### Exiting the sandbox

Press `Ctrl` + `D` to exit. If stuck, reboot your device (and feel free to open an issue).

### View sandbox list and status

```bash
arch-sandbox list
```

### Remove a sandbox

```bash
arch-sandbox delete
# or with name
arch-sandbox delete mysandbox
```

> [!TIP]
> 
> Always use the `arch-sandbox delete` command. This ensures that lock files and temporary scripts are cleaned up correctly.
> 
> This tool uses Private Mount Namespaces. This means mounts created inside the sandbox are invisible to the host system. While manual deletion of the sandbox directory is safe, using the built-in delete command is still the preferred method to prevent state inconsistencies.

### Rename a sandbox

```bash
arch-sandbox rename mysandbox yoursandbox
```

### Duplicate a sandbox

```bash
arch-sandbox duplicate mysandbox mysandbox2
```

### Export a sandbox

```bash
arch-sandbox export mysandbox mysandbox.tar.gz
```

This command exports the complete sandbox environment, including all its metadata.

### Import a sandbox

```bash
arch-sandbox import mysandbox.tar.gz
# or skip verifying metadata with --force or -f
arch-sandbox import mysandbox.tar.gz -f
```

### Uninstall `arch-sandbox`

```bash
arch-sandbox uninstall
```

## Implementation Overview

* **Private Mount Namespaces (`unshare`)** are used to isolate the file system hierarchy. Mounts created inside the sandbox are invisible to the host, preventing accidental host data loss during cleanup.
* **Chroot** provides a minimal root filesystem based on the Arch Linux ARM rootfs.
* **Pacman Compatibility Adjustments** automatically comment out `CheckSpace` and `DownloadUser` and enable `DisableSandbox` in `/etc/pacman.conf` to work around Android kernel and chroot limitations.
* **Network Namespace Sharing** allows the sandbox to use the host's network connection directly.
* **Automatic DNS Configuration** removes any dangling `/etc/resolv.conf` symlink and generates a standard Linux `/etc/resolv.conf` by auto-detecting DNS connectivity, bypassing Android-specific DNS properties that often fail inside chroots.
* **Optional Systemctl Replacement**: When `--systemd` (`-s`) is passed, the script installs `docker-systemctl-replacement` patched for `Type=notify-reload` and adds a pacman hook to restore it after `systemd` package upgrades.
* **Smart Exporting**: When exporting, pacman package caches (`/var/cache/pacman/pkg/`) and runtime files (`busybox_static_internal`, entry scripts, lock files, mount points) are automatically excluded to minimize the archive size.

---

[Back to Root](../#supported-environments)
