# ☕ MokaPro — POS & Roastery OS

![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?style=flat&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?style=flat&logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat&logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Multi--Stage-2496ED?style=flat&logo=docker&logoColor=white)

**MokaPro** adalah sistem informasi *Point of Sale* (POS) dan *Roastery Operating System* terpadu berbasis web untuk operasional kedai kopi spesialitas (*specialty coffee shop*) dan pemanggangan kopi (*roastery*). Sistem ini dibangun menggunakan arsitektur **Single-Container Full-Stack** yang menggabungkan antarmuka **React (Vite)** dengan RESTful API **Laravel 11** serta basis data relasional **PostgreSQL (Neon.tech)**.

🌐 **Live Production Demo:** [https://mokapro-production.up.railway.app](https://mokapro-production.up.railway.app)

---

## ✨ Fitur Utama

1. **Autentikasi Cepat Berbasis PIN 6-Digit & RBAC**
   - *Quick User Switch* pada layar masuk (Admin Operasional & Kasir) menggunakan 6 digit PIN tanpa perlu mengetik ulang email/password.
   - Autentikasi sesi *stateful* SPA yang aman menggunakan Laravel Sanctum dan pemisahan hak akses berbasis peran (*Role-Based Access Control*).
2. **Manajemen Shift Kasir & Rekonsiliasi Laci Kas**
   - Pembatasan operasional maksimal 3 sesi shift harian (*Shift 1 Pagi*, *Shift 2 Siang*, *Shift 3 Malam*) dengan validasi penguncian transaksi bersamaan (`DB::transaction` & `lockForUpdate`).
   - Pencatatan modal kas awal (*opening float*), pemisahan otomatis omset Tunai (*Cash*) dan QRIS, serta perhitungan selisih kas fisik saat tutup shift.
3. **Kasir POS & Pemotongan Stok Otomatis Berbasis Resep**
   - Mendukung pesanan *Dine-In* (terhubung dengan status meja) dan *Takeaway*.
   - Setiap penjualan produk otomatis memotong volume bahan baku gudang (*raw ingredients*) sesuai formulasi resep yang terikat.
4. **Katalog Produk & Kategori Menu**
   - Pengelompokan produk (*Espresso Based*, *Manual Brew*, *Non-Coffee*, *Pastry & Food*), kode SKU unik, serta unggahan foto produk.
5. **Manajemen Denah & Kapasitas Meja Responsif**
   - Pemantauan okupansi meja secara *real-time* (*Kosong* / *Terisi*) dengan antarmuka responsif untuk tablet kasir maupun perangkat seluler.
6. **Kitchen Display System (KDS)**
   - Antrean pesanan dapur elektronik yang diperbarui secara berurutan untuk mempercepat proses penyajian barista dan dapur.

---

## 🛠️ Arsitektur & Tech Stack

| Lapisan | Teknologi | Keterangan |
| :--- | :--- | :--- |
| **Frontend** | React 18, Vite, CSS3 (Grid & Flexbox) | *Single Page Application* (SPA) yang dikompilasi menjadi aset statis di dalam direktori publik Laravel. |
| **Backend** | Laravel 11 (PHP 8.3), Laravel Sanctum | RESTful API, autentikasi cookie *stateful* (`SESSION_DRIVER=database`), dan *middleware* otorisasi peran. |
| **Database** | PostgreSQL 16 (Neon.tech Serverless) | Penyimpanan data transaksional ACID dengan *connection pooling*. |
| **Deployment** | Docker Multi-Stage Build & Railway PaaS | Kontainer tunggal (Node.js 20 Alpine untuk build + PHP 8.3 CLI untuk runtime) dengan auto-deploy dari GitHub. |

---

## 📁 Struktur Direktori Proyek

```text
MokaPro/
├── backend/                 # Aplikasi Laravel 11 (API, Models, Controllers, Migrations, Seeders)
│   ├── app/Http/Controllers/Api/
│   ├── bootstrap/app.php    # Konfigurasi statefulApi() & trustProxies()
│   ├── database/
│   └── routes/
├── frontend/                # Aplikasi React + Vite
│   ├── src/
│   │   ├── assets/          # Aset gambar produk bawaan untuk seeder
│   │   └── pages/           # Halaman POS, Shift, Katalog, Meja, KDS, & Admin
│   └── package.json
├── Dockerfile               # Konfigurasi Multi-Stage Build (React + Laravel)
└── README.md
```

---

## 🚀 Panduan Instalasi Lokal (Development)

### Prasyarat
- PHP >= 8.3 & Composer
- Node.js >= 20 & NPM
- PostgreSQL / SQLite

### 1. Clone Repositori
```bash
git clone [https://github.com/username-kamu/MokaPro.git](https://github.com/username-kamu/MokaPro.git)
cd MokaPro
```

### 2. Setup Backend (Laravel)
```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
```

Sesuaikan konfigurasi database di file `backend/.env`, lalu jalankan migrasi, seeder, dan *storage link*:
```bash
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

### 3. Setup Frontend (React)
Buka terminal baru dan masuk ke direktori `frontend`:
```bash
cd frontend
npm install
npm run dev
```

Aplikasi frontend akan berjalan di `http://localhost:5173` dan terhubung ke backend Laravel di `http://127.0.0.1:8000`.

---

## ☁️ Deployment Produksi (Docker + Railway + Neon.tech)

Proyek ini menggunakan `Dockerfile` *multi-stage* di direktori root sehingga frontend dan backend berjalan dalam satu kontainer.

### Variabel Lingkungan Wajib di Railway
Pastikan variabel berikut sudah diatur pada tab **Variables** di layanan Railway:

```env
APP_NAME=MokaPro
APP_ENV=production
APP_DEBUG=false
APP_KEY=base64:ISI_DENGAN_APP_KEY_ANDA
APP_URL=[https://mokapro-production.up.railway.app](https://mokapro-production.up.railway.app)

SANCTUM_STATEFUL_DOMAINS=mokapro-production.up.railway.app
SESSION_DRIVER=database

DB_CONNECTION=pgsql
DB_URL=postgresql://user:password@ep-xxx.aws.neon.tech/mokapro?sslmode=require
```

---

## 🧪 Alur Penggunaan & Demo Singkat

1. **Login PIN:** Pilih profil karyawan pada layar utama dan masukkan 6 digit PIN.
2. **Buka Shift:** Pilih sesi shift (*Shift 1*, *2*, atau *3*) dan masukkan modal kas awal (*opening float*).
3. **Transaksi POS:** Pilih tipe pesanan (*Dine-In* dengan nomor meja atau *Takeaway*), pilih menu, lalu proses pembayaran (*Tunai* atau *QRIS*).
4. **Pantau KDS & Meja:** Pesanan otomatis masuk ke antrean KDS dapur, stok bahan baku terpotong sesuai resep, dan status meja diperbarui.
5. **Tutup Shift:** Cocokkan jumlah uang tunai fisik di laci dengan estimasi kas sistem saat mengakhiri shift.

---

## 👥 Tim Pengembang (Kelompok 4 — MPPL)

**Jurusan Teknik Informatika, Fakultas Sains dan Teknologi — UIN Sunan Gunung Djati Bandung (2026)**

| NIM | Nama Lengkap | Peran |
| :--- | :--- | :--- |
| `1247050082` | Naufal Dzaki | Project Manager & DevOps |
| `1247050041` | Naila Ramadhani | UI/UX Designer & System Analyst |
| `1247050051` | Muhammad Haikal Fadhil Imani | Backend Developer 1 |
| `1247050128` | Naufal Ramadhan | Backend Developer 2 |
| `1247050110` | Muhammad Rafi Ramadhan | Frontend Developer 1 |
| `1247050090` | Muhammad Fikri Khairi | Frontend Developer 2 |
| `1247050027` | Novita Hanum | Quality Assurance / Software Tester |

---

## 📄 Lisensi

Proyek ini dikembangkan untuk memenuhi tugas Ujian Akhir Semester (UAS) Mata Kuliah **Manajemen Proyek Perangkat Lunak** Semester 5, Jurusan Teknik Informatika, Universitas Islam Negeri Sunan Gunung Djati Bandung.
