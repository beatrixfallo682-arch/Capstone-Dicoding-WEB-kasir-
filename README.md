# Web Kasir Ayam Goreng Bawang Putih Bu Ningsih

Aplikasi kasir berbasis React dan Vite. Supabase menyimpan akun, katalog, pesanan, dan pengaturan pembayaran. Express melayani API saat pengembangan lokal, sedangkan Cloudflare Pages Functions melayani API setelah deploy.

## Fitur

### Karyawan

- Membuat pesanan dan memproses pembayaran tunai, QRIS, atau transfer.
- Melihat riwayat pesanan milik akun yang sedang masuk.
- Mengajukan penghapusan pesanan kepada Pemilik.
- Mengubah pengaturan akunnya.

### Pemilik

- Melihat ringkasan penjualan dan laporan keuangan.
- Mengelola katalog, pengeluaran, QRIS, rekening, dan akun Karyawan.
- Meninjau permintaan penghapusan pesanan.
- Menggunakan Asisten AI dalam satu obrolan untuk bertanya tentang usaha, melihat ringkasan, memprediksi penjualan, dan mengaudit stok ayam. Prediksi ditampilkan sebagai kalimat dengan ringkasan total dan rincian per hari.
- Melihat riwayat obrolan Asisten AI yang tersimpan di Supabase.
- Mendapat notifikasi yang menyebut nama produk saat produk ditambahkan atau dihapus.

### Admin

- Membuat akun melalui popup Manajemen Akun dengan sandi awal.
- Mengelola status akun dan membuka halaman Admin dengan PIN.
- Membuat akun Pemilik pertama. Akun yang dibuat Admin langsung terkonfirmasi dan aktif.

## Menjalankan secara lokal

Gunakan Node.js `^20.19.0` atau `>=22.12.0`, beserta npm. Dari folder proyek, pasang dependensi:

```bash
npm install
```

Buat `.env.local` dari `.env.example`, lalu isi konfigurasi Supabase:

```dotenv
VITE_SUPABASE_URL=https://PROJECT_REF.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_...
SUPABASE_SERVICE_ROLE_KEY=...
```

`SUPABASE_SERVICE_ROLE_KEY` dipakai oleh API server dan jangan pernah dibagikan atau ditulis ke kode frontend. File `.env.local` diabaikan Git.

Jalankan aplikasi:

```bash
npm run dev
```

Buka `http://localhost:5173`. Perintah ini menjalankan Vite dan API Express lokal pada port `3001`. Tekan `Ctrl+C` di terminal untuk menghentikannya.

## Supabase dan akun

Aplikasi memakai tabel Supabase yang sudah ada untuk katalog (`katalog_produk`), pesanan (`transaksi`), pengaturan toko (`pengaturan_toko`), dan pengeluaran (`pengeluaran`). Profil dan role akun berada di `public.profiles`, sementara kredensial dikelola Supabase Auth.

Buat akun Admin pertama dari Authentication > Users di Supabase Dashboard. Pastikan email akun itu dikonfirmasi. Setelah masuk sebagai Admin, buka Manajemen Akun untuk membuat akun Pemilik pertama, lalu buat akun Admin atau Karyawan lain. Admin menentukan sandi awal dan akun baru langsung aktif. Aplikasi tidak memakai tombol daftar publik atau email undangan.

File SQL berada di `supabase/migrations/`. Migrasi penting untuk alur akun, API bersama, transaksi Karyawan, dan akses QRIS antara lain:

- `20261207160000_store_finance_data.sql`
- `20261208120000_cloudflare_shared_api.sql`
- `20261209130000_admin_first_seed_and_owner_invite.sql`
- `20261209140000_admin_created_accounts_active.sql`
- `20261209150000_add_transaction_employee_identity.sql`
- `20261209160000_store_payment_settings_access.sql`

Project Supabase yang dipakai saat ini memiliki migrasi lama yang diterapkan manual dan belum seluruhnya tercatat dalam migration history. Jangan jalankan `supabase db push` atau menjalankan semua file SQL secara berulang. Untuk project yang sudah ada, periksa skema dan migration history lalu terapkan hanya migrasi yang belum dijalankan. Migrasi `20261209150000` dan `20261209160000` sudah diterapkan pada project yang terhubung.

## Menggunakan dari perangkat lain di jaringan lokal

Komputer yang menjalankan aplikasi harus tetap menyala dan berada di jaringan yang sama dengan perangkat Karyawan. Untuk mengaksesnya melalui HTTPS:

1. Cari alamat IP lokal komputer server.
2. Buat sertifikat untuk alamat tersebut, misalnya:

   ```bash
   npm run setup-https -- 192.168.1.10
   ```

