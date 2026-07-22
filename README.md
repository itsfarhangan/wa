# WA Queue — Portable Static Version

WA Queue membantu menyiapkan antrean link WhatsApp dari daftar client di Excel. Seluruh proses pembacaan Excel, normalisasi nomor, pembuatan link `wa.me`, dan penyimpanan progress berlangsung di browser pengguna.

## Privasi

- File Excel tidak diunggah ke server.
- Tidak ada database atau backend.
- Progress disimpan di `localStorage` browser.
- Jangan memasukkan file Excel client ke repository GitHub.

## Jalankan secara lokal

Persyaratan: Node.js 22 atau lebih baru.

```bash
npm install
npm run dev
```

## Build produksi

```bash
npm ci
npm run build
```

Hasil produksi akan tersedia di folder `dist/`.

## Deploy ke hosting/cPanel

1. Jalankan `npm ci` dan `npm run build`, atau gunakan folder `dist/` yang sudah disertakan dalam paket.
2. Buka File Manager hosting.
3. Buat folder tujuan, misalnya `public_html/wa-queue/`.
4. Upload **isi** folder `dist/` ke folder tersebut.
5. Buka `https://domain-anda.com/wa-queue/`.

Hosting hanya perlu mendukung file statis dan HTTPS. PHP, Node.js server, serta database tidak diperlukan.

## Deploy ke GitHub Pages

1. Buat repository GitHub baru.
2. Upload/push seluruh source project ini ke branch `main`.
3. Buka **Settings → Pages**.
4. Pada bagian **Build and deployment**, pilih **GitHub Actions**.
5. Workflow `.github/workflows/deploy-pages.yml` akan melakukan build dan deployment otomatis.

Konfigurasi `base: "./"` membuat asset tetap bekerja pada domain utama maupun subfolder repository GitHub Pages.

## Format Excel

Aplikasi mendeteksi header secara otomatis dan menyediakan mapping kolom. Format yang direkomendasikan:

| Nama Client | Kontak Person |
| --- | --- |
| PT Contoh | 0877 7708 0834 (Bp. Tri Nugroho) |

Nomor akan dinormalisasi menjadi `6287777080834`, sedangkan keterangan akan tampil sebagai `Atas nama Bp. Tri Nugroho`.
