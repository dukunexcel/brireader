# BRImo Statement Reader (PWA)

Pembaca dan alat audit cepat file **CSV e-Statement BRImo** (serta CSV mutasi bank umum) berbasis web/PWA yang berjalan **100% lokal di perangkat Anda**.

> **Privasi 100% Lokal:** Seluruh proses pembacaan, filter, penyimpanan arsip, dan ekspor file berlangsung langsung di browser (client-side). Tidak ada data mutasi rekening yang dikirim atau disimpan ke server mana pun.

## Fitur Utama

- **Siap pakai di Android & Desktop:** Mendukung **Web Share Target** (`share_target`) di Android dan **File Handling API** di desktop.
- **Arsip CSV Lokal (IndexedDB):** Simpan beberapa periode CSV ke browser HP, beri label bank/rekening otomatis, gabungkan lintas bulan dalam sekali centang, atau unduh ulang sebagai file `.csv` murni (bebas ekstensi ganda `.csv.pdf` dari BRImo).
- **Ringkasan Saldo & Arus Kas Otomatis:** Saldo Awal, Total Masuk (Bank Kredit), Total Keluar (Bank Debet), Saldo Akhir, dan Selisih bersih.
- **Mode Kartu (Mobile) & Tabel Akuntansi (Desktop):** Pengelompokan per hari di HP, ketuk deskripsi untuk membuka rincian penuh, dan toggle kolom di menu **Filter**.
- **Filter & Kategori Cerdas:** Pencarian cepat (*debounced*), filter `Semua / Masuk / Keluar / Biaya`, multi-pilih kategori (`Transfer`, `BRIVA / Belanja`, `Pulsa / Data`, `E-Wallet`, `Biaya & Pajak`, `Bunga Bank`, `Lainnya`), rentang tanggal, nominal minimum, serta sembunyikan transaksi kecil `≤ Rp 5.000`.
- **Ekspor Siap Audit:** Unduh laporan **Excel (`.xlsx`)** 2 sheet (*Rekapitulasi* & *Rincian Mutasi* lengkap dengan kolom *Kategori*) atau **PDF ukuran F4 (`215 × 330 mm`)**.
- **Bisa Offline:** Service Worker menyimpan aset aplikasi di cache browser setelah kunjungan pertama.
- **Arsitektur Multi-Bank:** Sudah dilengkapi `BANK_ADAPTERS` (profil `BRImo` dan *fallback* `CSV Umum`) agar mudah ditambah profil bank lain di masa depan.

## Cara Pakai di Android (Mengatasi File CSV BRImo)

Aplikasi BRImo di Android menyimpan file unduhan di folder privat dan melabelinya sebagai `application/pdf` (kadang berujung ekstensi `.csv.pdf`), sehingga sulit dibuka aplikasi biasa atau dicari di folder `Download`.

1. Buka halaman GitHub Pages aplikasi ini di **Google Chrome**, lalu ketuk banner **Instal** (atau menu `⋮` → **Instal aplikasi / Tambahkan ke layar utama**).
2. Saat membuka file CSV e-Statement dari BRImo (termasuk saat Google Drive menampilkan *"Tidak dapat membuka file PDF"*) atau dari WhatsApp:
   - Ketuk ikon **Bagikan (Share)** → pilih **BRImo Reader**.
3. Data langsung terbaca! Klik **Simpan ke Arsip** agar file tersimpan rapi di Arsip Lokal perangkat Anda tanpa perlu mencarinya lagi.

## Cara Pakai di PC / Laptop

1. Buka aplikasi di Chrome / Edge.
2. Klik **`+ CSV`** lalu pilih satu atau beberapa file CSV sekaligus untuk langsung digabungkan.

## Menambah Profil Bank Baru

Buka `index.html`, cari konstanta `BANK_ADAPTERS`, lalu tambahkan objek adapter baru sebelum adapter `generic`:

```js
{
  id: 'namabank',
  name: 'Nama Bank',
  detect: (headers) => headers.includes('NAMA_KOLOM_KHAS'),
  normalize: (row) => ({
    ...row,
    TGL_TRAN: row.TANGGAL || '',
    SALDO_AWAL_MUTASI: 0,
    MUTASI_KREDIT: parseNominal(row.KREDIT),
    MUTASI_DEBET: parseNominal(row.DEBET),
    SALDO_AKHIR_MUTASI: parseNominal(row.SALDO),
    REMARK_CUSTOM: row.KETERANGAN || '',
    DESK_TRAN: '',
    NOREK: '',
    _bankId: 'namabank',
    _bankName: 'Nama Bank'
  })
}
```

## Catatan

Proyek ini adalah alat bantu independen untuk mempermudah pembacaan dan audit mutasi rekening dalam format CSV, serta **tidak berafiliasi secara resmi** dengan PT Bank Rakyat Indonesia (Persero) Tbk maupun bank lainnya.
