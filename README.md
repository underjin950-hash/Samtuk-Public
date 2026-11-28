# Samtuk (삼뚝) — Zero-Server Local Continuity for Apple Silicon Mac & Android

[한국어 문서 (Korean README)](README.ko.md)

**A local-first, end-to-end encrypted continuity suite connecting Apple Silicon macOS and Android over local Wi-Fi — with $0 monthly server cost. Available for full product & source-code acquisition.**

- **Asking Price**: **$2,900 USD (Negotiable)**
- **Stage**: Pre-launch, real-device validated (**0 public users · $0 revenue · $0 monthly server overhead**)
- **Repository Scope**: Public product overview, verified performance highlights, real-installation UI screenshots, and 85-second 1080p live side-by-side demo video only. **No source code, installable binaries (APK/DMG), handover archives, internal protocol specifications, or open-source license are published in this repository.**

---

## Live 1080p Functional Demo Video (85s · Side-by-Side Real Hardware)

Watch the full **85-second 1080p real-device demonstration** recorded live between **Apple Silicon macOS** and **Samsung Galaxy `SM-F971N` (Android 17)** over local Wi-Fi — with English subtitles, click/touch indicators, and zero simulated data:

[![Watch Samtuk 1080p Live Demo](screenshots/00_demo_poster.png)](media/samtuk_demo_1080p.mp4)

- **Direct Video File**: [`media/samtuk_demo_1080p.mp4`](media/samtuk_demo_1080p.mp4) *(1920×1080 · 30 fps · H.264 MP4)*
- **What Is Demonstrated Live**:
  - `0:00 – 0:05` — Product overview
  - `0:05 – 0:15` — Live QR code pairing, mutual 6-digit verification & automatic encrypted connection
  - `0:15 – 0:30` — Bidirectional text clipboard copy & paste (Galaxy → Mac and Mac → Galaxy)
  - `0:30 – 0:45` — Bidirectional original-quality image & file transfer via Drop Zone
  - `0:45 – 0:55` — Android background automatic clipboard sync (no manual send required)
  - `0:55 – 1:10` — Multi-device management, send-target selection & live Notification Sync
  - `1:10 – 1:25` — Unified native macOS & Android One UI, live Light/Dark mode toggle & key strengths

---

## Real-Installation UI Screenshots (English · Light & Dark Mode)

All screenshots below are captured directly from the latest installed **Apple Silicon macOS (`v1.0.0-rc2`)** and **Samsung Galaxy `SM-F971N` (Android 17, `v1.0.0-rc2`)** builds connected live over local Wi-Fi — zero mockups, zero fake accounts or dummy connection states.

### Apple Silicon macOS — Control Center (Light & Dark)

| Home (Light · Connected) | Home (Dark · Connected) |
|---|---|
| ![macOS Home Light](screenshots/01_macos_home_light_en.png) | ![macOS Home Dark](screenshots/02_macos_home_dark_en.png) |

| Devices Management (Light) | Files, Drop Zone & Drive (Light) |
|---|---|
| ![macOS Devices Light](screenshots/03_macos_devices_light_en.png) | ![macOS Transfer Light](screenshots/04_macos_transfer_light_en.png) |

| Settings (Light) | Settings (Dark) |
|---|---|
| ![macOS Settings Light](screenshots/05_macos_settings_light_en.png) | ![macOS Settings Dark](screenshots/06_macos_settings_dark_en.png) |

### Apple Silicon macOS — Native Receiver UI (Menu Bar · Drop Zone · Notifications)

| Menu Bar Receiver UI | Drop Zone Receiver (Live Received Files) | Notification Sync Center Receiver |
|---|---|---|
| ![macOS Menu Bar Receiver](screenshots/07_macos_receiver_menubar_light_en.png) | ![macOS Drop Zone Receiver](screenshots/08_macos_receiver_dropzone_light_en.png) | ![macOS Notifications Receiver](screenshots/09_macos_receiver_notices_light_en.png) |

### Android (`SM-F971N` · Android 17) — One UI–Style Native Interface (Light & Dark)

| Home (Light) | Home (Dark) | Transfer | Live Drop Zone |
|---|---|---|---|
| ![Android Home Light](screenshots/11_android_home_light_en.png) | ![Android Home Dark](screenshots/12_android_home_dark_en.png) | ![Android Transfer Light](screenshots/13_android_transfer_light_en.png) | ![Android Drop Zone Light](screenshots/14_android_dropzone_light_en.png) |

| Devices & Auto-Sync | Settings (Light) | Settings (Dark) |
|---|---|---|
| ![Android Devices & Sync](screenshots/15_android_devices_sync_light_en.png) | ![Android Settings Light](screenshots/16_android_settings_light_en.png) | ![Android Settings Dark](screenshots/17_android_settings_dark_en.png) |

---

## Key Capabilities

