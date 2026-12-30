<div align="center">

  <img src="./assets/hero-banner.svg" alt="Reclaim — Native macOS storage inspector, PDF Studio &amp; media toolkit" width="100%" />

  <br /><br />

  <p>
    <a href="https://github.com/exitliquid1ty/reclaim/releases/latest">
      <img src="https://img.shields.io/badge/Download_DMG-v1.0.01-3DE7CE?style=for-the-badge&logo=apple&logoColor=081514&labelColor=0e1116" alt="Download Reclaim v1.0.01" />
    </a>
    <a href="https://reclaimmac.pages.dev">
      <img src="https://img.shields.io/badge/Website-reclaimmac.pages.dev-e8edf5?style=for-the-badge&labelColor=0e1116" alt="Website" />
    </a>
    <a href="https://polar.sh/reclaim/portal">
      <img src="https://img.shields.io/badge/Manage_License-Polar.sh-e8edf5?style=for-the-badge&labelColor=0e1116" alt="Manage License" />
    </a>
    <a href="https://github.com/exitliquid1ty/reclaim/issues/new">
      <img src="https://img.shields.io/badge/Report_a_Bug-GitHub_Issues-ff6b61?style=for-the-badge&labelColor=0e1116" alt="Report a Bug" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/macOS-15%2B_(Sequoia–27)-141820?style=flat-square&labelColor=0b0d11" alt="macOS 15+" />
    <img src="https://img.shields.io/badge/Apple_Silicon-arm64_Native-141820?style=flat-square&labelColor=0b0d11" alt="Apple Silicon Native" />
    <img src="https://img.shields.io/badge/Swift_6-SwiftUI_%2B_Liquid_Glass-141820?style=flat-square&labelColor=0b0d11" alt="Swift 6 & SwiftUI" />
    <img src="https://img.shields.io/badge/Updates-Sparkle_2_Ed25519-32d598?style=flat-square&labelColor=0b0d11" alt="Sparkle 2 Ed25519" />
    <img src="https://img.shields.io/badge/Privacy-100%25_Local-32d598?style=flat-square&labelColor=0b0d11" alt="100% Local" />
  </p>

  <p>
    <a href="#live-product-demos">Demos</a> ·
    <a href="#three-suites-one-native-app">Suites</a> ·
    <a href="#safety-architecture">Safety</a> ·
    <a href="#pricing">Pricing</a> ·
    <a href="#automatic-updates">Updates</a> ·
    <a href="#privacy--diagnostics">Privacy</a>
  </p>

</div>

> **Repository notice:** This public repository hosts **signed official releases, the Sparkle 2 `appcast.xml` feed, documentation, and issue tracking only**. Reclaim is commercial macOS software; source code is maintained privately.

---

## Live Product Demos

Every recording below is captured directly from **Reclaim** running natively on Apple Silicon — zero mockups, zero cloud uploads.

### Storage Overview & Smart Cleanup
Instant APFS overview, dynamic top-category cards, safe-cache detection, and smooth treemap drill-down built on POSIX `FTS_PHYSICAL | FTS_XDEV` traversal.

<p align="center">
  <img src="./assets/demos/overview.gif" alt="Reclaim Storage Overview &amp; Smart Cleanup demo" width="100%" />
</p>

### Full App Uninstaller & Trash Recovery
| Full App Uninstaller (with Linked Leftovers) | Trash-First Cleanup & One-Click Recovery |
| :---: | :---: |
| <img src="./assets/demos/uninstall.gif" alt="Reclaim App Uninstaller demo" width="100%" /> | <img src="./assets/demos/trash.gif" alt="Reclaim Trash and Recovery demo" width="100%" /> |
| Spots hidden app caches, Application Support, HTTP storages, containers, and preferences so apps leave zero clutter behind. | Every removal defaults to Trash with durable recovery receipts in **Logs & Trash** and an irreversible-action guard for system items. |

### AI Background Removal & Target-KB Image Converter
| Local AI Background Cutout Studio | Target-KB Image Convert & Resize |
| :---: | :---: |
| <img src="./assets/demos/cutout.gif" alt="Reclaim AI Background Removal demo" width="100%" /> | <img src="./assets/demos/convert.gif" alt="Reclaim Image Converter demo" width="100%" /> |
| On-device segmentation, smooth alpha matting, smart object selection, and lossless color preservation — nothing ever leaves your Mac. | Convert HEIC, PNG, JPG, or WebP to an exact target KB/MB budget with live file-size estimates before saving. |

