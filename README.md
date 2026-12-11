☕ MokaPro — POS & Roastery OSMokaPro adalah sistem informasi Point of Sale (POS) dan Roastery Operating System terpadu berbasis web untuk operasional kedai kopi spesialitas (specialty coffee shop) dan pemanggangan kopi (roastery). Sistem ini dibangun menggunakan arsitektur Single-Container Full-Stack yang menggabungkan antarmuka React (Vite) dengan RESTful API Laravel 11 serta basis data relasional PostgreSQL (Neon.tech).🌐 Live Production Demo: https://mokapro-production.up.railway.app✨ Fitur UtamaAutentikasi Cepat Berbasis PIN 6-Digit & RBACQuick User Switch pada layar masuk (Admin Operasional & Kasir) menggunakan 6 digit PIN tanpa perlu mengetik ulang email/password.Autentikasi sesi stateful SPA yang aman menggunakan Laravel Sanctum dan pemisahan hak akses berbasis peran (Role-Based Access Control).Manajemen Shift Kasir & Rekonsiliasi Laci KasPembatasan operasional maksimal 3 sesi shift harian (Shift 1 Pagi, Shift 2 Siang, Shift 3 Malam) dengan validasi penguncian transaksi bersamaan (DB::transaction & lockForUpdate).Pencatatan modal kas awal (opening float), pemisahan otomatis omset Tunai (Cash) dan QRIS, serta perhitungan selisih kas fisik saat tutup shift.Kasir POS & Pemotongan Stok Otomatis Berbasis ResepMendukung pesanan Dine-In (terhubung dengan status meja) dan Takeaway.Setiap penjualan produk otomatis memotong volume bahan baku gudang (raw ingredients) sesuai formulasi resep yang terikat.Katalog Produk & Kategori MenuPengelompokan produk (Espresso Based, Manual Brew, Non-Coffee, Pastry & Food), kode SKU unik, serta unggahan foto produk.Manajemen Denah & Kapasitas Meja ResponsifPemantauan okupansi meja secara real-time (Kosong / Terisi) dengan antarmuka responsif untuk tablet kasir maupun perangkat seluler.Kitchen Display System (KDS)Antrean pesanan dapur elektronik yang diperbarui secara berurutan untuk mempercepat proses penyajian barista dan dapur.🛠️ Arsitektur & Tech StackLapisanTeknologiKeteranganFrontendReact 18, Vite, CSS3 (Grid & Flexbox)Single Page Application (SPA) yang dikompilasi menjadi aset statis di dalam direktori publik Laravel.BackendLaravel 11 (PHP 8.3), Laravel SanctumRESTful API, autentikasi cookie stateful (SESSION_DRIVER=database), dan middleware otorisasi peran.DatabasePostgreSQL 16 (Neon.tech Serverless)Penyimpanan data transaksional ACID dengan connection pooling.DeploymentDocker Multi-Stage Build & Railway PaaSKontainer tunggal (Node.js 20 Alpine untuk build + PHP 8.3 CLI untuk runtime) dengan auto-deploy dari GitHub.📁 Struktur Direktori ProyekMokaPro/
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
🚀 Panduan Instalasi Lokal (Development)PrasyaratPHP >= 8.3 & ComposerNode.js >= 20 & NPMPostgreSQL / SQLite1. Clone Repositorigit clone https://github.com/username-kamu/MokaPro.git
cd MokaPro
2. Setup Backend (Laravel)cd backend
composer install
cp .env.example .env
php artisan key:generate
Sesuaikan konfigurasi database di file backend/.env, lalu jalankan migrasi, seeder, dan storage link:php artisan migrate --seed
php artisan storage:link
php artisan serve
3. Setup Frontend (React)Buka terminal baru dan masuk ke direktori frontend:cd frontend
npm install
npm run dev
Aplikasi frontend akan berjalan di http://localhost:5173 dan terhubung ke backend Laravel di http://127.0.0.1:8000.🎮 Panduan Singkat Alur Penggunaan (Demo)Login Karyawan: Pilih profil Kasir atau Admin pada layar masuk, lalu masukkan PIN 6 digit (default seeder: 123456).Buka Shift Kasir: Pilih sesi shift aktif (Shift 1 / 2 / 3) dan masukkan nominal Modal Kas Awal (misal: Rp 500.000).Transaksi POS: Pilih tipe pesanan (Dine-In dengan nomor meja atau Takeaway), masukkan menu ke keranjang, lalu selesaikan pembayaran via Tunai atau QRIS.Tutup Shift & Rekonsiliasi: Di akhir sesi, buka menu Tutup Shift, masukkan total kas fisik di laci, dan sistem akan mencocokkan selisihnya secara otomatis.☁️ Deployment Produksi (Docker + Railway + Neon.tech)Proyek ini menggunakan Dockerfile multi-stage di direktori root sehingga frontend dan backend berjalan dalam satu kontainer.Variabel Lingkungan Wajib di RailwayPastikan variabel berikut sudah diatur pada tab Variables di layanan Railway:APP_NAME=MokaPro
APP_ENV=production
APP_DEBUG=false
APP_KEY=base64:ISI_DENGAN_APP_KEY_ANDA
APP_URL=https://mokapro-production.up.railway.app

SANCTUM_STATEFUL_DOMAINS=mokapro-production.up.railway.app
SESSION_DRIVER=database

DB_CONNECTION=pgsql
DB_URL=postgresql://user:password@ep-xxx.aws.neon.tech/mokapro?sslmode=require
👥 Tim Pengembang (Kelompok 4 — MPPL)Jurusan Teknik Informatika, Fakultas Sains dan TeknologiUniversitas Islam Negeri Sunan Gunung Djati Bandung (2026)NIMNama LengkapPeran1247050082Naufal DzakiProject Manager & DevOps1247050041Naila RamadhaniUI/UX Designer & System Analyst1247050051Muhammad Haikal Fadhil ImaniBackend Developer 11247050128Naufal RamadhanBackend Developer 21247050110Muhammad Rafi RamadhanFrontend Developer 11247050090Muhammad Fikri KhairiFrontend Developer 21247050027Novita HanumQuality Assurance / Software Tester📄 Lisensi & Keterangan AkademikProyek ini dikembangkan untuk memenuhi tugas Ujian Akhir Semester (UAS) Mata Kuliah Manajemen Proyek Perangkat Lunak (MPPL) — Semester 5, Jurusan Teknik Informatika, Fakultas Sains dan Teknologi, Universitas Islam Negeri Sunan Gunung Djati Bandung.
