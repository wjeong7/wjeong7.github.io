# File Manager - Design

| Item | Value |
|---|---|
| Document version | 1.0 (draft) |
| Based on | `requirement.md` |
| Date | 2026-11-23 |
| Scope | Mock-test phase (C: NVMe → D: SATA), Python and Rust implementations |

---

## 1. Overview

### 1.1 Design Goals (in priority order)
1. **No data loss by the transfer process.** At every instant, at least one complete copy of each file exists (NFR-002-1).
2. **Minimal impact on the vision application.** Low CPU, constant memory, low-priority I/O, and never blocking the writer (NFR-001).
3. **Simple, predictable behavior.** One worker, one file at a time, explicit state machines (FR-002-3).
4. **Two interchangeable implementations.** Python and Rust share one design, config format, log format, checksum (xxHash64, seed 0), and test tools, so they can be compared under the same mock test.

### 1.2 Key Design Decisions
| # | Decision | Reason | Requirements |
|---|---|---|---|
| D1 | A **single worker thread** runs scan → transfer → cleanup sequentially. | Matches one-file-at-a-time; no locking between transfer and cleanup; "finish current transfer before source cleanup" comes for free. | FR-002-3, FR-004-6 |
| D2 | Copy to `<final>.partial`, **verify the `.partial`**, then rename with write-through, then delete the source. | A final-named file is always complete and verified. | FR-002-4, FR-003-3 |
| D3 | A small **journal** records the in-flight transfer and pending source deletions. | Recovery after crash between rename and source delete without making a duplicate copy. | FR-002-8, FR-003-6, NFR-002-1 |
| D4 | Source checksum is computed **while copying**; destination checksum is computed by re-reading the destination **bypassing the OS cache**. | One source read; verification checks what is actually on disk, and avoids evicting the vision app's cached data. | FR-003-2, NFR-001 |
| D5 | Source opened read-only with `FILE_SHARE_READ \| FILE_SHARE_WRITE \| FILE_SHARE_DELETE`. "Locked" = our open fails with a sharing violation. No probe-open with deny-write. | We never block the vision app from writing, renaming, or deleting. | FR-002-2, NFR-001-10 |
| D6 | Per-handle **I/O priority hint = Low** + process priority **Below Normal**. | Lets the vision app's I/O and CPU always win. | NFR-001-1/2 |
| D7 | Cleanup keeps a **bounded cache of the oldest N files** per drive and re-enumerates only when exhausted. | Avoids walking the full destination tree every cycle. | NFR-001-9, FR-004 |
| D8 | UI and worker communicate only through a **command queue** and a **status snapshot**. | Core is testable without the GUI; UI refresh ≤ 1 Hz. | NFR-005-1, FR-005-7 |

---

## 2. Architecture

### 2.1 Components
```
+--------------------------------------------------------------------+
|  File Manager process (Below Normal priority)                      |
|                                                                    |
|  +-----------------+   commands    +----------------------------+  |
|  |  UI (tray +     | ------------> |  Worker (core engine)      |  |
|  |  main window)   |               |                            |  |
|  |  UI thread      | <------------ |  Scheduler loop            |  |
|  +-----------------+ status (1 Hz) |   ├ Scanner                |  |
|          |                         |   ├ Transfer pipeline      |  |
|          v                         |   │  └ Copier / Verifier   |  |
|   ConfigStore (config.json)        |   ├ Cleanup (src, dst)     |  |
|                                    |   ├ Journal (state.json)   |  |
|                                    |   └ Throttle / Guards      |  |
|                                    +-------------+--------------+  |
|                                                  |                 |
|   Logger (rotating files)  <---------------------+                 |
|   Platform layer (Win32: files, priority, disk space, mutex)       |
+--------------------------------------------------------------------+

Separate test tools (not part of the app):
  mockgen     – simulates the vision app writing into the source (FR-007)
  monitor     – samples CPU / memory / disk I/O to CSV (NFR-001-11)
  verifier    – checks destination against mockgen's checksum manifest (AC-08b)
```

