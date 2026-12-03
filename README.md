# Ruang Sandang — Prototype Katalog Toko Baju

Prototype website katalog pakaian modern, clean, dan mobile-first sebagai bahan diskusi awal alur pemesanan toko baju. Dibangun dalam satu file [`index.html`](./index.html) menggunakan **HTML5**, **Tailwind CSS (CDN)**, **Lucide Icons (CDN)**, dan **Vanilla JavaScript**.

## Fitur Utama

- **Header & Pencarian Cepat**: Pencarian real-time berdasarkan nama model, kode produk, kategori, bahan, potongan, maupun warna.
- **Katalog 18 Produk Baju**: Mencakup kategori *Kemeja*, *Kaos*, *Dress*, *Outerwear*, serta *Celana & Rok*.
- **Filter & Pengurutan**: Filter kategori, ukuran (`S`–`XXL`, `All Size`), status stok (`Ready Stock`, `Stok Menipis`, `Pre-Order`), toggle produk promo, serta pengurutan harga & terbaru.
- **Modal Detail & Panduan Ukuran**: Pemilihan warna & ukuran, info bahan/potongan, tabel estimasi ukuran per tipe pakaian, dan pengatur jumlah.
- **Keranjang Belanja (Slide-over) & Checkout WhatsApp**: Simpan keranjang di `localStorage`, ubah jumlah/hapus item, hitung total otomatis, tombol **Pesan via WhatsApp** dengan format pesan otomatis, serta tombol salin teks pesanan.

## Menjalankan Secara Lokal

Cukup buka `index.html` langsung di browser, atau jalankan server lokal:

```bash
python3 -m http.server 8080
```

Lalu buka http://localhost:8080 di browser.

## Kustomisasi Cepat

Buka `index.html` dan sesuaikan konfigurasi pada bagian `<script>`:
- `STORE_CONFIG`: Nama toko, nomor WhatsApp admin, alamat, dan jam operasional.
- `PRODUCTS`: Daftar produk, foto, bahan, ukuran, warna, harga, dan status stok.
