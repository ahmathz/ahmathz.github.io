# Product Requirements Document (PRD) — Website AHmathZ

> **Status Dokumen:** Baseline / Diperbarui 1 Desember 2026 (penambahan kebutuhan Dashboard Pengajar Tryout & pemisahan soal beranak independen)  
> **URL Produksi:** `https://ahmathz.github.io`  
> **Repositori:** `d:\ahmathz` (Static site di GitHub Pages)

---

## 1. Ringkasan Produk (Product Overview)

**AHmathZ** adalah platform web untuk layanan bimbingan belajar (les privat dan kelompok) Matematika & Kalkulus tingkat perguruan tinggi — tersedia secara **offline di Surabaya** dan **online** — yang dilengkapi ekosistem materi belajar interaktif gratis, asesmen diagnostik, latihan soal, portal tryout, serta portal manajemen murid dan pengajar.

### Tujuan Produk
1. **Akuisisi & Transparansi Biaya:** Memudahkan calon murid menghitung estimasi biaya les secara mandiri sesuai mata kuliah, status kampus, paket, mode belajar, durasi, dan jumlah peserta, lalu langsung mengonfirmasi via WhatsApp.
2. **Edukasi & Pembuktian Kualitas (Lead Magnet):** Menyediakan materi Kalkulus 1 gratis (soal latihan, petunjuk, grafik interaktif, dan visualisasi konsep laju terkait) serta tes diagnostik untuk memetakan kesiapan belajar mahasiswa.
3. **Operasional Pembelajaran Murid:** Memberikan akses terpusat berbasis kode akses (tanpa akun/password rumit) bagi murid terdaftar untuk membuka pembahasan lengkap, latihan per level, portal tryout berbatas waktu, serta jadwal & rekaman pertemuan.
4. **Efisiensi Pengajar:** Menyediakan dashboard pengajar untuk mengelola murid, kode akses, paket tryout, koreksi lembar jawaban foto dari Google Drive, input nilai, serta impor konten soal/pembahasan langsung dari LaTeX (`.tex`).

---

## 2. Target Pengguna & Persona

| Persona | Deskripsi | Kebutuhan Utama |
| :--- | :--- | :--- |
| **Calon Murid / Pengunjung Publik** | Mahasiswa Matematika ITS, mahasiswa ITS jurusan lain, dan mahasiswa non-ITS yang mencari bantuan belajar Matematika/Kalkulus. | Cek kecocokan mata kuliah, simulasi harga transparan (termasuk diskon grup/ITS), melihat jadwal kosong, mencoba materi gratis & tes diagnostik, dan menghubungi tutor via WhatsApp. |
| **Murid Terdaftar** | Mahasiswa yang sudah mendaftar les atau mengikuti kelas/tryout dan memiliki **kode akses** dari pengajar. | Membuka langkah pembahasan lengkap (`pembahasan/`), mengerjakan latihan soal bertingkat (`latihan.html`), mengikuti tryout & mengunggah foto jawaban (`tryout/`), serta memantau jadwal, PDF materi, dan rekaman les (`murid.html`). |
| **Pengajar / Admin AHmathZ** | Tutor/pengelola AHmathZ. | Mengelola daftar murid & kode akses, mengatur akses paket tryout, mengoreksi foto jawaban & mengisi nilai, memperbarui harga/jadwal di Google Sheets, dan mengunggah konten soal/pembahasan dari `.tex`. |

---

## 3. Peta Situs & Status Halaman (Site Map)