### 2.2 Layers
| Layer | Responsibility | Depends on |
|---|---|---|
| `platform` | Thin wrappers over Win32: `CreateFileW` with flags, `FlushFileBuffers`, `SetFileTime`, `MoveFileExW`, `GetDiskFreeSpaceExW`, `FindFirstFileExW`, priority, I/O hints, named mutex. All paths in `\\?\` long-path form. | OS only |
| `core` | Config model + validation, scanner, transfer pipeline, verifier, cleanup, journal, throttle, worker loop, status model. | `platform` (through an interface, so tests can inject faults) |
| `app` | Tray icon, main window, single-instance, autostart, wiring. | `core` |
| `tools` | mockgen, monitor, verifier. | Shared xxHash64 (seed 0) only |

### 2.3 Threads
| Thread | Work | Priority |
|---|---|---|
| UI thread | Window, tray, reads status snapshot once per second. | Normal (within Below Normal process) |
| Worker thread | Everything in §3–§6. | Below Normal; all file handles with I/O hint Low |
| (Python only) tray thread | `pystray` event loop. | — |

No thread pools, no async runtime. Idle = the worker blocks on the command queue with a timeout equal to the time until the next scan, so idle CPU is ~0 (NFR-001-5).

---

## 3. Worker Loop

### 3.1 States
```
            Start                       Stop / Exit
 STOPPED ───────────► RUNNING ◄──────────────────────┐
    ▲                  │   │                         │
    │ Stop             │   │ destination unavailable │
    │                  │   ▼                         │
    └────────────── PAUSED (reason: dest offline / dest full /
                            outside time window / CPU limit)
                               │ condition cleared → RUNNING
```
`ERROR` is not a worker state; it is a flag in the status (last error + count of skipped files), shown on the tray icon.

### 3.2 One Cycle
```
cycle():
  apply pending config (if any)                         # FR-001-7
  check guards: time window, system CPU limit          # NFR-001-8  → PAUSED
  check destination root reachable + writable          # FR-002-10  → PAUSED
  retry pending source deletions from journal          # FR-003-6
  run cleanup check (source, destination)              # FR-004-1
  candidates = scanner.scan()                          # FR-002-1/2
  for file in candidates (oldest first):
      if stop requested or config changed: break
      if guards fail: break
      transfer(file)                                   # §4
      run cleanup check (source, destination)          # FR-004-1
  wait until next scan or command