---

## Three Suites, One Native App

| Mac Care | PDF Studio (PDFium) | Media & Print Studio |
| :---: | :---: | :---: |
| <img src="./assets/demos/cleanup.jpg" alt="Mac Care" width="280" /> | <img src="./assets/demos/studio.jpg" alt="PDF Studio" width="280" /> | <img src="./assets/demos/crop.jpg" alt="Media & Print Studio" width="280" /> |
| APFS disk overview, **Smart Cleanup**, **Squarified Treemap Explorer**, **App Leftovers**, **Xcode / Simulator / Docker** cleanup, **Duplicate Finder**, and live **CPU & Memory** per-core monitor. | Inline text editing (including nested Form XObjects), 8-handle image resizing, interactive image crop, page crop & **N-up imposition**, drag-to-reorder pages, signatures, redaction, and undo stack. | Frame-accurate video trim, lossless image crop & rotate, batch resize with live estimates, **Print Layout Studio** (`Full`, `2/4/6/9-up`, contact, wallet), and dedicated standalone Finder windows. |

---

## Finder Quick Actions

Right-click any file, folder, image, video, or PDF directly inside Finder:

| Quick Action | What It Opens |
| :--- | :--- |
| **Delete with Reclaim** | Move to Trash (default) or review linked files before removing |
| **Open & Preview with Reclaim** | Tabbed native viewer for images, GIFs, video, audio, archives, and PDFs |
| **Edit PDF with Reclaim** | Launches PDF Studio directly with full PDFium editing & imposition |
| **Trim Video with Reclaim** | Standalone play/pause scrubber with timer, range handles, and export |
| **Crop & Rotate with Reclaim** | Auto-zoom crop framing with aspect presets and lossless rotation |
| **Remove Background** | On-device AI cutout & erase studio |
| **Print with Reclaim** | Clamped multi-up Print Layout Studio with safe auto-fit and live sheet preview |

---

## Safety Architecture

<img src="./assets/safety-pipeline.svg" alt="Reclaim 4-Tier Trash-First Safety Pipeline" width="100%" />

- **Never touches protected macOS roots:** `/`, `/System`, `/Applications`, `~`, and core `~/Library` directories are hard-blocked by `SafetyPolicy`.
- **Trash-first by default:** Cleanup actions record local recovery receipts so emptied or moved items remain transparent.
- **No background surprise deletions:** Nothing is ever removed automatically without your explicit review and confirmation.

---

## Pricing

Every Mac starts with a **7-day full-feature free trial** — no credit card required.

<img src="./assets/pricing-banner.svg" alt="Reclaim Pricing — Monthly $3.99, 3 Months $9.99, Yearly $29.99" width="100%" />

<br />

| Plan | USD | Billed | Savings | License |
| :--- | :--- | :--- | :--- | :--- |
| **Monthly** | **`$3.99` / mo** | Monthly | — | All tools · 1 Mac per key |
| **3 Months** | **`$9.99` / 3 mo** | Quarterly (`$3.33/mo`) | **Save 17%** | All tools · 1 Mac per key |
| **Yearly** | **`$29.99` / yr** | Annually (`$2.50/mo`) | **Save 37%** | All tools · Priority updates · 1 Mac per key |

<details>
  <summary><strong>View all 19 supported regional currencies (auto-detected with .99 / 99 rounding)</strong></summary>
  <br />

