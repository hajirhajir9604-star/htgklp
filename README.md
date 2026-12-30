# Hitung Kelapa Syamsul Bahri

Aplikasi web (PWA) kalkulator hitung kelapa yang dapat diinstal ke layar utama HP dan digunakan secara **offline**.

## Daftar File
- `index.html` — Halaman utama aplikasi beserta logika perhitungan dan cetak struk.
- `manifest.json` — Konfigurasi aplikasi PWA (nama aplikasi, tema warna, dan ikon).
- `sw.js` — *Service Worker* agar aplikasi bisa diinstal dan tetap berjalan tanpa koneksi internet.
- `icon-192.png` & `icon-512.png` — Ikon aplikasi untuk layar utama Android/iOS.

## Cara Upload ke GitHub & Mengaktifkan Aplikasi
1. Buat repository baru di GitHub (misalnya: `hitung-kelapa`).
2. Unggah **semua file** di dalam folder ini (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`) langsung ke halaman utama (*root*) repository tersebut.
3. Buka menu **Settings** > **Pages** di repository GitHub Anda.
4. Pada bagian **Build and deployment** -> **Branch**, pilih `main` (atau `master`) dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu 1–2 menit hingga tautan GitHub Pages muncul (contoh: `https://username.github.io/hitung-kelapa/`).
6. Buka tautan tersebut menggunakan Chrome (Android) atau Safari (iPhone), lalu klik tombol **"Pasang / Unduh Aplikasi ke HP"** atau pilih menu browser **"Tambahkan ke Layar Utama" (Add to Home Screen)**.