```
- Stop/exit requests are checked **between chunks** of a copy. On stop, the current copy is aborted, the `.partial` is deleted, and the source is untouched (FR-002-7, FR-005-6).
- Any unexpected exception inside `transfer()` or cleanup is caught, logged with stack trace, counted as a failure for that file, and the loop continues (NFR-002-3/4). An exception escaping the whole cycle restarts the worker after 10 s.

---

## 4. File Transfer Pipeline

### 4.1 Scanner (FR-002-1/2, NFR-001-9)
- Enumerate with `FindFirstFileExW(FindExInfoBasic, FIND_FIRST_EX_LARGE_FETCH)` (Python: `os.scandir`, which uses the same API and returns size/mtime without opening files).
- Skip: entries with `FILE_ATTRIBUTE_REPARSE_POINT` (never follow links/junctions), `*.partial`, files not matching the extension filter, subdirectories if "include subdirectories" is off, files in the skipped-error set, files in the journal's pending-delete set.
- **Readiness (age):** `now - mtime ≥ min_age` (default 60 s).
- **Readiness (lock):** checked at open time in §4.2. A sharing violation → "not ready", silently retried next scan, **not** counted as a failure.
- Sort candidates by `(mtime, path)` ascending.
- Memory: the candidate list holds only (path, size, mtime). For very large backlogs it is capped (e.g., 10,000 oldest via a bounded max-heap) so memory stays constant (NFR-001-4).

### 4.2 Transfer Steps
```
transfer(src):
  1  S1 = stat(src)                      size, mtime, file ID (volume serial + index)
  2  hSrc = CreateFile(src, GENERIC_READ,
                       SHARE_READ|SHARE_WRITE|SHARE_DELETE,
                       FILE_FLAG_SEQUENTIAL_SCAN)
        sharing violation → "not ready", return
     set I/O priority hint Low on hSrc
  3  dst_final = map(src) into destination (keep relative folder structure)   FR-001-4
     dst_tmp   = dst_final + ".partial"
     create parent folders; hDst = CreateFile(dst_tmp, GENERIC_WRITE, CREATE_ALWAYS)
     set I/O priority hint Low on hDst; preallocate to S1.size (SetFileInformationByHandle EndOfFile)
  4  loop: read chunk (buffer size, default 1 MB) → xxh64.update(chunk) → throttle → write chunk
           check stop flag between chunks
  5  set destination creation/mtime = source (SetFileTime on hDst)            FR-002-5
     FlushFileBuffers(hDst); close hDst                                       NFR-002-5
  6  S2 = stat via hSrc (GetFileInformationByHandle); close hSrc
     check (d) part 1: S2 == S1 and bytes_copied == S1.size                   FR-003-5
  7  VERIFY dst_tmp:                                                          FR-003-2
       (a) size(dst_tmp) == S1.size
       (b) xxh64(dst_tmp, read with FILE_FLAG_NO_BUFFERING) == source hash
  8  journal.begin(src, S1, hash, dst_tmp, dst_final)                         §4.4
  9  resolve name conflict → final name                                       FR-002-6, §4.3
     MoveFileExW(dst_tmp, dst_final, MOVEFILE_WRITE_THROUGH)                  FR-002-4
     check (c): dst_final exists and size == S1.size
     journal.update(phase = RENAMED, dst_final)
 10  S3 = stat(src); check (d) part 2: S3 == S1                               FR-003-3(d)
 11  DeleteFileW(src)
       ok   → journal.clear(); log TRANSFERRED (duration, MB/s)               FR-006-5
       fail → journal.mark_pending_delete(src); log WARNING                   FR-003-6
