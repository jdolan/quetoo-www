---
title: "Downloads"
description: "Download Quetoo for Linux, macOS, and Windows. Free to download, play, and modify."
---

<div class="download-grid">
  <div class="download-card">
    <div class="platform-icon"><img src="/icons/apple.svg" class="brand-icon" alt="macOS"></div>
    <h3>macOS</h3>
    <p>Apple Silicon <tt>.app</tt> for macOS Sequoia or later.</p>
    <a href="https://github.com/jdolan/quetoo/releases/latest#macos" class="btn btn-primary">Download for macOS</a>
  </div>
  <div class="download-card">
    <div class="platform-icon"><img src="/icons/windows.svg" class="brand-icon" alt="Windows"></div>
    <h3>Windows</h3>
    <p>64-bit installer for Windows 10 or later.</p>
    <a href="https://github.com/jdolan/quetoo/releases/latest/download/quetoo-x86_64-pc-windows-setup.exe" class="btn btn-primary">Download for Windows</a>
  </div>
  <div class="download-card">
    <div class="platform-icon"><img src="/icons/linux.svg" class="brand-icon" alt="Linux"></div>
    <h3>x64 Linux Client</h3>
    <p>64-bit <tt>.tgz</tt> for modern <tt>x86-64</tt> distros.</p>
    <a href="https://github.com/jdolan/quetoo/releases/latest#linux" class="btn btn-primary">Download for Linux</a>
  </div>
  <div class="download-card">
    <div class="platform-icon"><img src="/icons/linux.svg" class="brand-icon" alt="Linux"></div>
    <h3>arm64 Linux Client</h3>
    <p>64 bit <tt>.tgz</tt> for modern <tt>aarch64</tt> distros.</p>
    <a href="https://github.com/jdolan/quetoo/releases/latest#linux" class="btn btn-primary">Download for Linux</a>
  </div>
  <div class="download-card">
    <div class="platform-icon"><img src="/icons/linux.svg" class="brand-icon" alt="x86-64 Linux Server"></div>
    <h3>x64 Linux Server</h3>
    <p>Prebuilt packages for <tt>x86-64</tt> servers.</p>
    <a href="https://github.com/jdolan/quetoo/releases/latest#linux-packages-requires-quetoo-data" class="btn btn-primary">Linux Server Packages</a>
  </div>
  <div class="download-card">
    <div class="platform-icon"><img src="/icons/linux.svg" class="brand-icon" alt="aarch64 Linux Server"></div>
    <h3>arm64 Linux Server</h3>
    <p>Prebuilt packages for <tt>aarch64</tt> servers.</p>
    <a href="https://github.com/jdolan/quetoo/releases/latest#linux-packages-requires-quetoo-data" class="btn btn-primary">Linux Server Packages</a>
  </div>
</div>

<div style="text-align: center;">{{< download-counter >}}</div>

## Updates

Quetoo updates itself. Game content is downloaded on first launch and kept current from there; new releases are offered when you launch, and installed with a restart, or when you quit if you'd rather play first.

Two exceptions, where something else is already in charge of updating:

- **Dedicated servers** update through `quetoo-update`; use `apt` or `dnf` to install the Linux packages below.
- **itch.io installs** made through the itch app are updated by the itch app.

## Platform Notes

### macOS — `.app` Bundle

Drag `Quetoo.app` to a folder you can write to — for example `~/Applications` — and launch it to play.

### Windows — Installer

Run the installer. It puts Quetoo in `Program Files` and on the Start menu, and lets it through Windows' firewall. Windows _SmartScreen_ may warn you about it. Click **More info**, then **Run anyway** to proceed.

If you'd rather not install anything, there is a [`.zip`](https://github.com/jdolan/quetoo/releases/latest/download/quetoo-x86_64-pc-windows.zip) too. Extract it to a folder you can write to, and run `bin\quetoo.exe`.

### Linux Client — `.tgz` Bundle

The Linux client is distributed as a tarball. Extract it to a location of your liking and run `./bin/quetoo`.

### Linux Server — `.deb` / `.rpm` Packages

For dedicated server operators on Debian/Ubuntu or Fedora/RHEL, install the `quetoo-server` and `quetoo-data` packages using your package manager:

```sh
# Debian / Ubuntu
apt install ./quetoo-server_*.deb ./quetoo-data_*.deb

# Fedora / RHEL
dnf install quetoo-server-*.rpm quetoo-data-*.rpm
```

### Building from Source

Quetoo builds with GNU Autotools on macOS, Linux, and BSD. For details, see the [Documentation](/docs/) page.
