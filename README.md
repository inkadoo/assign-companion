# Assign Companion

Installers for Assign Companion, the app that shares your computer's spare CPU and memory with [Assign](https://assigncompute.com). Jobs run in an isolated virtual machine, and you can pause sharing at any time.

**[Download for Mac](https://github.com/inkadoo/assign-companion/releases/latest/download/Assign-Companion-macOS-arm64.dmg)** (Apple silicon, macOS 13 or later)

## Install

1. Open the downloaded file and drag **Assign Companion** to Applications.
2. Open it. The app isn't notarized by Apple yet, so macOS will block it the first time. Go to **System Settings > Privacy & Security** and click **Open Anyway**.
3. Log in at [assigncompute.com](https://assigncompute.com) and click **Link this computer**.

Each release lists the file's SHA-256 checksum. To check your download:

```sh
shasum -a 256 ~/Downloads/Assign-Companion-macOS-arm64.dmg
```

This repository holds installers only, not source code.
