<h1 align="center">🏝️ Karimunjawa Travel Admin Dashboard</h1>

<p align="center">
  Dashboard Admin Travel modern, responsif, dan performa tinggi untuk pengelolaan bisnis tur & reservasi Karimunjawa.
  Aplikasi ini dibangun menggunakan arsitektur <b>Frontend-Only (Vue 3 + Vite)</b> dengan desain antarmuka <i>ultra-premium</i>, visualisasi data interaktif, serta responsivitas penuh dari layar HP hingga Desktop.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Vue.js-3.5-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white" alt="Vue 3" />
  <img src="https://img.shields.io/badge/Vite-7.3-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/TypeScript-5.9-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Shadcn_Vue-000000?style=for-the-badge&logo=shadcnui&logoColor=white" alt="Shadcn Vue" />
</p>

<hr />

## ✨ Fitur Utama (Key Features)

- **📱 Responsivitas Sempurna (Mobile-First & Adaptive)**:
  - **Desktop**: Grid multi-kolom penuh dengan Sidebar interaktif.
  - **Tablet**: Auto-collapse Sidebar (`w-20`) secara cerdas saat dimensi layar `<1024px`.
  - **Mobile**: Off-canvas Hamburger drawer lengkap dengan backdrop overlay transparan.
- **📊 Visualisasi Data & KPI Dashboard**:
  - Ringkasan statistik pendapatan, pemesanan, dan grafik tren interaktif menggunakan `ApexCharts`.
  - Widget aktivitas terbaru, pemesanan populer, dan aksi cepat (*Quick Actions*).
- **🗂️ Manajemen Pemesanan (Bookings)**:
  - Tabel interaktif dengan filter pencarian dan status (Confirmed, Pending, Cancelled).
  - Modal Form Sheet untuk tambah/edit data booking secara reaktif.
- **👥 Manajemen Pelanggan (Customers)**:
  - Manajemen basis data pelanggan lengkap dengan filter status (*Active*, *VIP*, *Inactive*) dan dialog detail profil.
- **🗺️ Katalog Destinasi Travel (Destinations)**:
  - Grid card estetis (*Floating Image aesthetic*) untuk mengelola destinasi dan paket perjalanan Karimunjawa.
- **💳 Riwayat & Transaksi Pembayaran (Payments)**:
  - Pelacakan arus transaksi keuangan, status pembayaran, serta ringkasan total pendapatan.
- **📈 Analitik Performa Bisnis (Analytics)**:
  - Analisis mendalam perkembangan bisnis, performa pemasaran, dan tren pengunjung.
- **⚙️ Halaman Pengaturan (Settings)**:
  - Pengaturan informasi agensi travel, preferensi notifikasi, dan keamanan sesi.
- **❓ Pusat Bantuan & Support (Help & Support)**:
  - FAQ interaktif dengan fitur pencarian cepat serta formulir kirim tiket kendala teknis.
- **👤 Profil Admin (Profile)**:
  - Kelola identitas akun admin, perbarui password, dan lihat riwayat aktivitas login.
- **🚫 Halaman Error 404 Custom (NotFound)**:
  - Halaman 404 modern dengan efek *ambient glow*, instruksi navigasi, dan pengalihan otomatis (*catch-all route*).

---

## 🛠️ Tech Stack & Libraries