```
**Failure handling (FR-003-4):** if any of steps 4–10 fails, the source is kept, the `.partial` (or the renamed final file, if step 10 fails) is deleted, the journal entry is cleared, and an error is logged with the failed check and expected vs. actual values, e.g.:
```
ERROR verify_failed check=checksum src="C:\vision\out\a.bmp" expected=0x9f3c... actual=0x11ab... action=kept_source retry=2/3
```

| Failure | Counts toward retry limit (FR-002-9)? | Effect |
|---|---|---|
| Sharing violation on open / too young | No | Not ready, next scan |
| Source changed (step 6 or 10) | No | Treated as still being written; retried next scan |
| Read/write I/O error, size mismatch, checksum mismatch, rename failure | Yes | After 3 failures → skipped-error set, shown in UI until cleared/restart |
| Destination unreachable, disk full (`ERROR_DISK_FULL`, `ERROR_PATH_NOT_FOUND` on root) | No | Worker → PAUSED, resume check every 10 s (FR-002-10) |

### 4.3 Name Conflicts (FR-002-6)
Resolved at rename time, so the check is atomic with the rename:
- **Rename (default):** `MoveFileExW` without `REPLACE_EXISTING`; on `ERROR_ALREADY_EXISTS` try `name_1.ext`, `name_2.ext`, … (up to 9999).
- **Skip:** on conflict, delete `.partial`, keep source, log warning, add to skipped set (source is **not** deleted).
- **Overwrite:** `MOVEFILE_REPLACE_EXISTING | MOVEFILE_WRITE_THROUGH`.

### 4.4 Journal and Crash Recovery (FR-002-7/8, FR-003-6, NFR-002-1)
File: `%APPDATA%\FileManager\state.json`, written atomically (write `state.json.tmp` → flush → `MoveFileExW(REPLACE_EXISTING | WRITE_THROUGH)`). Two small writes per transferred file.

```json
{
  "version": 1,
  "in_flight": {
    "src": "C:\\vision\\out\\2026\\a.bmp",
    "src_size": 5242880, "src_mtime": 133771234567890000, "src_file_id": "…",
    "xxh64": "9f3c0a1b22d4e5f6",
    "dst_tmp": "D:\\archive\\2026\\a.bmp.partial",
    "dst_final": "D:\\archive\\2026\\a.bmp",
    "phase": "VERIFIED"
  },
  "pending_delete": [
    { "src": "...", "src_size": 0, "src_mtime": 0, "dst_final": "...", "xxh64": "..." }
  ]
}
```

**Startup recovery** (before the first scan):
| Crash point | On-disk state | Recovery |
|---|---|---|
| Before step 8 | source + maybe `.partial` | Delete all `*.partial` in destination (FR-002-8). Source retried normally. |
| Between 8 and 9 (`VERIFIED`) | source + `.partial` | Delete `.partial`, clear journal, retry source. |
| After rename (`RENAMED`), before delete | source + verified final | Re-check final size + xxh64 and source unchanged (S1). All OK → delete source. Otherwise keep both and log a warning (no duplicate copy is made). |
| `pending_delete` entries | source + verified final | Retried each cycle: check source still matches the recorded size/mtime, then delete. |

Power-loss safety: data is flushed before rename; the rename uses write-through so the NTFS metadata change is durable before the source is deleted.

### 4.5 Throttle (NFR-001-7)
Token bucket on bytes, refilled at `limit_MBps`; the worker sleeps before writing a chunk when the bucket is empty. Unlimited = bypass. Throttle applies to copy and verify reads.

### 4.6 Buffers and Memory (NFR-001-3/4)
- One reusable copy buffer (default 1 MB, range 64 KB–16 MB) and one **sector-aligned** verify buffer of the same size (required by `FILE_FLAG_NO_BUFFERING`; allocate page-aligned memory: Python `mmap.mmap(-1, n)`, Rust `std::alloc` with 4096 alignment).
- No per-chunk allocations (Python: `readinto` into a `memoryview`).
- Expected working set: Rust ≈ 10–20 MB; Python ≈ 40–70 MB (interpreter + Tk). Both below the 100 MB target **[TBD]**.

---

## 5. Storage Cleanup (FR-004)

### 5.1 Per-Drive State Machine
One instance for the source drive and one for the destination drive, each with its own thresholds and enable flag.
```
         free < low                    free ≥ high
  IDLE ─────────────► CLEANING ─────────────────────► IDLE
                         │
                         │ no eligible files left and free < high
                         ▼
                     EXHAUSTED (warning shown, FR-004-9)
                         │ free ≥ high, or new eligible files appear (next scan)
                         ▼
                        IDLE
