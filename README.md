# DompetKu PWA + Supabase (GitHub Pages)

Paket ini sudah terhubung dengan **Supabase** (Auth Email/Password + database PostgreSQL online + sinkronisasi otomatis antar perangkat) sekaligus tetap memiliki **cache lokal** agar cepat dibuka.

## Cara Memasang Kredensial Supabase
1. Buka file `index.html` dengan Notepad / VS Code / editor teks.
2. Cari 2 baris ini di bagian `<script>`:
   ```js
   const SUPABASE_URL = 'PASTE_SUPABASE_URL_DI_SINI';
   const SUPABASE_ANON_KEY = 'PASTE_SUPABASE_ANON_KEY_DI_SINI';
   ```
3. Ganti dengan **Project URL** dan **anon / publishable key** dari dashboard Supabase kamu (**Project Settings → API**).
4. Simpan `index.html`, lalu unggah dan timpa file lama di repository GitHub kamu (`index.html` dan `sw.js`).
5. Tunggu ~1 menit sampai GitHub Pages memperbarui, lalu buka aplikasinya → klik tombol **Cloud** di kanan atas → **Daftar Akun** atau **Masuk**.

## Tips Pertama Kali Sinkronisasi
- Jika sebelumnya sudah punya catatan lokal di HP/laptop, setelah login klik **Unggah Semua Data Lokal ke Cloud** sekali agar semua data berpindah ke Supabase.
- Setelah itu, setiap tambah/edit/hapus transaksi dan tabungan akan tersinkron otomatis ke database online.
