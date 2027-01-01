# Changelog

All notable changes to **Reclaim** for macOS are documented here.

## [1.0.01] — 2027-01-01 (Build 5)
- **Remote Announcements & Signed Security Control:** Added server-driven in-app announcements (holiday banners, feature highlights, and notices delivered without requiring app updates) alongside an Ed25519-signed remote control plane (emergency kill switch, build/version blocking, remote feature kill flags, device/key revocation lists, and security event audit logging).
- **In-App Plan Switching:** Switch directly between **Monthly**, **3 Months**, and **Yearly** inside **Reclaim Pro** (`LicensePass`) with clear next-billing-cycle confirmation (**no charge today**), live scheduled-change notice, and one-click cancellation to keep your current plan — backed by Polar `next_period` scheduling and signed Ed25519 `/change-plan` responses.
- **Interactive Spotlight Tour:** Added a 4-step guided tour (**Help → Interactive Spotlight Tour…** / **Settings → Privacy → Replay Tour**) with a full-window frosted blur cutout, native Liquid Glass callouts, animated curved white arrow, and a real 256 KB practice file using Reclaim's full selection checkbox, **Review & Clean** bar, and **Delete Permanently** sheet.
- **PDF Studio Layers, Redact & Solid Fills:** Added real-time **Blackout / Whiteout / Color / Blur** redaction styles, solid opaque shape fills, true WYSIWYG **Behind Text** compositing, unified **Back / Down / Up / Front** layer ordering across page text, accurate top-down hit-testing, viewport-aware floating action bar sizing/hiding, and removed redundant **Cut** / **Fit Width** inspector buttons.
- **Login Auto-Scan & Crash Fix:** Reclaim now automatically runs a quiet background storage scan on login launch, and fixed the macOS 27 `titlebarAccessoryViewControllers` appearance layout crash.
- **PDF Studio Image Editing & Seamless Selection:** Improved nested Form XObject image move, resize, crop, replace, and backdrop rendering; image drags now auto-commit on release with a single `⌘Z` undo step, clicking another object no longer requires pressing **Done** first, and images can be selected directly from **Edit Text** mode.
- **Active License & Billing Sync:** Redesigned the **Reclaim Pro** active license pass (`LicensePass`) with a compact plan-matched membership card, live renewal/expiry dates, cycle progress bar, copyable key, **Deactivate…**, and one-click status refresh backed by exact Polar subscription/benefit-grant syncing (fixes Monthly/3-Month keys previously showing Yearly).
- **Popup Keyboard Shortcuts:** Added `Return`/`Enter` confirmation and window-scoped `Esc`/`⌘W` shortcuts across cleanup, uninstall, archive, print, crop, convert, PDF merge/resize, update, and error popups.
- **Quit & Unsaved Prompt Fix:** Fixed **Quit Reclaim** failing after trial expiry or when popups/sheets are open. Any popup or document with unsaved edits is brought straight to the front, and Reclaim exits cleanly once you resolve it.
- **Video Trim Fix:** Removed the blank floating Liquid Glass pill in Trim mode on macOS 26/27 by swapping to an `AVPlayerLayer` surface without reloading 4K playback.
- **Stability & Crash Guard:** Fixed the Explorer sizing crash when opening folders and added global error/crash recovery (`REC-101`–`REC-903`) with sanitized local logs (`~` replaces home path) and direct in-app **Send Report**.
- **Archive Studio:** Refined encrypted ZIP/7Z/TAR.GZ creation, inspection, and drag-and-drop workflows across the menu bar and Tools hub.
- **Privacy Accuracy:** Aligned **Settings → Privacy** with cookieless TelemetryDeck analytics (opt-out) and Sentry diagnostic reporting.
- **Direct Downloads:** Website download buttons start downloading the signed macOS DMG immediately.
- **Launch Experience:** Full-screen native Liquid Glass opening animation using Reclaim's continuous squircle geometry (automatically skipped when Reduce Motion is enabled).
- **Installer:** Custom Retina obsidian drag-to-Applications DMG with machined pedestals and custom volume icon.
- **OTA Updates & Popups:** Signed Sparkle 2 Ed25519 auto-updater with custom native Liquid Glass popups, automatic check/download settings, menu bar & app menu `"Check for Updates…"`, and signed `appcast.xml`.
- **CPU & Performance:** Verified Apple Silicon **Efficiency** / **Performance** core clustering in **Per-Core Activity** with smooth continuous bars, plus major **Storage Overview** scroll-smoothness optimizations.
- **UI Polish:** Redesigned monochrome **Settings** window, live-motion **Tools** hub cards, and calmer **Classic Light** surfaces with instant **Noir ↔ Classic** theme switching.

## [1.0.0] — Initial Launch
- **Mac Care:** APFS overview, Smart Cleanup (`Safe`, `Review`, `Caution`, `Protected`), Squarified Treemap Explorer, Full App Uninstaller with linked leftovers, Developer & Simulator cleanup, Large Files spotlight scan, and live menu bar meter.
- **PDF Studio (PDFium):** Inline text editing inside nested Form XObjects, 8-handle image resizing, interactive image crop sheet, page cropping & N-up imposition, drag-to-reorder thumbnails, signatures studio, watermarks, stamps, and full undo history.
- **Media & Print:** Print Layout Studio (`Full`, `2/4/6/9-up`, contact, wallet), Batch Image Resize with live KB/MB estimates, target-KB image converter, frame-accurate video trim, and Finder Quick Actions.
- **Licensing & Trial:** 7-day full-feature trial (anti-tamper server-anchored), Monthly (`$3.99`), 3-Month (`$9.99`), and Yearly (`$29.99`) single-device license keys via Polar.sh.