| Halaman / Path | Status | Indeksasi | Fungsi Utama |
| :--- | :--- | :--- | :--- |
| `index.html` | Live | Publik | Beranda utama saat ini: Kalkulator harga les 5 langkah, nota perkiraan, dan kontak. |
| `beranda-baru.html` | Staging / Draft | `noindex` | Kandidat beranda baru: menggabungkan landing page layanan, paket les, tes diagnostik, kalkulator harga, jadwal kosong tutor, materi gratis, toko `lynk.id`, dan cara daftar. |
| `pembahasan.html` | Live | Publik | Indeks Pembahasan Latihan Kalkulus 1 (Bab 5 & Bab 6). |
| `pembahasan/5-1.html` – `5-6.html` | Live | Publik (soal & petunjuk) | Halaman soal Bab 5 Aplikasi Turunan (255 soal) + pembuka langkah pembahasan dengan kode akses. |
| `pembahasan/6-1.html`, `6-2.html`, `6-4.html` – `6-7.html` | Live | Publik (soal & petunjuk) | Halaman soal Bab 6 Integral (283 soal) + pembuka langkah pembahasan dengan kode akses. |
| `grafik-5-4.html` | Live | Publik | Grafik interaktif HTML5 Canvas untuk seluruh soal sketsa Subbab 5.4. |
| `visualisasi/index.html` (+ 21 halaman) | Live | Publik | 21 simulasi SVG interaktif Bab 5.1 Laju Terkait. |
| `tes-diagnostik/index.html` | Live | `noindex, nofollow` | Tes diagnostik adaptif 2 tahap (20 soal PG) untuk memetakan kesiapan Kalkulus 1 (EAS). |
| `tryout/index.html` | Live | `noindex, nofollow` | Portal Tryout & Kuis Kalkulus berbasis kode akses dengan timer & unggah foto jawaban. |
| `latihan.html` | Staging / Draft | `noindex` | Latihan soal per subbab dan level (1–3), satu soal per tampilan dengan kunci & pembahasan bertahap. |
| `murid.html` | Staging / Draft | `noindex` | Portal personal murid: progress bar pertemuan, jadwal mendatang, riwayat, materi PDF, dan link rekaman. |
| `tryout/pengajar-zcvn8qzgt5.html` | Internal | `noindex, nofollow` | Dashboard pengajar (dilindungi kata sandi & token sesi). |
| `warna.html` | Internal | `noindex` | Tool pratinjau & eksperimen palet warna CSS untuk `beranda-baru.html`. |
| `_arsip-v1/` | Arsip | — | Arsip versi lama sebelum redesain Design System. |

---

## 4. Spesifikasi Fitur Saat Ini (Functional Requirements)

### 4.1 Beranda & Akuisisi Layanan (`index.html`, `beranda-baru.html`)
- **Hero & Value Proposition:** Menampilkan identitas brand `AHmathZ`, penawaran utama (*tutor mahasiswa & lulusan Matematika ITS*, *rekaman & catatan tiap pertemuan*, *makin ramai makin hemat*, *konsultasi gratis*).
- **Katalog 3 Paket Layanan (di `beranda-baru.html`):**
  1. **Les Rutin (6 pertemuan):** Konsep + latihan soal, tanya chat di luar jam les selama paket berjalan, file latihan + pembahasan, soal ETS/EAS tahun lalu (Kalkulus ITS), try out sebelum ujian (request maks H-3).
  2. **Paket Satuan (per pertemuan):** Fleksibel untuk persiapan mendadak (kuis/ujian/bab tertentu), chat sampai 24 jam setelah pertemuan.
  3. **Latihan Soal Mandiri (4 x 2 jam):** Khusus offline Surabaya, murid mengerjakan soal dengan pendampingan langsung di tempat.
- **Catatan Fasilitas & Kebijakan:** Kelompok 2–7 orang (offline maks 5 orang; mulai 3 orang offline mendapat ruangan ber-AC, WiFi gratis, es teh, dan refill air), durasi 60/90 menit, rekaman & catatan tiap pertemuan.
- **Toko Produk Digital (`lynk.id/ahmathz` di `beranda-baru.html`):**
  - *1104 Soal dan Pembahasan Aplikasi Turunan* (`Rp11.040`).
  - *Support suka-suka* (donasi sukarela).
- **Alur Cara Daftar & Kontak:** 4 langkah pendaftaran di `beranda-baru.html` serta kartu kontak WhatsApp (`0851-7697-1148`, dilengkapi tombol salin nomor), TikTok (`@ahmathz`), Instagram (`belajar.ahmathz`), dan CV Tutor (`bit.ly/CVAHmathZ`).

### 4.2 Kalkulator Harga Les (`index.html`, `beranda-baru.html`)
- **Konfigurasi 5 Langkah:**
  - **01 Mata Kuliah (15 pilihan):** Kalkulus, Aljabar / Struktur Aljabar 1 & 2, Aljabar Linear, Aljabar Linear Elementer, Analisis Real 1 & 2, Matematika Diskrit, Matematika Statistika, Metode Matematika, Persamaan Diferensial Biasa, Geometri Analitik, Dasar Pemrograman (Java & Python), Metode Numerik, Fisika Matematika.
  - **02 Status Mahasiswa:** `Matematika ITS`, `ITS jurusan lain`, `Bukan ITS`.
  - **03 Pilihan Paket:** UI saat ini menampilkan `Les Rutin` dan `Paket Satuan` (logika JS juga sudah mendukung `Latihan Soal Mandiri`).
  - **04 Tempat & Durasi:** `Online` (Zoom) atau `Offline Surabaya`; durasi `60 menit` atau `90 menit` (otomatis terkunci `Offline` & `120 menit` jika paket `mandiri`).
  - **05 Jumlah Peserta & Pertemuan:** Pilihan 1–7 orang untuk Online, 1–5 orang untuk Offline (maks 4 untuk Mandiri); stepper jumlah pertemuan `1–40` untuk Paket Satuan.
