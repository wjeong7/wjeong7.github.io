# File Manager - Requirements (Version 2.2)

| Item | Value |
|---|---|
| Document version | 3.0 (draft) |
| Based on | `requirement_ver2.md` (v2.2) |
| Date | 2026-11-23 |
| Status | Draft — values marked **[TBD]** still need confirmation |

---

## 1. Purpose and Scope

### 1.1 Goal
Develop a Windows desktop application that automatically **moves** files (copy → verify → delete original) from a source directory to a destination directory, and automatically **frees space** on the destination drive by deleting the oldest files, according to user-defined settings — while consuming as few system resources as possible so that the primary (vision) application running on the same PC is not affected.

### 1.2 Operating Context
- The application runs on the same PC as a primary vision application that continuously writes files (e.g., images, result data) to the source directory.
- The primary application has absolute priority for CPU, RAM, and disk I/O.
- The application runs unattended for long periods (days to months) without user interaction.

### 1.3 Current Phase: Mock Test
- This version is for a **mock test**. The main focus is **file transfer** (FR-002, FR-003). Other features are kept simple.
- Test setup: source on **C: (NVMe SSD)** → destination on **D: (SATA drive)**, both on the same PC.
- No real vision application is used. Its load is simulated by a mock file generator (see FR-007).

| Priority | Requirements |
|---|---|
| P1 — must work and be tested in depth | FR-002 File Transfer, FR-003 Integrity & Deletion, NFR-001 Resource Efficiency, NFR-002 Reliability |
| P2 — required, basic version is enough | FR-001 Configuration, FR-004 Storage Management, FR-006 Logging, FR-007 Mock Generator |
| P3 — minimal | FR-005 User Interface (tray app with basic settings and status) |

### 1.4 Out of Scope (this phase)
- Bidirectional sync or mirroring.
- Network shares (UNC paths, NAS) and cloud storage targets.
- More than one source → destination pair.
- Korean (or other non-English) UI.
- Running as a Windows Service. A tray application is used instead.
- File compression or encryption.
- Remote management over a network.
- Support for operating systems other than Windows 10/11.

### 1.5 Terms
| Term | Definition |
|---|---|
| Source directory | Directory where the primary application writes files. Files are moved out of here. Also a target of storage cleanup. |
| Destination directory | Directory where files are moved to. Also a target of storage cleanup. |
| Transfer | One full cycle for a file: copy → verify → delete original. |
| Cleanup | Deleting the oldest files in the source or destination directory to free disk space on that drive. |
| Low threshold | Free-space level below which cleanup starts. |
| High threshold | Free-space level at which cleanup stops. |

---

## 2. Functional Requirements

### FR-001: Directory Selection and Configuration
| ID | Requirement |
|---|---|
| FR-001-1 | The user shall select the source and destination directories using a standard Windows folder browser dialog. The user may also type/paste a path. |
| FR-001-2 | Local drive paths (e.g., `C:\vision\out`, `D:\archive`) shall be supported. Network paths are out of scope for this phase. |
| FR-001-3 | The application shall validate the settings before saving and reject them with a clear message if: a directory does not exist, is not accessible (read on source, write/delete on destination), the source and destination are the same, or one directory is inside the other. |
| FR-001-4 | The user shall be able to choose whether subdirectories of the source are included. If included, the relative folder structure shall be recreated in the destination. Default: included. |
| FR-001-5 | The user shall be able to define a file filter by extension (e.g., `*.bmp; *.png; *.csv`). Default: all files. |
| FR-001-6 | All settings shall be saved to a configuration file (e.g., `%APPDATA%\FileManager\config.json`) and automatically loaded on the next start. |
| FR-001-7 | Settings changes shall take effect without restarting the application. A file transfer already in progress shall finish before the new settings are applied. |

