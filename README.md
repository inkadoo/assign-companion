<p align="center">
  <a href="https://assigncompute.com"><img src="assets/hero.png" alt="Assign Companion: put your spare compute to work" width="100%"></a>
</p>

<p align="center">
  Assign Companion runs jobs for AI teams on the CPU and memory your Mac isn't using.
</p>

<p align="center">
  <a href="https://github.com/inkadoo/assign-companion/releases/latest/download/Assign-Companion-macOS-arm64.dmg"><img src="assets/download.png" alt="Download for Mac" width="260"></a>
</p>

<p align="center">
  <sub>Apple silicon, macOS 13 or later · <a href="https://github.com/inkadoo/assign-companion/releases/latest">Release notes</a> · <a href="https://assigncompute.com">assigncompute.com</a></sub>
</p>

## Install

<p align="center"><img src="assets/install.png" alt="" width="100%"></p>

1. **Drag it to Applications.** Open the download and drag the app across.
2. **Click Open Anyway.** Apple hasn't notarized the app yet, so macOS blocks it the first time. Allow it in **System Settings > Privacy & Security**.
3. **Link your Mac.** Log in at [assigncompute.com](https://assigncompute.com) and click **Link this computer**.

## Potential earnings

<p align="center"><img src="assets/earnings.png" alt="Credits per 100 hours of running jobs: 0.96 sharing 2 cores and 4 GB, 1.92 sharing 4 cores and 8 GB, 3.84 sharing 8 cores and 16 GB" width="100%"></p>

You earn 0.004 credits per CPU core and 0.0004 credits per GB of memory for each hour a job uses them. The chart assumes jobs use everything you share.

> [!NOTE]
> Credits can't be cashed out yet. You only earn while a job is running, and how often that happens depends on demand. These are estimates, not a promise.

## What a job can reach

Jobs run inside a Linux virtual machine, separate from macOS.

<table>
  <tr><td><b>Your files</b></td><td>No access. None of your folders or disks are attached.</td></tr>
  <tr><td><b>The internet</b></td><td>No access. The virtual machine has no network card.</td></tr>
  <tr><td><b>CPU and memory</b></td><td>You set the limits.</td></tr>
  <tr><td><b>When it runs</b></td><td>Only while sharing is on. Pause whenever you like.</td></tr>
</table>

## Finish jobs, unlock coats

<p align="center">
  <a href="https://assigncompute.com/rewards"><img src="assets/coats.png" alt="Eight cats on a metro line, with a new coat at 1, 10, 100, 500, 1,000 and 5,000 jobs and a hidden cat at 10,000" width="100%"></a>
</p>

<details>
<summary><b>Check your download</b></summary>

<br>

Run this, then compare the result with the SHA-256 in the [release notes](https://github.com/inkadoo/assign-companion/releases/latest).

```sh
shasum -a 256 ~/Downloads/Assign-Companion-macOS-arm64.dmg
```

</details>

<br>

<p align="center"><sub>This repository holds the installers, not the source code.</sub></p>