- **Aturan Tarif & Diskon:**
  - Mata kuliah `Kalkulus`: mahasiswa ITS (Matematika maupun jurusan lain) mendapat **Tarif Khusus ITS**; non-ITS menggunakan tarif `umum`.
  - Mata kuliah non-Kalkulus (tarif `lain`): mahasiswa `ITS jurusan lain` mendapat **diskon 10%** (`diskonITS: 0.10`), dan `Matematika ITS` mendapat tambahan **diskon 5%** (`diskonMatITS: 0.05`).
- **Nota Perkiraan & CTA WhatsApp:**
  - Menampilkan rincian pilihan, harga per orang, harga coret & nominal hemat (dibanding tarif sebelum diskon, dibanding bayar satuan, serta persentase hemat dibanding les sendiri), harga per pertemuan, total grup, dan daftar fasilitas termasuk.
  - Tombol CTA **"Kirim nota ke WhatsApp"** otomatis menyusun pesan terformat (`wa.me/6285176971148?text=...`).
  - Di layar mobile (`<= 860px`), tampil sticky bottom bar ringkasan harga per orang + tombol lompat ke nota.
- **Sumber Data Harga:** Mengambil CSV live dari Google Sheets yang dipublikasikan (`PUB_CSV`), dengan fallback otomatis ke tabel statis `T` di dalam kode jika fetch gagal.

### 4.3 Jadwal Kosong Tutor (`beranda-baru.html`)
- Menampilkan tabel jadwal mingguan (Senin–Minggu) dari pukul `07.00` hingga `22.30` (interval 30 menit).
- Kode warna: biru muda (`kosong`) dan oranye (`penuh`).
- Mendukung pengambilan data live dari `window.JADWAL_API` (Apps Script) dengan fallback ke data statis `JADWAL_SEMENTARA`.

### 4.4 Pembahasan Latihan Kalkulus 1 (`pembahasan.html`, `pembahasan/*.html`)
- **Cakupan Materi (Total 538 soal di 12 subbab):**
  - **Bab 5 Aplikasi Turunan (255 soal):** `5.1` Laju yang Berkaitan (30), `5.2` Interval Naik, Turun dan Kecekungan (35), `5.3` Ekstrim Relatif, Uji Turunan Pertama dan Kedua (46), `5.4` Grafik Polinomial dan Fungsi Rasional (55), `5.5` Nilai Maksimum atau Minimum Suatu Fungsi (39), `5.6` Aplikasi Masalah Maksimum dan Minimum (50).
  - **Bab 6 Integral (283 soal):** `6.1` Integral Tak Tentu (50), `6.2` Integrasi dengan Substitusi (48), `6.4` Integral Tertentu (40), `6.5` Teorema Fundamental Kalkulus Pertama (58), `6.6` Integral Tertentu dengan Substitusi (51), `6.7` Teorema Fundamental Kalkulus Kedua (36).
- **Model Akses Berjenjang:**
  - **Publik:** Soal, gambar SVG (`pembahasan/g/*.svg`), dan tombol **Petunjuk** dapat dibuka siapa saja.
  - **Terkunci Kode Akses:** Langkah pembahasan lengkap diambil dari backend Apps Script menggunakan kode akses murid (kode `DEMO` tidak dapat membuka pembahasan web).
- **UX Pendukung:** Navigasi nomor soal sticky dengan highlight otomatis via `IntersectionObserver` (`ds-nav.js`), rendering rumus dengan MathJax 3 (`tex-svg-full.min.js`) beserta makro kustom (`\penting`, `\nol`, `\hasil`, `\at`, `\R`).
- *Pemisahan Soal Beranak Independen (diimplementasikan di `tex2web.py`, `templat.html`, `Code.gs` — menunggu konversi ulang & re-deploy):*
  - **Pemisahan Soal Beranak Independen (`a, b, c, ...`):** Pada soal bernomor tunggal yang memiliki sub-butir `(a), (b), (c), ...` di bawah satu kalimat perintah umum (mis. *"Hitunglah:"*), apabila persamaan/isi masing-masing sub-butir berdiri sendiri dan tidak saling berkaitan satu sama lain, setiap sub-butir dipisah menjadi kartu soal tersendiri (mis. `1a`, `1b`, `1c` lengkap dengan kalimat perintahnya, petunjuk, dan langkah pembahasannya masing-masing). Sebaliknya, jika sub-butir masih merujuk pada satu fungsi/kasus/gambar yang sama secara berurutan, tetap digabung dalam satu kartu soal. (Mendukung penanda manual `%%PISAH` / `%%GABUNG` di `.tex` bila perlu override).

