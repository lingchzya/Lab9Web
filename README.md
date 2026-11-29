Praktikum 9: PHP Modular (Lab9Web)

Repository ini berisi hasil pengerjaan Praktikum 9 Pemrograman Web dengan topik PHP Modular. Project ini menerapkan konsep pemisahan tanggung jawab kode (separation of concerns) menggunakan template bersama, library function (helpers), penataan struktur direktori, sistem routing berbasis whitelist, serta integrasi aplikasi CRUD database dari praktikum sebelumnya.

🎯 Tujuan Project

Memahami dan menerapkan konsep modularisasi program pada aplikasi berbasis PHP.
Membedakan penggunaan include, require, include_once, dan require_once sesuai kebutuhan file
Membuat komponen template antarmuka (header.php dan footer.php) yang digunakan secara konsisten di seluruh halaman.Membangun library function dengan parameter, type declaration, dan nilai return yang dapat digunakan ulang (reusable).Menata struktur direktori aplikasi secara rapi sesuai fungsi masing-masing modul.Mengimplementasikan sistem routing sederhana yang aman menggunakan whitelist rute dan penanganan halaman 404 Not Found.Mengintegrasikan konsep modularisasi dan routing ke dalam aplikasi CRUD database.

💻 Kebutuhan Perangkat

-Web Server Lokal: Apache (melalui XAMPP / Laragon) dengan modul mod_rewrite aktif (opsional untuk clean URL).
-Bahasa Pemrograman: PHP versi 7.4 atau versi 8.x ke atas.
-Database: MySQL / MariaDB.
-Text Editor / IDE: Visual Studio Code atau sejenisnya.
-Web Browser: Google Chrome, Mozilla Firefox, atau Microsoft Edge.

📁 Struktur Direktori

Struktur folder pada project ini disusun berdasarkan tanggung jawab masing-masing bagian aplikasi:

Lab9Web/
├── index.php                  # Entry point aplikasi dan pengatur routing utama
├── .htaccess                  # Konfigurasi URL rewrite (Opsional)
├── config/
│   └── database.php           # Konfigurasi koneksi database (PDO / MySQLi)
├── views/
│   ├── header.php             # Template bagian atas (head, header, navigasi)
│   ├── footer.php             # Template bagian bawah (footer & penutup tag HTML)
│   ├── dashboard.php          # Halaman utama / beranda aplikasi
│   └── 404.php                # Halaman error jika rute tidak ditemukan
├── helpers/
│   └── functions.php          # Kumpulan function umum (formatRupiah, validasi, escaping, dll.)
├── modules/
│   ├── auth/
│   │   ├── login.php          # Modul halaman login
│   │   └── logout.php         # Modul proses logout
│   └── user/
│       ├── list.php           # Modul menampilkan daftar data pengguna (Read)
│       ├── add.php            # Modul tambah data pengguna (Create)
│       ├── edit.php           # Modul ubah data pengguna (Update)
│       └── delete.php         # Modul hapus data pengguna (Delete)
└── assets/
    ├── css/
    │   └── style.css          # Stylesheet utama aplikasi
    └── js/                    # File JavaScript pendukung


🛣️ Daftar Rute Aplikasi

Aplikasi menggunakan parameter URL index.php?page=<rute> dengan validasi whitelist di dalam index.php untuk mencegah celah keamanan path traversal.

Parameter Rute (?page=)
File Tujuan
Keterangan
dashboard (default)
views/dashboard.php
Halaman utama / ringkasan informasi
user/list
modules/user/list.php
Menampilkan seluruh data dari database
user/add
modules/user/add.php
Form dan proses penambahan data baru
user/edit
modules/user/edit.php
Form dan proses pembaruan data
user/delete
modules/user/delete.php
Proses penghapusan data
Rute tidak terdaftar
views/404.php
Menampilkan pesan halaman tidak ditemukan (HTTP 404)

🚀 Cara Menjalankan Aplikasi

Clone / Salin Repository
Letakkan folder Lab9Web ke dalam direktori docroot web server lokal Anda:

XAMPP: C:\xampp\htdocs\Lab9Web

Laragon: C:\laragon\www\Lab9Web

Konfigurasi Database

Jalankan layanan Apache dan MySQL melalui panel kontrol XAMPP/Laragon.

Buka phpMyAdmin (http://localhost/phpmyadmin), buat database baru (misalnya db_latihan), lalu impor struktur tabel dari praktikum sebelumnya.

Sesuaikan kredensial koneksi ($host, $db, $user, $pass) pada file config/database.php.

Akses Aplikasi di Browser
Buka browser dan kunjungi alamat:

http://localhost/Lab9Web/


(Jika menggunakan .htaccess, Anda dapat langsung mengakses URL ringkas seperti http://localhost/Lab9Web/user/list).

🛠️ Langkah-Langkah Praktikum yang Dikerjakan

Pengujian Pemanggilan File (include & require)
Melakukan percobaan perbedaan perilaku antara include (menghasilkan warning dan tetap melanjutkan eksekusi) dengan require (menghasilkan fatal error dan menghentikan skrip) ketika file yang dipanggil tidak ditemukan.

Pembuatan Template Layout (Latihan 1)
Memisahkan elemen HTML berulang ke dalam views/header.php dan views/footer.php, serta menghubungkannya ke halaman konten menggunakan require_once __DIR__ . '/...'.

Pembuatan Library Function (Latihan 2)
Membuat file helpers/functions.php yang memuat fungsi-fungsi modular seperti formatRupiah(), hitungDiskon(), validasiEmail(), ringkasTeks(), serta fungsi sanitasi output e() menggunakan htmlspecialchars().

Implementasi Router Aman (Latihan 3)
Membangun front controller pada index.php menggunakan array asosiatif $routes sebagai whitelist dan mengarahkan permintaan tidak valid ke views/404.php dengan kode status http_response_code(404).

Refactoring Aplikasi CRUD (Latihan 4)
Memigrasikan aplikasi CRUD dari praktikum sebelumnya ke dalam struktur folder config/, views/, helpers/, dan modules/user/, serta memperbarui seluruh tautan navigasi dan aksi agar menggunakan format index.php?page=....

📸 Dokumentasi & Screenshot Hasil

1. Struktur Direktori Project

2. Implementasi Template & Function Helper

3. Pengujian Routing & Halaman 404

4. Hasil Pengujian CRUD Modular (List, Tambah, Ubah, Hapus)

⚠️ Kendala yang Ditemukan dan Solusinya

No

Kendala yang Ditemukan

Penyebab

Solusi yang Dilakukan

1

Error Failed opening required saat berpindah halaman modul

Penggunaan path relatif yang berubah tergantung lokasi file pemanggil

Menggunakan konstanta magic __DIR__ pada setiap pemanggilan require_once agar path selalu absolut dari lokasi file.

2

Error Cannot redeclare function pada helpers/functions.php

File helper terpanggil lebih dari satu kali pada halaman dan router

Mengubah pemanggilan menjadi require_once sehingga file hanya dimuat satu kali dalam satu siklus permintaan.

3

File CSS (style.css) tidak termuat saat mengakses rute tertentu

Path stylesheet menggunakan path relatif yang tidak konsisten

Mengarahkan path aset secara konsisten dari root project (assets/css/style.css).

4

Halaman menampilkan error 404 saat menggunakan URL tanpa index.php

Modul mod_rewrite Apache belum aktif atau file .htaccess belum terbaca

Mengaktifkan mod_rewrite di konfigurasi Apache (httpd.conf) dan menambahkan aturan RewriteRule pada .htaccess.