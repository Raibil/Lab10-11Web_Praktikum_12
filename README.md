# Lab10Web – Praktikum 12: Integrasi API dan Web Dinamis

## Deskripsi Project

Praktikum 12 merupakan pengembangan dari aplikasi modular yang telah dibuat pada Praktikum 10 (PHP OOP dan Framework Modular) dan Praktikum 11 (Autentikasi dan Manajemen Sesi).

Pada praktikum ini, aplikasi dikembangkan dengan menambahkan fitur **REST API** untuk mengelola data artikel menggunakan format JSON serta halaman demonstrasi yang memanfaatkan **Fetch API (AJAX)**. Dengan demikian, aplikasi dapat mengambil, menambahkan, memperbarui, dan menghapus data tanpa harus memuat ulang halaman.

### Fitur Utama

Fitur dari praktikum sebelumnya tetap dipertahankan, yaitu:

- CRUD artikel.
- Class Form dan Database.
- Template dan sistem routing.
- Registrasi, login, dan logout.
- Manajemen session dan role pengguna.

Adapun fitur baru yang ditambahkan pada Praktikum 12 meliputi:

1. REST API melalui endpoint `api/artikel.php` dengan respons JSON.
2. Fetch GET untuk menampilkan daftar artikel.
3. Tampilan state loading, data kosong, dan error.
4. Fetch POST untuk menambahkan artikel tanpa reload halaman.
5. Method PUT dan PATCH untuk memperbarui artikel.
6. Method DELETE untuk menghapus artikel.
7. Validasi ID dan penggunaan prepared statement.
8. Autentikasi API untuk seluruh method yang mengubah data.
9. Penambahan method publik pada class Database dengan tetap mempertahankan prinsip enkapsulasi.

---

## Kebutuhan Perangkat

Perangkat lunak yang diperlukan untuk menjalankan aplikasi:

- PHP 8.x
- Apache (XAMPP atau Laragon).
- MySQL / MariaDB.
- Visual Studio Code.
- Browser modern yang mendukung Fetch API.
- DevTools untuk pengujian.
- Postman atau Thunder Client (opsional).

**Catatan:** Pastikan Apache telah mengaktifkan `mod_rewrite` dan konfigurasi `AllowOverride All`.

---

## Cara Menjalankan Aplikasi

### 1. Clone Repository

Buka terminal pada folder `htdocs` XAMPP, kemudian jalankan perintah:

```bash
git clone <url-repository> lab10_php_oop_12
```

Struktur lokasi project:

```text
htdocs/
└── lab10_php_oop_12/
    └── aplikasi_modular/
```

### 2. Jalankan XAMPP

Aktifkan layanan berikut melalui XAMPP Control Panel:

- Apache
- MySQL

### 3. Konfigurasi Database

