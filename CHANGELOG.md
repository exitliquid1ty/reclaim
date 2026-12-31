# Changelog

All notable changes to **Reclaim** for macOS are documented here.

## [1.0.02] — 2026-12-31
- **Video Trim Fix:** Removed the blank floating Liquid Glass pill in Trim mode on macOS 26/27 by swapping to an `AVPlayerLayer` surface without reloading 4K playback.
- **Stability & Crash Guard:** Fixed the Explorer sizing crash when opening folders and added global error/crash recovery (`REC-101`–`REC-903`) with sanitized local logs (`~` replaces home path) and direct in-app **Send Report**.
- **Archive Studio:** Refined encrypted ZIP/7Z/TAR.GZ creation, inspection, and drag-and-drop workflows across the menu bar and Tools hub.
- **Privacy Accuracy:** Aligned **Settings → Privacy** with cookieless TelemetryDeck analytics (opt-out) and Sentry diagnostic reporting.
- **Direct Downloads:** Website download buttons start downloading the signed macOS DMG immediately.

## [1.0.01] — 2026-12-30
- **Launch Experience:** New full-screen native Liquid Glass opening animation using Reclaim's continuous squircle geometry (automatically skipped when Reduce Motion is enabled).
- **Installer:** Custom Retina obsidian drag-to-Applications DMG with machined pedestals and custom volume icon.
- **OTA Updates & Popups:** Signed Sparkle 2 Ed25519 auto-updater with custom native Liquid Glass popups, automatic check/download settings, menu bar & app menu `"Check for Updates…"`, and signed `appcast.xml`.
- **Observability & Error Codes:** Structured `REC-101`–`REC-903` error catalog with privacy-sanitized rotating local log (`~/Library/Logs/Reclaim/errors.log`), direct in-app **Send Report** popup, one-click diagnostic copy, and cookieless TelemetryDeck analytics with instant opt-out under **Settings → Privacy** (plus Sentry diagnostic reporting).
- **CPU & Performance:** Verified Apple Silicon **Efficiency** / **Performance** core clustering in **Per-Core Activity** with smooth continuous bars, plus major **Storage Overview** scroll-smoothness optimizations (removed live blurs and nested materials inside `ScrollView`).
- **UI Polish:** Redesigned monochrome **Settings** window, live-motion **Tools** hub cards, and calmer **Classic Light** surfaces with instant **Noir ↔ Classic** theme switching.

## [1.0.0] — Initial Launch
- **Mac Care:** APFS overview, Smart Cleanup (`Safe`, `Review`, `Caution`, `Protected`), Squarified Treemap Explorer, Full App Uninstaller with linked leftovers, Developer & Simulator cleanup, Large Files spotlight scan, and live menu bar meter.
- **PDF Studio (PDFium):** Inline text editing inside nested Form XObjects, 8-handle image resizing, interactive image crop sheet, page cropping & N-up imposition, drag-to-reorder thumbnails, signatures studio, watermarks, stamps, and full undo history.
- **Media & Print:** Print Layout Studio (`Full`, `2/4/6/9-up`, contact, wallet), Batch Image Resize with live KB/MB estimates, target-KB image converter, frame-accurate video trim, and Finder Quick Actions.
- **Licensing & Trial:** 7-day full-feature trial (anti-tamper server-anchored), Monthly (`$3.99`), 3-Month (`$9.99`), and Yearly (`$29.99`) single-device license keys via Polar.sh.
