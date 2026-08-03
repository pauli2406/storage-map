<p align="center">
  <img src="assets/app-icon.png" width="112" alt="Storage Map app icon">
</p>

<h1 align="center">Storage Map</h1>

<p align="center">See what is filling your Mac — before it fills up.</p>

<p align="center">
  <a href="https://storage-map.mpochert.chatgpt.site">Product website</a>
  ·
  <a href="PRIVACY.md">Privacy</a>
  ·
  <a href="SUPPORT.md">Support</a>
</p>

Storage Map is a private, native disk-space analyzer for Apple Silicon Macs. It watches available capacity from the menu bar, keeps a 90-day local history, maps the folders consuming your disk, and helps you clean them up safely.

The Mac App Store release is being prepared as a **€9.99 one-time purchase**. No subscription, account, tracking, or cloud service.

![Storage Map analyzer showing a synthetic, privacy-safe storage overview](assets/storage-map-analyzer.png)

> Every screenshot in this repository uses synthetic demo data. No real username, path, filename, or storage measurement is visible.

## What makes it different

- **Always visible:** current free space, recent change, last scan, and largest areas in the menu bar.
- **Correct physical sizing:** allocated size is the default, including deliberate handling for sparse files, hardlinks, firmlinks, and macOS data volumes.
- **Native analyzer:** an interactive treemap, breadcrumb navigation, search, sortable tables, and Finder integration.
- **Cloud-aware:** iCloud Drive, CloudStorage providers, OneDrive, and custom roots can be excluded individually.
- **Safe cleanup:** Trash-first actions, protected system roots, typed confirmation for permanent deletion, and file-identity revalidation.
- **Private by design:** filesystem paths and capacity history remain on the Mac.

<p align="center">
  <img src="assets/storage-map-menubar.png" width="380" alt="Storage Map menu bar widget using synthetic data">
</p>

## Requirements

- Apple Silicon Mac
- macOS 13 or newer
- Full Disk Access for complete system scans

Storage Map remains useful without Full Disk Access: live capacity and accessible partial scans continue to work, and incomplete results are marked clearly. `sudo` is not presented as a replacement for macOS privacy permission.

## Product status

Storage Map is currently in private pre-release testing. The public repository intentionally contains no app binary or source code. The paid Mac App Store product link will replace this notice when the release is approved.

The standalone `storage-map` terminal interface is a separate distribution surface because Mac App Store apps cannot install a CLI into `/usr/local/bin`.

## Privacy and support

- [Privacy policy](PRIVACY.md)
- [Support and troubleshooting](SUPPORT.md)
- [Security policy](SECURITY.md)

Please use [GitHub Issues](https://github.com/pauli2406/storage-map/issues) for reproducible bugs and feature requests. Remove personal paths and filenames from screenshots and logs before posting.

## License

Storage Map is proprietary commercial software, not an open-source project. Repository text and artwork are all rights reserved under [LICENSE](LICENSE). The future Mac App Store application is licensed to customers under the applicable App Store EULA.

Copyright © 2026 Marcel Pochert. All rights reserved.