### 4.5 Grafik Interaktif 5.4 (`grafik-5-4.html`, `js/grafik54.js`)
- Menyediakan plot interaktif HTML5 Canvas untuk seluruh soal sketsa Latihan 5.4.
- Fitur interaksi: **pan** (seret), **zoom** (gulir/cubit), **hover readout** nilai `f(x)` real-time, tombol reset tampilan, dan navigasi daftar soal.
- Konvensi warna titik konsisten dengan PDF pembahasan: merah (maksimum relatif), biru (minimum relatif), hijau (titik belok), hitam (perpotongan sumbu), oranye (tak dapat diturunkan), dan garis putus-putus (asimtot).

### 4.6 Visualisasi Laju Terkait (`visualisasi/`)
- Berisi **21 modul simulasi interaktif SVG** untuk Bab 5.1 (antara lain: Balon Bulat, Bayangan dan Lampu Jalan, Diagonal Persegi Panjang, Helikopter dan Mobil, Jarum Menit, Kamera dan Roket, Tangki Kerucut, Kubus Mengembang, Riak Kolam dan Tumpahan Minyak, Papan Kayu Bersandar, Partikel pada Kurva, Perahu Ditarik Tali, Sudut Elevasi Pesawat, Pesawat Menanjak, Pesawat dan Peluru Kendali, Roket dan Radar, Satelit Mengorbit Bumi, Volume Silinder, Sudut Segitiga, Tangga Bersandar, Tumpukan Kerucut).
- Didukung helper bersama `visualisasi/base.js` dan `visualisasi/base.css`: slider parameter, tombol animasi `Putar`/`Berhenti`, serta pembaruan label MathJax secara dinamis.

### 4.7 Tes Diagnostik Kalkulus 1 (`tes-diagnostik/index.html`)
- **Struktur Tes Adaptif 2 Tahap (20 Soal Pilihan Ganda):**
  - **Tahap 1:** Bagian A (8 soal dasar aljabar/pangkat/SPL/pertidaksamaan/pemfaktoran) dan Bagian B (6 soal pemodelan/persamaan pecahan/komposisi/polinom/akar).
  - **Tahap 2 (Bagian C, 6 soal):** Hanya terbuka jika skor Bagian A `>= 6`.
- **Variasi Soal & Anti-Tebak:**
  - Soal dan pengecoh dibangkitkan secara parametris menggunakan seeded PRNG (`rng(seed)`).
  - Setiap jawaban **wajib** ditandai tingkat keyakinannya: **Yakin** atau **Menebak**.
- **Timer & Persistensi:** Timer 45 menit (bersifat *soft limit* — masih bisa lanjut lewat waktu, namun keterlambatan dicatat), daftar navigasi soal (status dijawab/menebak/belum ditandai/kosong), serta auto-save & resume di `localStorage`.
- **Laporan Hasil:**
  - Klasifikasi 3 level: `Fondasi` (`A <= 5`), `Siap EAS` (`A >= 7`, `B >= 5`, `C >= 5`), atau `Inti`.
  - Pengecekan level ketat (*strict level*) jika jawaban "Menebak" dianggap salah, dengan penanda `Perlu dicek tutor`.
  - Peta jawaban 20 sel, daftar topik yang perlu diperkuat, dan tautan rujukan materi/PDF Kemendikbud.
- **Pengiriman Data:** Dengan persetujuan (*consent*) pengguna, hasil dikirim ke Google Sheets via `SHEET_URL` (Apps Script) lengkap dengan mekanisme retry queue di `localStorage` jika jaringan gagal.

### 4.8 Latihan Soal per Subbab & Level (`latihan.html`)
- Login menggunakan kode akses murid (berbagi kunci `portal-tryout-kode` di `localStorage`).
- Alur: Pilih **Subbab** -> Pilih **Level (1, 2, atau 3)** dengan info jumlah soal tersedia -> Tampilkan **1 soal** dari backend (`aksi: "latihan"`).
- Melacak ID soal yang sudah dikerjakan per subbab & level di `localStorage` agar soal tidak berulang hingga satu putaran selesai.
- Pengungkapan bertahap: tombol **Lihat kunci** -> **Lihat pembahasan** (langkah demi langkah) -> **Soal berikutnya**.

