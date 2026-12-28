# WATERMARK KTP

Alat stempel / *watermark* foto KTP berbasis **1 file `index.html` mandiri** yang berjalan **100% lokal di browser** (HTML5 Canvas + `Blob`), tanpa *backend* server, tanpa Google Apps Script (GAS), dan tanpa integrasi Google Spreadsheet.

## Fitur Utama
1. **Privasi 100% lokal:** Foto KTP di-decode dan diproses langsung di perangkat pengguna; tidak diunggah ke server mana pun.
2. **Tema hitam pekat (*dark mode*):** Tata letak *mobile-first* dengan *badge* tanggal otomatis (`id-ID`) dan pratinjau kanvas *real-time*.
3. **Kustomisasi watermark:**
   - Isian **Keperluan** dan **Dikirim ke siapa** (otomatis digabung dengan tanggal hari ini, dengan *fallback* `SALINAN TERBATAS` jika kosong).
   - Format ekspor **PNG** (`image/png`) atau **JPEG** (`image/jpeg`, kualitas `0.92`).
   - Pilihan kemiringan sudut (`-28°`, `-35°`, `-20°`, `0°`), pemilih warna teks, dan slider transparansi (`10%–60%`).
   - Pengaturan **Jumlah / Kerapatan** (1–5: *Sangat Jarang* sampai *Sangat Rapat*) dan **Jarak antar teks** (`1.2x–6.0x`).
4. **Sensor 5 angka NIK (opsional):**
   - Mode **Blok hitam** atau **Blur / pixel** yang di-render permanen ke hasil ekspor.
   - Dapat digeser langsung dengan *pointer*/sentuhan di kanvas atau diatur lewat slider **Posisi X**, **Posisi Y**, dan **Lebar blok**.
5. **Nama file hasil:** `WATERMARK KTP.png` atau `WATERMARK KTP.jpg`.
6. **Reset cepat:** Mengembalikan form, pengaturan sensor, dan kanvas ke kondisi awal.

## Cara Penggunaan
1. Buka halaman GitHub Pages yang aktif untuk repository ini (misalnya `[https://sadikinh.github.io/watermark.id/](https://sadikinh.github.io/watermark.id/)`).
2. Pilih foto KTP dari galeri/penyimpanan lokal.
3. Isi **Keperluan** dan **Dikirim ke siapa**.
4. Sesuaikan **Format**, **Kemiringan**, **Warna**, **Transparansi**, **Jumlah / Kerapatan**, dan **Jarak antar teks**.
5. *(Opsional)* Centang **Tutup 5 angka NIK**, pilih mode **Blok hitam** atau **Blur / pixel**, lalu geser kotak sensor hingga menutupi 5 angka NIK.
6. Klik **Simpan Hasil** untuk mengunduh `WATERMARK KTP.png` atau `WATERMARK KTP.jpg`.
7. Klik **Reset** untuk membersihkan form dan pratinjau sebelum memproses foto berikutnya.

## Deployment & Troubleshooting
1. **Aktifkan GitHub Pages:** Masuk ke **Settings > Pages**, pilih *branch* `main` dan folder `/ (root)`, lalu tunggu proses *build* selesai.
2. **Tombol Simpan Hasil tidak aktif / 404 modul lama:** Pastikan seluruh kode *engine* sudah berada di dalam `index.html` (tidak lagi bergantung pada `watermark-engine.js` terpisah).
3. **Perubahan belum tampil di HP:** Lakukan *clear site data* / hapus *cache* untuk domain GitHub Pages lalu muat ulang halaman.
4. **Nama file ganda di folder Downloads:** Jika `WATERMARK KTP.png` atau `WATERMARK KTP.jpg` sudah ada, browser biasanya otomatis menambahkan akhiran `(1)`, `(2)`, dan seterusnya.

## Batasan & Catatan Keamanan
1. Penutupan NIK bersifat manual (bukan deteksi OCR otomatis), jadi selalu periksa pratinjau kanvas sebelum menyimpan.
2. Hindari membagikan hasil KTP ke pihak yang tidak berwenang meskipun sudah diberi *watermark* dan sensor.

## Struktur Repository
- `index.html` — Kode aplikasi tunggal (HTML, CSS, dan JavaScript/Canvas)
- `README.md` — Dokumentasi proyek
