# AGENTS.md — Interior Batam

## 1. Bahasa & Komunikasi
- **WAJIB**: Selalu berkomunikasi dalam Bahasa Indonesia
- Nama teknis dan kode tetap dalam bahasa Inggris
- Gunakan gaya komunikasi yang ringkas dan langsung

## 2. Akses Data & Kebenaran
- **SUMBER-PENGETAHUAN.md** adalah sumber kebenaran tunggal untuk:
  - Data bisnis (brand, layanan, wilayah)
  - Kontak bisnis (WhatsApp, alamat kantor & workshop)
  - Harga (jika ada)
  - Aturan penulisan artikel
- Selalu refer ke file ini sebelum menulis konten atau membuat perubahan

## 3. Alur Kerja Penulisan Artikel (Dua Tahap Wajib)
Setiap penulisan artikel baru wajib melalui alur kerja berurutan (chaining dua skill):

1. **Tahap 1 — Riset Semantik & Arsitektur (Skill `pakar-entity-seo`)**:
   - Lakukan ekstraksi kata kunci komersial/transaksional lokal Batam.
   - Petakan entitas semantik (Schema.org), knowledge graph, dan rancang outline yang kaya data teknis/masalah lapangan.
   - Pastikan sudut pandang riset mengarah ke penawaran jasa kontraktor/custom furniture (bukan panduan DIY).

2. **Tahap 2 — Penulisan Artikel Final (Skill `penulis-ahli`)**:
   - Gunakan hasil dari Tahap 1 sebagai input.
   - Eksekusi penulisan dengan gaya bahasa marketing persuasif, solutif, dan manusiawi (humanizer).
   - Terapkan kaidah SEO/GEO 2026, validasi frontmatter Astro, serta pastikan bebas pola klise AI.

## 4. Status Draft dan Tanggal Terbit
Artikel ditulis dengan `draft: true`. Situs **tidak membangun** halaman draft,
sehingga tidak tayang dan tidak masuk sitemap. Semua halaman yang menampilkan
artikel wajib memakai `getPublishedArticles()` dari `src/lib/articles.ts`,
bukan `getCollection('articles')` langsung.

Tanggal di frontmatter hanya label dan tidak dipakai untuk menyaring. Karena itu
artikel hanya boleh diterbitkan lewat perintah workflow, satu artikel per hari:

```bash
python3 _workflow/terbit.py daftar --site interiorbatam.web.id
python3 _workflow/terbit.py terbit --site interiorbatam.web.id
```

Perintah ini menyetel `draft: false` dan `pubDate` ke **tanggal hari ini**,
bukan tanggal rencana. Kalau sehari terlewat, artikel yang tertunda tetap
bertanggal hari saat benar-benar diterbitkan.

## 5. Tech Stack Project
**Framework:** Astro
**Styling:** (tunggu konfirmasi)
**Deployment:** (tunggu konfirmasi)

## 6. Perintah Utama
- `npm run dev` - Jalankan development server
- `npm run build` - Build untuk production
- `npm run preview` - Preview build production

## 7. Konvensi Project & Kategori Artikel
- **6 Kategori Layanan (Wajib untuk Semua Artikel Blog)**:
  1. `kitchen-set` — Kitchen Set
  2. `rumah-subsidi` — Renovasi Rumah Subsidi
  3. `apartemen` — Interior Apartemen
  4. `ruang-tamu` — Interior Ruang Tamu
  5. `interior-kantor` — Interior Kantor
  6. `kamar-tidur` — Interior Kamar Tidur
- Artikel baru **tidak boleh** keluar dari 6 kategori pilar layanan di atas.
- Judul layanan maupun artikel sebisa mungkin tidak menggunakan titik dua (`:`).
- **DILARANG menggunakan angka di dalam judul artikel** (buat judul mengalir secara alami dan deskriptif tanpa angka).