### FR-002: File Transfer
| ID | Requirement |
|---|---|
| FR-002-1 | The application shall periodically scan the source directory for files to transfer. Scan interval is user-configurable. Default: 60 s; range: 10 s – 24 h. |
| FR-002-2 | **File readiness:** A file shall only be transferred when the primary application has finished writing it. A file is considered ready when (a) it is not locked by another process, and (b) its last-modified time is older than a configurable minimum age. Default minimum age: 60 s. |
| FR-002-3 | Files shall be transferred one at a time (no parallel copies), in order of oldest last-modified time first. |
| FR-002-4 | **Safe write:** Each file shall be copied to a temporary name in the destination (e.g., `name.ext.partial`) and renamed to its final name only after the copy completes and is flushed to disk. A file with the final name shall therefore never be incomplete. |
| FR-002-5 | The original file's last-modified time shall be preserved on the copy (required for oldest-first cleanup in FR-004). |
| FR-002-6 | **Name conflicts:** If a file with the same name already exists in the destination, the application shall not overwrite it. Default behavior: rename the new file with a suffix (e.g., `name_1.ext`). Options: rename / skip / overwrite. |
| FR-002-7 | **Interruption safety:** The original file shall never be modified, locked for longer than the copy, or deleted before verification succeeds (FR-003). If a transfer is interrupted (error, application exit, power loss), the original shall remain in the source directory. |
| FR-002-8 | **Recovery:** On startup, the application shall delete any leftover `.partial` files in the destination and retry the corresponding files on the next scan. |
| FR-002-9 | **Retry:** If a file transfer fails, it shall be retried on later scans. After a configurable number of consecutive failures (default: 3), the file shall be skipped and reported as an error in the log and UI until the user clears the error or restarts the application. |
| FR-002-10 | If the destination drive is unavailable (e.g., disconnected or full), the application shall pause transfers, show a warning, and resume automatically when the destination becomes available again. |
| FR-002-11 | Empty subdirectories left in the source after transfer may be removed. Default: keep. **[TBD]** |

### FR-003: File Integrity Verification and Original Deletion
| ID | Requirement |
|---|---|
| FR-003-1 | After copying, the application shall verify that the copy is identical to the original. |
| FR-003-2 | Verification shall compare both **file size** and **checksum**: |
|  | • The source checksum is computed while the source is read for copying (no extra source read). After the copy is flushed, the destination file is read back and its checksum is computed and compared. |
|  | • **Algorithm: xxHash64**, seed = `0`. Performance and low resource usage take priority over cryptographic strength. |
|  | • The Python and Rust implementations shall use the **same algorithm and seed**, so checksums (including those recorded by the mock generator, FR-007-5) are directly comparable. |
| FR-003-3 | The original file shall be deleted **only** when **all** of the following are confirmed: (a) destination file size equals source size, (b) destination checksum equals source checksum, (c) the destination write has completed successfully — data flushed to disk (NFR-002-5) and the `.partial` file renamed to its final name (FR-002-4), and (d) the source file did not change during the operation (FR-003-5). |
| FR-003-4 | If any check in FR-003-3 fails, the application shall keep the original, delete the destination copy (if one was created), log the failure as an error with the reason (which check failed, expected vs. actual values), and retry per FR-002-9. |
| FR-003-5 | If the original file was changed during the copy (size or last-modified time differs before and after copy), the transfer shall be treated as failed and retried later. |
| FR-003-6 | If deletion of the original fails (e.g., file locked), the application shall keep the verified copy, log a warning, and retry the deletion on later scans. The file shall not be copied again. |

### FR-004: Storage Management (Cleanup)
Cleanup runs separately on **both** drives: the source drive (C:) and the destination drive (D:).

| ID | Requirement |
|---|---|
| FR-004-1 | The application shall monitor free space on the drive containing the source directory and on the drive containing the destination directory. Check interval: every scan cycle and after each file transfer. |
| FR-004-2 | Thresholds are set as a **percentage of total drive capacity**, separately for the source drive and the destination drive. |
| FR-004-3 | **Hysteresis:** For each drive, cleanup **starts** when free space < low threshold and **stops** when free space ≥ high threshold. High threshold must be greater than low threshold. Defaults: low = 10%, high = 15% for both drives. |
| FR-004-4 | Cleanup shall delete files from oldest to newest, based on last-modified time, considering all files in the configured directory (source or destination) and its subdirectories — not only files moved by this application. |
| FR-004-5 | **Source cleanup and data loss:** Source cleanup deletes original files that have **not** been transferred. These files are permanently lost. This is accepted behavior. Each source cleanup deletion shall be logged as a **warning**, and the UI shall show how many untransferred files were deleted. |
| FR-004-6 | **Source cleanup order:** When the source drive is low, the application shall first finish the current transfer (which frees space). Source cleanup then deletes the oldest files. It shall never delete the file currently being transferred, or a file that is not yet ready (still being written, FR-002-2). |
| FR-004-7 | **Safety:** Cleanup shall only delete files inside the configured source or destination directory. It shall never delete files outside them, never follow symbolic links or junctions, and never delete the configured directory itself. `.partial` files of an in-progress transfer shall not be deleted. |
| FR-004-8 | Cleanup shall delete files permanently (not to the Recycle Bin), since the Recycle Bin does not free space. |
| FR-004-9 | If all eligible files on a drive are deleted and free space is still below the high threshold (space used by other data), cleanup on that drive shall stop, and the application shall show a warning. |
| FR-004-10 | Files that cannot be deleted (locked, access denied) shall be skipped and logged; cleanup continues with the next-oldest file. |
| FR-004-11 | Empty subdirectories left after cleanup shall be removed (except the configured root directories). |
| FR-004-12 | Source cleanup and destination cleanup can each be enabled/disabled independently of file transfer. Default: both enabled. |

