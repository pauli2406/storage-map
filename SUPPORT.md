# Storage Map Support

## Before reporting a scan problem

1. Confirm the Mac uses Apple Silicon and macOS 13 or newer.
2. For a complete system scan, enable Storage Map under **System Settings → Privacy & Security → Full Disk Access** and reopen the app.
3. Check whether the affected folder is listed under cloud or custom exclusions.
4. Remember that Finder capacity, APFS purgeable space, snapshots, allocated size, and apparent size can legitimately differ.

## Reporting a bug

Open a [GitHub issue](https://github.com/pauli2406/storage-map/issues) with:

- macOS version and Mac model family
- Storage Map version
- expected and observed behavior
- reproducible steps
- whether Full Disk Access was enabled

Never post an unredacted system scan, home-directory path, username, filename, or other personal information. Replace sensitive path components with placeholders before attaching logs or screenshots.

## Feature requests

Feature requests are welcome through GitHub Issues. Describe the workflow or problem first; this helps evaluate solutions without locking the request to one interface.
