Lab10Web - Praktikum 12: Integrasi API dan Web Dinamis

Praktikum 12 melanjutkan aplikasi modular Praktikum 10 (PHP OOP dan Framework Modular) dan Praktikum 11 (Autentikasi dan Manajemen Sesi). Ditambahkan REST API artikel yang menghasilkan JSON serta halaman demo yang memakai Fetch API (AJAX) untuk mengambil dan mengirim data tanpa memuat ulang halaman.

Deskripsi Project

Fitur Praktikum 10 (CRUD artikel, class Form, class Database, template, routing) dan Praktikum 11 (registrasi, login, logout, session, role) tetap dipertahankan. Fitur baru:

Endpoint REST API api/artikel.php yang mengirim JSON murni dengan status HTTP yang sesuai.
Fetch GET: halaman demo menampilkan daftar artikel dengan state loading, kosong, dan error.
Fetch POST: form pada halaman demo mengirim artikel baru tanpa reload.
PUT, PATCH, DELETE (pengayaan) dengan validasi ID dan prepared statement.
Autentikasi endpoint: method yang mengubah data hanya dapat dipakai pengguna yang sudah login.
Method publik pada class Database (enkapsulasi dipertahankan; properti koneksi tidak diakses langsung).
Kebutuhan Perangkat
PHP 8.x
Apache (XAMPP/Laragon) dengan mod_rewrite aktif dan AllowOverride All
MySQL / MariaDB
Browser modern (DevTools untuk pengujian) dan Visual Studio Code
Opsional: Postman atau Thunder Client
Cara Menjalankan Aplikasi
Clone repository ke folder htdocs (XAMPP):
bash
git clone <url-repository> lab10_php_oop_12

Hasil akhir: htdocs/lab10_php_oop_12/aplikasi_modular/...

Jalankan Apache dan MySQL dari XAMPP Control Panel.
Siapkan database sesuai bagian Konfigurasi Database.
Sesuaikan RewriteBase pada aplikasi_modular/.htaccess:
apache
RewriteBase /lab10_php_oop_12/aplikasi_modular/
Sesuaikan BASE_URL pada aplikasi_modular/assets/js/artikel-api.js dan URL <script> pada module/artikel/api-demo.php jika nama folder berbeda:
js
const BASE_URL = '/lab10_php_oop_12/aplikasi_modular';
Buka aplikasi:
http://localhost/lab10_php_oop_12/aplikasi_modular/
Untuk mencoba API: buka halaman demo /artikel/api-demo. Login terlebih dahulu (/auth/login) agar dapat menambah artikel.
Konfigurasi Database

Edit aplikasi_modular/config.php sesuai database lokal:

php
<?php
$config = [
    "host"     => "localhost",
    "username" => "root",
    "password" => "",
    "db_name"  => "latihan_oop"
];

Tabel yang dipakai:

sql
-- Praktikum 10-11
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    email VARCHAR(120) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL DEFAULT 'user'
);

-- Dipakai API Praktikum 12
CREATE TABLE artikel (
    id INT AUTO_INCREMENT PRIMARY KEY,
    judul VARCHAR(200) NOT NULL,
    isi TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

Jangan mengunggah kredensial database produksi ke repository publik.

Struktur Folder
lab10_php_oop_12/
└── aplikasi_modular/
    ├── .htaccess
    ├── config.php
    ├── index.php                  # Front controller, routing whitelist
    ├── api/                       # [BARU]
    │   └── artikel.php            # Endpoint REST API (JSON)
    ├── assets/js/                 # [BARU]
    │   └── artikel-api.js         # Fetch GET dan POST
    ├── class/
    │   ├── Database.php           # + getAllArticles, getArticleById, createArticle,
    │   │                          #   updateArticle, deleteArticleById
    │   ├── Form.php
    │   └── Auth.php
    ├── module/
    │   ├── artikel/               # index, tambah, ubah, api-demo [BARU]
    │   ├── auth/                  # register, login, logout
    │   ├── dashboard/             # index, profil
    │   └── admin/                 # kelola
    └── template/                  # header, sidebar, footer
Dokumentasi API

Endpoint: http://localhost/lab10_php_oop_12/aplikasi_modular/api/artikel.php

Semua respons berformat JSON (Content-Type: application/json; charset=utf-8).

Daftar Method
Method	URL	Autentikasi	Fungsi
GET	/api/artikel.php	Tidak	Mengambil daftar artikel
POST	/api/artikel.php	Login	Menambah artikel
PUT	/api/artikel.php?id=N	Login	Mengganti seluruh artikel
PATCH	/api/artikel.php?id=N	Login	Mengubah sebagian artikel
DELETE	/api/artikel.php?id=N	Login	Menghapus artikel
GET - daftar artikel

Respons 200 OK:

json
{
  "success": true,
  "data": [
    { "id": 2, "judul": "Artikel kedua", "isi": "Isi artikel kedua" },
    { "id": 1, "judul": "Belajar API", "isi": "Isi artikel pertama" }
  ]
}

Tabel kosong menghasilkan "data": [].

POST - tambah artikel

Request (Content-Type: application/json):

json
{ "judul": "Judul artikel", "isi": "Isi artikel" }

Respons 201 Created:

json
{ "success": true, "message": "Artikel berhasil ditambahkan", "id": 3 }

Contoh Fetch:

js
fetch('/lab10_php_oop_12/aplikasi_modular/api/artikel.php', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ judul: 'Judul', isi: 'Isi' })
}).then(r => r.json()).then(console.log);
PUT dan PATCH - ubah artikel
PUT ...?id=N mengganti seluruh resource: judul dan isi wajib dikirim.
PATCH ...?id=N mengubah sebagian: kirim judul dan/atau isi.

