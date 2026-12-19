# Lelang Properti Jakarta & Kota Sekitarnya

**Dasbor satu berkas tanpa server yang mengubah katalog lelang publik [lelang.go.id](https://lelang.go.id/) menjadi tabel yang rapi, bisa difilter, dan siap diekspor ke Excel.**

[English](README.md) · **Bahasa Indonesia**

![Tema gelap, desktop](docs/screenshot-dark.png)

**[Buka demo langsung](https://ahmad-rohimawan.my.id/jakarta-property-auctions/)**

> Screenshot memakai data contoh.

---

### Tentang proyek ini
Saya tidak punya latar belakang pemrograman. Proyek ini saya bangun bersama AI (Claude), satu permintaan demi satu permintaan, untuk membuktikan bahwa orang tanpa karier coding pun bisa membuat sesuatu yang benar-benar berguna. Data lelang publik terbuka untuk siapa saja tetapi sulit dipakai, dan saya ingin membuatnya lebih mudah dibaca dan dibandingkan oleh masyarakat umum. Saya memakai AI sebagai sarana belajar, berkarya, dan mempermudah hal-hal sehari-hari, dan repositori ini adalah bagian dari proses belajar itu. Masukan dan saran sangat saya harapkan.

### Kenapa ada
Memantau lelang aset di lelang.go.id berarti membuka lot satu per satu. Lokasi, uang jaminan, nilai limit, estimasi biaya, dan batas waktu tidak bisa dilihat berdampingan, dan tidak bisa diekspor. Halaman ini melakukannya dengan satu klik: pilih kota, urutkan, filter, unduh.

### Fitur
- **Satu klik, gambaran lengkap.** Mengambil semua lot tanah, rumah, dan apartemen sampai Rp2 miliar di seluruh Jakarta (lima kota administrasi), Kota Bekasi, Kota Depok, Kota Tangerang, dan Kota Tangerang Selatan. Kabupaten tidak termasuk.
- **Kolom rapi.** Jenis, kota, kelurahan, kecamatan, kode pos, luas (m²), uang jaminan, nilai limit, estimasi biaya, deadline DP, batas lelang, sisa hari, sertifikat (SHM, SHGB, dan lainnya), serta link langsung ke tiap lot.
- **Estimasi biaya.** Nilai limit ditambah 2% (Bea Lelang).
- **Filter dan urutan.** Kota, kecamatan, pencarian teks, rentang limit, rentang batas lelang, dan jenis properti. Semua kolom bisa diurutkan, dan header tabel tetap terlihat saat menggulir.
- **Ekspor.** Unduh Excel (link bisa diklik, format rupiah), dengan cadangan CSV.
- **Tema gelap dan terang**, **bahasa Inggris dan Indonesia**, tampilan responsif dari HP sampai layar lebar.

| Gelap | Terang | HP |
|---|---|---|
| ![](docs/screenshot-dark.png) | ![](docs/screenshot-light.png) | ![](docs/screenshot-mobile.png) |

### Cara pakai
1. Unduh `index.html` (atau buka demo langsungnya).
2. Buka di browser biasa (Chrome, Edge, Safari, Firefox).
3. Klik **Ambil data lelang** (atau **Fetch auction data**, jika bahasa tampilan masih English).

Tanpa instalasi, tanpa proses build, tanpa server, tanpa akun.

### Cara kerja
```
Browser Anda ──► api.lelang.go.id (katalog publik + detail lot)
      │
      └─► baca alamat → cocokkan dengan data kode pos → tabel → Excel
```
Semuanya berjalan di browser. Halaman ini tidak punya server dan tidak memakai analitik. Yang disimpan di browser hanya pilihan tema dan bahasa.

### Keterbatasan
- **Tidak resmi.** Memakai API publik yang sama dengan yang dipakai situs lelang.go.id. Jika berubah, halaman bisa berhenti bekerja sampai diperbarui.
- **Kode pos adalah hasil pencocokan**, bukan data resmi lot. Diambil dari alamat jika tertulis, jika tidak dari dataset publik Indonesia-Postal-Code berdasarkan kelurahan, dan bisa berbeda dengan kondisi terbaru. Lot tanpa kelurahan di alamat tertulis `-`.
- **Estimasi biaya hanya perkiraan sederhana** (nilai limit ditambah 2%), bukan penawaran resmi.
- **Selalu verifikasi di lelang.go.id** sebelum menawar. Alat ini bukan nasihat keuangan atau hukum.

### Saran dan permintaan
Saran maupun permintaan lain dapat disampaikan melalui email ke [mail@ahmad-rohimawan.my.id](mailto:mail@ahmad-rohimawan.my.id).

### Penafian
Tidak berafiliasi dengan DJKN, KPKNL, atau lelang.go.id. Data adalah milik penerbit aslinya.

### Kredit
Data kode pos: [pentagonal/Indonesia-Postal-Code](https://github.com/pentagonal/Indonesia-Postal-Code). Lisensi dan sumber terkait, termasuk [edwin/database-kodepos-seluruh-indonesia](https://github.com/edwin/database-kodepos-seluruh-indonesia/), ada di [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Dibuat bersama Claude (Anthropic).

### Lisensi
MIT. Lihat [LICENSE](LICENSE).