### Core Framework & Build Tools
- **Framework**: [Vue 3](https://vuejs.org/) (Composition API & `<script setup>`)
- **Language**: [TypeScript](https://www.typescriptlang.org/) (Strict typing, `noEmit: true`)
- **Build Tool / Bundler**: [Vite 7](https://vitejs.dev/) (Instant HMR & fast build)
- **Router**: [Vue Router 4](https://router.vuejs.org/)

### UI & Styling System
- **CSS Framework**: [Tailwind CSS 3](https://tailwindcss.com/)
- **UI Components**: [Shadcn Vue](https://www.shadcn-vue.com/) & [Reka UI](https://reka-ui.com/)
- **Utility Classes**: `clsx`, `tailwind-merge`, `class-variance-authority` (cva)
- **Icons**: [Lucide Vue Next](https://lucide.dev/)
- **Animation Utilities**: `tailwindcss-animate`, `@vueuse/core`

### Data & Visualization
- **Charts**: [Vue3 ApexCharts](https://apexcharts.com/) & ApexCharts
- **Data Table**: [TanStack Table Vue](https://tanstack.com/table/v8)
- **Mock Data**: Tersimpan pada file JSON terstruktur di `src/data/`

---

## 📂 Struktur Direktori (_Project Structure_)

```text
Dashboard-karimunjawa-travel/
├── public/                 # Asset statis publik (logo, favicon, gambar)
├── src/
│   ├── assets/             # Asset gambar & SVG pattern dekoratif
│   ├── components/         # Komponen UI modular
│   │   ├── analytics/      # Grafik & statistik analitik
│   │   ├── bookings/       # Tabel, form, & dialog pemesanan
│   │   ├── customers/      # Tabel, form, & dialog pelanggan
│   │   ├── dashboard/      # Ringkasan KPI & widget utama
│   │   ├── Destinations/   # Grid katalog destinasi & paket tur
│   │   ├── layout/         # Header, Sidebar, dan Footer
│   │   ├── Payments/       # Ringkasan transaksi & tabel pembayaran
│   │   └── ui/             # Primitive UI Shadcn (Button, Card, Dialog, Toast, Table, dll)
│   ├── composables/        # Vue Composables reaktif (useAppToast.ts)
│   ├── data/               # Mock Dataset JSON (dashboard, bookings, customers, dll)
│   ├── layouts/            # Layout pembungkus aplikasi (AppLayout.vue)
│   ├── lib/                # Utility helpers (utils.ts dengan cn, formatCurrency, formatDate)
│   ├── pages/              # Halaman Navigasi Utama:
│   │   ├── Analytics.vue   # Halaman Analitik Performa
│   │   ├── Bookings.vue    # Halaman Kelola Pemesanan
│   │   ├── Customers.vue   # Halaman Kelola Pelanggan
│   │   ├── Dashboard.vue   # Halaman Ringkasan Utama
│   │   ├── Destinations.vue# Halaman Destinasi & Paket
│   │   ├── Login.vue        # Halaman Login Admin
│   │   ├── NotFound.vue     # Halaman Error 404 Custom
│   │   ├── Payments.vue     # Halaman Riwayat Transaksi
│   │   ├── Profile.vue      # Halaman Profil Admin
│   │   ├── Settings.vue     # Halaman Pengaturan Sistem
│   │   └── Support.vue      # Halaman Pusat Bantuan & FAQ
│   ├── router/             # Konfigurasi rute Vue Router & Catch-all 404
│   ├── services/           # Layanan autentikasi (auth.ts)
│   ├── App.vue             # Komponen Utama Root
│   ├── main.ts             # Entri utama TypeScript
│   └── style.css           # Stylesheet global Tailwind CSS
├── components.json         # Konfigurasi Shadcn Vue
├── index.html              # Entri HTML utama
├── package.json            # Daftar dependensi & script NPM
├── postcss.config.js       # Konfigurasi PostCSS
├── tailwind.config.js      # Konfigurasi Tema Tailwind CSS
├── tsconfig.app.json       # Konfigurasi TypeScript App (noEmit: true)
├── tsconfig.json           # Konfigurasi TypeScript Root & Path Alias (@/)
└── vite.config.ts          # Konfigurasi Bundler Vite & Module Resolution
```

---

## 🚀 Panduan Instalasi & Memulai (_Getting Started_)

### Prasyarat System
- **Node.js**: Versi `18.0.0` atau lebih baru
- **NPM**: Versi `9.0.0` atau lebih baru (bisa juga menggunakan `pnpm` / `yarn`)

### 1. Kloning Repositori & Masuk ke Direktori
```bash
git clone https://github.com/Dhiooonn/Dashboard-admin-travel-karimunjawa.git
cd Dashboard-admin-travel-karimunjawa
```

### 2. Instalasi Dependensi
Jalankan perintah berikut untuk menginstal seluruh dependensi paket:
```bash
npm install
```

### 3. Jalankan Server Pengembangan (Development Server)
```bash
npm run dev
```
Atau jika ingin membersihkan cache bundler secara menyeluruh:
```bash
npx vite --force
```

> Buka alamat URL yang tertera di terminal (biasanya `http://localhost:5173`) pada browser Anda.

### 4. Build untuk Produksi (Production Build)
Untuk mengompilasi dan mengoptimalkan aset aplikasi sebelum di-deploy:
```bash
npm run build
```

Untuk menguji pratinjau hasil build produksi secara lokal:
```bash
npm run preview
```

---

## 📄 Skrip NPM yang Tersedia

| Command | Fungsi |
| --- | --- |
| `npm run dev` | Menjalankan server pengembangan lokal dengan Vite HMR |
| `npm run build` | Melakukan Type-checking (`vue-tsc`) dan membangun bundle produksi ke `dist/` |
| `npm run preview` | Menjalankan server lokal pratinjau hasil build produksi |

---

## 📝 Lisensi & Hak Cipta
Hak Cipta © 2026 **Karimunjawa Travel Admin**. Dikembangkan untuk pengelolaan pariwisata Karimunjawa yang profesional dan responsif.
