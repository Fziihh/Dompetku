# DompetKu

Aplikasi **Progressive Web App (PWA)** pencatat keuangan pribadi yang ringan, responsif, dan mendukung sinkronisasi cloud otomatis antar perangkat menggunakan **Supabase**.

**Live Demo:** [fziihh.github.io/Dompetku](https://fziihh.github.io/Dompetku/)

## Fitur Utama

- **Ringkasan Keuangan** — Menampilkan **Total Uang** (akumulasi saldo seluruh bulan) serta ringkasan **Total Pemasukan** dan **Total Pengeluaran** per bulan secara berdampingan.
- **Analitik Kategori** — Visualisasi proporsi pengeluaran bulanan per kategori menggunakan grafik donat SVG interaktif tanpa dependensi library chart eksternal.
- **Kalender Pengeluaran Harian** — Peta intensitas pengeluaran per tanggal dengan panel rincian harian untuk memantau dan mencatat transaksi dengan cepat.
- **Manajemen Transaksi** — Pencarian, filter berdasarkan jenis dan kategori, pengeditan, penghapusan, serta ekspor data bulanan ke format **CSV**.
- **Manajemen Tabungan** — Dukungan beberapa jenis tabungan (Dana Darurat, Tabungan Reguler, Deposito, Emas & Logam Mulia, Investasi, Target/Impian) lengkap dengan progres target, fitur setor/tarik, dan riwayat mutasi.
- **Sinkronisasi Cloud & Mode Offline** — Autentikasi email/password dan sinkronisasi otomatis ke **Supabase (PostgreSQL)** dengan **Row Level Security (RLS)**, tetap dapat diakses secara lokal melalui `localStorage` dan Service Worker.
- **Backup & Restore** — Ekspor dan impor seluruh data transaksi serta tabungan dalam format **JSON**.

## Teknologi

- **Frontend:** HTML5, CSS3 (Custom Properties & Responsive Grid), Vanilla JavaScript
- **PWA:** Web App Manifest (`manifest.json`) & Service Worker (`sw.js`, strategi *network-first* untuk pembaruan cepat)
- **Backend & Database:** [Supabase](https://supabase.com) (Auth & PostgreSQL dengan RLS)
- **Hosting:** GitHub Pages

## Struktur File

```text
├── index.html       # Aplikasi utama (UI, logika, SVG inline, integrasi Supabase)
├── manifest.json    # Konfigurasi metadata & ikon PWA
├── sw.js            # Service Worker untuk caching & dukungan offline
├── icon-192.png     # Ikon aplikasi 192×192
├── icon-512.png     # Ikon aplikasi 512×512
└── README.md        # Dokumentasi proyek
