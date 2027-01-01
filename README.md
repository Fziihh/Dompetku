# DompetKu — Paket PWA (Siap GitHub Pages)

Paket ini sudah siap diunggah ke **GitHub Pages** agar bisa diinstal langsung sebagai aplikasi (PWA) di Android, iPhone, maupun desktop dan tetap berjalan **100% offline**.

## Isi Paket
- `index.html` — Aplikasi utama DompetKu (semua CSS, ikon SVG, dan grafik donat sudah tertanam, tanpa CDN eksternal)
- `manifest.json` — Konfigurasi nama, warna tema, tampilan standalone, dan ikon aplikasi
- `sw.js` — Service Worker untuk menyimpan cache agar tetap bisa dibuka tanpa internet
- `icon-192.png` & `icon-512.png` — Ikon aplikasi
- `README.md` — Panduan unggah ke GitHub Pages

## Cara Deploy ke GitHub Pages
1. Buka [GitHub](https://github.com) lalu buat repository baru (misalnya `dompetku`), pilih **Public**.
2. Ekstrak file zip ini, lalu unggah **semua file** di dalamnya (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`) ke root repository tersebut (**Add file → Upload files → Commit changes**).
3. Masuk ke menu **Settings → Pages**.
4. Pada bagian **Build and deployment**, pilih **Source: Deploy from a branch**, lalu pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu sekitar 1–2 menit sampai link `https://<username>.github.io/dompetku/` aktif.

## Cara Instal sebagai Aplikasi
- **Android (Chrome)**: Buka link GitHub Pages → ketuk menu titik tiga (`⋮`) → pilih **Tambahkan ke layar utama / Instal aplikasi**.
- **iPhone (Safari)**: Buka link → ketuk ikon **Share** → pilih **Add to Home Screen**.
- **Desktop (Chrome/Edge)**: Klik ikon **Instal** di sisi kanan address bar.

## Catatan Data
- Semua data pemasukan, pengeluaran, dan tabungan tersimpan otomatis di `localStorage` perangkat masing-masing (tidak dikirim ke server mana pun).
- Gunakan tombol **Backup** di dalam aplikasi secara berkala untuk menyimpan cadangan file `.json`.
