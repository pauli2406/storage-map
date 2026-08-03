# Storage Map Privacy Policy

Last updated: August 3, 2026

Storage Map is designed to analyze storage locally on a Mac. It does not require an account and does not include advertising, analytics, or tracking SDKs.

## Data collection

Storage Map does not collect, transmit, sell, or share personal data, filesystem paths, filenames, storage measurements, or usage analytics.

## Data stored on the Mac

Storage Map stores the following locally under `~/Library/Application Support/Storage Map/`:

- hourly available-capacity samples, retained for up to 90 days
- the most recent compact analysis summary
- FSEvents freshness state

Preferences such as warning thresholds, scan cadence, login startup, and exclusion rules are stored in macOS UserDefaults. A complete million-node scan tree is not persisted and is released after the interactive analyzer closes or a background summary is created.

## Permissions

Full Disk Access is optional but required for a complete system scan. The person using the Mac grants or revokes this permission manually in System Settings. Storage Map does not attempt to bypass macOS privacy controls, and `sudo` is not treated as a substitute.

Notification permission is requested only after an explanation and is used for local low-space alerts. Login startup is registered only after user consent.

## Network access

Storage Map does not upload scan results or contact a Storage Map service. Mac App Store distribution and operating-system services may communicate with Apple under Apple's own terms and privacy policy.

## Deleting local data

Capacity history and saved analysis summaries can be cleared in Storage Map settings. Removing the app and its Application Support data removes the remaining locally stored Storage Map information.

## Changes and contact

Material changes will be published in this repository with a revised date. For privacy questions, open an issue at <https://github.com/pauli2406/storage-map/issues> without including personal filenames or paths.
