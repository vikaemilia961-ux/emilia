# SI KEPO (Sistem Kelola Elektronik Pencatatan Objek)
**Aplikasi Manajemen Inventaris Aset & Barang Milik Daerah (BMD) — Dinas Komunikasi dan Informatika Kabupaten Banyuasin**

Repositori ini berisi kode sumber (*source code*) resmi dari pengembangan sistem informasi berbasis web **SI KEPO**, yang dirancang untuk mendigitalisasi pencatatan barang masuk, distribusi barang keluar (Berita Acara Serah Terima/BAST elektronik), pelaporan kerusakan, hingga riwayat pemeliharaan aset TIK.

---

## 📄 Informasi Publikasi
* **Judul Artikel:** *[Sistem Informasi Inventaris Barang pada Dinas Komunikasi dan Informatika Kabupaten Banyuasin Berbasis Web]*
* **Penulis:** Vika Emilia, dkk.
* **Instansi:** Dinas Komunikasi dan Informatika Kabupaten Banyuasin

---

## 🛠️ Teknologi yang Digunakan (*Tech Stack*)
* **Backend:** PHP 8.3+, Laravel Framework v13.x (Arsitektur MVC)
* **Frontend:** Laravel Blade, Tailwind CSS, Alpine.js v3.14, HTML5 Canvas 2D API (Tanda Tangan Elektronik)
* **Database:** SQLite (*default*) / MySQL / MariaDB
* **Library Tambahan:** `simplesoftwareio/simple-qrcode` (Pelabelan QR Code & Verifikasi BAST), `maatwebsite/excel` (Ekspor Laporan CSV/XLSX)

---

## 🚀 Panduan Instalasi Lokal

1. **Clone repositori ini:**
   ```bash
   git clone https://github.com
   cd emilia

   ```

2. **Install dependensi PHP:**
   ```bash
   composer install
   ```

3. **Konfigurasi file environment (`.env`):**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Jalankan migrasi dan data awal (*seeder*):**
   ```bash
   php artisan migrate --seed
   ```

5. **Jalankan server lokal:**
   ```bash
   php artisan serve
   ```
   Akses aplikasi melalui browser di alamat `http://127.0.0.1:8000`.

---

## 🔑 Akun Demo Pengujian (*Role-Based Access Control*)
*(Sesuaikan email dan kata sandi di bawah ini dengan data pada DatabaseSeeder Anda)*

| Peran (*Role*) | Email / Username | Kata Sandi | Hak Akses Utama |
| :--- | :--- | :--- | :--- |
| **Super Admin (Kepala Dinas)** | `kadis@banyuasinkab.go.id` | `password` | Monitoring seluruh aset, laporan, dan persetujuan |
| **Admin Aset (Pengurus Barang)** | `aset@banyuasinkab.go.id` | `password` | Kelola master barang, barang masuk/keluar, cetak BAST |
| **Teknisi TIK** | `teknisi@banyuasinkab.go.id` | `password` | Penanganan laporan kerusakan & pencatatan riwayat servis |
| **Pegawai Bidang** | `pegawai@banyuasinkab.go.id` | `password` | Pengajuan laporan kerusakan aset & melihat inventaris bidang |
