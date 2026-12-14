# Buku Tamu Kampus

## Identitas
Nama dan NIM: Haniif Noufal Pradista - A12.2025.07408
Mata kuliah: Pemrograman Web Dasar (A12.76305) - PjBL 1
Tema: Buku Tamu

## Tujuan dan batas
Menerima tiga input (nama, email, pesan) lewat POST, memvalidasi di server dengan PHP, lalu menampilkan respons.
Belum menyimpan permanen (tanpa database) dan belum mengirim email.

## Cara menjalankan
Kebutuhan: XAMPP, Apache, PHP 8.x, ekstensi mbstring aktif.
Folder: `C:\xampp\htdocs\buku-tamu`
URL: http://localhost/buku-tamu/index.php

## Berkas
- `index.php` - form (action="proses.php", method="post")
- `proses.php` - membaca $_POST, validasi, respons sukses/gagal
- `style.css` - tampilan responsif
- `data-uji.php` - alat bantu data uji batas (opsional)

## Aturan input
- Nama: wajib, maksimal 80 karakter setelah trim.
- Email: format valid (filter_var), maksimal 120 karakter.
- Pesan: wajib, maksimal 500 karakter setelah trim.

## Hasil uji aktual
> Isi kolom "Hasil aktual" dan "Status" setelah menjalankan sendiri. Jangan menyalin harapan sebagai hasil.

| ID | Input / tindakan | Harapan | Hasil aktual | Status |
|----|------------------|---------|--------------|--------|
| W12-01 | Rani; rani@example.com; Halo kampus | Sukses, 200 | | |
| W12-02 | Nama hanya spasi | Ditolak, 422 | | |
| W12-03 | Email `rani@` | Ditolak, 422 | | |
| W12-04 | Pesan kosong/spasi | Ditolak, 422 | | |
| W12-05a | Nama 80 huruf A | Lolos | | |
| W12-05b | Nama 81 huruf A | Ditolak | | |
| W12-06a | Pesan 500 huruf A | Lolos | | |
| W12-06b | Pesan 501 huruf A | Ditolak | | |
| W12-07a | Email 120 karakter | Lolos | | |
| W12-07b | Email 121 karakter | Ditolak | | |
| W12-08 | Pesan `<b>Halo</b>` | Tampil sebagai teks | | |
| W12-09 | Buka proses.php langsung (GET) | 405 | | |

Catatan: untuk uji server, tambahkan `novalidate` pada tag form dan lepas `maxlength` sementara, lalu pulihkan setelah selesai.

## Perbaikan
Catat gejala, penyebab, perubahan, dan hasil uji ulang.

## Luaran akhir
Tautan repository: (isi)
Tautan video: (isi)
