# SIRKULAR (Sistem Informasi Pendampingan & Pemantauan Sekolah Binaan)

> **Platform Web Terintegrasi berbasis Google Apps Script (GAS) & Modern Single-Page Application (SPA)**  
> Dirancang khusus untuk Pengawas Pembina SMK (**Aries Setyorini, S.Pd**) guna memantau progres **Sinkronisasi, Kolaborasi, Refleksi, Program Khas**, serta keterserapan lulusan **BMW (Bekerja, Melanjutkan, Wirausaha)** secara real-time, akuntabel, dan berbasis analisis kecerdasan buatan (*Dual-AI Architecture*).

---

## 🌟 Daftar Isi
- [Latar Belakang & Filosofi](#-latar-belakang--filosofi)
- [Fitur Utama & Modul](#-fitur-utama--modul)
- [Arsitektur Teknis](#-arsitektur-teknis)
- [Struktur Indikator & Rubrik Penilaian](#-struktur-indikator--rubrik-penilaian)
- [Skor & Formula Penilaian Resmi](#-skor--formula-penilaian-resmi)
- [Panduan Penggunaan Cepat](#-panduan-penggunaan-cepat)
- [Struktur Repositori](#-struktur-repositori)
- [Deployment & Pengujian](#-deployment--pengujian)

---

## 📖 Latar Belakang & Filosofi

Program **SIRKULAR** lahir dari kebutuhan pengawasan pendidikan vokasi yang modern, terukur, dan berkelanjutan. Pendampingan sekolah binaan tidak lagi sekadar inspeksi administratif, melainkan siklus pembinaan berkala sepanjang 12 bulan yang berpusat pada:
1. **Sinkronisasi**: Penyelarasan kurikulum kejuruan dengan DUDIKA, keterkaitan antarmapel, dan validasi dokumen ajar.
2. **Kolaborasi**: Pembelajaran berbasis proyek terpadu (PBL), kehadiran praktisi/guru tamu industri, dan pemanfaatan budaya kerja industri di sekolah.
3. **Refleksi**: Pembiasaan refleksi guru pasca-mengajar, diskusi komunitas belajar (Kombel), serta rencana tindak lanjut (RTL) nyata.
4. **Diferensiasi Vokasi**: Pengawalan program unggulan khas sekolah (misal: *Teaching Factory*, *Unit Produksi*, *Inkubator Wirausaha*) dan ketercapaian serapan lulusan BMW.

---

## 🚀 Fitur Utama & Modul

Aplikasi terdiri dari 4 modul utama dalam navigasi sidebar fixed yang responsif:

### 1. 🏠 Dashboard Eksekutif & Hero Atmosferik
- **Kartu Sapaan Dinamis (Greeting Card):** Menyapa otomatis menyesuaikan waktu (*Pagi, Siang, Sore, Malam*) lengkap dengan ilustrasi lanskap pemandangan vektor 2D gunung & pohon yang membentang penuh (*full-bleed*).
- **Animasi Three.js Suasana Langit:** Menampilkan siklus langit matahari/bulan dan bintang secara interaktif dan ringan.
- **Ringkasan KPI Utama:** Statistik instan jumlah sekolah aktif dibina, rata-rata ketercapaian wilayah, serta rekapitulasi data BMW.

### 2. 📊 Matriks Pemantauan 12 Bulan (SIRKULAR Engine)
- **Tabel 9 Indikator x 12 Bulan:** Grid pemantauan berkala dengan pewarnaan dinamis berbasis capaian skor.
- **Dual Input Mode:**
  - *Pilih Cepat 1–4*: Popover mini instan per sel untuk entri cepat dengan mouse.
  - *Siklus +1*: Klik berulang langsung menambahkan poin 1 s.d. 4 secara sirkular.
- **Navigasi Keyboard Penuh:** Navigasi sel menggunakan tombol arah panah (`↑`, `↓`, `←`, `→`), entri skor langsung via angka `1`, `2`, `3`, `4`, atau kosongkan sel via `0`/`Backspace`.
- **Slide-Over Detail Bulan:** Panel samping untuk mencatat keterangan umum bulanan, progres Program Khas, catatan reguler, serta catatan spesifik per indikator.
- **Optimistic UI & Auto-Sync Debounce (600ms):** Perubahan skor langsung ter-update di layar (0ms latency), disimpan di SWR snapshot lokal, dan dikirim secara micro-batch ke server tanpa *race condition*.

### 3. 🏫 Sekolah & Serapan Lulusan BMW
- **Master-Detail Directory (Option A):**
  - *Panel Kiri:* Direktori padat sekolah (54px per row) lengkap dengan pencarian cepat (*instant search*) dan filter pill (*Semua / Aktif / Arsip*).
  - *Panel Kanan:* Profil lengkap sekolah, Kepala Sekolah, NPSN, Program Khas, dan catatan program reguler, lengkap dengan aksi Edit, Arsip/Aktifkan, dan Hapus Permanen.
- **Pelacakan Data Tahunan BMW:**
  - Input jumlah siswa aktif per tingkat (Kelas X, XI, XII).
  - Statistik serapan lulusan BMW: Bekerja (B), Melanjutkan (M), dan Wirausaha (W) terhadap Total Lulusan.
  - Grafik batang komposisi persentase BMW interaktif dan tabel riwayat tahun ajaran tersimpan.
  - Dukungan multi-tahun ajaran (`2024/2025` s.d. `2030/2031`).

### 4. 📈 Paparan Akhir Tahun & Dual-AI Studio
- **Tab 1: Tren & Posisi Capaian:** Visualisasi grafik tren bulanan, posisi klaster sekolah, dan indikator prioritas intervensi.
- **Tab 2: Rekapitulasi Sekolah:** Tabel komprehensif seluruh sekolah binaan dengan filter kategori predikat dan pencarian instan.
- **Tab 3: Analisis Strategis Dual-AI:**
  - Toolbar terstruktur 2 baris: Pilihan tingkat analisis (*Lintas Sekolah Eksekutif, Tahunan Sekolah, Bulanan Sekolah*) dan selektor target sekolah/bulan.
  - Failover cerdas antara **Google Gemini** (Gemini 2.5 Flash) dan **Groq Llama 3.3 70B Versatile** untuk menghasilkan ringkasan eksekutif, diagnosis 3 aspek, evaluasi program khas, dan rekomendasi RTL konkret.
- **Export Excel Komprehensif (.xlsx Multi-Sheet):**
  - Dihasilkan secara client-side via generator OpenXML murni (PKZIP/OOXML) tanpa pustaka eksternal berat.
  - Terdiri dari 3 lembar kerja: *Rekapitulasi Wilayah*, *Capaian Matriks Bulanan*, dan *Serapan Lulusan BMW*.
  - Sanitasi formula otomatis mencegah kerentanan *Formula / CSV Injection*.
- **Cetak Laporan Resmi A4 Landscape (PDF):** Format cetak dokumen berstandar dinas dengan kop resmi, tabel matriks, data BMW, dan blok tanda tangan pengawas pembina & kepala sekolah.

---

## 🏗️ Arsitektur Teknis

```
┌────────────────────────────────────────────────────────┐
│               Frontend SPA (Vite + SingleFile)         │
│  - TypeScript 5.7 (Strict Type Safety, No Any/Ignore)  │
│  - Vanilla Reactive Store + SWR LocalStorage Cache     │
│  - CSS Modern (CSS Variables, Flexbox/Grid, Responsive)│
│  - Three.js WebGL Engine (Hero Ambient Atmosphere)     │
│  - SweetAlert2 & Custom Toast System                   │
└───────────────────────────┬────────────────────────────┘
                            │ RPC Single-Flight Batches (POST)
                            ▼
┌────────────────────────────────────────────────────────┐
│            Google Apps Script Backend (Code.js)        │
│  - HTMLService Web App Gateway                         │
│  - Zod Schema Validation & Input Sanitization          │
│  - LockService (Atomic Concurrency Control)            │
│  - CacheService + Spreadsheet Database Layer           │
│  - Dual-AI Provider Failover (Gemini / Groq APIs)      │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│               Google Sheets Database                   │
│  - Sheet 'SEKOLAH'       - Sheet 'MONITORING_BULANAN'  │
│  - Sheet 'STATISTIK_BMW' - Sheet 'ANALISIS_AI'         │
│  - Sheet 'PENGATURAN'                                  │
└────────────────────────────────────────────────────────┘
```

### Standar Rekayasa & Keamanan
1. **Strict TypeScript & Zero Escape Hatches:** Seluruh kode bebas dari `as any`, `as unknown as`, `// @ts-ignore`, dan `// @ts-expect-error`. Validasi tipe memanfaatkan Zod dan type narrowing murni.
2. **Anti-Slop Design:** Menolak estetika template generik AI (tanpa gradien ungu-biru murahan, tanpa glassmorphism berlebihan, layout adaptif, kontras warna AA/AAA, dan tipografi berbobot profesional).
3. **Optimistic Locking (`rowVersion`):** Setiap pembaharuan data diverifikasi berdasarkan nomor versi baris untuk mencegah penumpukan data dari sesi bersamaan.

---

## 📋 Struktur Indikator & Rubrik Penilaian

Matriks bulanan memantau 9 indikator inti yang terbagi dalam 3 aspek:

| Aspek | Kode | Indikator | Fokus Pembinaan |
|---|---|---|---|
| **1. Sinkronisasi** | `1.1` | Penyelarasan Kurikulum dengan DUDIKA | Keselarasan CP/TP/UKK dengan standar industri |
| | `1.2` | Sinkronisasi Lintas Mata Pelajaran | Integrasi proyek mapel umum, kejuruan & kokurikuler |
| | `1.3` | Validasi Dokumen Pembelajaran | Kelayakan modul ajar berbasis industri |
| **2. Kolaborasi** | `2.1` | Pembelajaran Berbasis Proyek Lintas Mapel | Pelaksanaan team teaching & proyek kolaboratif |
| | `2.2` | Keterlibatan Praktisi/Guru Tamu DUDIKA | Frekuensi & kualitas kehadiran instruktur industri |
| | `2.3` | Optimalisasi Sarana & Budaya Industri | Penerapan K3, 5R, dan etos kerja industri |
| **3. Refleksi** | `3.1` | Pembiasaan Refleksi Diri Guru | Konsistensi pencatatan evaluasi pasca-mengajar |
| | `3.2` | Diskusi Reflektif Komunitas Belajar | Aktivitas dialog Kombel bulanan di sekolah |
| | `3.3` | Penyusunan Rencana Tindak Lanjut (RTL) | Realisasi perbaikan nyata siklus pembelajaran berikutnya |

### Rubrik Skor (1–4)
- **Skor 1 (Belum Berkembang):** Belum ada aksi nyata terstruktur.
- **Skor 2 (Mulai Berkembang):** Berada dalam tahap perencanaan atau awal implementasi.
- **Skor 3 (Berkembang Sesuai Harapan):** Telah berjalan rutin, konsisten, dan terdokumentasi.
- **Skor 4 (Sangat Berkembang):** Mencapai target maksimal, mandiri, dan telah menjadi budaya sekolah.

---

## 📐 Skor & Formula Penilaian Resmi

Setiap bulan, sekolah dinilai pada 9 indikator dengan skor maksimal $9 \times 4 = 36$ poin.

$$\text{Persentase Capaian Bulanan} = \left( \frac{\text{Total Skor Terisi}}{36} \right) \times 100\%$$

### Kategori Predikat Mutu Sekolah
- **91% – 100%:** `Sangat Baik / Pembudayaan Mandiri` (Badge Hijau)
- **76% – 90%:** `Baik / Konsisten` (Badge Biru)
- **51% – 75%:** `Cukup / Dalam Proses` (Badge Kuning)
- **0% – 50%:** `Perlu Intervensi Khusus` (Badge Merah)
- *(Belum Dinilai jika belum ada indikator yang diisi)*

---

## ⚡ Panduan Penggunaan Cepat

### 1. Prasyarat Lingkungan
- **Node.js:** Versi 20+ disarankan
- **npm:** Versi 10+
- **Google Clasp:** CLI Google Apps Script (`@google/clasp`)

### 2. Instalasi Dependensi
```bash
npm install
```

### 3. Menjalankan Pengujian (Testing Suite)
Proyek dilengkapi 110 unit test otomatis meliputi validasi skema Zod, formula matematika penilaian, failover AI, integrasi navigasi UI, dan format ekspor XLSX:
```bash
npm run test
```

### 4. Pemeriksaan Tipe & Build Bundle
Menghasilkan bundle statis tunggal `dist/index.html` dan server script `dist/Code.js`:
```bash
npm run build
```

### 5. Deployment ke Google Apps Script
```bash
# Push bundle terbaru ke proyek Apps Script
npx clasp push --force

# Deploy ke Web App publik aktif
npx clasp deploy -i <DEPLOYMENT_ID> -d "Deskripsi versi deployment"
```

---

## 📂 Struktur Repositori

```
bu aries/
├── .agents/                   # Panduan rekayasa agen AI & aturan arsitektur
├── scripts/
│   └── prepare-dist.mjs       # Skrip injeksi wrapper GAS & validasi scriptlet
├── src/
│   ├── shared/                # Modul kontrak bersama (Frontend & Backend)
│   │   ├── constants.ts       # Indikator, profil pengawas, rentang tahun (2025-2030)
│   │   ├── schemas.ts         # Kontrak tipe Zod, DTO RPC, & skema validasi
│   │   └── scoring.ts         # Engine kalkulasi capaian & formula BMW
│   ├── ui/                    # Frontend Single Page Application
│   │   ├── icons.ts           # Registry ikon SVG inline independen
│   │   ├── main.ts            # Entry-point bootstrap, routing, & event delegator
│   │   ├── rpc-client.ts      # Klien komunikasi ke Google Apps Script
│   │   ├── store.ts           # State machine, SWR engine, debounce, & sync status
│   │   ├── styles.css         # Desain sistem CSS murni (Anti-slop compliant)
│   │   ├── xlsx-exporter.ts   # Client-side multi-sheet Excel engine (.xlsx)
│   │   └── views/             # Modul tampilan visual
│   │       ├── dashboard-view.ts        # Dashboard, Three.js vector canvas
│   │       ├── executive-ai-view.ts     # Analisis Dual-AI, 3 sub-tab, recap table
│   │       ├── header-nav.ts            # Header bar, spotlight modal, sync pill
│   │       ├── login-view.ts            # Formulir autentikasi pengguna
│   │       ├── matrix-view.ts           # Matriks 12 bulan, popover skor, rubrik
│   │       ├── official-report-print.ts # Layout instrumen cetak A4 resmi
│   │       ├── school-bmw-view.ts       # Direktori master-detail sekolah & BMW
│   │       ├── settings-modal.ts        # Modal konfigurasi spreadsheet & API key
│   │       └── sidebar-nav.ts           # Navigasi sidebar fixed
│   └── server/                # Backend Google Apps Script (Code.js)
│       ├── main.ts            # Handler doGet(), doPost(), & rpcDispatcher
│       ├── db.ts              # Driver interaksi Google Spreadsheet
│       ├── auth.ts            # Verifikasi password & token JWT-like
│       ├── ai-service.ts      # Integrasi Dual-AI Gemini & Groq fallback
│       └── utils.ts           # Sanitasi injeksi formula & helper LockService
├── tests/                     # Unit test Vitest (110 test suite)
├── .clasp.json                # Konfigurasi ID Google Apps Script
├── package.json               # Konfigurasi package & skrip NPM
└── vite.ui.config.ts          # Bundler Vite single-file untuk HTMLService GAS
```

---

## 🔒 Konfigurasi & Kredensial

Pengaturan ID Spreadsheet dan API Key AI dapat dikonfigurasi langsung dari antarmuka Web App melalui menu **Pengaturan (Settings Modal)**:
- **ID Spreadsheet:** ID Google Sheets target penyimpanan data.
- **Google Gemini API Key:** Kunci API Google AI Studio untuk pemrosesan analisis utama.
- **Groq API Key:** Kunci API Groq (Llama 3.3 70B) sebagai penyedia failover berkecepatan tinggi saat kuota Gemini mencapai batas.

---

## 📄 Lisensi & Hak Cipta
Hak Cipta © 2026 **Program SIRKULAR - Aries Setyorini, S.Pd**. Seluruh hak cipta dilindungi undang-undang. Dirancang dan dikembangkan untuk pengawasan mutu pendidikan vokasi berkelanjutan.
