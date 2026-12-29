# QR Studio — 100% Client-Side QR Code Generator

<p align="left">
  <img src="https://img.shields.io/badge/React-18.2.0-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 18.2.0" />
  <img src="https://img.shields.io/badge/Vite-4.4.5-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 4.4.5" />
  <img src="https://img.shields.io/badge/qrcode-1.5.3-0F766E?style=flat-square" alt="qrcode 1.5.3" />
  <img src="https://img.shields.io/badge/ESLint-8.45.0-4B32C3?style=flat-square&logo=eslint&logoColor=white" alt="ESLint 8.45.0" />
  <img src="https://img.shields.io/badge/Architecture-100%25%20Client--Side-0F172A?style=flat-square" alt="100% Client-Side" />
  <img src="https://img.shields.io/badge/License-MIT-10B981?style=flat-square" alt="License: MIT" />
</p>

**QR Studio** (*QR Studio — Pro Max QR Code Generator*) is a **100% browser-based** QR code generator and customizer built with **React** and **Vite**. It supports 7 structured data formats, customizable module and finder-eye geometry, center logo/sticker overlays, live scan-contrast telemetry, bilingual EN/VI UI, Light/Dark mode, and high-resolution **PNG** and **vector SVG** export.

- **Repository:** [nhdinhdev03/qr-studio](https://github.com/nhdinhdev03/qr-studio)

> [!IMPORTANT]
> **Note on legacy naming:** Although this repository was previously named `AI_QR_CODE` (and `package.json` retains `ai-qr-code-generator` alongside `design-system/ai-qr-studio/`), **this project does not integrate any AI API, AI model, or backend server.** All QR encoding, Canvas/SVG rendering, contrast analysis, and history storage run locally in the browser.

---

## Table of Contents

- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Scripts & Code Quality](#scripts--code-quality)
- [Design System & Performance](#design-system--performance)
- [Notes & Known Limitations](#notes--known-limitations)
- [Author](#author)

---

## Key Features

### 1. Structured Content & Data Formats (`ContentTypeTabs.jsx`, `ContentForm.jsx`, `qrValidation.js`)
- Supports **7 structured QR payload formats** with WAI-ARIA keyboard tab navigation (`ArrowLeft` / `ArrowRight` / `Home` / `End`):
  - **URL:** automatically prepends `https://` when omitted.
  - **Text:** free-form text or custom payloads (up to `MAX_QR_LENGTH = 2000` characters).
  - **WiFi:** supports `WPA`, `WEP`, and `nopass` (open networks), hidden network flag (`H:true;`), and special-character escaping.
  - **Email:** generates `mailto:` URIs with optional `subject` and `body`.
  - **Phone:** generates `tel:` URIs.
  - **SMS:** generates `sms:<number>:<message>` URIs.
  - **Location:** generates `geo:<lat>,<lng>` URIs.
- Includes **quick templates**, one-click **Paste** from clipboard, quick clear, and a live preview of the encoded payload string.

### 2. Visual & Geometric Customization (`StyleCustomizer.jsx`, `FrameAdvancedPanel.jsx`, `qrRenderer.js`)
- **6 curated color presets:** *Swiss Noir*, *Studio Teal*, *Deep Indigo*, *Forest Pine*, *Warm Terracotta*, and *Obsidian Dark*.
- Foreground and background customization via native color picker or HEX input (3- or 6-character format) with a one-click **swap colors** action.
- **4 data module styles (`dotStyle`):** `square` (Classic), `rounded`, `dots`, and `diamond`.
- **3 finder-eye styles (`eyeStyle`):** `square` (Sharp), `rounded`, and `circle`.
- **4 error correction levels (ECC):** `L` (7%), `M` (15%), `Q` (25%), and `H` (30% — default and recommended when embedding a logo).
- **Quiet Zone Margin slider:** adjustable from `1` to `6` (default `2`).
- **Bottom Caption Frame:** optional pill-style label up to 28 characters (default `SCAN ME`) with 6 quick presets (`SCAN ME`, `VISIT WEBSITE`, `FREE WIFI`, `VIEW MENU`, `CONTACT US`, `PAY HERE`).

### 3. Center Logo & Sticker Studio (`LogoStudio.jsx`, `memeCollection.js`, `imageLoader.js`)
- **31 bundled stickers** in `src/img/` (compact initial view of 14 items with expand-all toggle and `Randomize` button).
- **Local image upload:** drag-and-drop or file picker (`image/*`, `5 MB` limit, read via `FileReader`).
- **External image URL loader:** attempts direct load with `crossOrigin = "anonymous"`, falls back to `https://api.allorigins.win/raw?url=...` with an 8-second timeout and `image/*` MIME validation.
- Adjustable **logo scale** (`0.14`–`0.28`, default `0.22`), **mask shape** (`circle` / `rounded`), and **Clean Quiet Halo** to keep data modules clear of the logo.
- Automatically upgrades ECC to `H` when adding a logo if currently set to `L` or `M`.

### 4. Scannability Check, Export & Local History (`QRPreviewStage.jsx`, `ScanZoomModal.jsx`, `storage.js`)
- **Live Scannability Analyzer (`evaluateScannability`):**
  - Calculates relative-luminance contrast ratio (`getContrastRatio`).
  - Flags contrast `< 3.0:1` (`poor`), `< 4.5:1` or **inverted colors** (foreground lighter than background — `warning`), and logo usage with ECC `L`/`M` (with a one-click fix to `H`).
- Displays live telemetry: detected content type, contrast ratio, and QR matrix dimensions (e.g., `29x29`).
- **High-resolution PNG export:** `512px` (Web), `1024px` (HD), and `2048px` (Print) via offscreen Canvas. Inside mobile in-app browsers (Facebook, Instagram, TikTok, Zalo, Messenger, MoMo, VNPay, LINE, WeChat), prefers `navigator.share` before falling back to `<a download>`.
- **Standalone vector SVG export** (embeds logo data URL and caption frame when enabled).
- **Copy PNG to clipboard** (`ClipboardItem`), copy raw payload string, and open **Scan Zoom Modal** (`ScanZoomModal`) for quick phone testing.
- **Recent History:** persisted in `localStorage` under `ai_qr_studio_history_v1` (up to `8` deduplicated items) with restore, per-item delete, and clear-all controls.
- **Bilingual & Theme Support:** English (`en`) / Vietnamese (`vi`) toggle and Light / Dark mode (auto-detected from system preferences and persisted to `localStorage`).

---

## Tech Stack

| Layer | Technology / Package | Version (`package.json`) | Notes |
| :--- | :--- | :--- | :--- |
| **UI Framework** | React / React DOM | `^18.2.0` | Functional components, Hooks, Context API |
| **Build Tool** | Vite | `^4.4.5` | `@vitejs/plugin-react` `^4.0.3` |
| **QR Engine** | `qrcode` | `^1.5.3` | Matrix generation (`QRCode.create`), custom Canvas & SVG renderers |
| **Icons** | `lucide-react` | `^0.263.1` | Consistent crisp SVG icons |
| **Styling** | CSS Custom Properties | Built-in | Semantic tokens (`src/styles/tokens.css`), Light/Dark themes |
| **Typography** | `Be Vietnam Pro`, `JetBrains Mono` | Google Fonts | Loaded via `index.html` |
| **Linting** | ESLint | `^8.45.0` | With `react`, `react-hooks`, and `react-refresh` plugins |
| **Other Dependencies** | `file-saver` | `^2.0.5` | Declared in `package.json` (currently unused; see limitations) |

---

## Project Structure

```text
qr-studio/
├── design-system/
│   └── ai-qr-studio/
│       ├── MASTER.md                 # Bento Grid spec, WCAG color tokens & interaction contract
│       └── tokens.css                # Source design system tokens
├── src/
│   ├── assets/
│   │   └── memeCollection.js         # 31 bundled sticker registry + pickRandomSticker helper
│   ├── components/
│   │   ├── ContentForm.jsx           # Input forms for 7 payload types + templates + Paste/Clear
│   │   ├── ContentTypeTabs.jsx       # WAI-ARIA keyboard-accessible content-type tabs
│   │   ├── FrameAdvancedPanel.jsx    # Caption frame, ECC (L/M/Q/H), and quiet zone controls
│   │   ├── Header.jsx                # Header bar with Light/Dark and EN/VI toggles
│   │   ├── LogoStudio.jsx            # Sticker picker, drag-drop upload, URL loader, mask & halo
│   │   ├── MobilePreviewBar.jsx      # Sticky preview bar for viewports <= 1024px
│   │   ├── QRCodeGenerator.jsx       # Primary state & orchestration container
│   │   ├── QrPatternIcons.jsx        # Miniature SVG previews for dot & finder-eye patterns
│   │   ├── QRPreviewStage.jsx        # Live preview, telemetry, PNG/SVG/clipboard export
│   │   ├── RecentHistory.jsx         # localStorage-backed recent export list
│   │   ├── ScanZoomModal.jsx         # Enlarged modal for phone scan testing
│   │   ├── StyleCustomizer.jsx       # Color presets, picker, HEX input, swap & pattern picker
│   │   └── ToastContainer.jsx        # Accessible toast region (aria-live="polite")
│   ├── contexts/
│   │   └── ThemeContext.jsx          # Theme (light/dark) and language (en/vi) state
│   ├── img/                          # 31 bundled PNG sticker assets
│   ├── styles/
│   │   └── tokens.css                # Active CSS custom properties
│   ├── utils/
│   │   ├── imageLoader.js            # In-app browser detection, file reader, URL loader (+ CORS fallback)
│   │   ├── qrRenderer.js             # Custom Canvas (logo/halo/frame) & vector SVG renderer
│   │   ├── qrValidation.js           # Payload builders, validation, contrast & scannability engine
│   │   ├── storage.js                # localStorage history CRUD (max 8 entries)
│   │   └── translations.js           # EN / VI translation dictionary
│   ├── App.jsx                       # Root layout with ThemeProvider & skip link
│   ├── index.css                     # Global stylesheet & responsive rules
│   └── main.jsx                      # React entry point
├── index.html                        # HTML shell, inline SVG favicon, no-flash theme script
├── package.json                      # Scripts & dependencies
├── PERFORMANCE_OPTIMIZATIONS.md      # UI, CSS, and mobile performance notes
└── vite.config.js                    # Vite config (dev: 5173, preview: 4173, build: dist)
```

---

## Getting Started

### Prerequisites
- **Node.js** `>= 16` (`18` or `20+` recommended for Vite 4)
- **npm** (bundled with Node.js)

### Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/nhdinhdev03/qr-studio.git
cd qr-studio

# 2. Install dependencies
npm install

# 3. Start the dev server (defaults to http://localhost:5173)
npm run dev
```

Build and preview the production bundle:

```bash
npm run build
npm run preview
```

---

## Environment Variables

This application is **100% client-side** and requires **no environment variables or API keys**.

---

## Scripts & Code Quality

Defined in `package.json`:

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts Vite dev server on port `5173` (`host: true`, auto-opens browser) |
| `npm run build` | Builds the production bundle into `dist/` |
| `npm run preview` | Serves `dist/` locally on port `4173` |
| `npm run lint` | Runs ESLint on `js`/`jsx` with `--report-unused-disable-directives --max-warnings 0` |

> [!NOTE]
> No automated unit or E2E test suite (Vitest/Jest/Playwright) is currently configured in `package.json`.

---

## Design System & Performance

- **`PERFORMANCE_OPTIMIZATIONS.md`:** Documents GPU compositing (`transform: translateZ(0)`, `will-change`), easing curves, `>= 44px` mobile touch targets, CSS containment, `prefers-reduced-motion` / `prefers-contrast: high` / `prefers-color-scheme: dark` media queries, and React memoization.
- **`design-system/ai-qr-studio/MASTER.md`:** Defines the Swiss Minimalism + Bento Grid layout, semantic color tokens (Light *Swiss Studio Paper* & Dark *Studio Obsidian*), WCAG AA+ contrast ratios, `Be Vietnam Pro` + `JetBrains Mono` typography, and accessibility conventions.

---

## Notes & Known Limitations

- **No AI features:** Despite legacy `AI_QR_CODE` / `ai-` identifiers in internal naming, no AI APIs or generative QR models are used.
- **CORS on external logo URLs:** When third-party image hosts block CORS, `imageLoader.js` falls back to the public proxy `https://api.allorigins.win/raw?url=...` (8-second timeout). Offline environments or rate-limited proxies may prevent external URL imports; local file uploads continue to work without network access.
- **Web fonts:** `Be Vietnam Pro` and `JetBrains Mono` load from Google Fonts CDN in `index.html`; offline sessions fall back to system fonts.
- **Unused dependency:** `file-saver` (`^2.0.5`) is listed in `package.json` but is not currently imported in `src/` (downloads use `Blob` / data URLs with `<a download>` and `navigator.share`).
- **`localStorage` history scope:** Up to 8 recent entries are saved locally without embedding logo image data (only payload, colors, dot/eye styles, ECC level, margin, and caption frame settings).
- **Clipboard API requirements:** Pasting or copying PNG images requires a secure context (`https://` or `localhost`) and browser `ClipboardItem` support.

---

## Author

**Nguyen Hoang Dinh** — [@nhdinhdev03](https://github.com/nhdinhdev03)