## 8. Sudut Pandang Penulisan (Marketing & Komersial)
- **WAJIB**: Gunakan **sudut pandang marketing, penawaran jasa, dan persuasif komersial**.
- **DILARANG**: Menulis artikel dengan sudut pandang "Panduan", "Tutorial", "Cara Memasang Sendiri / DIY", atau kata "Panduan" pada judul/slug.
- **Fokus Konten**:
  - Tulis dari sudut pandang kontraktor/vendor interior yang menawarkan solusi tuntas.
  - Angkat masalah nyata pemilik rumah/kantor di Batam (lembab pesisir, rayap, mebel toko cepat rusak, dinding hebel, birokrasi izin klaster/apartemen).
  - Tampilkan keunggulan jasa Interior Batam (workshop sendiri di Valley Park Batam Center, bahan multipleks maritim & PVC board anti rayap, visualisasi 3D gratis, bebas debu di rumah, garansi, transparansi RAB).
  - Tujuan akhir artikel: meyakinkan pembaca agar langsung menghubungi WhatsApp untuk konsultasi dan survey gratis.

---

**Pengingat Penting:** 
1. Jalankan **Tahap 1 (`pakar-entity-seo`)** untuk riset keyword, entitas, dan outline komersial sebelum menulis.
2. Lanjutkan ke **Tahap 2 (`penulis-ahli`)** untuk eksekusi artikel marketing persuasif.
3. Selalu verifikasi data di `SUMBER-PENGETAHUAN.md` sebelum membuat konten.
4. Selalu gunakan sudut pandang marketing/penawaran jasa (BUKAN panduan/DIY).
5. Selalu sertakan kontak WhatsApp (+62 813-7370-3639) di artikel.

---

## Deployment Target

- **Platform:** DomaiNesia (cPanel Addon Domain)
- **Target Path:** `/home/apitowpc/interiorbatam.web.id/`
- **Catatan & Metode:** Gunakan skill `cpanel-domainesia`. Perintah cepat: `npm run deploy`

---

## Standar Wajib Artikel dan Draft (rujukan AGENTS.md induk)

Berlaku untuk semua artikel dan draft di project ini. Rujukan lengkap:
`AGENTS.md` induk bagian `Standar Wajib Artikel dan Draft`.

- Draft baru wajib `draft: true`; jangan ubah manual, terbitkan lewat
  `python3 _workflow/terbit.py terbit --site interiorbatam.web.id`.
- Judul SEO 50-60 karakter, description/meta 110-160 karakter, tanpa em dash,
  en dash, emoji, atau pola AI. Semua fakta dari `SUMBER-PENGETAHUAN.md`.
- Gambar lokal `.webp` dengan nama file = slug artikel; `imgPrompt` bahasa
  Inggris satu paragraf.
- Artikel pilar (>=600 kata, intent komersial) wajib punya minimal satu tabel
  komparasi markdown (3-4 kolom, baris `|---|`) dan blok FAQ minimal 3
  pertanyaan (disarankan 4-6) sejak tahap draft, bukan menunggu terbit.
- FAQ project ini: FAQ teks badan koleksi `articles` (schema `articles` tidak
  punya field `faq`), dengan heading `## Pertanyaan yang Sering Diajukan
  Seputar <topik>` lalu tiap pertanyaan `### <pertanyaan>` dan paragraf
  jawaban. `FAQPage` JSON-LD DILARANG ditambahkan.
- Audit wajib sebelum draft dianggap selesai (dari folder induk):
  `python3 _workflow/audit_pilar.py --draft --site interiorbatam.web.id --rinci`,
  `python3 _workflow/audit_teknis.py --site interiorbatam.web.id --rinci`,
  `python3 _workflow/cek_tautan.py --site interiorbatam.web.id`,
  `python3 _workflow/status.py --stok`. Wajib 0 kurang tabel/FAQ, 0 judul
  kembar, 0 judul/description di luar rentang, 0 tautan internal rusak.
  Gambar yang belum ada dicatat menunggu Fase B.
- Wajib lolos enam butir Gerbang Kepatuhan Spam Google di `AGENTS.md` induk.
