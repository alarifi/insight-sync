<div align="center">
  <img src="./docs/assets/insight-sync-github-banner.png" alt="INSIGHT Sync Banner" width="100%" />
  <h1>INSIGHT Sync (v2.1.7)</h1>
  <p><strong>Multi-Target Folder Synchronization & Android USB MTP Transfer Utility</strong></p>
  <p>
    <a href="./README.ar.md">العربية</a> ·
    <a href="https://software.insight-ye.com/software/insight-sync">Official Product Page</a> ·
    <a href="https://github.com/alarifi/insight-sync/releases">GitHub Releases</a>
  </p>
</div>

---

## Overview & Problem Solved
Automates folder backups, two-way synchronization, and USB phone media transfers without cloud subscriptions.

- **Version & Status:** `v2.1.7` — **Stable** (Released `2026-11-02`)

## Key Features
- Two-Way Sync, Exact Mirror, Update-Only, and Super Copy multi-target modes.
- Direct Android MTP device browsing & transfer over USB.
- Collision & exclusion rules with preview support.

## Practical Use Cases
- Backing up work folders to multiple USB drives simultaneously.
- Copying photos from an Android phone to PC folders.

## Interface Screenshots
- Official UI screenshots will be synced to `docs/screenshots/` upon repository rollout.

## Direct Downloads & Integrity Verification
| Edition | Download Link | File Size | SHA-256 Checksum |
|---|---|---|---|
| **Setup Installer** | [INSIGHT_SYNC_Setup_v2.1.7.exe](https://github.com/alarifi/insight-sync/releases/download/v2.1.7/INSIGHT_SYNC_Setup_v2.1.7.exe) | 4.59 MB (4,810,312 bytes) | `81c8203814dc9d6d1116fb32db7f8068bb3d88b68768bc142fb0f76d1f66c914` |

> **Note:** SHA-256 verifies file integrity against corruption or tampering; it is **not** an Authenticode digital signature. Executables are currently unsigned.

## System Requirements
Windows 10 / 11 (x64) · .NET 8 Desktop Runtime (x64).

## Installation
Download `INSIGHT_SYNC_Setup_v2.1.7.exe`, verify SHA-256, and install.

## Quick Usage Guide
Pick source and destination folders, select sync direction/mode, review exclusions, and run.

## Known Limitations & Warnings
WARNING: Exact Mirror mode deletes extra files in the destination folder to match the source—always preview before running. Android MTP throughput depends on USB cable and device MTP implementation. Portable build pending; binary is unsigned.

## Frequently Asked Questions
**Q: Does Exact Mirror delete files?**
Yes, it deletes destination files not present in the source.


## License & Privacy
- **License:** Freemium / Pro ($14.99 lifetime).
- **Privacy:** Transfers occur strictly locally over disk/USB.

## Support & Official Website
- **Official Website:** [https://software.insight-ye.com/software/insight-sync](https://software.insight-ye.com/software/insight-sync)
- **Issue Tracker:** [GitHub Issues](https://github.com/alarifi/insight-sync/issues)
