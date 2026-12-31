# MyWallet

> Aplikasi pencatatan keuangan pribadi untuk mengelola dompet, rekening, pemasukan, pengeluaran, dan riwayat transaksi dalam satu dashboard.

[![Laravel](https://img.shields.io/badge/Laravel-10.x-red)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.1%2B-777BB4)](https://www.php.net)
[![License](https://img.shields.io/badge/License-MIT-green)](composer.json)

## Overview

MyWallet merupakan aplikasi web berbasis Laravel yang membantu pengguna mencatat dan memantau kondisi keuangan pribadi. Pengguna dapat mengelola saldo dompet dan beberapa rekening, mencatat transaksi pemasukan/pengeluaran, melihat riwayat transaksi, serta memantau ringkasan keuangan melalui dashboard dan grafik.

Aplikasi juga menyediakan fitur sosial terbatas berupa pencarian pengguna, permintaan pertemanan, penerimaan/penolakan notifikasi, serta halaman profil pengguna.

## Preview

<!-- Tambahkan screenshot aplikasi di folder docs/images/ lalu tampilkan di sini. -->

Belum tersedia.

**Live Demo:** Belum tersedia.

## Features

- Registrasi, login, dan logout pengguna
- Dashboard ringkasan total saldo, saldo dompet, saldo rekening, pengeluaran, dan transaksi terbaru
- Grafik pemasukan dan pengeluaran bulanan
- Manajemen saldo dompet
- Manajemen rekening beserta nomor rekening dan saldo
- Pencatatan transaksi pemasukan dan pengeluaran
- Edit dan hapus transaksi beserta penyesuaian saldo terkait
- Riwayat transaksi dengan pagination
- Pencarian pengguna berdasarkan username dan ID pengguna
- Permintaan pertemanan serta penerimaan atau penolakan melalui notifikasi
- Daftar pertemanan
- Profil pengguna, foto profil, nama, username, email, dan nomor telepon
- Status online/offline pengguna
- SweetAlert untuk feedback aksi aplikasi

## Tech Stack

**Frontend:**

- Blade Templates
- HTML, CSS, dan JavaScript
- Tailwind CSS (CDN)
- jQuery
- Chart.js
- SweetAlert2
- Select2
- Boxicons

**Backend:**

- PHP 8.1+
- Laravel 10
- Laravel Sanctum
- Eloquent ORM

**Database:**

- MySQL (default pada `.env.example`)

**Tools:**

- Composer
- NPM
- Vite
- Laravel Pint
- PHPUnit
- Laravel Clockwork

## Getting Started

### Prerequisites

- PHP 8.1 atau lebih baru
- Composer
- Node.js dan NPM
- MySQL
- Ekstensi PHP yang dibutuhkan Laravel, seperti BCMath, Ctype, Fileinfo, JSON, Mbstring, OpenSSL, PDO, Tokenizer, dan XML

### Installation

1. Clone repository.

    ```bash
    git clone <repository-url> my-wallet
    cd my-wallet
    ```

2. Install dependency PHP.

    ```bash
    composer install
    ```

3. Install dependency frontend.

    ```bash
    npm install
    ```

4. Buat file environment.

    ```bash
    cp .env.example .env
    ```

    Untuk Windows Command Prompt:

    ```bat
    copy .env.example .env
    ```

5. Generate application key.

    ```bash
    php artisan key:generate
    ```

6. Buat database MySQL, misalnya `my_wallet`, lalu sesuaikan konfigurasi database pada `.env`.

    ```env
    DB_CONNECTION=mysql
    DB_HOST=127.0.0.1
    DB_PORT=3306
    DB_DATABASE=my_wallet
    DB_USERNAME=root
    DB_PASSWORD=
    ```

7. Jalankan migration.

    ```bash
    php artisan migrate
    ```

8. Buat symbolic link untuk file yang diunggah.

    ```bash
    php artisan storage:link
    ```

9. Jalankan asset bundler.

    Untuk development:

    ```bash
    npm run dev
    ```

    Untuk production build:

    ```bash
    npm run build
    ```

10. Jalankan aplikasi Laravel.

    ```bash
    php artisan serve
    ```

    Aplikasi dapat diakses melalui `http://127.0.0.1:8000`.

## Environment Variables

| Variable | Description | Required |
| --- | --- | --- |
| `APP_NAME` | Nama aplikasi | Yes |
| `APP_ENV` | Environment aplikasi, misalnya `local` atau `production` | Yes |
| `APP_KEY` | Encryption key aplikasi | Yes |
| `APP_DEBUG` | Menampilkan detail error saat development | Yes |
| `APP_URL` | URL utama aplikasi | Yes |
| `DB_CONNECTION` | Driver database, default `mysql` | Yes |
| `DB_HOST` | Host database | Yes |
| `DB_PORT` | Port database | Yes |
| `DB_DATABASE` | Nama database | Yes |
| `DB_USERNAME` | Username database | Yes |
| `DB_PASSWORD` | Password database | Sesuaikan |
| `SESSION_DRIVER` | Penyimpanan sesi, default `file` | Yes |
| `CACHE_DRIVER` | Penyimpanan cache, default `file` | Yes |
| `QUEUE_CONNECTION` | Koneksi queue, default `sync` | Yes |

## Project Structure

```text
my-wallet/
├── app/
│   ├── Http/Controllers/   # Controller autentikasi, dashboard, transaksi, dan fitur pengguna
│   └── Models/             # Model Eloquent
├── bootstrap/
├── config/
├── database/
│   ├── migrations/         # Skema tabel aplikasi
│   └── seeders/
├── public/                 # Asset publik, gambar, CSS, dan JavaScript
├── resources/
│   ├── js/
│   ├── css/
│   └── views/              # Blade templates
├── routes/
│   └── web.php             # Route web aplikasi
├── tests/
├── .env.example
├── composer.json
├── package.json
└── README.md
```

## API Documentation

Aplikasi saat ini memiliki satu route JSON internal untuk data grafik dashboard:

### Monthly Wallet Activity

```http
GET /api/wallet
```

Endpoint ini mengembalikan total `money_out` dan `money_in` dari transaksi pengguna yang sedang login, dikelompokkan berdasarkan bulan Januari sampai Desember.

Contoh struktur respons:

```json
{
  "money_out": [[0], [0]],
  "money_in": [[0], [0]]
}
```

> Perlu diperhatikan bahwa endpoint tersebut saat ini tidak dilindungi middleware autentikasi dan aksesnya perlu ditinjau sebelum digunakan sebagai API publik.

## Database

Migration utama membentuk tabel berikut:

- `users` - data akun, profil, ID pengguna, level, foto, dan status online
- `wallets` - saldo dompet milik pengguna
- `rekenings` - rekening pengguna beserta bank, nomor, dan saldo
- `purchases` - riwayat transaksi pemasukan/pengeluaran
- `friendlists` - hubungan pertemanan antar pengguna
- `notifications` - permintaan dan status pertemanan
- `reminders` - tabel scaffold untuk pengingat; fitur belum diimplementasikan

Relasi utama:

- Satu pengguna dapat memiliki banyak dompet, rekening, transaksi, pertemanan, dan notifikasi.
- Setiap transaksi dapat dikaitkan dengan dompet atau rekening.
- Notifikasi pertemanan dapat menghasilkan dua data relasi pertemanan.

## Testing

Jalankan test dengan PHPUnit:

```bash
php artisan test
```

Atau:

```bash
vendor/bin/phpunit
```

## Future Improvements

- Menyelesaikan dan mengintegrasikan fitur reminder
- Menambah authorization dan policy untuk data pengguna
- Melindungi endpoint `/api/wallet` dengan autentikasi
- Menambahkan foreign key constraint yang lengkap pada migration
- Membuat unit dan feature test yang mencakup transaksi serta autentikasi
- Memperbaiki konsistensi validasi dan penanganan saldo
- Menambahkan screenshot aplikasi dan live demo
- Memindahkan dependency CDN ke package manager bila diperlukan

## License

Proyek ini menggunakan lisensi MIT sebagaimana ditetapkan pada [composer.json](composer.json).

## Author

**Muhammad Ega Dermawan**

- Portfolio: [mhdegadermawan.vercel.app](https://mhdegadermawan.vercel.app/)
