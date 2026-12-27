# QR Studio — Trình tạo mã QR 100% Client-side

![React](https://img.shields.io/badge/React-18.2.0-61DAFB?style=flat-square&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-4.4.5-646CFF?style=flat-square&logo=vite&logoColor=white)
![qrcode](https://img.shields.io/badge/qrcode-1.5.3-0F766E?style=flat-square)
![ESLint](https://img.shields.io/badge/ESLint-8.45.0-4B32C3?style=flat-square&logo=eslint&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Client-Side](https://img.shields.io/badge/Architecture-100%25_Client--Side-0F172A?style=flat-square)

**QR Studio** (tên hiển thị: *QR Studio — Pro Max QR Code Generator*) là ứng dụng web tạo và tùy biến mã QR hoạt động **100% ở phía trình duyệt (client-side)** bằng React và Vite. Ứng dụng hỗ trợ 7 định dạng dữ liệu, tùy biến hình học module và góc định vị (finder eyes), chèn logo/sticker trung tâm, kiểm tra độ tương phản quét theo thời gian thực, và xuất ảnh **PNG độ phân giải cao** lẫn **SVG vector**.

> [!IMPORTANT]
> **Lưu ý quan trọng về tên gọi cũ:** Mặc dù repository trước đây có tên `AI_QR_CODE` (và `package.json` còn giữ tên `ai-qr-code-generator`, thư mục `design-system/ai-qr-studio/`), **dự án hoàn toàn KHÔNG tích hợp bất kỳ AI API, mô hình AI hay backend server nào**. Mọi thao tác mã hóa, dựng Canvas/SVG, kiểm tra độ tương phản và lưu lịch sử đều chạy cục bộ trên trình duyệt người dùng.

---

## Mục lục

- [Tính năng nổi bật](#tính-năng-nổi-bật)
- [Tech Stack](#tech-stack)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Yêu cầu hệ thống & Cài đặt nhanh](#yêu-cầu-hệ-thống--cài-đặt-nhanh)
- [Biến môi trường](#biến-môi-trường)
- [Scripts & Kiểm tra chất lượng mã nguồn](#scripts--kiểm-tra-chất-lượng-mã-nguồn)
- [Tối ưu hóa & Hệ thống thiết kế](#tối-ưu-hóa--hệ-thống-thiết-kế)
- [Ghi chú & Giới hạn đã biết](#ghi-chú--giới-hạn-đã-biết)
- [Tác giả](#tác-giả)

---

## Tính năng nổi bật

### 1. Nội dung & Định dạng dữ liệu (`ContentTypeTabs.jsx`, `ContentForm.jsx`, `qrValidation.js`)
- Hỗ trợ **7 định dạng QR có cấu trúc** (điều hướng tab bằng bàn phím theo chuẩn WAI-ARIA `ArrowLeft`/`ArrowRight`/`Home`/`End`):
  - **URL**: tự động thêm tiền tố `https://` nếu người dùng bỏ qua.
  - **Text**: văn bản tự do hoặc payload tùy chỉnh (giới hạn `MAX_QR_LENGTH = 2000` ký tự).
  - **WiFi**: hỗ trợ `WPA`, `WEP`, `nopass` (mạng mở), cờ mạng ẩn (`H:true;`) và escape ký tự đặc biệt.
  - **Email**: tạo URI `mailto:` kèm `subject` và `body`.
  - **Phone**: tạo URI `tel:`.
  - **SMS**: tạo URI `sms:<number>:<message>`.
  - **Location**: tạo URI `geo:<lat>,<lng>`.
- Tích hợp **mẫu nhanh (quick templates)**, dán nhanh từ clipboard (`Paste`), xóa nhanh nội dung đang nhập và hiển thị chuỗi payload đã mã hóa.

### 2. Tùy biến giao diện & hình học QR (`StyleCustomizer.jsx`, `FrameAdvancedPanel.jsx`, `qrRenderer.js`)
- **6 bộ màu mẫu (presets)**: *Swiss Noir*, *Studio Teal*, *Deep Indigo*, *Forest Pine*, *Warm Terracotta*, *Obsidian Dark*.
- Tùy chỉnh màu tiền cảnh/nền qua color picker hoặc mã HEX (hỗ trợ cả dạng 3 và 6 ký tự) kèm nút **hoán đổi màu (swap)**.
- **4 kiểu module dữ liệu (`dotStyle`)**: `square` (Classic), `rounded`, `dots`, `diamond`.
- **3 kiểu mắt định vị (`eyeStyle`)**: `square` (Sharp), `rounded`, `circle`.
- **4 mức sửa lỗi (Error Correction Level)**: `L` (7%), `M` (15%), `Q` (25%), `H` (30% — mặc định và khuyến nghị khi chèn logo).
- Thanh trượt **Quiet Zone Margin**: từ `1` đến `6` (mặc định `2`).
- **Khung chú thích bên dưới (Bottom Caption Frame)**: bật/tắt nhãn dạng pill tối đa 28 ký tự (mặc định `SCAN ME`) kèm 6 gợi ý nhanh (`SCAN ME`, `VISIT WEBSITE`, `FREE WIFI`, `VIEW MENU`, `CONTACT US`, `PAY HERE`).

### 3. Chèn Logo & Sticker trung tâm (`LogoStudio.jsx`, `memeCollection.js`, `imageLoader.js`)
- **31 sticker có sẵn** trong `src/img/` (chế độ hiển thị gọn 14 ảnh ban đầu, mở rộng xem đủ 31, có nút chọn ngẫu nhiên `Randomize`).
- **Tải ảnh từ máy tính** (hỗ trợ kéo-thả, kiểm tra định dạng `image/*`, giới hạn `5 MB`, đọc qua `FileReader`).
- **Tải ảnh từ URL ngoài** (thử tải trực tiếp với `crossOrigin = "anonymous"` và fallback qua CORS proxy `https://api.allorigins.win/raw?url=...`, timeout 8 giây và kiểm tra MIME `image/*`).
- Tùy chỉnh **tỉ lệ logo** (`0.14`–`0.28`, mặc định `0.22`), **mặt nạ cắt** (`circle` / `rounded`) và **vòng halo trống (Clean Quiet Halo)** giúp không bị chấm QR đè sát sau logo.
- Tự động nâng mức sửa lỗi lên `H` khi người dùng chèn logo (nếu đang ở mức `L` hoặc `M`).

### 4. Kiểm tra khả năng quét, Xuất file & Lịch sử cục bộ (`QRPreviewStage.jsx`, `ScanZoomModal.jsx`, `storage.js`)
- **Phân tích khả năng quét trực tiếp (`evaluateScannability`)**:
  - Tính tỉ lệ tương phản dựa trên độ sáng tương đối (`getContrastRatio`).
  - Cảnh báo khi tương phản `< 3.0:1` (`poor`), `< 4.5:1` hoặc **đảo màu** (foreground sáng hơn background — `warning`), hoặc khi chèn logo kèm ECC `L`/`M` (kèm nút nâng nhanh lên `H`).
- Hiển thị thông số telemetry: loại nội dung nhận diện được, tỉ lệ tương phản và kích thước ma trận QR (ví dụ `29×29`).
- **Xuất ảnh PNG độ phân giải cao**: `512px` (Web), `1024px` (HD), `2048px` (Print) qua offscreen canvas. Trên in-app browser (Facebook, Instagram, TikTok, Zalo, Messenger, MoMo, VNPay, LINE, WeChat), ứng dụng ưu tiên `navigator.share` trước khi fallback sang thẻ `<a>` tải xuống.
- **Xuất SVG vector độc lập** (nhúng logo dạng data URL và caption frame nếu bật).
- **Sao chép ảnh PNG vào clipboard** (`ClipboardItem`), sao chép chuỗi payload, và mở **chế độ phóng to kiểm tra quét (`ScanZoomModal`)**.
- **Lịch sử gần đây**: lưu trong `localStorage` với khóa `ai_qr_studio_history_v1` (tối đa `8` mục, tự chống trùng lặp), cho phép khôi phục cấu hình, xóa từng mục hoặc xóa toàn bộ.
- **Đa ngôn ngữ & Giao diện**: song ngữ **Tiếng Việt (`vi`) / Tiếng Anh (`en`)** và chế độ **Light / Dark** (tự nhận diện theo trình duyệt và lưu vào `localStorage`).

---

## Tech Stack

| Thành phần | Công nghệ / Thư viện | Phiên bản (`package.json`) | Ghi chú |
| --- | --- | --- | --- |
| UI Framework | React / React DOM | `^18.2.0` | Functional components, Hooks, Context API |
| Build Tool | Vite | `^4.4.5` | `@vitejs/plugin-react` `^4.0.3` |
| QR Engine | `qrcode` | `^1.5.3` | Tạo ma trận QR (`QRCode.create`), dựng Canvas & SVG tùy biến |
| Icons | `lucide-react` | `^0.263.1` | Hệ thống icon SVG nét mảnh thống nhất |
| Styling | CSS Custom Properties | Built-in | Design tokens (`src/styles/tokens.css`), Light/Dark theme |
| Fonts | `Be Vietnam Pro`, `JetBrains Mono` | Google Fonts | Tải trong `index.html` |
| Linting | ESLint | `^8.45.0` | Kèm `eslint-plugin-react`, `react-hooks`, `react-refresh` |
| Dependencies khác | `file-saver` | `^2.0.5` | Có khai báo trong `package.json` (xem mục giới hạn) |

---

## Cấu trúc thư mục

```text
qr-studio/
├── design-system/
│   └── ai-qr-studio/
│       ├── MASTER.md                 # Đặc tả thiết kế Bento Grid, color tokens WCAG & interaction contract
│       └── tokens.css                # Token màu sắc / khoảng cách gốc của design system
├── src/
│   ├── assets/
│   │   └── memeCollection.js         # Danh sách 31 sticker tích hợp sẵn + hàm pickRandomSticker
│   ├── components/
│   │   ├── ContentForm.jsx           # Form nhập liệu cho 7 định dạng + templates + Paste/Clear
│   │   ├── ContentTypeTabs.jsx       # Thanh chuyển tab loại nội dung chuẩn WAI-ARIA
│   │   ├── FrameAdvancedPanel.jsx    # Bật/tắt khung chú thích, mức sửa lỗi ECC (L/M/Q/H), quiet zone
│   │   ├── Header.jsx                # Thanh tiêu đề, nút chuyển Light/Dark và EN/VI
│   │   ├── LogoStudio.jsx            # Chọn sticker, kéo-thả upload ảnh, tải từ URL, shape & halo
│   │   ├── MobilePreviewBar.jsx      # Thanh xem trước dính (sticky) trên màn hình <= 1024px
│   │   ├── QRCodeGenerator.jsx       # State & orchestration chính của ứng dụng
│   │   ├── QrPatternIcons.jsx        # SVG minh họa thu nhỏ cho kiểu module & mắt định vị
│   │   ├── QRPreviewStage.jsx        # Khung xem trước trực tiếp, telemetry, xuất PNG/SVG/clipboard
│   │   ├── RecentHistory.jsx         # Danh sách lịch sử xuất QR lưu trên localStorage
│   │   ├── ScanZoomModal.jsx         # Modal phóng to để quét thử bằng điện thoại
│   │   ├── StyleCustomizer.jsx       # Color presets, color picker, HEX input, swap & pattern picker
│   │   └── ToastContainer.jsx        # Vùng thông báo toast (aria-live="polite")
│   ├── contexts/
│   │   └── ThemeContext.jsx          # Quản lý theme (light/dark) và ngôn ngữ (en/vi)
│   ├── img/                          # 31 ảnh PNG sticker đóng gói sẵn
│   ├── styles/
│   │   └── tokens.css                # CSS custom properties sử dụng trực tiếp trong app
│   ├── utils/
│   │   ├── imageLoader.js            # Nhận diện in-app browser, đọc file upload, tải URL ảnh (+ CORS fallback)
│   │   ├── qrRenderer.js             # Engine dựng Canvas (có logo/halo/frame) & SVG vector
│   │   ├── qrValidation.js           # Builder payload, kiểm tra hợp lệ, tính contrast & scannability
│   │   ├── storage.js                # CRUD lịch sử QR trên localStorage (tối đa 8 mục)
│   │   └── translations.js           # Từ điển song ngữ Anh – Việt
│   ├── App.jsx                       # Root layout với ThemeProvider & skip-link
│   ├── index.css                     # Stylesheet toàn cục & responsive layout
│   └── main.jsx                      # Điểm khởi chạy React
├── index.html                        # HTML shell, favicon SVG inline, script chống chớp theme
├── package.json                      # Scripts và dependencies
├── PERFORMANCE_OPTIMIZATIONS.md      # Tài liệu ghi chép các tối ưu hóa UI/CSS/mobile
└── vite.config.js                    # Cấu hình Vite (dev: 5173, preview: 4173, build: dist)
```

---

## Yêu cầu hệ thống & Cài đặt nhanh

### Yêu cầu
- **Node.js** `>= 16` (khuyến nghị `18` hoặc `20+` tương thích Vite 4)
- **npm** đi kèm Node.js

### Các bước chạy cục bộ

```bash
# 1. Clone repository
git clone https://github.com/nhdinhdev03/qr-studio.git
cd qr-studio

# 2. Cài đặt dependencies
npm install

# 3. Chạy server phát triển (mặc định mở tại http://localhost:5173)
npm run dev
```

Để build bản production và xem trước cục bộ:

```bash
npm run build
npm run preview
```

---

## Biến môi trường

Ứng dụng hoạt động **100% client-side** và **không yêu cầu bất kỳ biến môi trường hay API key nào**.

---

## Scripts & Kiểm tra chất lượng mã nguồn

Các lệnh được định nghĩa trong `package.json`:

| Lệnh | Mô tả |
| --- | --- |
| `npm run dev` | Khởi chạy Vite dev server tại cổng `5173` (`host: true`, tự mở trình duyệt) |
| `npm run build` | Đóng gói bản production vào thư mục `dist/` |
| `npm run preview` | Chạy server xem trước thư mục `dist/` tại cổng `4173` |
| `npm run lint` | Chạy ESLint kiểm tra `js`/`jsx` với cờ `--report-unused-disable-directives --max-warnings 0` |

> [!NOTE]
> Dự án hiện **chưa có bộ unit test / E2E test tự động** (không có Vitest/Jest/Playwright trong `package.json`).

---

## Tối ưu hóa & Hệ thống thiết kế

- **`PERFORMANCE_OPTIMIZATIONS.md`**: ghi nhận các tối ưu GPU (`transform: translateZ(0)`, `will-change`), transition theo easing curve, touch target `>= 44px` trên mobile, CSS containment, hỗ trợ `prefers-reduced-motion` / `prefers-contrast: high` / `prefers-color-scheme: dark`, và memoization trong React.
- **`design-system/ai-qr-studio/MASTER.md`**: mô tả hệ thống thiết kế Bento Box Grid kết hợp Swiss Minimalism, bảng màu semantic tokens (Light *Swiss Studio Paper* & Dark *Studio Obsidian*), tỷ lệ tương phản WCAG AA+, typography `Be Vietnam Pro` + `JetBrains Mono` và các quy ước accessibility.

---

## Ghi chú & Giới hạn đã biết

- **Không có AI thực sự**: Tên repository cũ là `AI_QR_CODE` (và một số tên file/package nội bộ vẫn còn tiền tố `ai-`), nhưng ứng dụng hoàn toàn không gọi API AI hay mô hình tạo ảnh nghệ thuật QR bằng AI.
- **CORS khi tải logo từ URL ngoài**: Nếu máy chủ ảnh bên thứ ba chặn CORS, `imageLoader.js` sẽ fallback qua proxy công khai `https://api.allorigins.win/raw?url=...` (có timeout 8 giây). Trong môi trường không có internet hoặc proxy bị chặn/giới hạn tần suất, việc tải logo từ URL có thể thất bại; tải file ảnh cục bộ vẫn hoạt động bình thường.
- **Font chữ**: Google Fonts (`Be Vietnam Pro`, `JetBrains Mono`) được nạp từ CDN trong `index.html`; khi offline trình duyệt sẽ fallback về font hệ thống.
- **Thư viện chưa dùng**: `file-saver` (`^2.0.5`) được khai báo trong `package.json` nhưng hiện không được import trong `src/` (việc tải xuống dùng `Blob` / data URL với thẻ `<a>` và `navigator.share`).
- **Hạn chế của `localStorage`**: Lịch sử tối đa 8 mục được lưu cục bộ trên trình duyệt hiện tại và **không lưu lại dữ liệu ảnh logo** (chỉ lưu nội dung, màu sắc, kiểu dot/eye, mức ECC, margin và frame).
- **Quét thử in-app browser / clipboard**: Chức năng dán/sao chép clipboard yêu cầu ngữ cảnh bảo mật (`https://` hoặc `localhost`) và quyền trình duyệt hỗ trợ `ClipboardItem`.

---

## Tác giả

**Nguyễn Hoàng Dinh** — [@nhdinhdev03](https://github.com/nhdinhdev03)
