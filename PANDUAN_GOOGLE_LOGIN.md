# Panduan Mengaktifkan Login Google & Install DailyMate sebagai Aplikasi

Folder ini berisi paket **Progressive Web App (PWA)** lengkap untuk **DailyMate**:
- `index.html` — Aplikasi DailyMate dengan integrasi **Google Identity Services (Sign in with Google)**
- `manifest.json` — Konfigurasi agar bisa di-install di HP Android/iOS & Laptop
- `sw.js` — Service worker agar tampilan aplikasi cepat & mendukung cache offline
- `icon-192.png` & `icon-512.png` — Ikon aplikasi DailyMate

> **Catatan Penting:** Google **tidak mengizinkan** login Google berjalan jika file dibuka langsung via `file://...`. Aplikasi harus dijalankan lewat `https://` (hosting gratis seperti Netlify, Vercel, GitHub Pages) atau `http://localhost`.

## Langkah 1: Hosting Gratis (Pilih Salah Satu)
- **Netlify Drop** (paling cepat): buka `https://app.netlify.com/drop`, seret seluruh isi folder ini ke halaman tersebut. Anda akan langsung mendapatkan URL `https://nama-acak.netlify.app`.
- **GitHub Pages / Vercel**: unggah semua file di folder ini ke repositori lalu aktifkan hosting.

## Langkah 2: Buat Google OAuth Client ID
1. Buka **Google Cloud Console** (`https://console.cloud.google.com/`).
2. Buat project baru (misalnya `DailyMate App`).
3. Buka menu **APIs & Services > OAuth consent screen**:
   - Pilih **External**, isi Nama Aplikasi (`DailyMate`), email Anda, lalu simpan.
4. Buka menu **APIs & Services > Credentials > Create Credentials > OAuth client ID**:
   - Application type: **Web application**
   - Name: `DailyMate Web`
   - **Authorized JavaScript origins**: tambahkan URL hosting Anda (misalnya `https://nama-acak.netlify.app`, tanpa garis miring di akhir).
5. Salin **Client ID** yang dihasilkan (berakhiran `.apps.googleusercontent.com`).

## Langkah 3: Pasang Client ID di DailyMate
Anda punya 2 cara:
- **Cara cepat (di aplikasi):** Buka URL DailyMate → klik **Pasang Google OAuth Client ID sekarang** (atau di menu **Pengaturan**) → tempel Client ID → klik **Simpan**.
- **Cara permanen (untuk semua pengguna):** Buka `index.html`, cari baris `const DEFAULT_GOOGLE_CLIENT_ID = '';` lalu isi dengan Client ID Anda, kemudian unggah ulang.

## Langkah 4: Install sebagai Aplikasi
- **Android (Chrome):** Buka URL HTTPS DailyMate → tekan menu titik tiga (`⋮`) → pilih **Install app / Tambahkan ke layar utama**.
- **Laptop (Chrome/Edge):** Klik ikon **Install** di sisi kanan address bar.
