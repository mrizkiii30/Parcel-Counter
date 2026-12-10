# 📦 Parcel Counter MY

\<p align="center">   \<img src="./banner.png" alt="Parcel Counter MY Banner" width="100%"> \</p>

\<h3 align="center">Smart Parcel Scanner & Counter for Malaysia\</h3>

\<p align="center">   A lightweight, mobile-first parcel scanning solution designed for fast, accurate, and efficient warehouse operations. \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Platform-Web-blue?style=flat-square](https://img.shields.io/badge/Platform-Web-blue?style=flat-square)" alt="Platform">   \<img src="[https://img.shields.io/badge/JavaScript-Vanilla-yellow?style=flat-square&logo=javascript](https://img.shields.io/badge/JavaScript-Vanilla-yellow?style=flat-square\&logo=javascript)" alt="JavaScript">   \<img src="[https://img.shields.io/badge/License-MPL--2.0-green?style=flat-square](https://img.shields.io/badge/License-MPL--2.0-green?style=flat-square)" alt="License"> \</p>

---

## ✨ Overview

**Parcel Counter MY** is a standalone web-based parcel counting application built for warehouse staff, sorting hubs, and courier operations in Malaysia.

It combines QR code and barcode scanning, automatic courier detection, duplicate prevention, real-time parcel statistics, and export functionality in one lightweight application.

Designed with a mobile-first interface, it provides a practical scanning experience without requiring a backend server or database.

## 🚀 Key Features

### 📷 Smart Scanning Engine

- High-performance barcode and QR code scanning powered by WebAssembly.
- Live camera scanning with rear-camera support.
- Image upload scanning.
- USB barcode scanner and manual input support.
- Center-crop scanning for improved detection accuracy.
- Built-in flashlight and continuous autofocus support.
- Multiple barcode format support.

### 🚚 Courier Auto-Detection

Automatically identifies and categorizes Malaysian courier tracking numbers.

| Courier                 | Support |
| ----------------------- | ------- |
| J&T Express             | ✅       |
| Shopee Express (SPX MY) | ✅       |
| Pos Laju                | ✅       |
| Ninja Van               | ✅       |
| GDEX                    | ✅       |
| General / Other         | ✅       |

Includes **Courier Scan Lock** to restrict scanning to a selected courier during sorting operations.

### 🛡️ Duplicate Prevention

- 48-hour duplicate tracking protection.
- Automatic detection of previously scanned tracking numbers.
- High-visibility duplicate warning.
- Red-highlighted duplicate log entries.
- Three-beep audio alert.
- Visual LED status indicator.

### 🔊 Audio & Voice Feedback

- Custom scanner sound generated locally.
- Three-beep duplicate warning.
- Voice counter announcing parcel totals.
- Adjustable audio volume.
- Independent sound and voice controls.

### 📊 Dashboard & Analytics

- Real-time parcel counting.
- Daily scanning statistics.
- Courier breakdown visualization.
- Hourly scanning activity.
- Duplicate scan tracking.
- 30-day historical data retention.

### 📤 Export & Sharing

- Export parcel records to Excel.
- Generate PDF reports.
- Filter exports by courier.
- Preview matching parcel counts before exporting.
- Share daily summaries through WhatsApp.
- Customizable status, remarks, hub, and notes.

### ⚡ Performance & Optimization

- Lightweight single-file architecture.
- Optimized camera processing at 10 FPS.
- Configurable camera resolution.
- Automatic camera pause after inactivity.
- Local data storage.
- Optimized for mobile devices and warehouse workflows.

---

## 🛠️ Technology Stack

Built using modern web technologies and carefully selected libraries.

| Technology                                                                            | Purpose                   |
| ------------------------------------------------------------------------------------- | ------------------------- |
| [HTML5](https://developer.mozilla.org/en-US/docs/Web/HTML)                            | Application structure     |
| [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)                 | Application logic         |
| [Tailwind CSS](https://tailwindcss.com/)                                              | Styling and responsive UI |
| [Lucide Icons](https://lucide.dev/)                                                   | Interface icons           |
| [ZXing WASM](https://github.com/Sec-ant/barcode-detector)                             | Barcode and QR scanning   |
| [SheetJS](https://github.com/SheetJS/sheetjs)                                         | Excel export              |
| [jsPDF](https://github.com/parallax/jsPDF)                                            | PDF generation            |
| [AutoTable](https://github.com/simonbengtsson/jsPDF-AutoTable)                        | PDF table generation      |
| [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)       | Scanner sound effects     |
| [Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API)     | Voice counter             |
| [Local Storage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) | Local data persistence    |

---

## 📱 Application Design

Designed with a clean, lightweight, mobile-first interface to make parcel scanning easier and more efficient.

- Compact scanning dashboard.
- Real-time parcel count display.
- Clear scanning indicators.
- Responsive navigation.
- Mobile-friendly controls.
- Minimal visual distractions.

---

## 🔒 Privacy & Data Storage

Parcel Counter MY operates locally in the browser.

- No backend server required.
- No external database required.
- Scanning records are stored locally.
- Duplicate tracking data is maintained using browser storage.
- No account registration required.

**Note:** Clearing browser storage or changing browsers/devices may remove access to locally stored records.

---

## 📂 Project Structure

```text
Parcel-Tracking-Count/
│
├── banner.png
├── index.html
├── README.md
└── LICENSE
```

---

## 👨‍💻 Credits

Designed and developed by **RIZKI**.

Built with a focus on improving parcel counting accuracy, reducing duplicate scans, and simplifying warehouse sorting operations.

## 📄 License

This project is licensed under the **Mozilla Public License 2.0 (MPL-2.0)**.

See the [LICENSE](./LICENSE) file for details.

---

\<p align="center">
&#x20; \<b>Parcel Counter MY\</b>\<br>
&#x20; Smarter Scanning. Faster Counting. Better Operations.
\</p>
