<div align="center">
  <img src="./docs/assets/insight-sync-github-banner.png" alt="INSIGHT Sync Banner" width="100%" />
  <h1>INSIGHT SYNC (v2.2.0)</h1>
  <p><strong>Smart File Synchronization, Super Copy &amp; Encrypted Local/Cloud Backup Platform (.NET 10)</strong></p>
  <p>
    <a href="./README.ar.md">العربية</a> ·
    <a href="https://software.insight-ye.com/software/insight-sync">Official Product Page</a> ·
    <a href="https://github.com/alarifi/insight-sync/releases">GitHub Releases</a>
  </p>
</div>

---

## Overview & Problem Solved
**INSIGHT SYNC** is a Windows desktop utility built on **.NET 10 (WPF)** that unifies **reusable folder synchronization**, **high-speed multi-target Super Copy (including Android USB MTP)**, and an **encrypted local/cloud Backup & Restore engine** in one cohesive dark-mode workspace.

- **Version & Status:** `v2.2.0` — **Stable** (Upgraded to **.NET 10 LTS**)

---

## What's New in v2.2.0
- **Upgraded to .NET 10 LTS (`net10.0-windows`)** for long-term support, faster I/O, and modern Windows 10/11 compatibility.
- **Full Backup Engine (`Backup` Workspace):**
  - **Three Backup Modes:** *Files & Folders* (Incremental), *Disk / VSS Image* (Windows Volume Shadow Copy for open/locked files), and *Cloud Backup*.
  - **Cloud Storage Integration (Embedded `rclone.exe`):** Connect **Google Drive, OneDrive, Dropbox, Amazon S3, Backblaze B2, and WebDAV** directly from the **Connect Cloud** dialog, with custom **OAuth Client ID / Client Secret** support to avoid shared Google `403: rate_limit_exceeded` limits.
  - **Client-Side AES-256 Encryption & Compression:** Compresses and encrypts snapshots (`AES-256-CBC` + `PBKDF2 SHA-256`) before local storage or cloud upload.
  - **Readable Backup Folder Layout:** Stores snapshots cleanly under `INSIGHT_SYNC_BACKUP\[Backup_Name]\Snapshot_YYYY-MM-DD_HH-mm-ss\`.
  - **Schedule & Retention:** Automated *Hourly / Daily / Weekly* background backups and automatic pruning of old snapshots (`Keep Last N Snapshots`).
  - **Smart Restore (`Restore & Logs`):** View both *Local* and *Cloud* snapshots, inspect included sources/size, and restore either to the **Original Location** (automatically recreating deleted folders) or a **Custom Folder**.
- **Super Copy Workspace:** Fast multi-source & multi-target transfers (`1→1`, `1→N`, `N→1`) and Android MTP device transfers with conflict policies.
- **Unified Main Dashboard:** Saved `[Backup]` profiles appear alongside synchronization tasks in the main dashboard with status and last run time.
- **Automatic Update Checker:** Checks GitHub Releases on startup and notifies users with a direct download link when a newer version is available.
- **Updated User Guide (`INSIGHT_SYNC_User_Guide.pdf`):** Expanded to 31 pages covering Sync, Super Copy, Backup, Google Drive OAuth, AES-256 passwords, and Restore.

---

## Key Features
- **Synchronization Modes:** One-Way (`A → B` / `B → A`), Real Two-Way Sync (`A ↔ B`), Update-Only, Copy All, and Exact Mirror (with mandatory Mirror Safety Preview).
- **Super Copy:** High-speed multi-target copy and direct Android MTP device browsing over USB.
- **Backup & Restore:** Incremental snapshots, Windows VSS open-file capture, AES-256 encryption, Cloud sync via embedded `rclone.exe`, and point-in-time restore.
- **Reports, Settings & About:** Detailed TXT execution reports, Light/Dark themes, Tray & Startup options, Export/Import configuration, and License/About management.

---

## Interface Screenshots

### Main Dashboard (`v2.2.0`)
<img src="./dashboard.png" alt="INSIGHT SYNC Main Dashboard" width="100%" />

### Super Copy Workspace
<img src="./super_copy.png" alt="INSIGHT SYNC Super Copy" width="100%" />

### Backup Workspace
<img src="./backup_workspace.png" alt="INSIGHT SYNC Backup Workspace" width="100%" />

### Snapshot Restore & Activity Logs
<img src="./backup_restore.png" alt="INSIGHT SYNC Restore and Logs" width="100%" />

### Task Setup
<img src="./task_setup.png" alt="INSIGHT SYNC Task Setup" width="100%" />

---

## Direct Downloads & Integrity Verification
| Edition | Download Link | File Size | SHA-256 Checksum |
|---|---|---|---|
| **Setup Installer** | [INSIGHT_SYNC_Setup_v2.2.0.exe](https://github.com/alarifi/insight-sync/releases/download/v2.2.0/INSIGHT_SYNC_Setup_v2.2.0.exe) | 28.62 MB (30,006,365 bytes) | `1b090ae90b81f559c6722d2c1fb2ce59cda2e8167c0499d664fd8204db4919fc` |
| **Portable Edition** | [INSIGHT_SYNC_Portable_v2.2.0.zip](https://github.com/alarifi/insight-sync/releases/download/v2.2.0/INSIGHT_SYNC_Portable_v2.2.0.zip) | 35.46 MB (37,185,927 bytes) | `708f5a5f75d5a5fa5dbfc9f86a1a81a06d2e2a3498f58434ff62c2fceca62ea4` |

> **Note:** Both packages include `embedded\rclone.exe` for Cloud Backup and the updated `INSIGHT_SYNC_User_Guide.pdf`. SHA-256 verifies file integrity against corruption or tampering; executables are currently unsigned.

---

## System Requirements
- **OS:** Windows 10 / Windows 11 (x64)
- **Runtime:** [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)

## Installation & Quick Start
1. Download `INSIGHT_SYNC_Setup_v2.2.0.exe` (or extract `INSIGHT_SYNC_Portable_v2.2.0.zip`), verify the SHA-256 checksum, and launch **INSIGHT SYNC**.
2. Use **+ New Task** for folder synchronization, **Super Copy** for multi-target/USB transfers, or **Backup** for encrypted local/cloud snapshots.
3. Click the **?** (User Guide) icon or **About → User Guide** inside the app to read the 31-page PDF manual.

## Known Limitations & Warnings
- **Exact Mirror Mode:** Deletes target-only files to match the source—always review the **Mirror Safety Preview** first.
- **AES-256 Backup Passwords:** Passwords are never stored in the cloud or manifest; if lost, encrypted snapshots cannot be recovered.
- **Windows VSS:** Creating shadow copies for locked/in-use files requires running INSIGHT SYNC as **Administrator**.

## License & Privacy
- **License:** Freemium / Pro.
- **Privacy:** Local sync, Super Copy, and local backups run strictly offline; Cloud Backup communicates only with your chosen cloud provider via your own OAuth credentials.

## Support & Official Website
- **Official Website:** [https://software.insight-ye.com/software/insight-sync](https://software.insight-ye.com/software/insight-sync)
- **GitHub Organizations & Releases:** [InsightSoftwareHub](https://github.com/orgs/InsightSoftwareHub) · [alarifi/insight-sync](https://github.com/alarifi/insight-sync)
