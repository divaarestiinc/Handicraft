# KriyaNusa - Pusat Kerajinan Lokal Terlengkap 🇮🇩

## 📜 Deskripsi

**KriyaNusa** adalah platform marketplace berbasis web single-page application (SPA) yang dirancang untuk memfasilitasi jual beli kerajinan tangan lokal Indonesia. Aplikasi ini dibangun dengan pendekatan *lightweight* menggunakan **HTML5**, **Tailwind CSS**, dan **Alpine.js**, tanpa memerlukan backend server (menggunakan `localStorage` browser sebagai basis data).

## ✨ Fitur Utama

- **Multi-Role System**: Mendukung 3 peran pengguna (Admin, Penjual, Pembeli).
- **Manajemen Produk (CRUD)**:
  - **Admin**: Dapat melihat dan mengelola semua produk di platform.
  - **Penjual**: Hanya dapat mengelola produk toko mereka sendiri.
- **Katalog Belanja**:
  - Pencarian real-time.
  - Filter berdasarkan Kategori (Anyaman, Tekstil, Kayu, dll).
  - Filter rentang harga.
  - Sorting produk (Terbaru, Termurah, Terlaris).
- **Keranjang Belanja**: Menambah, mengubah jumlah, dan menghapus item.
- **Checkout Simulasi**: Formulir pengiriman dan pemilihan metode pembayaran.
- **Riwayat Pesanan**: Melihat status pesanan (Dipesan, Diproses, Dikirim, Selesai).
- **Desain Responsif**: Tampilan modern dan mobile-friendly dengan Tailwind CSS.
- **Mode Tamu**: Pengunjung dapat melihat-lihat produk tanpa login.

## 🛠️ Teknologi yang Digunakan

- **HTML5**: Struktur halaman semantik.
- **Tailwind CSS (CDN)**: Framework CSS utility-first untuk styling cepat dan responsif.
- **Alpine.js (CDN)**: Framework JavaScript ringan untuk reaktivitas dan state management.
- **Local Storage API**: Penyimpanan data persisten di sisi klien (browser).

## 🚀 Cara Menjalankan

Karena aplikasi ini adalah *static web page*, Anda tidak memerlukan instalasi Node.js, PHP, atau database server.

1.  **Download** atau **Clone** repositori ini.
2.  Buka file `index.html` menggunakan browser modern (Chrome, Edge, Firefox, Safari).
3.  Aplikasi siap digunakan!

> **Catatan**: Pastikan Anda terhubung ke internet saat pertama kali membuka aplikasi untuk memuat library Tailwind CSS dan Alpine.js dari CDN.

## 🔐 Akun Demo

Gunakan akun berikut untuk mencoba berbagai fitur berdasarkan peran pengguna:

| Peran (Role) | Email | Password | Akses |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin@kriyanusa.com` | `123` | Dashboard Admin (Kelola semua produk & user) |
| **Penjual** | `seller@kriyanusa.com` | `123` | Dashboard Toko (Kelola produk sendiri) |
| **Pembeli** | `buyer@gmail.com` | `123` | Belanja, Keranjang, Checkout, Riwayat Pesanan |

## 📂 Struktur File

Hanya terdiri dari satu file utama untuk kemudahan distribusi dan pembelajaran:

- `index.html`: Berisi semua kode HTML, CSS Custom, dan Logika JavaScript (Alpine.js).

## 📝 Lisensi

Proyek ini dibuat untuk tujuan demonstrasi dan pembelajaran pengembangan web modern dengan *stack* minimalis. Bebas digunakan dan dimodifikasi.

---
*Dibuat dengan ❤️ untuk kemajuan UMKM Indonesia.*