- **Zero-Config Consumer Onboarding**: Pair devices over local Wi-Fi using a scannable QR code or automatic nearby discovery + 6-digit one-time verification code with mutual 6-digit confirmation on both screens — no manual IP addresses, ports, or encryption keys to type.
- **End-to-End Encrypted Local Wi-Fi Sync**: Bidirectional text and original-quality image clipboard sync directly on local Wi-Fi without ADB, root, Shizuku, or mandatory cloud servers. Hardware-backed key storage (**macOS Keychain** & **Android Keystore**) and automatic exclusion of banking, payment, authentication, password-manager apps, and sensitive system clipboards.
- **Multi-Device Support**:
  - **7-day evaluation mode** (no payment required): up to **2 smartphones** and **3 Macs** connected simultaneously with per-device independent encryption keys, data isolation, target device selection, individual device disconnect, duplicate/echo prevention, and automatic reconnect.
  - **Official Plus registration policy preserved**: up to **2 smartphones** and **4 tablets/Macs** per member.
- **Large File/Folder Drop Zone & Native Finder Drive**: Disk-streamed multi-GiB file and folder transfer with integrity verification and disconnect resume, plus native macOS Finder integration (`File Provider`) ↔ Android folder read/write (SAF).
- **Remote Camera / PDF Scan & Smart Notifications**: Explicit user-approved still photo & multi-page PDF document scanning from phone to Mac, browser/file handoff, and opt-in notification mirroring with quick replies (Direct Android build).
- **Commercial Localization & Clean Distribution Split**:
  - Native **Korean, English, and Japanese (`KO / EN / JA`)** with fixed **`Language`** selector (`System Default / 한국어 / English / 日本語`) and live switching across Android & macOS.
  - Separate **Google Play–compliant APK** (API 36, Accessibility & Notification Listener physically omitted) and **Direct APK** builds.
  - Built-in offline license verification engine, 7-day trial controls, and signed update verification structure ready for buyer checkout and release signing.
  - **0 GPL / AGPL / LGPL / MPL / SSPL dependencies**; zero third-party Java libraries in Android DEX; zero third-party fonts, icons, or image assets.

---

## Verified Performance & Footprint Highlights

Internal real-device measurements recorded between **Samsung Galaxy `SM-F971N` (Android 17)** and **Apple Silicon macOS** over local Wi-Fi (plus isolated multi-instance testing for 3-Mac / 2-Phone concurrency):

| Metric | Measured Result |
|---|---|
| QR pairing completion (real device) | **2.39 s** |
| 6-digit code pairing completion (real device) | **7.04 s** |
| Automatic reconnect after drop (real device) | **1.90 s** |
| Live encrypted clipboard push latency (20 consecutive pushes) | **p50 0.2 ms · p95 7.9 ms** |
| Folder Drop Zone transfer (real device) | **29.7 ms** |
| Multi-image batch transfer (real device) | **132.6 ms** |
| Entire macOS process tree idle / connected average CPU & RSS | **0.22% CPU · 118.96 MB RSS** |
| Android background idle CPU & memory (PSS) | **0.0% CPU · 25.3–34.5 MB PSS** |
| Post-soak memory drift (20 pushes + 3 reconnects) | **Android -324 KB · macOS +64 KB** (no leak observed) |
| Android APK footprint (zero third-party Java deps) | **~267 KB** (Direct) · **~231 KB** (Google Play API 36) |
| Multi-device 3-Mac & 2-Phone concurrency suite *(isolated multi-instance)* | **9 / 9 checks passing** (isolation, target routing, dedup, reconnect) |

---

## Supported Platforms

| Platform | Requirements |
|---|---|
| **macOS** | Apple Silicon (M1 / M2 / M3 / M4), macOS 14 or newer |
| **Android** | Android 10 – 17 (API 29 – 37), standard smartphones & Galaxy foldables |
| **Network** | Same local Wi-Fi (LAN) — $0 mandatory server cost |

---

## Acquisition Terms & Inquiry

Samtuk is offered as a **one-time full product, technology, and clean source-code asset sale** on a transparent **AS-IS** basis:

- **Asking Price**: **$2,900 USD (Negotiable)**
- **Private Evaluation Access**: A binary-only 7-day evaluation package (macOS DMG + Android Direct APK + KO/EN/JA guides) is available privately upon serious buyer inquiry under separate agreement.
- **Included Upon Closing (Private Handover Package)**: Clean source snapshot (Android Direct & Play, Apple Silicon macOS app/extensions/helpers, optional portable relay reference, build scripts, automated test suites), unsigned reference builds, architecture & operations handover guides, SBOM & third-party notices, and due-diligence documentation.
- **Transparent Buyer Notes**:
  - Pre-launch technical asset: **0 active users, $0 revenue, 0 owned registered patents/trademarks**.
  - Buyer provisions their own Apple Developer ID (+ notarization), Google Play Console account/package IDs, and production license/update signing keys.
  - Sold AS-IS with transparent provenance disclosures (including AI-assisted development and clean-room scope, no formal attorney FTO opinion, and seller's retained perpetual non-commercial personal-use right without commercial competition).
- **How to Inquire**: Open a GitHub Issue on this repository or reach out through the associated sales listing to request private evaluation access or discuss acquisition terms.

---

## Copyright & Notice

**Copyright © 2026 Samtuk. All Rights Reserved.**  
No open-source license is granted. See [`LICENSE`](LICENSE) for full terms.