### 4.9 Portal Tryout & Kuis Murid (`tryout/index.html`)
- Login menggunakan kode akses murid.
- Menampilkan daftar paket tryout beserta durasi, status (`Belum dikerjakan`, `Sedang dikerjakan`, `Sudah dikumpulkan`, `Belum dibuka`, `Ditutup pengajar`), dan nilai jika sudah diisi pengajar.
- **Layar Konfirmasi & Pengerjaan:**
  - Timer berjalan di server/real-time sejak klik **Mulai mengerjakan** (tetap berjalan walau halaman ditutup).
  - Murid mengerjakan di kertas, lalu mengunggah foto lembar jawaban (maksimal **20 foto** per paket) dengan indikator status per foto (`terkirim` / `gagal` + retry saat diketuk).
  - Auto-submit saat waktu habis, serta ringkasan konfirmasi sebelum kumpul.
  - Setelah dikumpulkan, tombol **Lihat pembahasan** terbuka di daftar paket.

### 4.10 Halaman Murid (`murid.html`)
- Login menggunakan kode akses murid (tanpa membuat akun).
- Menampilkan sapaan nama murid, **progress bar pertemuan** (`selesai + sebagian` dari `total`), daftar **Jadwal berikutnya** (tanggal, jam, durasi, tempat, materi, status), dan **Riwayat pertemuan** lengkap dengan tombol akses **Materi PDF** dan **Tonton rekaman**.

### 4.11 Dashboard Pengajar (`tryout/pengajar-zcvn8qzgt5.html`) & Tool Internal (`warna.html`)
- **Autentikasi:** Login kata sandi pengajar ke backend (`g_masuk`) yang mengembalikan token sesi (disimpan di `sessionStorage`).
- **4 Tab Utama Dashboard Pengajar:**
  1. **Hasil:** Filter paket & kelas, ringkasan progres, tabel peserta (status, mulai, durasi, keterlambatan), input nilai inline (auto-save), lihat galeri foto jawaban dari Google Drive, beri ulang tryout, dan cabut akses (satuan atau massal).
  2. **Murid & kode:** Tambah murid massal via tempel teks (`Nama; Kelas`), pembuatan kode akses otomatis, filter kelas, dan salin daftar kode.
  3. **Paket & akses:** Lihat/kelola status paket, filter & cari paket (ID/judul/status di tab *Hasil*, *Paket*, dan *Beri akses*), preview isi paket (soal, petunjuk, langkah pembahasan, MathJax, & SVG) langsung dari dashboard (`g_previewPaket`), hapus paket beserta akses terkait (`g_hapusPaket`, dengan pengaman dua klik bila sudah ada jawaban/nilai murid), unggah satu atau banyak file JSON paket sekaligus, beri akses **multi-paket sekaligus** ke beberapa kelas dan/atau murid (`g_beriAkses`), serta **impor langsung dari file `.tex`** (`soalv4.tex` & `pembahasan.tex`) melalui helper lokal (`kirim-helper.bat`). *(Catatan: pastikan `Code.gs` di-deploy ulang ke Google Apps Script agar endpoint `g_hapusPaket`, `g_previewPaket`, dan `g_beriAkses` multi-paket aktif di produksi).*
  4. **Pembahasan web:** Unggah file `bahas-5-N.json` atau impor dari `.tex` buku melalui helper lokal, serta lihat daftar subbab terunggah beserta waktu pembaruan & ukuran.
- **Tool Warna (`warna.html`):** Halaman split-screen (iframe `beranda-baru.html` mode Desktop/HP + panel color picker & preset CSS) untuk uji coba palet warna sebelum diterapkan permanen.

---

## 5. Arsitektur Teknis & Integrasi

### 5.1 Stack & Hosting
- **Frontend:** Static HTML5, CSS3, Vanilla JavaScript (ES6+) tanpa bundler atau framework eksternal.
- **Hosting:** GitHub Pages (`ahmathz.github.io`) dengan `.nojekyll`.
- **Design System (`ds.css`, `ds-skin.css`, `ds-nav.js`):**
  - Tema terang bergaya poster/stiker (*neo-brutalist* ringan dengan border tegas `--ink: #1B2A3C`, drop shadow solid, dan palet biru pastel `--cream: #EEF5FC`, `--pink: #8DBBEA`, `--lime: #BCD7F5`).
  - Tipografi Google Fonts: `Unbounded` (heading), `Plus Jakarta Sans` (body), `Space Mono` (angka/kode/nota).
- **Rendering Matematika:** MathJax 3 (`tex-svg-full.min.js` via CDN Cloudflare/jsDelivr, serta salinan lokal di `tes-diagnostik/vendor/tex-svg.js`).

### 5.2 Integrasi Backend Serverless
1. **Google Apps Script Portal (`window.TRYOUT_API` di `tryout/config.js`):**
   - Menangani autentikasi kode murid & token pengajar, tryout (paket, soal, unggah foto ke Google Drive, pengumpulan, nilai), latihan soal (`aksi: "latihan"`), halaman murid (`aksi: "murid"`), serta pembahasan web (`pembahasan/*.html` & tab `Pembahasan web`).