```
`free` = `GetDiskFreeSpaceExW(root).FreeBytesAvailable / TotalBytes`. Checked every cycle and after each transfer (cheap call).

### 5.2 Choosing Files (FR-004-4, NFR-001-9)
- Each cleaner keeps an **oldest-files cache**: a bounded max-heap (N = 5,000) of `(mtime, path, size)` built from one full enumeration of the directory tree. Deletions consume it in oldest-first order. Only when it is empty is the tree enumerated again.
- Entries that no longer exist are skipped (`ERROR_FILE_NOT_FOUND` is not an error).
- Destination: newly transferred files are always newer than cached entries, so the cache stays valid.

### 5.3 Deletion Rules
| Rule | Source cleaner | Destination cleaner |
|---|---|---|
| Only paths under the configured root (prefix check on normalized `\\?\` path) | ✓ | ✓ |
| Never follow / delete reparse points; never delete the root | ✓ | ✓ |
| Skip `*.partial` | ✓ | ✓ |
| Skip files not ready (`age < min_age`) | ✓ (FR-004-6) | — |
| Skip file currently being transferred | Guaranteed by D1 (cleanup never runs during a copy) | Same |
| Order | First: `pending_delete` sources (already have a verified copy — no data loss), then oldest | Oldest |
| Logging | Each deletion = **WARNING** `untransferred_deleted`; counter shown in UI (FR-004-5) | INFO |
| Delete method | `DeleteFileW` (permanent, no Recycle Bin — FR-004-8) | Same |
| Locked / access denied | Skip, log, continue (FR-004-10) | Same |

After a cleanup pass, empty folders are removed bottom-up, never the root (FR-004-11). Empty **source** folders after transfer are kept by default (FR-002-11 **[TBD]**); the same routine is reused if enabled.

---

## 6. Resource Control (NFR-001)

| Mechanism | Implementation | Requirement |
|---|---|---|
| Process priority | `SetPriorityClass(BELOW_NORMAL_PRIORITY_CLASS)` or `IDLE_PRIORITY_CLASS` (config) | NFR-001-1 |
| I/O priority | `SetFileInformationByHandle(FileIoPriorityHintInfo, IoPriorityHintLow)` on every handle the worker opens. Option `background_mode`: `SetThreadPriority(THREAD_MODE_BACKGROUND_BEGIN)` (very low I/O + memory priority) — evaluated in AC-08; may cause backlog. | NFR-001-2 |
| Cache pollution | Verify reads use `FILE_FLAG_NO_BUFFERING`; source uses `FILE_FLAG_SEQUENTIAL_SCAN`. | NFR-001 |
| Idle CPU | Worker blocks on queue with timeout; UI timer 1 Hz; no polling loops. | NFR-001-5, FR-005-7 |
| Time window / CPU guard | Checked before each file; system CPU from `GetSystemTimes` delta. Pause → re-check every 10 s. | NFR-001-8 |
| Throttle | §4.5 | NFR-001-7 |

**Expected load at the default mock rate (10 MB/s in):** C: read 10 MB/s (often cache hits), D: write 10 MB/s + verify read 10 MB/s. Hashing xxHash64 at > 5 GB/s → negligible CPU.

---

## 7. Configuration (FR-001)

Location: `%APPDATA%\FileManager\config.json` (same schema for Python and Rust). Saved atomically. Unknown keys ignored, missing keys → defaults.

```json
{
  "version": 1,
  "source_dir": "C:\\vision\\out",
  "dest_dir": "D:\\archive",
  "include_subdirs": true,
  "extensions": [],
  "scan_interval_s": 60,
  "min_file_age_s": 60,
  "name_conflict": "rename",
  "max_retries": 3,
  "buffer_size_kb": 1024,
  "speed_limit_mbps": 0,
  "process_priority": "below_normal",
  "background_io_mode": false,
  "active_window": null,
  "cpu_pause_percent": null,
  "source_cleanup":  { "enabled": true, "low_pct": 10, "high_pct": 15 },
  "dest_cleanup":    { "enabled": true, "low_pct": 10, "high_pct": 15 },
  "autostart_windows": false,
  "autostart_transfer": false,
  "log_dir": null,
  "log_retention_days": 30,
  "log_max_size_mb": 10
}
```
- `extensions: []` = all files. `speed_limit_mbps: 0` = unlimited. `active_window`: `{"start": "22:00", "end": "06:00"}`.
- **Validation (FR-001-3):** directories exist; source readable; destination writable and deletable (create + delete a probe file `.fm_probe`); not equal; neither contains the other (compare normalized absolute paths, case-insensitive); `high_pct > low_pct`; values within ranges in §4 of the requirements; log dir not inside source/destination (FR-006-3).
- **Hot reload (FR-001-7):** UI validates and saves, then sends `ApplyConfig(cfg)`; the worker applies it between files. If the source/destination changes, cleanup caches are dropped.
- Verification method is not configurable (always size + xxHash64, seed 0).

---

## 8. User Interface (FR-005)

### 8.1 Main Window
```
+---------------------------------------------------------------+
| File Manager                                    [Running ●]   |
|---------------------------------------------------------------|
| Source:      [C:\vision\out             ] [Browse]  [x] Subdirs|
| Destination: [D:\archive                ] [Browse]            |
| Filter:      [*.bmp; *.png              ]                     |
| Scan every [ 60] s   Min age [ 60] s   Conflict [Rename  v]   |
| Speed limit [   0] MB/s (0 = unlimited)  Priority [BelowNorm v]|
| Source cleanup  [x]  low [10]% high [15]%                     |
| Dest cleanup    [x]  low [10]% high [15]%                     |
|                                  [Save]  [Start] [Stop]       |
|---------------------------------------------------------------|
| Current: 2026\img_000123.bmp  (5.0 MB, 63%)                   |
| Today: 12,345 transferred | 0 failed | 0 untransferred deleted|
| C: 412.3 GB free (43.1%)    D: 98.7 GB free (10.6%) cleaning  |
| Last error: —                         [Clear errors] [Logs]   |
+---------------------------------------------------------------+
```
### 8.2 Tray
Icon states: running (green), paused (yellow), error (red), stopped (grey). Menu: Open, Start/Stop, Exit. Closing the window hides it; Exit = stop worker safely (abort copy, delete `.partial`) then quit (FR-005-6).

### 8.3 Status Snapshot
The worker updates one struct under a lock; the UI copies it once per second.
```
state, pause_reason, current_file, current_progress,
transferred_today, failed_today, skipped_errors[], untransferred_deleted_today,
src_free_bytes/pct, dst_free_bytes/pct, src_cleanup_state, dst_cleanup_state,
last_error, last_scan_time, backlog_count
```
### 8.4 Single Instance and Autostart
- Named mutex `Local\FileManager.SingleInstance`. If it exists, signal named event `Local\FileManager.Show` and exit; the first instance shows its window when signaled (FR-005-5).
- Autostart: `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` value (no admin needed, NFR-003-3).

---

## 9. Logging (FR-006)

- Location: `%APPDATA%\FileManager\logs\filemanager_YYYYMMDD[_n].log`. Rotate at midnight **or** at 10 MB; delete files older than retention (default 30 days), checked at startup and at each rotation.
- Same line format in Python and Rust, so one analysis script works for both:
```
2026-11-23T14:02:11.482+09:00 INFO  transferred src="C:\vision\out\a.bmp" dst="D:\archive\a.bmp" size=5242880 ms=61 mbps=82.0 xxh64=9f3c0a1b22d4e5f6
2026-11-23T14:02:12.010+09:00 WARN  untransferred_deleted src="C:\vision\out\old.bmp" size=5242880 mtime=2026-11-20T09:00:00
2026-11-23T14:02:13.300+09:00 ERROR verify_failed check=size src="..." expected=5242880 actual=5240000 action=kept_source retry=1/3
```
- Events: start/stop, config changes (diff), transferred, deleted (transfer / cleanup), warnings, errors, pause/resume, cleanup start/stop per drive.
- Logging is buffered and flushed at most once per second, plus immediately on WARN/ERROR.

---

## 10. Implementations

Both implementations follow this document. They must produce identical config files, journal format, log format, and checksums.

| Concern | Python | Rust |
|---|---|---|
| Version | Python 3.12 (64-bit) | Rust ≥ 1.85 (2021 edition) |
| Win32 access | `ctypes` wrappers in `platform/win32.py` | std `OpenOptionsExt` (share modes, flags) + a few direct `kernel32` declarations in `platform/windows.rs` (no extra crate) |
| Checksum | `xxhash` (`xxh64`, seed 0) | `xxhash-rust` (feature `xxh64`, seed 0) |
| Config / journal | `json` + dataclasses | `serde` + `serde_json` |
| UI | `tkinter` window + `pystray` tray | `native-windows-gui` (window + tray, native Win32, small) |
| Logging | `logging` with custom daily+size rotating handler | own `Logger` (daily+size rotation) + `chrono` for local time |
| Worker ↔ UI | `queue.Queue` + `threading.Lock` | `std::sync::mpsc` + `Mutex` |
| Packaging | PyInstaller **one-folder** (one-file extracts to temp on every start and triggers antivirus) | Single `.exe`, `lto = true`, `strip = true` |
| Expected size | ~25–40 MB | ~2–5 MB (Linux test build: ~1 MB without GUI) |

### 10.1 Directory Layout
```
file-manager/
  requirement.md
  design.md
  python/
    filemanager/
      checksum.py    xxHash64 seed 0
      platform/      base.py (FileSystem interface) win32.py posix.py (dev/tests) system.py
      core/          config.py scanner.py transfer.py journal.py cleanup.py
                     throttle.py worker.py status.py logsetup.py
      app/           main.py main_window.py tray.py
    tools/           (Python, shared by both implementations)
                     mockgen.py  monitor.py  verifier.py  compare_runs.py
    tests/
    pyproject.toml  build_exe.ps1  launcher.py
  rust/
    Cargo.toml       (workspace)  build.ps1
    fm-core/src/     checksum.rs  platform/ (mod.rs trait, windows.rs, unix.rs = dev/tests)  system.rs
                     config.rs scanner.rs transfer.rs journal.rs cleanup.rs
                     throttle.rs worker.rs status.rs logging.rs
    fm-core/tests/   transfer.rs core_modules.rs worker.rs (fault-injecting FileSystem in common/)
    fm-app/src/      main.rs (CLI / headless)  ui.rs (native-windows-gui window + tray)
  test-vectors/
    xxh64.json       known inputs → expected xxh64 (seed 0)
