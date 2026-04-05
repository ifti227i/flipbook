# 📖 Flipbook — PDF Viewer

A beautiful, interactive PDF flipbook viewer that runs entirely in the browser — no server or backend needed. Upload any PDF and flip through it like a real book.

**Live Demo:** https://[your-username].github.io/flipbook/

---

## ✨ Features

- 📂 **Drag & drop or click** to upload any PDF file
- 📖 **Realistic page-flip animation** powered by [PageFlip.js](https://github.com/Nodlik/StPageFlip)
- 🔍 **Zoom in/out** — starts pre-zoomed at 130% for comfortable reading
- 📑 **Thumbnail panel** — jump to any page at a glance
- 📋 **Table of Contents** — auto-extracted from PDF bookmarks
- ⌨️ **Keyboard shortcuts** — navigate hands-free
- 📱 **Fully responsive** — works on phones, tablets, and desktops
- 🌗 **Touch/swipe support** for mobile devices
- ⛶ **Fullscreen mode**

---

## 🚀 How to Use

### Option 1 — GitHub Pages (Hosted)

Simply open the live link:

```
https://[your-username].github.io/flipbook/
```

No installation required. Works in any modern browser.

### Option 2 — Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/[your-username]/flipbook.git
   cd flipbook
   ```

2. **Start a local server** (Python required)
   ```bash
   python -m http.server 8080
   ```

3. **Open in your browser**
   ```
   http://localhost:8080
   ```

> ⚠️ You must use a local server (not just open the file directly) because PDF.js requires HTTP to load files.

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `→` / `Space` | Next page |
| `←` | Previous page |
| `+` / `=` | Zoom in |
| `-` | Zoom out |
| `F` | Toggle fullscreen |
| `T` | Toggle thumbnails |
| `Home` | First page |
| `End` | Last page |

---

## 🛠️ Tech Stack

| Library | Version | Purpose |
|---------|---------|---------|
| [PDF.js](https://github.com/mozilla/pdf.js) | 3.11.174 | PDF rendering to canvas |
| [PageFlip.js](https://github.com/Nodlik/StPageFlip) | 2.0.7 | Flip animation engine |

Both libraries are loaded via CDN — no `npm install` needed.

---

## 📁 Project Structure

```
flipbook/
└── index.html      # Entire app — self-contained single file
```

---

## 👤 Credits

Created by **Sayed Ifti Ahmed**

---

## 📄 License

MIT — free to use, modify, and distribute.
