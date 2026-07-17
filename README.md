# Aplikasi Servis HP

Aplikasi sederhana berbasis Streamlit untuk mengelola produk/bahan servis HP, mencari sparepart, mencatat penjualan, dan melihat rekap hasil penjualan.

## Fitur

1. **➕ Tambah Produk / Bahan** — input nama, kategori, modal, harga jual, stok
2. **🔍 Cari Produk** — pencarian nama + filter kategori
3. **🧾 Catat Penjualan** — pilih produk, jumlah terjual, otomatis hitung total & untung
4. **📊 Rekap Penjualan** — total omzet, total untung, grafik omzet per hari, produk terlaris, unduh CSV

## Menjalankan di komputer sendiri

```bash
pip install -r requirements.txt
streamlit run app.py
```

Aplikasi akan terbuka otomatis di browser, biasanya di `http://localhost:8501`.

## Upload ke GitHub

1. Buat repository baru di GitHub (bisa privat atau publik)
2. Di folder ini, jalankan:

```bash
git init
git add .
git commit -m "Aplikasi servis HP versi awal"
git branch -M main
git remote add origin https://github.com/USERNAME/NAMA-REPO.git
git push -u origin main
```

Ganti `USERNAME` dan `NAMA-REPO` sesuai punyamu.

## Deploy gratis ke Streamlit Community Cloud

1. Buka [share.streamlit.io](https://share.streamlit.io) dan login dengan akun GitHub
2. Klik **New app**
3. Pilih repository yang tadi di-upload, branch `main`, dan file utama `app.py`
4. Klik **Deploy** — tunggu beberapa menit, aplikasi akan online dengan link publik yang bisa dibuka lewat HP

## Catatan penting soal penyimpanan data

Aplikasi ini memakai database **SQLite** (`data_servis.db`) yang otomatis dibuat saat pertama kali dijalankan. Ini cukup untuk latihan kelas dan pemakaian pribadi.

⚠️ Kalau di-deploy ke Streamlit Community Cloud, penyimpanan bersifat **sementara**: data bisa hilang saat aplikasi restart, sleep karena tidak dipakai, atau saat kamu push update baru. Untuk kelas/latihan ini biasanya tidak masalah. Kalau nanti dipakai untuk usaha beneran dan datanya harus aman permanen, sebaiknya pindah ke database eksternal seperti Supabase, Turso, atau Google Sheets (bisa dibantu diubah ke situ kalau diperlukan).