```

### 10.2 Cross-Implementation Conformance
- `test-vectors/xxh64.json` (empty input, 1 byte, 1 MB pattern, 5 MB pattern) is checked by unit tests in both languages and by the tools.
- Same `config.json` must load in both. Same log line grammar (checked by a parser test in `tools/`).

---

## 11. Test Tools

### 11.1 Mock Generator `mockgen` (FR-007)
```
python tools/mockgen.py --dir C:\vision\out --size 5MB --rate 2 --duration 1h
       [--size-min 1MB --size-max 20MB] [--ext .bmp] [--chunk 256KB --chunk-delay-ms 20]
       [--subdirs hourly] [--fsync] [--seed 42]
       --manifest manifest.csv --timing timing.csv
```
- Files are produced on a fixed schedule (`t0 + i / rate`), so slow writes do not shift the schedule; late starts are recorded.
- Each file is written in chunks with optional delay between chunks (FR-007-3), so FR-002-2 is exercised.
- Content: fast pseudo-random bytes from `--seed` (reproducible). xxh64 (seed 0) computed while writing.
- `manifest.csv` (FR-007-5): `relative_path,size,xxh64`.
- `timing.csv` (FR-007-4): `index,path,size,scheduled_ts,start_ts,write_ms,late_ms`. Summary printed at the end: average, P50, P95, P99, max write time.

### 11.2 Monitor `monitor` (NFR-001-11)
Samples every 1 s to CSV using `psutil`: File Manager process CPU %, working set, private bytes, handle count, process read/write bytes; system CPU %; per-disk (C:, D:) read/write bytes/s and busy time. Runs for the same duration as mockgen.

### 11.3 Verifier `verifier` (AC-08b)
Reads `manifest.csv`, the File Manager log (`untransferred_deleted` and destination-cleanup deletions), and the destination tree. Reports: OK, missing (not explained by cleanup), corrupted (xxh64 mismatch), leftover `.partial`, and files still in source.

### 11.4 Run Comparison `compare_runs` (NFR-001-11, AC-08)
Compares a baseline run (mockgen + monitor, File Manager not running) with a test run:
```
                    baseline   with FM    change   limit