2. **Google Apps Script Tes Diagnostik (`SHEET_URL` di `tes-diagnostik/index.html`):**
   - Menerima payload hasil tes diagnostik (identitas opsional, durasi, skor A/B/C, level, level ketat, jawaban q1–q20) ke Google Sheets.
3. **Google Sheets Published CSV (`PUB_CSV` di `index.html` & `beranda-baru.html`):**
   - Menyediakan daftar harga les terbaru secara dinamis untuk kalkulator harga.
4. **Google Apps Script Jadwal (`window.JADWAL_API` di `beranda-baru.html`):**
   - Disiapkan untuk menyuplai slot jadwal kosong tutor mingguan (saat ini masih kosong dan memakai `JADWAL_SEMENTARA`).
5. **Local Helper (`kirim-helper.bat`):**
   - Helper lokal di sisi pengajar untuk mengonversi file `.tex` (beserta gambar TikZ) menjadi JSON sebelum diunggah melalui dashboard pengajar.

### 5.3 Penyimpanan Client-Side
- `localStorage`:
  - `portal-tryout-kode`: menyimpan kode akses murid lintas halaman (`tryout/`, `latihan.html`, `murid.html`).
  - `latihan-sudah-<subbab>-<level>`: melacak soal latihan yang sudah dilihat.
  - State progres & pending upload pada `tes-diagnostik/index.html`.
- `sessionStorage`:
  - `guru-token`: menyimpan token sesi login pengajar.

---

## 6. Kebutuhan Non-Fungsional (NFR)

1. **Responsivitas & Mobile Support:** Mendukung viewport mobile hingga desktop, termasuk `viewport-fit=cover` dan `env(safe-area-inset-*)` untuk perangkat ber-notch, serta touch target minimal 36–44px.
2. **Aksesibilitas (a11y):** Penggunaan atribut `aria-label`, `aria-current`, `aria-live="polite"`, `role="alert"` / `role="dialog"`, fokus keyboard (`:focus-visible`), serta dukungan `@media (prefers-reduced-motion: reduce)`.
3. **Ketahanan Offline/Jaringan (Graceful Degradation):** Kalkulator harga dan jadwal memiliki data fallback statis; tes diagnostik memiliki retry queue di `localStorage`; portal tryout mendukung retry per foto jawaban.
4. **Privasi & Keamanan:** Halaman privat/staging/internal dipasangi tag `<meta name="robots" content="noindex">`; tes diagnostik mewajibkan persetujuan eksplisit (*consent*) sebelum mengirim data ke Google Sheets; dashboard pengajar tidak menyimpan kata sandi di browser (hanya token sesi).
5. **SEO & Social Sharing:** Halaman publik dilengkapi metadata Open Graph (`og:title`, `og:description`, `og:image` 1200x630 di `img/og/*.png`) dan Twitter Card.

---

## 7. Temuan Gap & Catatan Pengembangan Lanjutan (Open Items)

Berikut beberapa ketidaksinkronan dan peluang pengembangan yang ditemukan dari kondisi codebase saat ini (untuk ditindaklanjuti pada iterasi berikutnya):

1. **Migrasi Beranda (`beranda-baru.html` -> `index.html`):**
   - `beranda-baru.html` jauh lebih lengkap (memuat layanan, tes diagnostik, kalkulator, jadwal, materi gratis, toko `lynk.id`, dan cara daftar) namun masih berstatus `noindex`. Perlu keputusan untuk mempromosikannya menjadi `index.html` utama.
2. **Penyeragaman Navigasi Lintas Halaman:**
   - Menu navigasi belum seragam: sebagian halaman mengarah ke `Kalkulator harga | Pembahasan | Grafik 5.4 | Visualisasi`, sedangkan `latihan.html` dan `murid.html` memiliki menu berbeda (`Beranda | Pembahasan | Latihan | Murid`), dan `tryout/` serta `tes-diagnostik/` belum terhubung konsisten di header menu utama.
3. **Aktivasi Jadwal Dinamis (`JADWAL_API`):**
   - `window.JADWAL_API` di `beranda-baru.html` masih kosong (`""`), sehingga jadwal yang tampil masih data statis pekan 23 Nov 2026 (`JADWAL_SEMENTARA`).
4. **Opsi Paket "Latihan Soal Mandiri" di Kalkulator:**
   - Tabel tarif `T` dan logika JS (`PAKET.mandiri`, `maxN()`, `sync()`) sudah mendukung paket `mandiri`, tetapi tombol pilihannya belum ditambahkan di langkah 03 UI kalkulator (`index.html` & `beranda-baru.html`).
