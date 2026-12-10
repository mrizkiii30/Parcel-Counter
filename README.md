# 📦 Parcel Counter MY — Barcode & QR Scanner (Anti-Repeat)

&lt;!-- Paste or keep your existing banner / screenshot images below --&gt;

A lightweight, mobile-first **Parcel Counter & Anti-Repeat Scanner** web app built as a single standalone `index.html` file for fast warehouse, hub, and courier drop-off operations in Malaysia.

🔗 **Live App (GitHub Pages):** https://www.google.com/search?q=https://mrizkiii30.github.io/Parcel-Tracking-Count-/

---

## ✨ Key Features

### ⚡ High-Precision `zxing-wasm` Scanner Engine
- **Powered by [`Sec-ant/barcode-detector`](https://github.com/Sec-ant/barcode-detector) v3 (`zxing-wasm`):** C++ WebAssembly engine replacing `html5-qrcode` for faster, sharper 1D barcode and 2D QR decoding.
- **Smart Multi-Barcode Picker:** Prioritizes valid Malaysian courier tracking numbers on crowded shipping labels.
- **86% × 46% ROI Center-Crop:** Crops the camera frame to the guide box before decoding for higher accuracy and lower CPU usage.
- **Multiple Input Modes:** Live rear camera, **Image Upload** scan, and **USB Barcode Scanner / Manual Input**.
- **Torch & Continuous Autofocus:** Built-in flashlight toggle and continuous autofocus support for low-light environments.

### 🔋 Battery & Thermal Optimization
- **Default HD 720p + 10 FPS Lock:** Balanced default resolution (`Auto`, `480p`, `720p`, `1080p` selectable in Settings) with a non-stacking `100ms` (`10 FPS`) decode loop (`isDecodingFrame` guard) to prevent phone overheating.
- **80-Second Idle Auto-Pause:** Automatically pauses the camera after 80 seconds of inactivity to save battery.
- **5 Fast Courier Formats by Default:** Scans QR, Code 128, Code 39, ITF, and EAN-13 by default (with an optional **All 17 Formats** toggle in Settings).
- **Non-Blocking Local Storage:** Uses `requestIdleCallback` with `pagehide` / `visibilitychange` flush so scanning stays smooth even with hundreds of parcels.

### 🚚 Malaysian Courier Auto-Detection & Scan Lock
Automatically detects and categorizes parcels into:
- **SPXMY** (Shopee Express)
- **J&T Express (JNT)** (including TikTok J&T formats)
- **Pos Laju**
- **Ninja Van** (including TikTok `MYNJV...`)
- **GDEX**
- **General / Other**

Includes **Scan Lock** to restrict scanning to a single courier when sorting specific batches.

### 🛡️ 48-Hour Anti-Repeat Guard
- Tracks scanned tracking numbers locally for **48 hours** to prevent double counting across sessions.
- Triggers a high-contrast **solid red alert banner**, highlighted red log row, 3-beep hardware alert, and visual LED indicator whenever a duplicate parcel is scanned.

### 🔊 100% Local Premium Audio & Voice Counter
- **Zero External Audio Dependencies:** Generates a crisp, loud dual-tone scanner chime and 3-beep repeat alert locally via the **Web Audio API** (`DynamicsCompressorNode`).
- **Voice Counter:** Announces the live parcel count in English (`en-US`) with adjustable volume and independent Beep/Voice toggles.

### 📊 Daily Dashboard, Filtered Exports & WhatsApp Summary
- **Daily Dashboard:** Tracks daily totals, blocked repeats, courier breakdown bars, and hourly scan activity with **30-day local retention** (persists even after resetting the active scanner session).
- **Courier-Filtered Excel & PDF Exports:** Lazy-loaded `xlsx` and `jsPDF` exports with a **Courier Filter** modal and live matching parcel count preview.
- **WhatsApp Summary Share:** Generates a clean daily summary without exposing tracking numbers, complete with **Courier Filter**, **Status / Remarks** (`Counted`, `Drop Off`, `Picked Up`, `Pending`, or `None`), and optional Hub/Note.

---

## 📱 Modern, Lightweight UI
- Clean light-first smartphone frame (`Plus Jakarta Sans` + `JetBrains Mono`) powered by **Tailwind CSS** and **Lucide Icons**.
- Segmented pill navigation (`Scanner` | `Dashboard`), compact 6-tile live HUD, corner-bracket viewfinder, and mobile-friendly bottom-sheet modals.
- Built without heavy GPU effects (`backdrop-blur`) or heavy table row animations so scrolling remains fast.

---

## 🛠️ Tech Stack
- **HTML5 + Vanilla JavaScript** (Single-file architecture, zero build step)
- **[Sec-ant/barcode-detector](https://github.com/Sec-ant/barcode-detector) v3** (`zxing-wasm` WebAssembly)
- **Tailwind CSS** (`3.4.17`) & **Lucide Icons** (`0.460.0`)
- **SheetJS (`xlsx@0.18.5`)** & **jsPDF (`2.5.2`) + AutoTable (`3.8.4`)** *(lazy-loaded only on export)*
- **Web Audio API** & **Web Speech API**
- **100% Local `localStorage`** (No backend, no external database required)

---

## 🚀 Usage / Deployment
1. Download `parcel_counter.html` and rename it to `index.html`.
2. Push `index.html` to your GitHub repository.
3. Enable **GitHub Pages** (`Settings` → `Pages` → Deploy from `main` branch).
4. Open the GitHub Pages URL on your mobile browser, allow camera permission, and start scanning.

---

## 👤 Credits
Designed by **RIZKI** · Built for fast & accurate parcel counting.