### FR-005: User Interface
| ID | Requirement |
|---|---|
| FR-005-1 | Main window with: source/destination selection, filters, scan interval, verification method, thresholds, resource limits (NFR-001), and Start/Stop buttons. |
| FR-005-2 | Status display: running/stopped/paused state, current file being transferred, number of files transferred/failed today, number of untransferred files deleted by source cleanup, free space (GB and %) on the source and destination drives, last error. |
| FR-005-3 | The application shall minimize to the Windows system tray and continue running in the background. The tray icon shall indicate state (running / paused / error) and provide menu items: Open, Start/Stop, Exit. |
| FR-005-4 | Option to start automatically when the user logs into Windows, and to start the transfer automatically after launch. Default: both off. |
| FR-005-5 | Only one instance of the application may run at a time. Launching a second instance shall bring the existing window to the front. |
| FR-005-6 | Closing the window (X) shall minimize to tray; exiting shall be done from the tray menu. On exit, an in-progress transfer shall be safely stopped (FR-002-7). |
| FR-005-7 | The UI shall not refresh more than once per second, to save CPU. |

### FR-006: Logging
| ID | Requirement |
|---|---|
| FR-006-1 | The application shall write a log file recording: start/stop, settings changes, each transferred file, each deleted file (transfer and cleanup), and every warning/error with its reason. |
| FR-006-2 | Log files shall be rotated daily or by size (default: 10 MB) and kept for a configurable number of days (default: 30). |
| FR-006-3 | Log location: `%APPDATA%\FileManager\logs\` (or configurable). The log directory must not be inside the source or destination directory. |
| FR-006-4 | The UI shall provide a button to open the log folder. |
| FR-006-5 | For the mock test, the log shall record per-file transfer time and speed (MB/s), so transfer performance can be analyzed afterward. |

### FR-007: Mock File Generator (Test Tool)
Because no real vision application is used in the mock test, a separate small tool simulates it.

| ID | Requirement |
|---|---|
| FR-007-1 | A separate command-line tool shall write files continuously into the source directory to simulate the vision application. It is not part of the File Manager application. |
| FR-007-2 | Configurable: file size (fixed or random range), write rate (files per second), file type/extension, and total run time. Default: **5 MB files at 2 files/s (≈ 10 MB/s)**. File size and write rate shall be configurable (command-line options) so that different workload and stress-test scenarios can be run. |
| FR-007-3 | Files shall be written in chunks (not all at once), so that the "still being written" case (FR-002-2) is tested. |
| FR-007-4 | The tool shall record the time taken to write each file. This is used to measure whether File Manager slows down the "vision" writes (AC-08). |
| FR-007-5 | The tool shall be able to save a checksum list of all generated files, so that the destination can be checked for missing or corrupted files after the test. |

---

## 3. Non-Functional Requirements

### NFR-001: Resource Efficiency (Highest Priority)
| ID | Requirement | Target |
|---|---|---|
| NFR-001-1 | Process priority shall be set to **Below Normal** (or Idle, configurable). | Default: Below Normal |
| NFR-001-2 | Disk I/O priority shall be set to **Low** (Windows I/O priority hint). | — |
| NFR-001-3 | Files shall be copied using a fixed-size buffer; files shall never be loaded entirely into memory. | Default buffer: 1 MB, range 64 KB – 16 MB |
| NFR-001-4 | Memory usage (working set) shall stay constant regardless of file size or count. | ≤ 100 MB **[TBD]** |
| NFR-001-5 | Average CPU usage while idle (waiting for next scan). | < 1% |
| NFR-001-6 | Average CPU usage during transfer. | < 5% of total CPU **[TBD]** |
| NFR-001-7 | The user shall be able to limit transfer speed (MB/s throttle). | Default: unlimited **[TBD: recommend a default, e.g., 50 MB/s]** |
| NFR-001-8 | Optional: the user may set active time windows (e.g., transfer only 22:00–06:00) or pause while system CPU usage exceeds a set limit. | Default: always active |
| NFR-001-9 | Scanning shall be lightweight: use directory enumeration (no file opening) and avoid re-scanning the whole destination tree every cycle where possible (e.g., cache the oldest-file list for cleanup). | — |
| NFR-001-10 | The application shall not interfere with files the primary application is writing (no locks on in-progress files; open source files in read-only, share-read/write mode). | — |
| NFR-001-11 | The impact on the primary application shall be measured during testing using the mock generator (FR-007, AC-08), comparing runs with and without File Manager under the same load. Recorded metrics: average write time, P95 write time, CPU usage, memory usage, and disk I/O. | Increase in average write time: **< 10%** (acceptance criterion); **< 5%** (optimization target) |

### NFR-002: Reliability
| ID | Requirement |
|---|---|
| NFR-002-1 | No file shall be lost by the transfer process under any failure: application crash, forced kill, power loss, disk full, destination disconnect. At every point in time, at least one complete copy of each file exists (original or verified copy). The only intended deletions are by cleanup (FR-004). |
| NFR-002-2 | The application shall run continuously for at least 30 days without restart, memory growth, or handle leaks. |
| NFR-002-3 | Errors on a single file shall not stop processing of other files. |
| NFR-002-4 | An unexpected internal error shall be logged and the application shall continue or restart its worker without user action where possible. |
| NFR-002-5 | Data written to the destination shall be flushed to disk (`fsync`/`FlushFileBuffers`) before the original is deleted. |

### NFR-003: Compatibility and Deployment
| ID | Requirement |
|---|---|
| NFR-003-1 | Shall run on Windows 10 (64-bit, version 1909 or later) and Windows 11 (64-bit). |
| NFR-003-2 | Shall be distributed as a standalone executable (e.g., single `.exe` or portable folder) — no Python, runtime, or development environment installation required on the target PC. |
| NFR-003-3 | Shall run without administrator privileges (as long as the user has access to the configured directories). |
| NFR-003-4 | Shall support local drives formatted with NTFS (required) and exFAT (optional). |
| NFR-003-5 | Shall support long paths (> 260 characters) and non-ASCII (e.g., Korean) file and folder names. |
| NFR-003-6 | Executable size should be small. Target ≤ 50 MB **[TBD]**. |

### NFR-004: Usability
| ID | Requirement |
|---|---|
| NFR-004-1 | An operator without technical training shall be able to configure and start the application within 5 minutes. |
| NFR-004-2 | All error messages shall describe the problem and the suggested action in plain language. |
| NFR-004-3 | UI language: English only. Non-ASCII file names must still work (NFR-003-5). |

### NFR-005: Maintainability
| ID | Requirement |
|---|---|
| NFR-005-1 | Core logic (scan, copy, verify, cleanup) shall be separated from the UI so it can be tested without the GUI. |
| NFR-005-2 | Core logic shall be covered by automated unit tests, including failure cases (interrupted copy, verification failure, locked files, disk full). |

---

## 4. Default Settings Summary

| Setting | Default | Range / Options |
|---|---|---|
| Include subdirectories | Yes | Yes / No |
| File filter | `*.*` | Extension list |
| Scan interval | 60 s | 10 s – 24 h |
| Minimum file age before transfer | 60 s | 0 s – 24 h |
| Name conflict | Rename | Rename / Skip / Overwrite |
| Max retries per file | 3 | 1 – 100 |
| Verification | Size + xxHash64 (seed 0) | Fixed (not configurable) |
| Source cleanup | Enabled | On / Off |
| Source low / high threshold | 10 % / 15 % | % of drive, high > low |
| Destination cleanup | Enabled | On / Off |
| Destination low / high threshold | 10 % / 15 % | % of drive, high > low |
| Process priority | Below Normal | Below Normal / Idle |
| Copy buffer size | 1 MB | 64 KB – 16 MB |
| Transfer speed limit | Unlimited | MB/s |
| Active time window | Always | Time range |
| Auto-start with Windows | Off | On / Off |
| Log retention | 30 days | 1 – 365 days |

---

## 5. Acceptance Criteria

| ID | Criterion | Related |
|---|---|---|
| AC-01 | Files written to the source are moved to the destination with identical content and folder structure; originals are removed only after successful verification. | FR-002, FR-003 |
| AC-02 | Files still being written by another process are not transferred until complete. | FR-002-2 |
| AC-03 | Killing the process or cutting power during a copy results in no data loss; after restart, the remaining files are transferred correctly and no `.partial` files remain. | FR-002-7/8, NFR-002-1 |
| AC-04 | A corrupted copy (simulated) is detected; the original is kept and the transfer is retried. | FR-003-4 |
| AC-05 | When free space on D: drops below the low threshold, oldest files in the destination are deleted until free space reaches the high threshold; no file outside the destination directory is touched. | FR-004 |
| AC-05b | When free space on C: drops below the low threshold, oldest untransferred source files are deleted until free space reaches the high threshold; the file being transferred and files still being written are not deleted; each deletion is logged as a warning. | FR-004-5/6 |
| AC-06 | When the destination is unavailable (e.g., D: full), transfers pause and resume automatically without data loss. | FR-002-10 |
| AC-07 | Transferring a file larger than available RAM (e.g., 10 GB) keeps memory usage within the NFR-001-4 limit. | NFR-001-3/4 |
| AC-04b | Each failed check in FR-003-3 (size mismatch, checksum mismatch, incomplete destination write, source changed) is detected; the original is kept and the reason is logged. | FR-003-3/4 |
| AC-08 | With the mock generator running at its default rate (5 MB, 2 files/s), File Manager keeps up (source backlog does not keep growing), and the generator's average file write time increases by < 10% (target < 5%). Average and P95 write time, CPU, memory, and disk I/O are recorded for both runs. | NFR-001-11, FR-007 |
| AC-08b | After a mock test run, every generated file that was not deleted by source cleanup exists in the destination with a matching checksum. | FR-007-5, NFR-002-1 |
| AC-09 | Idle CPU < 1%, transfer CPU < 5%, memory ≤ 100 MB, measured over 24 h. | NFR-001 |
| AC-10 | 30-day continuous run with no crash and no memory growth (≤ 10% drift). | NFR-002-2 |
| AC-11 | The packaged executable runs on clean Windows 10 and Windows 11 PCs without installing additional software or admin rights. | NFR-003 |

---

## 6. Change Summary (v1 → v2)

| v1 Item | Change in v2 |
|---|---|
| FR-001 | Added path validation, subdirectory option, extension filter, settings persistence. |
| FR-002 | Added file readiness check, safe temp-file write, timestamp preservation, name-conflict handling, retry, crash recovery, destination-offline handling. |
| FR-003 | Defined verification methods (size / hash during copy), failure handling, source-changed detection. |
| FR-004 | Split single threshold into low/high thresholds (hysteresis); defined "oldest" (last-modified time); added deletion safety rules and edge cases. |
| — | New FR-005 (UI / system tray) and FR-006 (logging). |
| NFR-001 | Added measurable targets: process/I/O priority, buffer size, CPU/RAM limits, throttle, time windows. |
| NFR-002 | Defined "no data loss" scenarios and 30-day continuous operation. |
| NFR-003 | Specified OS versions, no admin rights, file systems, long/non-ASCII paths. |
| — | New NFR-004 (usability) and NFR-005 (maintainability). |
| Acceptance Criteria | Replaced single general statement with 11 testable criteria. |
| — | Added default settings table and open questions. |

### v2.0 → v2.1
| Item | Change |
|---|---|
| §1.3 / §1.4 | Added mock-test phase (C: NVMe → D: SATA), priorities with focus on file transfer, and updated out-of-scope list (network, multiple pairs, Korean UI, Windows Service). |
| FR-004 | Cleanup now runs on both source and destination drives with separate % thresholds; source cleanup may delete untransferred files (accepted, logged as warning). |
| FR-007 | New: mock file generator test tool. |
| NFR-001-11, AC-08 | Proposed measurable impact limit based on the mock generator. |
| NFR-002-1, NFR-003-4, NFR-004-3 | Updated for cleanup exception, local drives only, English-only UI. |
| AC-05b, AC-08b | New acceptance criteria for source cleanup and end-to-end mock test check. |

### v2.1 → v2.2
| Item | Change |
|---|---|
| FR-003-2 | Algorithm fixed to xxHash64 (seed 0), shared by Python and Rust implementations. "Size only" option removed — size and checksum are always both checked. |
| FR-003-3/4 | Source deletion requires size match, checksum match, completed destination write, and unchanged source; any failure keeps the source and logs the reason. |
| FR-007-2 | Defaults confirmed (5 MB, 2 files/s); size and rate configurable for stress tests. |
| NFR-001-11, AC-08 | < 10% acceptance / < 5% target; record average and P95 write time, CPU, memory, disk I/O. |
| AC-04b | New acceptance criterion for each deletion pre-check. |