5. **Cakupan Materi Gratis di Luar Kalkulus 1:**
   - Kalkulator menawarkan 15 mata kuliah, namun seluruh materi gratis (`pembahasan/`, `grafik-5-4.html`, `visualisasi/`, `tes-diagnostik/`) saat ini baru berfokus pada Kalkulus 1 (khususnya Bab 5 & Bab 6).
6. **Sinkronisasi Kode Akses Terpusat:**
   - Halaman `pembahasan/*.html`, `latihan.html`, `murid.html`, dan `tryout/index.html` sama-sama mengandalkan kode akses murid dari `TRYOUT_API`; perlu dokumentasi/alur UX yang jelas bagi murid mengenai di mana mereka bisa mengakses seluruh fitur dengan satu kode tersebut.
7. **Peningkatan Operasional Dashboard Pengajar (`tryout/pengajar-zcvn8qzgt5.html` & `Code.gs`) — Selesai (menunggu re-deploy Apps Script):**
   - Filter/pencarian paket, hapus paket (`g_hapusPaket`), unggah banyak file JSON sekaligus, pemberian akses multi-paket, dan preview paket (`g_previewPaket`) sudah diimplementasikan di frontend dan `Code.gs`. Perlu re-deploy web app di Google Apps Script agar aktif di produksi.
8. **Pemisahan Soal Beranak Independen pada Pembahasan Web (`tex2web.py`, `templat.html`, `Code.gs`) — Selesai (menunggu konversi ulang & re-deploy):**
   - Logika pemisahan otomatis soal beranak independen (`1a`, `1b`, `1c`) serta dukungan nomor alfanumerik di `templat.html` dan `Code.gs` sudah diimplementasikan. Perlu menjalankan ulang **Konversi & unggah** di dashboard pengajar dan re-deploy `Code.gs` (serta commit/push ke GitHub Pages).

---

## 8. User Stories

### Calon Murid / Pengunjung Publik
- Sebagai **mahasiswa ITS atau umum**, saya ingin mensimulasikan biaya les sesuai mata kuliah, paket, mode belajar, durasi, dan jumlah teman, supaya saya tahu estimasi patungan per orang sebelum chat tutor.
- Sebagai **calon murid**, saya ingin melihat jadwal tutor yang masih kosong di web, supaya saya bisa langsung mengajukan jam belajar yang cocok tanpa tanya-jawab berulang di WhatsApp.
- Sebagai **mahasiswa yang akan menghadapi EAS Kalkulus 1**, saya ingin mengerjakan tes diagnostik gratis dan melihat topik mana yang masih lemah, supaya saya tahu harus mulai belajar dari bab apa.
- Sebagai **pengunjung publik**, saya ingin membaca soal latihan, petunjuk, grafik 5.4, dan visualisasi laju terkait secara gratis, supaya saya bisa belajar mandiri sekaligus menilai kualitas pengajaran AHmathZ.

### Murid Terdaftar
- Sebagai **murid les**, saya ingin masuk ke halaman murid hanya dengan kode akses tanpa membuat akun, supaya saya bisa langsung melihat jadwal berikutnya, mengunduh PDF materi, dan menonton ulang rekaman pertemuan.
- Sebagai **murid**, saya ingin berlatih soal per subbab dan level tanpa pengulangan soal, lalu melihat kunci dan langkah pembahasannya secara bertahap, supaya pemahaman saya teruji sebelum melihat jawaban.
- Sebagai **murid yang membuka pembahasan web**, saya ingin soal beranak `(a), (b), (c)` yang persamaannya berbeda-beda dan berdiri sendiri tampil sebagai butir soal terpisah (bukan satu kartu panjang), supaya lebih fokus mengerjakan dan membuka pembahasannya satu per satu.
- Sebagai **peserta tryout**, saya ingin mengerjakan soal berbatas waktu dan mengunggah foto lembar jawaban kertas secara bertahap (dengan status terkirim/gagal yang jelas), supaya jawaban saya aman tersimpan dan pembahasannya bisa langsung dibuka setelah dikumpulkan.

### Pengajar / Admin AHmathZ
- Sebagai **pengajar**, saya ingin membuat kode akses murid secara massal, mengatur akses **beberapa paket tryout sekaligus** ke beberapa kelas/murid, dan mengoreksi foto lembar jawaban langsung dari satu dashboard, supaya operasional kelas berjalan cepat.
- Sebagai **pengajar**, saya ingin mengunggah **banyak file paket JSON sekaligus**, memfilter dan menghapus paket yang sudah tidak dipakai, serta mem-**preview** tampilan soal dan pembahasan (rumus MathJax & gambar SVG) langsung dari dashboard sebelum paket dibuka ke murid.
- Sebagai **pengajar**, saya ingin mengonversi dan mengunggah soal/pembahasan langsung dari file `.tex` serta memperbarui harga dari Google Sheets, supaya tidak perlu mengedit HTML satu per satu.

