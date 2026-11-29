# Praktikum 9: PHP Modular (Modularisasi, Function, Template & Routing)

Repository ini berisi kumpulan latihan dan tugas implementasi **PHP Modular** pada mata kuliah **Pemrograman Web**. Fokus utama praktikum ini adalah memisahkan komponen program (tampilan, konfigurasi database, fungsi helper, dan logika fitur) ke dalam file-file terpisah yang memiliki tanggung jawab jelas serta menerapkan sistem *routing* yang aman.

---

## 📋 Daftar Isi
1. [Identitas Mahasiswa](#-identitas-mahasiswa)
2. [Tujuan Project](#-tujuan-project)
3. [Kebutuhan Perangkat & Teknologi](#-kebutuhan-perangkat--teknologi)
4. [Struktur Direktori Project](#-struktur-direktori-project)
5. [Daftar Rute (Routing)](#-daftar-rute-routing)
6. [Langkah Praktikum & Ringkasan Latihan](#-langkah-praktikum--ringkasan-latihan)
7. [Cara Menjalankan Aplikasi](#-cara-menjalankan-aplikasi)
8. [Dokumentasi & Screenshot](#-dokumentasi--screenshot)
9. [Kendala dan Solusi](#-kendala-dan-solusi)

---

## 👤 Identitas Mahasiswa
* **Nama:** Lingga Chezya Poetra
* **Program Studi:** Teknik Informatika - Universitas Pelita Bangsa
* **Mata Kuliah:** Pemrograman Web (Praktikum 9)
* **Repository:** [Lab9Web](https://github.com/lingchzya/Lab9Web)

---

## 🎯 Tujuan Project
1. Memahami konsep, tujuan, dan manfaat modularisasi program pada pengembangan aplikasi web berbasis PHP.
2. Membedakan fungsi dan penggunaan `include`, `require`, `include_once`, dan `require_once`.
3. Membangun *template layout* (`header.php` dan `footer.php`) yang dapat digunakan bersama oleh banyak halaman.
4. Membuat dan memanfaatkan *library function* dengan parameter dan nilai kembalian (`return`) di file `helpers/functions.php`.
5. Menyusun struktur direktori aplikasi web PHP secara modular dan terorganisir.
6. Menerapkan *routing* berbasis parameter URL (`index.php?page=...`) dengan validasi *whitelist* serta penanganan halaman error `404`.
7. Mengintegrasikan konsep modularisasi dan *routing* ke dalam aplikasi CRUD database dari praktikum sebelumnya.

---

## 💻 Kebutuhan Perangkat & Teknologi
* **Web Server Lokal:** Apache (via XAMPP / Laragon)
* **Bahasa Pemrograman:** PHP 8.x, HTML5, CSS3
* **Database:** MySQL / MariaDB (phpMyAdmin)
* **Code Editor:** Visual Studio Code
* **Version Control:** Git & GitHub
* **Web Browser:** Google Chrome / Microsoft Edge

--

## 📸 Dokumentasi & Screenshot

### 1. Struktur Direktori Project
Lab9Web/
├── latihan1/                   # Latihan 1: Template Layout Multi-Halaman
│   ├── header.php              # Template bagian atas & navigasi
│   ├── footer.php              # Template bagian bawah
│   ├── home.php                # Halaman beranda
│   ├── about.php               # Halaman profil/tentang
│   ├── kontak.php              # Halaman kontak
│   └── style.css               # Styling antarmuka
│
├── latihan2/                   # Latihan 2: Library Function & Helper
│   └── ...                     # Implementasi function & pemanggilan lintas halaman
│
├── latihan3/                   # Latihan 3: Router Aman dengan Whitelist
│   ├── index.php               # Front controller / router utama
│   ├── modules/
│   │   └── user/
│   │       ├── list.php        # Tampilan daftar pengguna
│   │       └── add.php         # Form tambah pengguna
│   └── views/                  # Template tampilan & halaman 404
│
├── latihan4/                   # Latihan 4: Refactoring Aplikasi CRUD Modular
│   ├── index.php               # Router utama aplikasi CRUD
│   ├── assets/                 # File statis (CSS / JS)
│   ├── config/
│   │   └── database.php        # Konfigurasi koneksi database MySQL
│   ├── gambar/                 # Direktori penyimpanan gambar produk/data
│   ├── helpers/
│   │   └── functions.php       # Kumpulan fungsi bantuan (formatRupiah, escaping, dll)
│   ├── modules/
│   │   └── user/               # Modul fitur CRUD (list, add, edit, delete)
│   └── views/
│       ├── header.php          # Template header bersama
│       ├── footer.php          # Template footer bersama
│       ├── dashboard.php       # Halaman utama aplikasi
│       └── 404.php             # Halaman error jika rute tidak ditemukan
│
└── README.md                   # Dokumentasi laporan praktikum


### 2. Pengujian Template Multi-Halaman (Latihan 1)

<!-- Tautan Screenshot Halaman Home -->
<img width="1912" height="1015" alt="Screenshot 2026-11-29 160223" src="https://github.com/user-attachments/assets/9113ec48-37de-4ae1-a0f5-a762363f18bc" />
[Tautan Screenshot Halaman Profil]

<!-- Tautan Screenshot Halaman Profil -->
<img width="1917" height="1078" alt="Screenshot 2026-11-29 160122" src="https://github.com/user-attachments/assets/ef42c729-cf54-4f53-931e-6877522df61e" />
[Tautan Screenshot Halaman Kontak]

<!-- Tautan Screenshot Halaman Kontak -->
<img width="1891" height="988" alt="Screenshot 2026-11-29 142045" src="https://github.com/user-attachments/assets/f7573acf-fa67-4258-aeff-8cd79510badc" />



### 3. Pengujian Function Helper (Latihan 2)

[Tautan Screenshot Halaman Produk]
<!-- Tautan Screenshot Halaman Produk -->
<img width="1917" height="1078" alt="Screenshot 2026-11-29 140649" src="https://github.com/user-attachments/assets/1c25ed90-3275-4e6f-ab0d-557f1588b96d" />

[Tautan Screenshot Halaman Artikel]
<!-- Tautan Screenshot Halaman Artikel -->
<img width="1917" height="1078" alt="Screenshot 2026-11-29 140608" src="https://github.com/user-attachments/assets/d50dbb3e-dff7-4a69-9575-c0c214527a57" />



### 4. Pengujian Routing & Halaman 404 (Latihan 3)

[Tautan Screenshot Rute Dashboard]
<img width="1917" height="1017" alt="Screenshot 2026-11-29 132533" src="https://github.com/user-attachments/assets/06159e52-56e9-422e-8de3-0e37fb520ca8" />

[Tautan Screenshot Rute Data User]
<img width="1917" height="1012" alt="Screenshot 2026-11-29 132623" src="https://github.com/user-attachments/assets/0f404c26-7515-458b-9c25-5c48faa5d21d" />

[Tautan Screenshot Rute Tambah User]
<img width="1917" height="1020" alt="Screenshot 2026-11-29 132636" src="https://github.com/user-attachments/assets/3f54aaeb-700a-4cad-9fde-49fbbb45f672" />

[Tautan Screenshot Rute Profil]
<img width="1917" height="1016" alt="Screenshot 2026-11-29 132644" src="https://github.com/user-attachments/assets/fb6b7643-14e4-439f-b031-40f9595781d7" />

[Tautan Screenshot Rute Kontak]
<img width="1917" height="1018" alt="Screenshot 2026-11-29 132650" src="https://github.com/user-attachments/assets/eac160df-4068-440c-a486-bc97cfd13adc" />

[Tautan Screenshot Pengujian Rute Tidak Terdaftar - 404]
<img width="1907" height="1020" alt="Screenshot 2026-11-29 133934" src="https://github.com/user-attachments/assets/75d8db64-cea3-430c-ae94-251f578755c8" />



### 5. Hasil Pengujian CRUD Modular (Latihan 4)
**a. Halaman Tampil Data (Read)**
<!-- Paste screenshot list data di bawah baris ini --
<img width="1902" height="1043" alt="Screenshot 2026-11-29 135428" src="https://github.com/user-attachments/assets/2c3c2853-a5ca-4d1f-a4fc-cf210493afed" />

**b. Halaman Tambah Data (Create)**
<!-- Paste screenshot form tambah data di bawah baris ini -->
<img width="1917" height="1078" alt="Screenshot 2026-11-29 135703" src="https://github.com/user-attachments/assets/1010470a-c68b-44a1-b4c5-67251c705f28" />

**c. Halaman Ubah Data (Update)**
<!-- Paste screenshot form edit data di bawah baris ini -->
<img width="1917" height="1076" alt="Screenshot 2026-11-29 135907" src="https://github.com/user-attachments/assets/a40358be-ddba-4180-b4b4-a96b5a891cda" />

**d. Hasil Hapus Data (Delete)**
<!-- Paste screenshot setelah data dihapus di bawah baris ini -->
<img width="1917" height="1072" alt="Screenshot 2026-11-29 161948" src="https://github.com/user-attachments/assets/4fa785b7-f299-40b9-8ff0-cc939a91a8c0" />