| Currency | Region | Monthly | 3 Months | Yearly |
| :--- | :--- | :---: | :---: | :---: |
| 🇺🇸 **USD** | United States | `$3.99` | `$9.99` | `$29.99` |
| 🇪🇺 **EUR** | Europe (20 countries) | `€3.99` | `€9.99` | `€29.99` |
| 🇬🇧 **GBP** | United Kingdom | `£2.99` | `£7.49` | `£24.99` |
| 🇮🇳 **INR** | India | `₹299` | `₹749` | `₹2,299` |
| 🇨🇦 **CAD** | Canada | `CA$4.99` | `CA$12.49` | `CA$39.99` |
| 🇦🇺 **AUD** | Australia | `A$5.99` | `A$14.99` | `A$44.99` |
| 🇳🇿 **NZD** | New Zealand | `NZ$6.99` | `NZ$16.99` | `NZ$49.99` |
| 🇯🇵 **JPY** | Japan | `¥499` | `¥1,299` | `¥3,999` |
| 🇰🇷 **KRW** | South Korea | `₩4,999` | `₩12,999` | `₩39,999` |
| 🇸🇬 **SGD** | Singapore | `S$4.99` | `S$12.49` | `S$39.99` |
| 🇦🇪 **AED** | UAE | `AED 14.99` | `AED 36.99` | `AED 109.99` |
| 🇧🇷 **BRL** | Brazil | `R$19.99` | `R$49.99` | `R$149.99` |
| 🇲🇽 **MXN** | Mexico | `MX$69.99` | `MX$169.99` | `MX$499.99` |
| 🇨🇭 **CHF** | Switzerland | `CHF 3.99` | `CHF 9.99` | `CHF 29.99` |
| 🇸🇪 **SEK** | Sweden | `SEK 39` | `SEK 99` | `SEK 299` |
| 🇳🇴 **NOK** | Norway | `NOK 49` | `NOK 119` | `NOK 349` |
| 🇩🇰 **DKK** | Denmark | `DKK 29` | `DKK 74` | `DKK 229` |
| 🇵🇱 **PLN** | Poland | `PLN 14.99` | `PLN 37.99` | `PLN 119.99` |
| 🇿🇦 **ZAR** | South Africa | `R69.99` | `R169.99` | `R499.99` |

</details>

- Checkout, invoices, and taxes handled by [Polar.sh](https://reclaimmac.pages.dev/#pricing)
- Switch currencies anytime inside the app or switch Macs via **Settings → License → Deactivate This Mac**
- Manage billing & receipts in the [Customer Portal](https://polar.sh/reclaim/portal)

---

## Automatic Updates

<img src="./assets/updates-pipeline.svg" alt="Sparkle 2 Ed25519 Signed Auto-Update Flow" width="100%" />

<br />

Reclaim replaces the default Sparkle dialog with a native **Liquid Glass update popup** supporting **Update Available**, **Downloading**, **Ready to Install**, and structured **Error Fallback (`REC-101`–`REC-106`)**:

<p align="center">
  <img src="./assets/update-popup-preview.png" alt="Reclaim Sparkle 2 Liquid Glass Update Popup States" width="100%" />
</p>

- **Signed Feed URL:** `https://github.com/exitliquid1ty/reclaim/releases/latest/download/appcast.xml`
- **Security:** Every release archive is verified against Reclaim's **Ed25519** public key before extraction; tampered packages are discarded immediately.

---

## Privacy & Diagnostics

- **100% local processing:** Files, folders, PDFs, images, and videos never leave your Mac.
- **Resilient error & crash popup (`REC-101`–`REC-902`):** Catchable exceptions and runtime errors open a native diagnostic popup instead of crashing silently, with sanitized **Technical Details** (`~` replaces your home path), **Show Log**, **Copy Details**, **Relaunch**, and one-click **Report Issue**.
- **Minimal license check:** Only a one-way SHA-256 hash of `IOPlatformUUID`, app version, and region code are sent for trial/license verification.
- **Anonymous telemetry opt-out:** Feature & error counts only (session replay & autocapture off), toggleable anytime under **Settings → Privacy**.

See [SECURITY.md](./SECURITY.md) and [CHANGELOG.md](./CHANGELOG.md).

---

## Open-Source Attributions

Reclaim bundles **PDFium** (BSD-3-Clause) along with its constituent open-source components (FreeType, HarfBuzz, libjpeg-turbo, OpenJPEG, zlib, and others). Complete license notices are shipped inside `Reclaim.app/Contents/`.

Signed auto-updates powered by [Sparkle 2](https://sparkle-project.org) (MIT License).

---

<div align="center">
  <sub>Built for Apple Silicon Macs · © Reclaim · <a href="https://reclaimmac.pages.dev">reclaimmac.pages.dev</a></sub>
</div>
