# CafeCycle

Aplikasi pemesanan dan pengelolaan kafe berbasis CLI (Python + PostgreSQL) dengan fitur **Anti-Waste Deals**: menu yang mendekati batas waktu dijual dengan harga promo agar stok tidak terbuang.

## Fitur Utama
- **Pelanggan (tanpa login):** melihat menu, memesan, membayar.
- **Karyawan:** pemesanan/kasir, kelola pesanan pelanggan, kelola stok, anti-waste deals, riwayat transaksi, rekomendasi menu.
- **Admin:** semua fitur karyawan + kelola menu, kelola akun karyawan, laporan penjualan.

## Struktur Berkas
| Berkas | Fungsi |
|---|---|
| `main.py` | Titik masuk aplikasi |
| `database.py` | Konfigurasi & koneksi PostgreSQL |
| `CafeCycle.sql` | Skrip inisialisasi database (tabel + data awal) |
| `login.py`, `pengguna.py` | Autentikasi & manajemen akun |
| `menu_utama.py`, `menu_data.py`, `kelola_menu.py`, `kelola_stok.py` | Menu & stok |
| `pemesanan.py`, `pesanan_pelanggan.py`, `riwayat.py`, `laporan.py` | Transaksi & laporan |
| `anti_waste.py`, `rekomendasi.py` | Fitur anti-waste & rekomendasi |
| `tampilan.py` | Helper tampilan & input |
| `requirements.txt` | Daftar dependency Python |

## 1. Prasyarat
- Python **3.10 atau lebih baru** (memakai `match-case`)
- PostgreSQL (disarankan versi 13+) dan pgAdmin
- pip
- Terminal / Command Prompt (disarankan Windows; di OS lain input password tidak menampilkan bintang)

## 2. Instalasi Dependency
Dari folder proyek:

```bash
# (opsional) buat virtual environment
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Linux/macOS

pip install -r requirements.txt
```

## 3. Konfigurasi Database
1. Pastikan layanan PostgreSQL berjalan.
2. Buat database kosong bernama **`CafeCycle`** (huruf besar/kecil harus sama):
   - pgAdmin: klik kanan *Databases* → *Create* → *Database…* → nama `CafeCycle`, atau
   - terminal: `psql -U postgres -c "CREATE DATABASE \"CafeCycle\";"`
3. Buka `database.py`, lalu sesuaikan dengan lingkungan Anda:

```python
HOST = "localhost"
PORT = 5432
NAMA_DB = "CafeCycle"
USER = "postgres"
PASSWORD = "<password PostgreSQL Anda>"
```

## 4. Inisialisasi Database & Data Awal
Jalankan `CafeCycle.sql` pada database `CafeCycle`:
- pgAdmin: klik kanan database `CafeCycle` → *Query Tool* → buka `CafeCycle.sql` → *Execute (F5)*, atau
- terminal: `psql -U postgres -d CafeCycle -f CafeCycle.sql`

Skrip ini membuat tabel (`pengguna`, `menu`, `anti_waste`, `transaksi`, `item_transaksi`) dan mengisi data contoh (akun, menu, deal, transaksi).

> **Perhatian:** skrip memuat perintah `TRUNCATE` yang **menghapus seluruh data lama** lalu mengisi ulang data contoh. Jangan dijalankan ulang jika ingin mempertahankan data.

## 5. Menjalankan Aplikasi
```bash
python main.py
```
Jika database mati / password salah / tabel belum dibuat, aplikasi menampilkan pesan yang menjelaskan langkah perbaikannya.

## 6. Akun Pengujian
| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Karyawan | `kasir1` | `kasir123` |
| Karyawan | `kasir2` | `kasir456` |
| Pelanggan | – (pilih menu **1** di layar awal, tanpa login) | – |

## 7. Skenario Uji Singkat
1. Menu awal → **1** (pelanggan) → pilih menu → bayar → catat nomor antrean.
2. Menu awal → **2** → login `kasir1` → cek pesanan pelanggan, stok, dan anti-waste deals.
3. Login `admin` → kelola menu, akun karyawan, dan lihat laporan penjualan.

## Pemecahan Masalah
| Pesan / gejala | Solusi |
|---|---|
| `Gagal terhubung ke database` | Cek PostgreSQL berjalan, serta `HOST/PORT/USER/PASSWORD` di `database.py` |
| `database "CafeCycle" does not exist` | Buat database `CafeCycle` (langkah 3) |
| `Struktur database belum lengkap` | Jalankan `CafeCycle.sql` (langkah 4) |
| `ModuleNotFoundError: psycopg2` | `pip install -r requirements.txt` |
| `SyntaxError` pada `match` | Python di bawah 3.10, perbarui Python |
