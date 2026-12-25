<div align="center">
  <img src="./assets/app-icon.png" alt="Reclaim App Icon" width="112" height="112" />
  <h1>Reclaim</h1>
  <p><strong>Native macOS storage inspector, app uninstaller, PDF Studio, print layout, and media toolkit.</strong></p>

  <p>
    <a href="https://reclaimmac.pages.dev"><strong>Website</strong></a> ·
    <a href="https://github.com/exitliquid1ty/reclaim/releases/latest"><strong>Download</strong></a> ·
    <a href="https://polar.sh/reclaim/portal"><strong>Manage License</strong></a> ·
    <a href="https://github.com/exitliquid1ty/reclaim/issues"><strong>Report a Bug</strong></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/macOS-15%2B-111414?style=flat-square&labelColor=0b0d0d" alt="macOS 15+" />
    <img src="https://img.shields.io/badge/Apple_Silicon-Native-111414?style=flat-square&labelColor=0b0d0d" alt="Apple Silicon Native" />
    <img src="https://img.shields.io/badge/Swift_6-SwiftUI-111414?style=flat-square&labelColor=0b0d0d" alt="Swift 6 & SwiftUI" />
    <img src="https://img.shields.io/badge/Version-1.0.0-3BD175?style=flat-square&labelColor=0b0d0d" alt="Version 1.0.0" />
  </p>
</div>

<br />

<img src="./assets/hero_mac.jpg" alt="Reclaim for macOS — Storage & Disk Map" width="100%" />

> **Note:** This public repository hosts **official releases, update feeds (`appcast.xml`), documentation, and issue tracking only**. Reclaim is commercial software — source code is maintained privately.

---

## Three focused suites in one native Mac app

| Mac Care | PDF Studio | Media & Print |
| :--- | :--- | :--- |
| <img src="./assets/hero_mac.jpg" alt="Mac Care" width="260" /> | <img src="./assets/hero_pdf.jpg" alt="PDF Studio" width="260" /> | <img src="./assets/hero_media.jpg" alt="Media & Print" width="260" /> |
| Safe POSIX disk scanning (`FTS_PHYSICAL \| FTS_XDEV`), interactive squarified treemap, 4-tier safety classification, Xcode & simulator cleanup, and full app uninstaller with linked leftovers. | Powered by **PDFium** for exact inline text editing (including nested Form XObjects), 8-handle image resizing, page cropping, N-up imposition, drag-to-reorder pages, and pen-style signature studio. | Finder Quick Actions launch directly into dedicated single windows: frame-accurate video trim, image crop/rotate, target-KB convert, batch resize with live estimates, and Print Layout Studio. |

---

## Quick Actions right inside Finder

Right-click any file, folder, image, video, or PDF in Finder:

- **Delete with Reclaim** — move to Trash (default) or review linked files before removing
- **Open & Preview with Reclaim** — crisp viewer for images, GIFs, video, audio, and PDFs
- **Trim Video with Reclaim** — play/pause scrubber with timer, crop, and rotate
- **Crop & Rotate with Reclaim** — lossless image framing with aspect presets
- **Print with Reclaim** — Full, 2/4/6/9-up, contact, and wallet layouts clamped to sheet bounds

---

## Pricing

Every new Mac starts with a **7-day full-feature trial** (no credit card required).

| Plan | Price (USD) | Regional Rounding | Includes |
| :--- | :--- | :--- | :--- |
| **Monthly** | **$3.99 / mo** | ₹299 · €3.99 · £2.99 | All tools, updates, 1 Mac per key |
| **Yearly** *(Save 37%)* | **$29.99 / yr** | ₹2,299 · €29.99 · £24.99 | All tools, priority updates, 1 Mac per key |

- Checkout & tax handling via [Polar.sh](https://reclaimmac.pages.dev/#pricing)
- Move Macs anytime via **Settings → License → Deactivate This Mac**
- Manage billing & invoices in the [Customer Portal](https://polar.sh/reclaim/portal)

---

## Automatic Updates

Reclaim ships with **Sparkle 2** EdDSA-signed auto-updates. When a new version is published to [Releases](https://github.com/exitliquid1ty/reclaim/releases), the app verifies the cryptographic signature, updates in place, and keeps all your macOS permissions intact.

Feed URL: `https://github.com/exitliquid1ty/reclaim/releases/latest/download/appcast.xml`

---

## Privacy & Safety

- **100% local processing:** Files, folders, PDFs, images, and videos never leave your Mac.
- **Trash-first safety:** Every cleanup action defaults to Move to Trash, and system roots (`/`, `/System`, `/Applications`, `~`, `~/Library`, etc.) are hard-blocked.
- **Minimal license check:** Only a one-way SHA-256 hash of `IOPlatformUUID`, app version, and region code are sent for trial/license verification.

See [SECURITY.md](./SECURITY.md) and [CHANGELOG.md](./CHANGELOG.md).

---

## Open-Source Attributions

Reclaim bundles **PDFium** (BSD-3-Clause) along with its constituent open-source components (FreeType, HarfBuzz, libjpeg-turbo, OpenJPEG, zlib, and others). Complete license notices are shipped inside `Reclaim.app/Contents/`.

Auto-updates powered by [Sparkle 2](https://sparkle-project.org) (MIT License).
