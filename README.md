<p align="left">
    <a href="https://backoffice.tedneustaedter.com">
        <img src="images/backoffice-logo.png" alt="CAE Logo" width="400">
    </a>
</p>

# BackOffice

### By Sooke Software

**Capture. Search. Manage. Protect.**

BackOffice is a native, cross-platform back-office document management suite designed for small businesses, professional services, property management companies and home offices.

Built in Rust using native operating system SDKs, BackOffice brings high-performance document search, background indexing, OCR, document scanning, PDF editing, and automated backup and recovery together in a single, resource-efficient desktop application.

**Local-first. Privacy-focused. Cloud-independent.**

---

## Core Features

BackOffice is currently under active development. The following represents the intended product capabilities.

### 🔍 Document Search & Indexing

- High-performance background document indexing.
- SQLite FTS5 full-text search.
- Real-time filesystem change detection.
- Configurable document folders and network locations.
- Document content and metadata extraction.
- Microsoft Office and LibreOffice document support.
- OCR indexing of images and scanned documents.
- Advanced search filters and Boolean queries.
- Document previews and highlighted search results.
- Duplicate document detection.
- Configurable CPU, memory and disk utilization.
- Incremental indexing of new and modified documents.
- Search previously indexed documents on disconnected network drives.

### 📠 Document Scanning

- Native USB and network scanner integration.
- WIA and TWAIN support on Windows.
- ImageCaptureCore support on macOS.
- SANE support on Linux.
- Cross-platform eSCL/AirScan support.
- Flatbed and automatic document feeder scanning.
- Single-sided and duplex scanning.
- Colour, grayscale and black-and-white scanning.
- Configurable resolution and reusable scanning profiles.
- Automatic blank page detection and removal.
- Image rotation, deskewing and enhancement.
- Single-page and multipage document creation.
- JPEG, PNG, TIFF, PDF and other popular output formats.
- Searchable PDF generation using OCR.

### 📄 PDF Document Studio

- Native PDF viewing and editing.
- PDF merging and splitting.
- Single-image and multiple-image PDF conversion.
- Drag-and-drop page rearrangement.
- Page rotation, cropping, insertion and deletion.
- Individual page extraction and duplication.
- Text highlighting, underlining and annotations.
- Comments, sticky notes and freehand drawing.
- Text boxes, shapes, stamps and watermarks.
- PDF form filling.
- Password protection.
- Permanent document redaction.
- OCR processing of existing PDFs.
- Document compression and optimization.
- Undo and redo.
- Non-destructive editing and Save As functionality.

### 💾 Document Backup & Recovery

- Automated and on-demand document backups.
- Full, incremental and differential backup strategies.
- Local, external drive, NAS and network storage destinations.
- SMB and mounted NFS network storage support.
- Multiple independent backup jobs.
- Configurable backup schedules and retention policies.
- Document version history.
- File deduplication and compression.
- Optional backup encryption.
- File integrity verification.
- Automatic retry and interrupted backup recovery.
- Individual file, folder and complete backup restoration.
- Restoration to original or alternate locations.
- Detailed backup reports and execution history.
- Native operating system sleep prevention during backup operations.

### 🔤 Optical Character Recognition (OCR)

- Fully local OCR processing.
- Native operating system OCR integration where available.
- Tesseract OCR support.
- Multiple language support.
- Automatic document orientation detection.
- Image preprocessing and noise reduction.
- Searchable PDF generation.
- Automatic integration with document indexing.

---

## Supported Platforms

| Platform | Architecture | Native Integration |
|---|---|---|
| Windows | x86-64, ARM64 | Windows SDK, Win32, COM |
| macOS | x86-64, ARM64 | AppKit, Apple SDKs |
| Linux | x86-64, ARM64 | GTK4, systemd, D-Bus |

Platform and architecture availability will depend on individual releases.

## Supported Document Formats