3. Jalankan `npm run dev:https`.
4. Pasang `certs/lan-ca.crt` sebagai sertifikat tepercaya pada perangkat lain.
5. Buka `https://192.168.1.10:5173` dengan IP server yang sebenarnya.

Jika IP berubah, buat sertifikat baru. Jangan bagikan `certs/lan-ca.key` atau `certs/server.key`.

## Deploy ke Cloudflare Pages

Aplikasi sudah terhubung ke Cloudflare Pages melalui GitHub dan tersedia di [capstone-dicoding-web-kasir.pages.dev](https://capstone-dicoding-web-kasir.pages.dev). Push ke branch `main` akan memicu deployment produksi baru.

Jika menyiapkan ulang project Pages, gunakan pengaturan build berikut:

| Pengaturan | Nilai |
|---|---|
| Build command | `npm run build` |
| Build output directory | `dist` |

Tambahkan variabel berikut di pengaturan Pages untuk Production dan Preview:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_PUBLISHABLE_KEY`
- `SUPABASE_SERVICE_ROLE_KEY` sebagai secret terenkripsi
- `AI_SERVICE_URL` berisi alamat HTTPS FastAPI yang di-host terpisah
- `AI_SERVICE_API_KEY` sebagai secret terenkripsi; nilainya harus sama dengan `SERVICE_API_KEY` di host FastAPI

Pages Functions pada `functions/api/v1/[[path]].js` menangani API akun dan Asisten AI. Untuk Asisten AI, host `ai-service` sebagai layanan Python FastAPI yang dapat diakses melalui HTTPS. Atur `GROQ_API_KEY` dan `SERVICE_API_KEY` sebagai secret di host tersebut. Jangan menaruh `SUPABASE_SERVICE_ROLE_KEY`, `AI_SERVICE_API_KEY`, atau `GROQ_API_KEY` pada nama variabel berawalan `VITE_`.

Tambahkan domain Pages (`*.pages.dev`) dan domain khusus jika ada ke daftar redirect URL Supabase Auth, lalu sesuaikan Site URL Supabase. Pastikan migration Supabase yang dibutuhkan sudah diterapkan sebelum deploy.

## Data yang disimpan

- Akun dan role: Supabase Auth dan `public.profiles`.
- Produk: `public.katalog_produk`.
- Pesanan: `public.transaksi`, termasuk email Karyawan agar riwayat bisa difilter per akun.
- Pengaturan QRIS dan rekening: `public.pengaturan_toko`.
- Pengeluaran: `public.pengeluaran`.
- Data bersama lama, seperti permintaan hapus pesanan: `public.app_shared_store`.
- Sesi login, keranjang, dan isian sementara: browser.

## Build

```bash
npm run build
```

Vite menaruh hasil build di folder `dist`.

## Struktur proyek

```text
src/pages/                  Halaman login, Pemilik, Karyawan, dan Admin
src/services/               Integrasi Supabase dan penyimpanan data
api-server.js               API Express untuk pengembangan lokal
functions/api/v1/           API Cloudflare Pages Functions
supabase/migrations/        Perubahan skema dan policy database
public/data-sync.js         Sinkronisasi data bersama di browser
public/auth.js              Verifikasi PIN Admin dan utilitas akun lama
vite.config.js              Konfigurasi Vite dan HTTPS lokal
```

## Data Science (Jalur DS)

### Peran & Ruang Lingkup
- **Tujuan:** Mendukung pemantauan pemasukan dan operasional harian UMKM **Ayam Goreng Bawang Putih Bu Ningsih** melalui pembersihan/standardisasi data, perhitungan metrik penjualan & rekap, visualisasi/analisis ringkasan, serta penyediaan data yang tervalidasi untuk kebutuhan tim dan evaluasi proyek.
- **Sumber Data & Koneksi:**
  - Data transaksi awal/pengujian (`data_transaksi_bu_ningsih.xlsx` dan/atau data uji yang relevan) serta tabel basis data pada Supabase (seperti `public.transaksi`, `public.katalog_produk`, dan `public.pengeluaran` sesuai skema aplikasi).
  - Pengolahan dan koneksi basis data dijalankan melalui notebook `capstone.ipynb` menggunakan klien Supabase (`create_client`), dengan kredensial disimpan secara aman (tidak di-hardcode pada berkas publik).

### Alur Pengolahan, Analisis & Validasi
- **Data Wrangling & Standardisasi:** Merapikan inkonsistensi penulisan (seperti spasi berlebih/ganda dan kapitalisasi) pada nama menu, kanal pemesanan, serta metode pembayaran agar kategori konsisten saat dianalisis dan direkap.
- **Analisis & Penyajian Temuan:** Menghitung metrik utama penjualan (total pemasukan/omzet, jumlah transaksi, total item/porsi terjual, rata-rata nilai transaksi, serta rincian kanal dan metode pembayaran) dan menyajikannya dalam bentuk tabel/grafik ringkasan beserta catatan rekomendasi operasional.
- **Pemeriksaan Ketepatan & Keterbatasan Data:** Memeriksa kecocokan hasil perhitungan/rekap data sebelum digunakan pada solusi akhir. Keterbatasan data (seperti tanggal sumber yang belum seragam/valid atau nilai transaksi yang kosong pada sebagian catatan) diperhitungkan agar kesimpulan tidak disalahartikan sebagai kondisi operasional penuh.

### 1. Tahapan Data Wrangling & Validasi Data (`df_clean`)
Proses pembersihan dan validasi data transaksi UMKM Ayam Goreng Bawang Putih Bu Ningsih dijalankan pada Google Colab dengan menjaga keamanan data mentah (`df_raw`) dan dataset bersih (`df_clean`) menggunakan `.copy()`:
- Pembacaan data mentah dan penyalinan data sebelum pemrosesan.
- Penyesuaian serta standardisasi tipe data (tanggal transaksi, jumlah/porsi, harga satuan, total, serta kategori teks seperti menu, kanal penjualan, dan metode pembayaran).
- Pemeriksaan kelengkapan data (*missing values*), duplikasi `id_transaksi`, konsistensi perhitungan `total` terhadap `jumlah * harga_satuan`, serta penyaringan baris tidak valid.

**Hasil Audit Dataset (`df_clean`):**
- Total baris bersih: **83 baris**
- Missing values: **0**
- Duplikat transaksi: **0**
- Selisih perhitungan total (`selisih_total != 0`): **0**
- Baris tidak valid: **0**

### 2. Pengolahan & Analisis Data untuk Menjawab Pertanyaan Bisnis
Data bersih (`df_clean`, terdiri dari **83 baris**) diolah menggunakan salinan (`df_clean.copy()`) untuk menghasilkan metrik utama (**Rp 2.245.000** total omzet, **83 transaksi**, **126 item/porsi** terjual, dan rata-rata **Rp 27.048** per transaksi), visualisasi *dashboard* Matplotlib (tren pemasukan harian, menu paling laku, pemasukan per kanal penjualan, dan pemasukan per metode pembayaran), serta analisis lanjutan guna menjawab kebutuhan pemantauan pemasukan dan operasional Bu Ningsih:
- **Menu paling laris:** **Nasi Ayam Jukut** (**51 porsi** | **Rp 1.020.000**), diikuti **Nasi Ayam** (**45 porsi**), **Ayam** (**23 porsi**), **Ayam + Jukut** (**2 porsi**), **Nasi Ayam + Jukut** (**2 porsi**), dan **Nasi + Ayam** (**1 porsi**)
- **Kanal penjualan terbesar:** **Warung** (**Rp 1.859.000**), diikuti **Grab_Food** (**Rp 386.000**)
- **Hari paling ramai:** **04-11-2026** (**Rp 869.000**), setelah **02-11-2026** (**Rp 759.000**) dan sebelum **11-11-2026** (**Rp 617.000**)
- **Metode pembayaran utama:** **Tunai** (**Rp 1.431.000** dari **53 transaksi**), diikuti **QRIS** (**Rp 428.000** dari **17 transaksi**) dan **Aplikasi Online** (**Rp 386.000** dari **13 transaksi**)
- **Rekomendasi bisnis & stok:** Prioritaskan kesiapan bahan baku untuk **Nasi Ayam Jukut** terutama menjelang hari ramai seperti **04-11-2026**, serta pertahankan pencatatan harian yang konsisten di tiap kanal dan metode pembayaran agar pemantauan omzet makin akurat.

### 3. Temuan Utama & Rekomendasi Operasional
Berdasarkan hasil olah data dan visualisasi dari **83 baris data bersih (`df_clean`)** dengan total omzet **Rp 2.245.000** dan **126 item/porsi** terjual pada *dashboard* harian dan analisis lanjutan, berikut temuan utama serta rekomendasi tindakan untuk UMKM Ayam Goreng Bawang Putih Bu Ningsih:
- **Temuan performa produk & penjualan:** **Nasi Ayam Jukut** memimpin penjualan dengan **51 porsi** (**Rp 1.020.000**), disusul **Nasi Ayam** (**45 porsi**) dan **Ayam** (**23 porsi**). Dari sisi kanal penjualan, **Warung** menyumbang omzet terbesar (**Rp 1.859.000**), sedangkan **Grab_Food** mencatatkan **Rp 386.000**. Untuk metode pembayaran, **Tunai** mendominasi dengan **Rp 1.431.000** (**53 transaksi**), diikuti **QRIS** (**Rp 428.000** | **17 transaksi**) dan **Aplikasi Online** (**Rp 386.000** | **13 transaksi**).
- **Temuan pola waktu/tren:** Pemasukan harian tercatat pada **02-11-2026** (**Rp 759.000**), naik mencapai puncak pada **04-11-2026** (**Rp 869.000**), lalu berada di **Rp 617.000** pada **11-11-2026**.
- **Rekomendasi stok & pengadaan:** Prioritaskan kesiapan bahan baku utama untuk **Nasi Ayam Jukut** (dan jaga juga ketersediaan untuk **Nasi Ayam** serta **Ayam**) terutama menjelang hari/periode dengan trafik transaksi tinggi agar ketersediaan menu tetap aman.
- **Rekomendasi operasional & pencatatan kasir:** Pertahankan disiplin pencatatan transaksi harian secara lengkap (tanggal, menu, jumlah, harga satuan, total, kanal penjualan, dan metode pembayaran) agar pemantauan pemasukan di sistem kasir berjalan konsisten.

### 4. Penyediaan Data & Hasil Analisis untuk Tim
Untuk mendukung kebutuhan tim (seperti pengembangan *web kasir*, tampilan antarmuka, maupun layanan analitik/AI), data dan hasil analisis disiapkan dengan alur serta struktur yang jelas:
- **Sumber data bersih (`df_clean`):** Terdiri dari **83 baris** transaksi tervalidasi (**126 item/porsi**, total omzet **Rp 2.245.000**) dengan **0** *missing values*, **0** duplikat transaksi, **0** selisih perhitungan `total`, dan **0** baris tidak valid; diproses menggunakan `.copy()` saat pembuatan *dashboard* dan analisis lanjutan agar data bersih utama tetap aman.
- **Artefak & rujukan analisis:** *Notebook* Google Colab (`capstone.ipynb`) hasil eksekusi lengkap dengan metrik, visualisasi *dashboard* (tren harian, menu paling laku, kanal penjualan, dan metode pembayaran), serta ringkasan temuan tersedia pada repositori.
- **Panduan penggunaan oleh anggota tim:**
  1. Gunakan `df_clean` (atau salinannya `.copy()`) sebagai acuan data transaksi yang sudah tervalidasi daripada data mentah yang belum dibersihkan.
  2. Gunakan ringkasan metrik (total omzet **Rp 2.245.000**, **83 transaksi**, **126 item/porsi**, rata-rata **Rp 27.048** per transaksi), rekap per menu/kanal/metode pembayaran/tanggal, serta poin rekomendasi sebagai rujukan konten analitik atau pemantauan pemasukan pada aplikasi.
  3. Jika memperbarui data transaksi, jalankan ulang alur *wrangling* dan validasi terlebih dahulu sebelum memakai hasilnya untuk laporan atau visualisasi.

### 5. Pemeriksaan Ketepatan Data & Hasil Analisis Sebelum Digunakan
Sebelum data dan hasil analisis digunakan untuk pelaporan maupun kebutuhan tim/aplikasi, dilakukan pengecekan ketepatan data serta verifikasi konsistensi hasil analisis:
- **Validasi integritas data (`df_clean`):** Memastikan tidak ada *missing values* (`0`), tidak ada duplikasi transaksi (`0`), tidak ada selisih perhitungan `total` terhadap `jumlah * harga_satuan` (`0`), serta tidak ada baris tidak valid (`0`), sehingga menghasilkan **83 baris** data bersih.
- **Pencegahan efek samping saat visualisasi:** Menggunakan `df_clean.copy()` pada proses *dashboard* dan analisis lanjutan agar data bersih utama tidak berubah akibat kolom bantu atau pemrosesan tampilan.
- **Verifikasi silang metrik & grafik:** Mencocokkan angka ringkasan metrik (**Rp 2.245.000** total omzet, **83 transaksi**, **126 item/porsi**, rata-rata **Rp 27.048** per transaksi) dengan rincian kategori pada grafik dan catatan *insight* (seperti **Nasi Ayam Jukut** 51 porsi / **Rp 1.020.000**, kanal **Warung** **Rp 1.859.000** dan **Grab_Food** **Rp 386.000**, puncak harian **04-11-2026** **Rp 869.000**, serta metode pembayaran **Tunai** **Rp 1.431.000** dari **53 transaksi**, **QRIS** **Rp 428.000** dari **17 transaksi**, dan **Aplikasi Online** **Rp 386.000** dari **13 transaksi**).


