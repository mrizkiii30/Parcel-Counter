<div align="center">
  
<img src="https://raw.githubusercontent.com/mrizkiii30/Parcel-Counter/refs/heads/main/banner-template.png" width="100%" />

# 📦 Parcel Counter MY

**Fast, anti-repeat parcel counting right from your phone's browser.**

A lightweight, zero-install barcode &amp; QR scanner built as a single `index.html` file — engineered for real-world Malaysian hubs, drop-off points, and warehouse teams.

<p>
  <img src="https://img.shields.io/badge/Engine-zxing--wasm%20v3-10b981?style=flat-square" alt="zxing-wasm v3" />
  <img src="https://img.shields.io/badge/Adaptive%20FPS-4%E2%80%9310%20FPS-0ea5e9?style=flat-square" alt="Adaptive 4-10 FPS" />
  <img src="https://img.shields.io/badge/Guard-48h%20Anti--Repeat-e11d48?style=flat-square" alt="48h Anti-Repeat" />
  <img src="https://img.shields.io/badge/Stack-Vanilla%20JS-f59e0b?style=flat-square" alt="Vanilla JS" />
</p>

🚚 **6 Malaysian couriers** · 🔒 **100% local &amp; offline-ready** · ⚡ **Single-file architecture**

🚀 [Launch Live App](https://mrizkiii30.github.io/Parcel-Tracking-Count-/)

</div>

---

## ✨ Why Parcel Counter MY?

- ⚡ **Built for Speed & Accuracy:** Powered by [`Sec-ant/barcode-detector`](https://github.com/Sec-ant/barcode-detector) v3 (`zxing-wasm` C++ WebAssembly) with **1:1 native pixel ROI (`90% × 62%`)**, smart multi-barcode picking, tap-to-refocus, **Code 39 `*...*` cleanup**, and an **adaptive contrast boost** specifically tuned for faded thermal labels like **Pos Laju**.
- 🔋 **Cool & Battery-Friendly:** Runs **HD 720p** by default with **Adaptive FPS (`4–10 FPS`)** — automatically dropping to Eco `4 FPS` when idle for 4 seconds and waking instantly to `10 FPS` on motion, plus an **80-second idle auto-pause**.
- 🛡️ **48-Hour Anti-Repeat Guard:** Keeps a local 48-hour duplicate history to block double-counts across sessions with a high-contrast red alert banner, highlighted log row, and LED feedback.
- 🔊 **Loud Industrial Scanner Audio:** 100% local Web Audio API synthesizer delivering a crisp **2700 Hz Zebra/Honeywell-style decode beep** and a **950 Hz 3-beep reject alert**, boosted with a speaker resonance EQ and dynamics limiter for noisy warehouses — plus an `en-US` voice counter.
- 📊 **Courier-Filtered Exports & WhatsApp Summary:** Lazy-loaded **Excel (`.xlsx`)** and **PDF** exports with a courier filter modal and live parcel count preview. Share clean daily summaries to **WhatsApp** without exposing tracking numbers, complete with **Status / Remarks** (`Counted`, `Drop Off`, `Picked Up`, `Pending`, or `None`).
- 🩺 **Lightweight Session Diagnostics:** Non-blocking **CPU/WASM (`avg ms`), Sensor, and SFX** telemetry saved per count session with one-tap **Copy Log** and **Delete Log** inside Settings.

---

## 🚚 Supported Couriers

| Courier | Auto-Detection | Scan Lock |
| :--- | :---: | :---: |
| **SPXMY** (Shopee Express) | ✅ | ✅ |
| **J&T Express (JNT)** *(incl. TikTok)* | ✅ | ✅ |
| **Pos Laju** *(Code 39 boosted)* | ✅ | ✅ |
| **Ninja Van** *(incl. TikTok `MYNJV...`)* | ✅ | ✅ |
| **GDEX** | ✅ | ✅ |
| **General / Other** | ✅ | — |

---

## 🛠️ Tech Stack

- **HTML5 + Vanilla JavaScript** (zero build step, zero framework overhead)
- **[Sec-ant/barcode-detector](https://github.com/Sec-ant/barcode-detector) v3** (`zxing-wasm` WebAssembly)
- **Tailwind CSS** (`3.4.17`) & **Lucide Icons** (`0.460.0`)
- **SheetJS (`xlsx@0.18.5`)** & **jsPDF (`2.5.2`) + AutoTable (`3.8.4`)** *(lazy-loaded on export)*
- **Web Audio API** & **Web Speech API**
- **100% Local `localStorage`** *(coalesced non-blocking writes via `requestIdleCallback`)*

---

<div align="center">
  <sub>Designed by <strong>RIZKI</strong> · Built for fast, reliable parcel counting. ✨</sub>
</div>