Respons 200 OK: { "success": true, "message": "Artikel berhasil diperbarui" }

DELETE - hapus artikel

DELETE ...?id=N - respons 200 OK: { "success": true, "message": "Artikel berhasil dihapus" }

Format Error
json
{ "success": false, "message": "Pesan kesalahan" }
Status	Kondisi
400	Input tidak valid (judul/isi kosong, ID tidak valid, JSON rusak)
401	Belum login pada method yang mengubah data (JSON, bukan redirect)
404	Artikel dengan ID tersebut tidak ditemukan (PUT/PATCH/DELETE)
405	Method tidak didukung
500	Kesalahan server (pesan umum, detail dicatat di error_log)
Autentikasi

API memakai session cookie dari login Praktikum 11. Endpoint memeriksa $_SESSION['user'] untuk method POST, PUT, PATCH, dan DELETE. GET dapat diakses tanpa login. Karena memakai cookie session, pada implementasi produksi perlu ditambahkan perlindungan CSRF (token) dan HTTPS.

Daftar Route Aplikasi

Base URL: http://localhost/lab10_php_oop_12/aplikasi_modular

Route	Akses	Keterangan
/artikel/index	Publik	Daftar artikel (Praktikum 10)
/artikel/tambah	Login	Tambah artikel
/artikel/ubah	Login	Ubah artikel
/artikel/api-demo	Publik	Halaman demo Fetch/API (baru)
/auth/register	Publik	Registrasi
/auth/login	Publik	Login
/auth/logout	Publik	Logout
/dashboard/index	Login	Dashboard
/dashboard/profil	Login	Profil
/admin/kelola	Login + role admin	Kelola pengguna
/api/artikel.php	Lihat tabel method	Endpoint REST API (file mandiri)
Langkah Pengujian
No	Skenario	Hasil yang diharapkan
1	GET endpoint artikel	Status 200 dan JSON daftar artikel
2	GET saat tabel kosong	"data": []
3	POST tanpa judul/isi	Status 400 dan pesan validasi
4	POST tanpa login	Status 401 dan JSON (bukan redirect HTML)
5	POST valid setelah login	Status 201 dan data tersimpan
6	Method tidak didukung	Status 405
7	Database tidak tersedia	Status 500 dengan pesan umum
8	Fetch gagal jaringan	Pesan error terlihat di halaman
9	Data berisi karakter HTML	Tampil sebagai teks, tidak dieksekusi

Alat pengujian: DevTools -> Network (URL, method, status, payload, response), Console (error JavaScript), phpMyAdmin (data tersimpan), dan opsional Postman/Thunder Client.

Screenshot Hasil Pengujian

Simpan gambar di folder screenshots/ pada root repository, lalu hapus baris > [HASIL SCREENSHOT] setelah gambar ditambahkan.

JSON endpoint

[HASIL SCREENSHOT] JSON endpoint GET - screenshots/json-endpoint.png

Halaman demo

[HASIL SCREENSHOT] Halaman artikel/api-demo - screenshots/halaman-demo.png

Network GET

[HASIL SCREENSHOT] Network tab: GET (status 200, response JSON) - screenshots/network-get.png

Network POST

[HASIL SCREENSHOT] Network tab: POST (payload, status 201) - screenshots/network-post.png

Data tersimpan

[HASIL SCREENSHOT] Data tersimpan di phpMyAdmin - screenshots/data-tersimpan.png

POST tanpa login

[HASIL SCREENSHOT] POST tanpa login (401) - screenshots/post-401.png

Input tidak valid

[HASIL SCREENSHOT] Input tidak valid ditolak (400) - screenshots/post-400.png

Kendala dan Debugging
Gejala	Pemeriksaan / perbaikan
response.json() error	Lihat Network -> Response; hapus output/spasi sebelum <?php di endpoint
Cannot redeclare ... di Database	Nama method baru bentrok dengan method lama; ganti salah satu
POST selalu 401	Pastikan sudah login dan session_start() ada di api/artikel.php
404 pada api-demo	Daftarkan route artikel/api-demo di whitelist index.php
Data tidak muncul ("data": [])	Cek nama tabel/kolom artikel dan isi tabel di phpMyAdmin
Fetch ke URL salah (404)	Samakan BASE_URL di artikel-api.js dengan nama folder project
500 saat GET	Periksa config.php, service MySQL, dan error_log Apache