---

## 9. Roadmap Pengembangan (Sementara)

### Fase 1 — Rapikan & Rilis Fitur Staging (Jangka Pendek)
- Mempromosikan `beranda-baru.html` menjadi `index.html` utama dan menghapus tag `noindex`.
- Menyeragamkan menu navigasi lintas halaman (menghubungkan Beranda, Pembahasan, Grafik/Visualisasi, Latihan, Tryout, Tes Diagnostik, dan Halaman Murid secara konsisten).
- Mengaktifkan endpoint `JADWAL_API` ke Google Apps Script/Sheets agar jadwal kosong tampil real-time.
- Menambahkan opsi paket **Latihan Soal Mandiri** ke UI langkah 03 kalkulator harga (logika tarif dan aturan JS sudah tersedia).
- ~~Meningkatkan **Dashboard Pengajar Tryout** (`pengajar-zcvn8qzgt5.html` & `Code.gs`): filter/cari paket, hapus paket (`g_hapusPaket`), unggah banyak paket JSON sekaligus, beri akses multi-paket ke multi-kelas/murid, serta preview paket (soal & pembahasan) untuk pengajar.~~ *(Sudah diimplementasikan; tinggal re-deploy `Code.gs` ke Apps Script).*
- ~~**Pemisahan Soal Beranak Independen (`tex2web.py`):** Memisahkan soal beranak `(a), (b), (c), ...` yang persamaan/isinya independen menjadi kartu soal terpisah (mis. `1a`, `1b`, `1c`), sambil tetap menggabungkan soal beranak yang masih merujuk pada satu kasus/persamaan yang sama.~~ *(Sudah diimplementasikan; tinggal konversi ulang berkas & re-deploy `Code.gs`).*

### Fase 2 — Pengalaman Murid Satu Pintu (Jangka Menengah)
- Menjadikan `murid.html` sebagai *hub* terpadu: dengan 1 kali input kode akses, murid bisa langsung mengakses jadwal, rekaman, materi PDF, latihan soal (`latihan.html`), portal tryout (`tryout/`), dan pembahasan (`pembahasan/`).
- Menambahkan ringkasan progres belajar murid (jumlah soal latihan yang sudah diselesaikan per subbab dan level).
- Menambahkan tautan konversi dari hasil Tes Diagnostik langsung ke WhatsApp (membawa ringkasan level & topik lemah) untuk mempermudah konsultasi.

### Fase 3 — Ekspansi Materi & Operasional (Jangka Panjang)
- Menambah materi gratis, bank soal latihan, atau visualisasi untuk mata kuliah lain yang paling banyak diminati di luar Kalkulus 1 (misalnya Kalkulus 2 atau Aljabar Linear).
- Dukungan jadwal dan manajemen multi-tutor apabila tim pengajar AHmathZ bertambah.

---

## 10. Metrik Sukses (KPI)

### Akuisisi & Konversi
- **Klik CTA WhatsApp dari Kalkulator:** Jumlah klik tombol *"Kirim nota ke WhatsApp"* per minggu/bulan dan rasio konversinya menjadi murid aktif.
- **Konversi Tes Diagnostik:** Persentase peserta yang menyelesaikan tes diagnostik hingga layar hasil lalu melanjutkan konsultasi ke WhatsApp atau mendaftar les.
- **Traksi Produk Digital:** Jumlah klik/kunjungan ke toko produk digital (`lynk.id/ahmathz`) dari beranda.

### Penggunaan Materi & Portal Murid
- **Completion Rate Tes Diagnostik:** Persentase pengunjung yang memulai tes hingga selesai (tahap 1 maupun tahap 2).
- **Retensi & Aktivitas Murid:** Persentase murid aktif yang rutin membuka `murid.html`, `latihan.html`, atau `pembahasan/` setiap pekan.
- **Keberhasilan Pengumpulan Tryout:** Persentase peserta tryout yang berhasil mengumpulkan jawaban tepat waktu tanpa kendala gagal unggah foto.

### Efisiensi Operasional Pengajar
- **Pengurangan Chat Berulang:** Berkurangnya pertanyaan berulang di WhatsApp mengenai rincian biaya, jadwal kosong tutor, serta permintaan ulang link materi PDF atau rekaman pertemuan.
- **Kecepatan Koreksi & Publikasi:** Waktu rata-rata yang dibutuhkan pengajar untuk mengimpor paket soal/pembahasan dan menyelesaikan input nilai per kelas.
