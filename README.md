<p align="center">
  <img src="assets/images/zpro-banner.png" width="100%" alt="Z-PRO Archiver — Powered by Z-PRO ENGINE 1.0">
</p>

<h1 align="center">Z-PRO Archiver</h1>

<p align="center">
  <strong>Intelligent File Archiving System</strong><br>
  Powered by <strong>Z-PRO ENGINE 1.0</strong>
</p>

Welcome to the official repository of **Z-PRO Archiver**, an intelligent file archiving system designed to provide efficient compression, reliable data management, archive integrity, and recovery capabilities.

Z-PRO is built around a dedicated archiving engine and its own archive format. The project focuses on performance, reliability, extensibility, and a professional user experience across supported operating systems.

Our goal is to provide a powerful archiving solution with modern technologies while maintaining control over the core architecture and future development.

---

## About Z-PRO

Z-PRO Archiver is the desktop application of the Z-PRO project.

It uses **Z-PRO ENGINE**, the dedicated processing engine responsible for archive creation, compression, extraction, integrity verification, and recovery operations.

The project introduces two dedicated file extensions:

- **`.zpro`** — Z-PRO archive format.
- **`.zrec`** — Z-PRO recovery file format.

These formats are designed to work together to provide archive management and data recovery functionality.

---

## User Interface Preview

<p align="center">
  <img src="assets/images/zpro-main-window.png" width="94%" alt="Z-PRO Archiver Windows desktop interface">
</p>

<p align="center">
  <em>Windows desktop interface preview. The screenshot shows the earlier GUI appearance; the Dark Neon visual refresh is being developed separately.</em>
</p>

---

## Core Technology

### Z-PRO ENGINE 1.0

Z-PRO ENGINE is the core technology behind the archiving system.

Its architecture is designed to support high-performance file processing, modular development, and reliable archive operations.

The engine incorporates technologies and capabilities including:

- Adaptive compression.
- Zstandard compression.
- XZ / LZMA2 compression.
- Store mode for files that do not require compression.
- Parallel archive processing.
- Parallel extraction.
- Chunk-based data processing.
- SHA-256-based data deduplication.
- Multi-volume archive support.
- Archive integrity verification.
- CRC32C integrity checking.
- Memory usage management.
- Extraction output size limits.
- Secure archive path handling.
- Operation cancellation.
- Performance benchmarking.
- Recovery support through `.zrec` files.

The current parity-based recovery implementation supports recovery of one damaged block per four-block recovery stripe.

## Supported Operating Systems

Z-PRO is developed with cross-platform support in mind.

**Windows**
- Windows desktop application development.
- Native Windows interface.
- Windows command-line engine.
- Portable application distribution.

**Linux**
- Linux engine support.
- Linux command-line operations.
- Cross-platform build and testing.

Desktop interface availability will be specified separately for each official release.

## Desktop Application

Z-PRO Archiver is being developed with a professional file-management interface.

The application is designed to provide:

- File and folder browsing.
- Archive creation and extraction.
- Archive content inspection.
- Integrity testing.
- Recovery file management.
- Windows File Explorer integration.
- Context-menu operations.
- Language selection and localization.

## Development and Versioning

Z-PRO follows a structured development and release process.

| Component | Version |
|---|---|
| Z-PRO ENGINE | 1.0 |
| Z-PRO Archiver | 0.8.4 |
| Archive extension | `.zpro` |
| Recovery extension | `.zrec` |

The engine and desktop application use independent version numbers because they represent separate components of the project.

## Official Releases

This repository is the official public distribution channel for Z-PRO Archiver.

Official release packages, installation files, portable builds, documentation, and release notes will be published through GitHub Releases.

**Download official releases:**

https://github.com/kasraaking131-lgtm/Z-PRO-Archiver/releases

Only packages published through the official repository should be considered official Z-PRO releases.

## Development Philosophy

Z-PRO is developed with several important principles:

1. **Performance:** Efficient processing and resource management.
2. **Reliability:** Data integrity and controlled extraction.
3. **Recovery:** Additional mechanisms for recovering damaged archive data.
4. **Security:** Careful handling of archive contents and file paths.
5. **Extensibility:** An architecture designed for future improvements.
6. **Cross-platform development:** Supporting Windows and Linux.
7. **Transparency:** Clearly documenting implemented features and limitations.

Features under development are not considered available until they have been implemented and verified.

## Project Information

**Project:** Z-PRO Archiver  
**Engine:** Z-PRO ENGINE 1.0  
**Developer:** kasraAking131  
**Platforms:** Windows and Linux  
**Distribution:** Official GitHub Releases  
**Product Availability:** Free

The original source code and internal development repository are maintained separately from this public release repository.

---

## Copyright

**Copyright © 2026 kasraAking131. All rights reserved.**

Z-PRO, Z-PRO Archiver, Z-PRO ENGINE, and the associated project assets and identifiers belong to their respective project owner.

This repository is maintained as the official distribution channel for Z-PRO Archiver.

No open-source license is granted through this repository. Any permissions regarding redistribution, modification, or commercial use must be established through the applicable official terms.

---

<p align="center">
  <strong>Z-PRO Archiver</strong><br>
  <em>Intelligent Archiving. Reliable Data. Dedicated Technology.</em><br><br>
  Powered by <strong>Z-PRO ENGINE 1.0</strong>
</p>