Buat database dan tabel sesuai dengan bagian [Konfigurasi Database](#konfigurasi-database).

### 4. Sesuaikan RewriteBase

Buka file `aplikasi_modular/.htaccess`, kemudian sesuaikan konfigurasi `RewriteBase` dengan nama folder project.

```apache
RewriteBase /lab10_php_oop_12/aplikasi_modular/
```

### 5. Sesuaikan BASE_URL

Buka file:

`aplikasi_modular/assets/js/artikel-api.js`

Sesuaikan nilai `BASE_URL` dengan lokasi folder project.

```javascript
const BASE_URL = '/lab10_php_oop_12/aplikasi_modular';
```

Pastikan URL pada pemanggilan file JavaScript di `module/artikel/api-demo.php` juga menggunakan lokasi yang sesuai.

### 6. Buka Aplikasi

Jalankan aplikasi melalui browser:

```text
http://localhost/lab10_php_oop_12/aplikasi_modular/
```

Untuk mencoba fitur REST API dan Fetch API, buka halaman:

```text
http://localhost/lab10_php_oop_12/aplikasi_modular/artikel/api-demo
```

Login terlebih dahulu melalui halaman `/auth/login` untuk mencoba fitur penambahan, perubahan, dan penghapusan artikel.

---

## Konfigurasi Database

Sesuaikan konfigurasi database pada file:

`aplikasi_modular/config.php`

Contoh konfigurasi:

```php
<?php

$config = [
    "host"     => "localhost",
    "username" => "root",
    "password" => "",
    "db_name"  => "latihan_oop"
];
```

### Struktur Tabel

Tabel yang digunakan dalam aplikasi terdiri dari tabel `users` dan `artikel`.

**1. Tabel Users**

Digunakan untuk menyimpan data pengguna dan autentikasi pada Praktikum 11.

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    email VARCHAR(120) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL DEFAULT 'user'
);
```

**2. Tabel Artikel**

Digunakan untuk menyimpan data artikel yang dikelola melalui REST API pada Praktikum 12.

```sql
CREATE TABLE artikel (
    id INT AUTO_INCREMENT PRIMARY KEY,
    judul VARCHAR(200) NOT NULL,
    isi TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

> **Keamanan:** Jangan mengunggah kredensial database produksi atau informasi sensitif ke repository GitHub publik.

---

## Struktur Folder Project

Berikut struktur folder aplikasi setelah pengembangan Praktikum 12:

```text
lab10_php_oop_12/
└── aplikasi_modular/
    ├── .htaccess
    ├── config.php
    ├── index.php
    │
    ├── api/
    │   └── artikel.php
    │
    ├── assets/
    │   └── js/
    │       └── artikel-api.js
    │
    ├── class/
    │   ├── Database.php
    │   ├── Form.php
    │   └── Auth.php
    │
    ├── module/
    │   ├── artikel/
    │   │   ├── index.php
    │   │   ├── tambah.php
    │   │   ├── ubah.php
    │   │   └── api-demo.php
    │   │
    │   ├── auth/
    │   │   ├── register.php
    │   │   ├── login.php
    │   │   └── logout.php
    │   │
    │   ├── dashboard/
    │   │   ├── index.php
    │   │   └── profil.php
    │   │
    │   └── admin/
    │       └── kelola.php
    │
    └── template/
        ├── header.php
        ├── sidebar.php
        └── footer.php
```

**Keterangan file baru pada Praktikum 12:**

| File | Fungsi |
|---|---|
| `api/artikel.php` | Endpoint REST API untuk pengelolaan artikel. |
| `assets/js/artikel-api.js` | Menangani komunikasi Fetch API GET dan POST. |
| `module/artikel/api-demo.php` | Halaman demonstrasi REST API. |
| `class/Database.php` | Penambahan method untuk mengambil, menambah, memperbarui, dan menghapus artikel. |

---

## Dokumentasi REST API

### Endpoint

Alamat endpoint REST API:

```text
http://localhost/lab10_php_oop_12/aplikasi_modular/api/artikel.php
```

Seluruh respons API menggunakan format JSON dengan header:

```http
Content-Type: application/json; charset=utf-8
```

### Daftar Method API

| Method | URL | Autentikasi | Fungsi |
|---|---|---|---|
| GET | `/api/artikel.php` | Tidak | Mengambil daftar artikel. |
| POST | `/api/artikel.php` | Login | Menambahkan artikel. |
| PUT | `/api/artikel.php?id=N` | Login | Mengganti seluruh data artikel. |
| PATCH | `/api/artikel.php?id=N` | Login | Memperbarui sebagian data artikel. |
| DELETE | `/api/artikel.php?id=N` | Login | Menghapus artikel. |

### 1. GET – Mengambil Daftar Artikel

Method GET digunakan untuk mengambil seluruh data artikel dari database.

**Respons: 200 OK**

```json
{
    "success": true,
    "data": [
        {
            "id": 2,
            "judul": "Artikel kedua",
            "isi": "Isi artikel kedua"
        },
        {
            "id": 1,
            "judul": "Belajar API",
            "isi": "Isi artikel pertama"
        }
    ]
}
```

Apabila tabel artikel masih kosong, API akan menghasilkan:

```json
{
    "success": true,
    "data": []
}
```

### 2. POST – Menambahkan Artikel

Method POST digunakan untuk menambahkan artikel baru ke database.

**Request (Content-Type: application/json):**

```json
{
    "judul": "Judul artikel",
    "isi": "Isi artikel"
}
```

**Respons: 201 Created**

```json
{
    "success": true,
    "message": "Artikel berhasil ditambahkan",
    "id": 3
}
```

**Contoh implementasi Fetch API:**

```javascript
fetch('/lab10_php_oop_12/aplikasi_modular/api/artikel.php', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        judul: 'Judul',
        isi: 'Isi'
    })
})
.then(response => response.json())
.then(data => console.log(data));
```

### 3. PUT dan PATCH – Memperbarui Artikel

Kedua method digunakan untuk memperbarui data artikel berdasarkan ID.

**PUT**

Mengganti seluruh data artikel. Field `judul` dan `isi` wajib dikirim.

Contoh URL:

```text
/api/artikel.php?id=3
```

**PATCH**

Memperbarui sebagian data artikel. Pengguna dapat mengirim salah satu atau kedua field, yaitu `judul` dan `isi`.

Contoh URL:

```text
/api/artikel.php?id=3
```

**Respons: 200 OK**

```json
{
    "success": true,
    "message": "Artikel berhasil diperbarui"
}
```

### 4. DELETE – Menghapus Artikel

Method DELETE digunakan untuk menghapus artikel berdasarkan ID.

Contoh URL:

```text
/api/artikel.php?id=3
```

**Respons: 200 OK**

```json
{
    "success": true,
    "message": "Artikel berhasil dihapus"
}
```

---

## Format Error dan HTTP Status

Apabila terjadi kesalahan saat menjalankan API, sistem akan memberikan respons JSON.

Contoh:

```json
{
    "success": false,
    "message": "Pesan kesalahan"
}
```

Daftar HTTP status yang digunakan:

| Status | Keterangan |
|---|---|
| 200 | Permintaan berhasil diproses. |
| 201 | Data berhasil dibuat. |
| 400 | Input tidak valid, ID tidak valid, atau JSON rusak. |
| 401 | Pengguna belum login untuk method yang membutuhkan autentikasi. |
| 404 | Artikel dengan ID yang diminta tidak ditemukan. |
| 405 | HTTP method tidak didukung. |
| 500 | Terjadi kesalahan pada server atau database. |

---

## Autentikasi REST API

REST API menggunakan mekanisme session cookie yang telah diterapkan pada Praktikum 11.

Ketentuan autentikasi:

- GET dapat diakses tanpa login.
- POST hanya dapat digunakan oleh pengguna yang sudah login.
- PUT hanya dapat digunakan oleh pengguna yang sudah login.
- PATCH hanya dapat digunakan oleh pengguna yang sudah login.
- DELETE hanya dapat digunakan oleh pengguna yang sudah login.

Endpoint memeriksa keberadaan `$_SESSION['user']` untuk memastikan pengguna telah melakukan autentikasi.

Apabila pengguna belum login dan mencoba menggunakan method yang mengubah data, API akan memberikan status HTTP `401 Unauthorized` dalam format JSON, bukan melakukan redirect ke halaman login.

**Catatan keamanan:** Untuk penggunaan pada lingkungan produksi, diperlukan perlindungan tambahan seperti CSRF token dan koneksi HTTPS.

---

## Daftar Route Aplikasi

Base URL:

```text
http://localhost/lab10_php_oop_12/aplikasi_modular
```

| Route | Hak Akses | Keterangan |
|---|---|---|
| `/artikel/index` | Publik | Menampilkan daftar artikel. |
| `/artikel/tambah` | Login | Menambahkan artikel. |
| `/artikel/ubah` | Login | Memperbarui artikel. |
| `/artikel/api-demo` | Publik | Halaman demonstrasi Fetch API. |
| `/auth/register` | Publik | Registrasi pengguna. |
| `/auth/login` | Publik | Login pengguna. |
| `/auth/logout` | Publik | Logout pengguna. |
| `/dashboard/index` | Login | Halaman dashboard. |
| `/dashboard/profil` | Login | Halaman profil pengguna. |
| `/admin/kelola` | Login + Admin | Mengelola pengguna. |
| `/api/artikel.php` | Sesuai method API | Endpoint REST API. |

---

## Langkah Pengujian

Pengujian dilakukan untuk memastikan seluruh fitur REST API dan Fetch API berjalan sesuai dengan fungsinya.

| No. | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| 1 | GET endpoint artikel | Status 200 dan JSON daftar artikel. |
| 2 | GET ketika tabel kosong | Menghasilkan `"data": []`. |
| 3 | POST tanpa judul atau isi | Status 400 dan pesan validasi. |
| 4 | POST tanpa login | Status 401 dan respons JSON. |
| 5 | POST valid setelah login | Status 201 dan data tersimpan. |
| 6 | Menggunakan method tidak didukung | Status 405. |
| 7 | Database tidak tersedia | Status 500 dengan pesan umum. |
| 8 | Fetch mengalami kegagalan jaringan | Pesan error ditampilkan pada halaman. |
| 9 | Data mengandung karakter HTML | Ditampilkan sebagai teks dan tidak dieksekusi. |

### Alat Pengujian

Beberapa alat yang digunakan untuk melakukan pengujian:

- **Browser DevTools – Network:** Memeriksa URL, HTTP method, status, payload, dan response.
- **Browser DevTools – Console:** Memeriksa kesalahan JavaScript.
- **phpMyAdmin:** Memastikan data berhasil tersimpan di database.
- **Postman / Thunder Client:** Menguji endpoint API secara manual (opsional).

---

## Screenshot Hasil Pengujian

Berikut dokumentasi hasil implementasi dan pengujian Praktikum 12.

Simpan seluruh gambar hasil pengujian ke dalam folder `screenshots/` pada root repository GitHub.

### 1. JSON Endpoint GET

Menampilkan hasil respons JSON dari endpoint REST API ketika mengambil daftar artikel.

<img width="940" height="97" alt="image" src="https://github.com/user-attachments/assets/3b727e17-f68b-4f7b-8dce-e5af7842c215" />

### 2. Halaman Demo Fetch API

Menampilkan halaman demonstrasi artikel yang menggunakan Fetch API.

<img width="653" height="234" alt="image" src="https://github.com/user-attachments/assets/06b85ad8-6cea-4bd4-8d7d-3430e9c3478f" />

### 3. Network GET

Menampilkan proses pengambilan data artikel melalui Fetch API dengan status HTTP 200.

<img width="818" height="245" alt="image" src="https://github.com/user-attachments/assets/1cc2a197-3990-405f-a7e8-520345682f7e" />

### 4. Network POST

Menampilkan proses pengiriman data artikel melalui Fetch API dengan status HTTP 201.

<img width="835" height="461" alt="image" src="https://github.com/user-attachments/assets/55abffa3-a8ae-4675-bf21-d3cc73f54aee" />

### 5. Data Berhasil Tersimpan

Menampilkan data artikel yang berhasil disimpan ke database melalui phpMyAdmin.

<img width="940" height="140" alt="image" src="https://github.com/user-attachments/assets/185db7b1-8304-42ee-9afb-d8b38076759b" />

### 6. POST Tanpa Login

Menampilkan hasil pengujian autentikasi ketika pengguna mencoba menambahkan artikel tanpa login.

<img width="940" height="271" alt="image" src="https://github.com/user-attachments/assets/2d27ec00-2bbd-46e1-8e74-382fbb6c9c7f" />

### 7. Input Tidak Valid

Menampilkan hasil validasi ketika pengguna mengirimkan data artikel yang tidak lengkap.

<img width="818" height="124" alt="image" src="https://github.com/user-attachments/assets/2e20ae13-eb0b-401f-970f-8e1fb15e8ccc" />

---

## Kendala dan Debugging

Berikut beberapa kendala yang mungkin ditemukan selama proses implementasi beserta pemeriksaannya.

| Kendala | Pemeriksaan / Solusi |
|---|---|
| `response.json()` error | Periksa Network → Response dan pastikan endpoint tidak menghasilkan output tambahan sebelum JSON. |
| `Cannot redeclare ...` pada Database | Periksa kemungkinan nama method baru bentrok dengan method yang sudah ada. |
| POST selalu menghasilkan 401 | Pastikan pengguna sudah login dan `session_start()` dipanggil pada endpoint API. |
| 404 pada halaman api-demo | Pastikan route `artikel/api-demo` telah didaftarkan pada whitelist di `index.php`. |
| Data tidak muncul (`data: []`) | Periksa nama tabel, kolom, dan isi tabel artikel di phpMyAdmin. |
| Fetch menggunakan URL yang salah | Sesuaikan `BASE_URL` pada file `artikel-api.js` dengan lokasi folder project. |
| Status 500 ketika GET | Periksa `config.php`, layanan MySQL, dan `error_log` Apache. |

---