| Category | Formats |
|---|---|
| Microsoft Word | DOC, DOCX, DOCM, RTF |
| Microsoft Excel | XLS, XLSX, XLSM, XLSB |
| Microsoft PowerPoint | PPT, PPTX, PPTM |
| LibreOffice | ODT, ODS, ODP |
| PDF | Native, scanned and searchable PDF |
| Images | JPEG, PNG, TIFF, BMP, WebP, HEIC |
| Text | TXT, CSV, Markdown, LOG |
| Structured Documents | XML, JSON, YAML, HTML |
| Email | EML, MSG |
| Electronic Books | EPUB |

Format support will be introduced progressively throughout development.

---

## Technology

BackOffice is designed around a modular, Rust-first architecture with native operating system integration.

- **Rust** — high-performance, memory-safe application core.
- **Native OS SDKs** — platform-specific functionality and desktop integration.
- **SQLite** — embedded database for document metadata, configuration and backup catalogs.
- **SQLite FTS5** — high-performance full-text document indexing and search.
- **Native filesystem monitoring** — efficient background change detection.
- **Native scanner interfaces** — direct integration with supported scanning hardware.
- **Local OCR engines** — private, offline text recognition.
- **Background services** — independent indexing, scheduling and backup operations.
- **BLAKE3** — file hashing and backup integrity verification.
- **Zstandard** — efficient backup compression.

## Design Principles

- Native desktop applications.
- No Electron.
- No embedded browser-based user interface.
- No mandatory cloud services.
- No mandatory AI dependencies.
- Fully functional offline.
- Minimal background resource consumption.
- High-performance document processing.
- Privacy and security by design.
- Existing documents remain in their original filesystem locations.
- No proprietary document repository required.
- Background services operate independently of the desktop interface.
- Cross-platform consistency with native operating system capabilities.

## Privacy & Security

Your documents belong to you.

BackOffice is designed to process, index, scan and manage documents locally without requiring confidential information to be uploaded to external services.

Documents remain within your existing filesystem and storage infrastructure. Search indexes, extracted document contents, OCR results and backup information are managed locally.

---

## Downloads & Installation

Official BackOffice installers and release packages will be distributed through GitHub Releases.

**[View GitHub Releases](../../releases)**

Release packages will include platform-specific installation instructions, release notes, system requirements and known issues.

## Development Status

**Active Development**

BackOffice is under active development. Features, platform compatibility and supported document formats may vary between releases.

Additional capabilities planned for future releases include:

- Automated document classification.
- Document tagging and categorization.
- Watched document inboxes.
- Barcode and QR code recognition.
- Automated document naming.
- Document processing workflows.
- Advanced backup deduplication.
- PDF/A archival support.
- Optional local AI integration.
- Semantic document search.
- Model Context Protocol (MCP) integration.
- Centralized multi-workstation management.

## About This Repository

This is the official public distribution repository for BackOffice.

This repository is intended for:

- Official software releases.
- Installation packages.
- Release notes.
- Product documentation.
- Bug reports.
- Feature requests.
- Community feedback.

The BackOffice source code and internal development repositories are privately maintained in Bitbucket by Sooke Software.

This is a **releases-only repository**, not an open-source code repository.

## Bug Reports & Feature Requests

Users are encouraged to report issues, suggest improvements and request new features through GitHub Issues, when enabled.

When reporting an issue, please include:

- BackOffice version.
- Operating system and version.
- System architecture.
- Steps to reproduce the issue.
- Expected and actual behaviour.
- Relevant error messages or diagnostic logs.

Please remove confidential document contents and personal information from submitted diagnostic information.

## Licensing

BackOffice is proprietary software developed by Sooke Software.

Public availability of release packages does not constitute an open-source license. Use and distribution are subject to the licensing terms accompanying each release.

## About Sooke Software

Sooke Software develops native, high-performance software with an emphasis on reliability, privacy, security and practical engineering.

Developed in Sooke, British Columbia, Canada.

- **Developer Website:** https://tedneustaedter.com
- **GitHub:** https://github.com/boxcar-teddy

---

**BackOffice — Capture. Search. Manage. Protect.**

Copyright © 2026 Sooke Software. All rights reserved.
