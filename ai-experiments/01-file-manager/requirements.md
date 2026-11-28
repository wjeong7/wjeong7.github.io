# File Manager - Requirements

## 1. Goal
Develop the Windows desktop application to automate file transfer and deletion based on user-defined setting while minimizing system resource consumption. 


## 2. Functional Requirement

### FR-001: Directory Selection
- Allow user to select source and destination directories through a GUI.

### FR-002: File Transfer
- Copy files from the source directory to the destination directory.
- Preserved the original files in case of unexpected interruptions or transfer failures.

### FR-003: File Integrity & Deletion
- Verify the integrity of copied files against the originals.
- Delete the original files only after successful integrity verification.
- Keep original files if verification fails.

### FR-004: Storage Management
- Monitor available storage space on the destination drive.
- Start file deletion when available disk space falls below a user-defined threshold.
- Delete files from oldest to newest within the designated destination directory.
- Stop file deletion once available disk space reaches the specified threshold.


## 3. Non-Functional Requirement

### NFR-001: Resource Efficiency (Highest Priority)
- Minimize the CPU, RAM, and disk I/O usage.
- Process files using limited-size memory buffer instead of loading entire files on memory.
- Minimize the performance impact on the primary (vision) application.
- Run in the background without interfering with the primary application's operation.

### NFR-002: Reliability 
- Minimize the risk of data loss during file transfer failure.

### NFR-003: Compatibility
- Run as standalone desktop application without requiring a development environment.
- Supports Windows 10 and 11


## 4. Acceptance Criteria
- The application successfully meets all functional requirements while minimizing system resource usage and performance impact on the primary application.