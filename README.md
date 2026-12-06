# Lelang Jakarta & South Tangerang

**A single-file, zero-backend dashboard that turns the public lelang.go.id auction catalogue into a clean, filterable table, ready for Excel.**

[English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

![Dark theme, desktop](docs/screenshot-dark.png)

**[Open the live demo](https://ahmad-rohimawan.github.io/jakarta-property-auctions/)** · **[Buka demo langsung](https://ahmad-rohimawan.github.io/jakarta-property-auctions/)**

> Screenshots use sample data.

---

## English

### About this project
I don't come from a coding background. I built this by working with AI (Claude), one request at a time, to see whether someone without a programming career could ship something genuinely useful. Public auction data is open to everyone but awkward to use, and I wanted to make it easier for ordinary people to read, compare and decide for themselves. I'm using AI as a way to learn, build and make everyday processes simpler, and this repository is part of that learning journey. Feedback and suggestions are very welcome.

### Why this exists
Browsing government property auctions on lelang.go.id means opening lot after lot. You can't see location, deposit, limit value, estimated cost and deadline side by side, and you can't export them. This page does that in one click: pick a city, sort, filter, download.

### What you get
- **One click, full picture.** Fetches every land, house and apartment lot up to Rp2 billion across all of Jakarta and South Tangerang.
- **Clean columns.** Type, city, sub-district (*kelurahan*), district (*kecamatan*), postal code, area (m²), bid deposit, limit value, estimated cost, deposit deadline, auction deadline, days left, land title (SHM, SHGB, ...) and a direct link to each lot.
- **Estimated cost.** Limit value plus 2% auction fee (*Bea Lelang*).
- **Filter and sort.** City, district, text search, limit range, deadline window, property type. Sort on any column. The header stays visible while you scroll.
- **Export.** Download as Excel (clickable links, currency formats) with a CSV fallback.
- **Dark and light theme**, **English and Bahasa Indonesia**, responsive from phone to widescreen, and keyboard and screen-reader friendly controls.

| Dark | Light | Mobile |
|---|---|---|
| ![](docs/screenshot-dark.png) | ![](docs/screenshot-light.png) | ![](docs/screenshot-mobile.png) |

### Quick start
1. Download `index.html` (or use the live demo).
2. Open it in a normal browser (Chrome, Edge, Safari, Firefox).
3. Press **Fetch auction data**.

No install, no build step, no server, no account.

### How it works
```
Your browser ──► api.lelang.go.id (public catalogue + lot detail)
      │
      └─► parse address → match against Pos Indonesia postal data → table → Excel
```
Everything runs in your browser. The page has no backend and no analytics, and it stores only your theme and language choice locally.

Engineering notes, for the curious:
- **Reverse-engineered public API.** The catalogue endpoint is queried once with a large page size and de-duplicated by lot ID, because small page sizes returned duplicate and missing lots when many lots tie on the same limit value.
- **Address parsing.** Free-text addresses are parsed for sub-district and district with tolerance for typos and abbreviations (`Kel.`, `Kelurahan`, `Kelurhan`, missing spaces), then matched to Pos Indonesia postal-code data using normalised keys and fuzzy matching (Levenshtein distance). When the sub-district is missing, a text search over known names is the fallback.
- **Concurrency control.** Lot details are fetched through a small worker pool with retry.
- **Vanilla JavaScript.** No framework and no dependencies except an optional Excel library loaded on demand.
- **i18n without a library.** A small dictionary layer for UI text, dates, number formats and exports.
- **Tested** with unit tests, a headless-browser (Playwright) run with mocked APIs, and a check against the live catalogue (283 lots at the time of writing).

### Limits you should know
- **Unofficial.** It relies on the same public API the lelang.go.id site itself uses. If that changes, the page may stop working until it is updated.
- **Postal codes are inferred**, not official lot data. They come from the address when written, otherwise from Pos Indonesia data by sub-district, and may differ from current conditions. Lots without a sub-district in the address show `-`.
- **Estimated cost is a simple estimate** (limit value plus 2%), not a quote.
- **Always verify on lelang.go.id** before bidding. This tool is not financial or legal advice.

### Disclaimer
Not affiliated with, endorsed by, or connected to DJKN, KPKNL or lelang.go.id. Data belongs to its original publisher.

### Credits
Postal-code data: [pentagonal/Indonesia-Postal-Code](https://github.com/pentagonal/Indonesia-Postal-Code). Built together with Claude (Anthropic).

### License
MIT. See [LICENSE](LICENSE).

---

## Bahasa Indonesia

### Tentang proyek ini
Saya tidak punya latar belakang pemrograman. Proyek ini saya bangun bersama AI (Claude), satu permintaan demi satu permintaan, untuk membuktikan bahwa orang tanpa karier coding pun bisa membuat sesuatu yang benar-benar berguna. Data lelang publik terbuka untuk siapa saja tetapi sulit dipakai, dan saya ingin membuatnya lebih mudah dibaca dan dibandingkan oleh masyarakat umum. Saya memakai AI sebagai sarana belajar, berkarya, dan mempermudah hal-hal sehari-hari, dan repositori ini adalah bagian dari proses belajar itu. Masukan dan saran sangat saya harapkan.

### Kenapa ada
Memantau lelang aset di lelang.go.id berarti membuka lot satu per satu. Lokasi, uang jaminan, nilai limit, estimasi biaya, dan batas waktu tidak bisa dilihat berdampingan, dan tidak bisa diekspor. Halaman ini melakukannya dengan satu klik: pilih kota, urutkan, filter, unduh.

### Fitur
- **Satu klik.** Mengambil semua lot tanah, rumah, dan apartemen sampai Rp2 miliar di seluruh Jakarta dan Tangerang Selatan.
- **Kolom rapi.** Jenis, kota, kelurahan, kecamatan, kode pos, luas (m²), uang jaminan, nilai limit, estimasi biaya, deadline DP, batas lelang, sisa hari, sertifikat, dan link langsung ke tiap lot.
- **Estimasi biaya.** Nilai limit ditambah 2% (Bea Lelang).
- **Filter dan urutan.** Kota, kecamatan, pencarian teks, rentang limit, rentang batas lelang, dan jenis. Semua kolom bisa diurutkan, header tabel tetap terlihat saat menggulir.
- **Ekspor.** Unduh Excel (link bisa diklik, format rupiah), dengan cadangan CSV.
- **Tema gelap dan terang**, **bahasa Indonesia dan English**, tampilan responsif dari HP sampai layar lebar.

### Cara pakai
1. Unduh `index.html` (atau buka demo langsungnya).
2. Buka di browser biasa (Chrome, Edge, Safari, Firefox).
3. Klik **Ambil data lelang**.

Tanpa instalasi, tanpa server, tanpa akun.

### Keterbatasan
- **Tidak resmi.** Memakai API publik yang sama dengan yang dipakai situs lelang.go.id. Jika berubah, halaman bisa berhenti bekerja sampai diperbarui.
- **Kode pos adalah hasil pencocokan**, bukan data resmi lot. Diambil dari alamat jika tertulis, jika tidak dari data Pos Indonesia berdasarkan kelurahan, dan bisa berbeda dengan kondisi terbaru. Lot tanpa kelurahan di alamat tertulis `-`.
- **Estimasi biaya hanya perkiraan sederhana**, bukan penawaran resmi.
- **Selalu verifikasi di lelang.go.id** sebelum menawar. Alat ini bukan nasihat keuangan atau hukum.

### Penafian
Tidak berafiliasi dengan DJKN, KPKNL, atau lelang.go.id. Data adalah milik penerbit aslinya.

### Lisensi
MIT. Lihat [LICENSE](LICENSE).