avg write (ms)        48.2       51.0     +5.8%    <10% PASS (target <5%: MISS)
P95 write (ms)        61.0       70.3    +15.2%    (recorded)
FM CPU avg (%)          —         1.9               <5% [TBD]
FM working set (MB)     —        18.4              ≤100 MB [TBD]
D: write (MB/s)       0.0        10.1
backlog end (files)     —           3               not growing → PASS
```

---

## 12. Test Strategy

### 12.1 Unit Tests (NFR-005-2)
Core runs against a `FileSystem` interface. A fault-injecting implementation can: fail read/write at byte offset N, return `ERROR_DISK_FULL`, corrupt one byte in the destination, change the source mid-copy, make open fail with sharing violation, make delete fail with access denied.
| Test | Expected |
|---|---|
| Normal copy | Final file equal, mtime preserved, source deleted, journal empty |
| Corrupt destination (each of size / checksum) | Source kept, dest deleted, error logged with check name, retry count +1 (AC-04, AC-04b) |
| Source changed during copy / before delete | Source kept, not counted as failure |
| Rename fails / final missing (check c) | Source kept, error logged |
| Delete source fails | Final kept, `pending_delete` recorded, not re-copied (FR-003-6) |
| 3 consecutive failures | File in skipped set |
| Name conflict rename / skip / overwrite | As §4.3 |
| Cleanup hysteresis, exhausted, locked file, reparse point, outside root | As §5 |
| Config validation cases | As §7 |
| xxh64 test vectors | Match `test-vectors/xxh64.json` |

### 12.2 Integration Tests on Windows (C: → D:)
| Test | Method | AC |
|---|---|---|
| Still-being-written files | mockgen with long chunk delays | AC-02 |
| Kill during copy | Script kills File Manager at random times (100 iterations), restarts, then runs verifier | AC-03 |
| Power loss | Manual: cut power on a test PC during transfer, then verifier | AC-03 |
| Destination full / missing | Fill D: with a dummy file; rename the destination folder | AC-06 |
| Destination cleanup | Small test volume (VHD, e.g., 2 GB) as destination | AC-05 |
| Source cleanup | Small VHD as source + mockgen faster than throttled transfer | AC-05b |
| 10 GB file | mockgen `--size 10GB --rate 0.01`, monitor working set | AC-07 |
| Impact | Baseline vs. with-FM run, 1 h each, default load; then stress loads (e.g., 20 MB × 5/s) | AC-08 |
| End-to-end | verifier after each run | AC-08b |
| Long run | 24 h (AC-09) and 30 days (AC-10) with monitor; check working set and handle count drift | AC-09, AC-10 |
| Clean PCs | Run packaged builds on clean Windows 10 / 11 VMs as standard user | AC-11 |

---

## 13. Requirements Traceability

| Requirement | Design section |
|---|---|
| FR-001 Configuration | §7, §8.1 |
| FR-002 File Transfer | §3, §4.1–4.5 |
| FR-003 Integrity & Deletion | §4.2, §4.4 |
| FR-004 Cleanup | §5 |
| FR-005 UI | §8 |
| FR-006 Logging | §9 |
| FR-007 Mock Generator | §11.1 |
| NFR-001 Resource Efficiency | §2.3, §4.5, §4.6, §6, §11.2, §11.4 |
| NFR-002 Reliability | §3.2, §4.2, §4.4, §12 |
| NFR-003 Compatibility | §2.2 (long paths), §8.4, §10 |
| NFR-004 Usability | §8, §9 (plain-language messages) |
| NFR-005 Maintainability | §2.2, §12.1 |

---

## 14. Open Design Points
1. Whether `background_io_mode` (very low I/O priority) or the default Low hint gives the better trade-off between impact and backlog — decided by AC-08 measurements.
2. Journal location: `%APPDATA%` is on C: (same drive as the vision app). If the extra small writes show up in AC-08, move the journal to the destination drive (outside the destination directory).
3. Which implementation (Python or Rust) ships after the mock test — decided from AC-08/AC-09 results and executable size.
4. Values still **[TBD]** in the requirements (memory/CPU limits, default speed limit, exe size, empty source folders) are used here as provisional targets.
