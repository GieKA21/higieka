---
last_used: 2026-11-30
---
# Format PKTI UIN Alauddin 2023: ringkasan pegangan

Ringkasan siap pakai untuk naskah **judul apa pun**. Setiap angka bersumber dari
Pedoman 2023 (P, nomor halaman cetak), templat resmi (T), atau Lampiran (L).

- Rinciannya: `temuan-teardown-2023.md`, `pedoman-uinam-2023.md`,
  `indentasi-tingkat.md`, `sistematika-per-jenis.md`.
- Urutan kekuatan: **P > T dan L > arahan pembimbing naskah itu > N5**.
- Hal yang tidak diatur P, T, maupun L ditetapkan per naskah di
  `konsep-<nama>.md`, bagian Konvensi.

## 1. Halaman dan huruf

| Unsur | Ketentuan | Sumber |
|---|---|---|
| Kertas, margin | A4; atas 4, kiri 4, bawah 3, kanan 3 cm; header 2,7, footer 1,7 cm; satu sisi | P 34–35, T |
| Huruf | Cambria 12 pt untuk seluruh naskah; ayat Calibri 16 pt | P 40, 48 |
| Spasi isi | tepat 24 pt; baris pertama paragraf 1,25 cm; rata kanan-kiri | P 35, T |
| Nomor halaman | bagian awal Romawi kecil, tengah bawah; isi kanan atas; halaman pertama tiap bab tengah bawah | P 51, T |
| Section | sampul tanpa nomor → bagian awal (Romawi, mulai ii) → satu section per bab (*different first page*), angka mulai 1 di BAB I | P 51; T tidak menyediakan, jadi harus dibuat |

## 2. Judul dan pemerian

- **Judul bab**: dalam satu paragraf bergaya `1BAB`, tulis "BAB I", lalu ganti
  baris (Shift+Enter), lalu "PENDAHULUAN". KAPITAL tebal, tengah, tepat 24 pt,
  sesudah 12 pt. Setiap bab mulai di halaman baru (P 35; T).
- **Judul halaman berjudul** (Kata Pengantar, Daftar Isi, Abstrak, Daftar
  Pustaka, dan seterusnya): KAPITAL tebal, tengah, di baris pertama halaman
  (4 cm dari tepi atas) (P 35).
- **Urutan pemerian**: BAB I → A. → 1. → a. → 1) → a) → (1) → (a). Kurung tutup
  menggantikan titik, jadi "1)." salah (P 51–53).
- **Wajib berpasangan**: kalau ada A. harus ada B.; kalau ada 1. harus ada 2.;
  dan seterusnya di semua tingkat (T).

| Tingkat | Gaya | Huruf | Jarak | Indentasi (nomor/teks, cm dari margin) |
|---|---|---|---|---|
| A. | `2Subbab` | Title Case, **tebal miring** | sebelum 12, sesudah 6 pt | 0 / 0,63 |
| 1. | `4Anak Subbab 1` | **tebal** | sebelum 6 pt | 0,5 / 1,0 |
| a. | `5Cucu Subbab a` | **tebal** | sebelum 6 pt | 0 / 0,5 |
| 1) | `6Cicit Subbab 1)` | **tebal** | sebelum 6 pt | 0,5 / 1,0 |
| a) | `7Piut Subbab a)` | **tebal** | sebelum 6 pt | 0 / 0,5 |
| (1) | `8Anggas Subbab (1)` | **tebal** | sebelum 6 pt | 0,5 / 1,25 |

- Indentasi **tidak menumpuk**.
- Paragraf uraian di bawah judul mana pun tetap kiri 0 dengan baris pertama
  1,25 cm ("setiap ketikan kembali ke margin, kecuali enumerasi dan alinea
  baru", P 34).
- Butir daftar di dalam uraian memakai indentasi tingkatnya, tanpa tebal.
- Cara memasang `w:ind` dan perangkap numbering.xml ada di
  `indentasi-tingkat.md`.
- Gaya `2Subbab` di templat tidak memuat jarak sesudah 6 pt. Pasang langsung,
  karena P yang menang.

## 3. Susunan naskah (P 21–23)

1. **Bagian awal**:
   - sampul;
   - halaman judul;
   - pernyataan keaslian (L 7);
   - persetujuan (UKPS/UKHS/Munaqasyah) atau pengesahan (L 10–14);
   - kata pengantar (1–3 halaman);
   - daftar isi;
   - daftar tabel dan daftar ilustrasi (kalau ada ≥ 5);
   - pedoman transliterasi dan singkatan (L 1);
   - abstrak.
2. **Bagian isi**: BAB I PENDAHULUAN, BAB II TINJAUAN TEORETIS, BAB III
   METODOLOGI PENELITIAN, BAB IV HASIL PENELITIAN DAN PEMBAHASAN, BAB V PENUTUP.
3. **Bagian akhir**: daftar pustaka, lampiran, daftar riwayat hidup.
4. **Proposal**: sampul dan BAB I–III, ditambah daftar pustaka dan komposisi bab
   (P 9–10); kelengkapan lain mengikuti prodi atau pembimbing.

### Isi BAB menurut jenis penelitian

Susunan lengkap per jenis ada di `sistematika-per-jenis.md`. Untuk Teknik
Informatika biasanya:

| Jenis | BAB I | BAB II | BAB III |
|---|---|---|---|
| **Kuantitatif / eksperimen** (L 22) | Latar Belakang Masalah; Rumusan Masalah; Hipotesis (kalau ada); Definisi Operasional dan Ruang Lingkup Penelitian; Kajian Pustaka/Penelitian Terdahulu; Tujuan dan Kegunaan Penelitian | teori per variabel, integrasi keilmuan, Kerangka Pikir | Etika Penelitian; Jenis dan Lokasi Penelitian; Pendekatan Penelitian; Populasi dan Sampel; Metode Pengumpulan Data; Desain Penelitian; Instrumen Penelitian; Validasi dan Reliabilitas Instrumen; Teknik Pengolahan dan Analisis Data |
| **Penelitian dan Pengembangan (R&D)**, untuk skripsi yang membangun aplikasi atau sistem (L 25) | Latar Belakang Masalah; Fokus Penelitian dan Deskripsi Fokus; Rumusan Masalah; Kajian Pustaka; Tujuan dan Kegunaan Penelitian; Spesifikasi Produk | teori per fokus, integrasi keilmuan, Konsep Pengembangan, Kerangka Pikir/Kerangka Pengembangan | Jenis dan Lokasi; Pendekatan; Desain Penelitian dan Pengembangan; Sumber Data; Metode Pengumpulan Data; Instrumen; Teknik Pengolahan dan Analisis Data; Pengujian Keabsahan Data |

- BAB IV: Hasil Penelitian (per submasalah) dan Pembahasan; tidak memuat teori
  baru.
- BAB V: **Kesimpulan** (menjawab tiap submasalah, bukan ringkasan bab) dan
  **Implikasi Penelitian**, bukan "Saran".
- Kegunaan penelitian berisi kegunaan ilmiah dan praktis, **bukan** "syarat
  memperoleh gelar" (P 14–15).
- Kajian pustaka/penelitian terdahulu ada di **BAB I** (P 12–14).

## 4. Halaman bagian awal (L 2, 7, 9, 22)

### Sampul (L 2)

**Urutan:** JUDUL → **logo** → "Skripsi" → "Diajukan untuk Memenuhi Salah Satu
Syarat Memperoleh Gelar Sarjana Komputer Jurusan Teknik Informatika pada
Fakultas Sains dan Teknologi" → "UIN Alauddin Makassar" → "Oleh:" → NAMA → NIM →
FAKULTAS SAINS DAN TEKNOLOGI → UNIVERSITAS ISLAM NEGERI ALAUDDIN MAKASSAR →
tahun.

| Unsur | Ketentuan |
|---|---|
| Judul | KAPITAL tebal tanpa singkatan, piramida terbalik, tepat 18 pt |
| Logo | 3,37 × 3,85 cm, di tengah |
| Kalimat peruntukan | tepat 14 pt |
| "Oleh:" | simetris, sebelum 24 pt, sesudah 12 pt |
| Nama | KAPITAL tebal |
| NIM | ditulis "NIM …" |
| Fakultas, universitas, tahun | tebal |
| Warna sampul Saintek | biru tua |

Gelar pada kalimat peruntukan disesuaikan dengan prodi. Kalau pembimbing
meminta urutan atau ukuran lain, catat di konsep naskah.

### Pernyataan keaslian (L 7)

Isinya: Nama, NIM, Tempat/Tgl. Lahir, Jurusan/Prodi, Fakultas, Alamat, Judul;
kalimat pernyataan baku; tempat dan tanggal; nama dan NIM.

### Abstrak (L 9, P 27, 36)

- Judul ABSTRAK bergaya 1BAB.
- Identitas Nama, NIM, Judul: tebal, gantung 1,78 cm, lalu garis pemisah.
- Isi empat alinea: masalah → metode → hasil → implikasi.
- Satu halaman (paling banyak dua), spasi tepat **14–16 pt**.
- Abstrak bukan kesimpulan.

### Daftar isi (L 22)

- **Judul**: tengah tebal, sesudah 12 pt.
- **Entri**: tepat 14 pt.
  - bagian awal dan BAB: kiri 1,75, gantung 1,75, sebelum/sesudah 3 pt;
  - subbab: kiri 2,25, gantung 0,5;
  - anak subbab: kiri 2,75, gantung 0,5.
- **Tab**: kanan 13,0 cm bertitik, lalu kanan 14,0 cm untuk nomor halaman.
- **Huruf**: judul subbab ditulis miring (P 25).

## 5. Kutipan, sitasi, pustaka

- **Mendeley wajib** (P 33). Fakultas Sains dan Teknologi memakai **APA 7**
  (catatan dalam kurung). Fakultas agama memakai MHRA 3 (catatan kaki).
- **Kutipan langsung**:
  - ≤ 3 baris: di dalam teks dengan tanda kutip;
  - > 3 baris: gaya `9KutLang`, kiri 1 cm, tepat 12 pt, sebelum dan sesudah
    6 pt, tanpa tanda kutip (P 37).
- **Setiap kutipan diikuti komentar penulis** (P 28).
- **Catatan kaki**: 10 pt, tepat 12 pt, sebelum 6 pt, baris pertama 1,25 cm,
  nomor mulai dari 1 tiap bab (P 36, 42).
- **Ayat**:
  - sumber ditulis sebelum ayat: `QS al-Mujādilah/58: 11:`;
  - ayat dalam paragraf tersendiri (gaya `Ayat al-Qur'an`), Calibri 16 pt;
  - lalu "Terjemahnya:" (gaya 3Paragraf);
  - terjemah bergaya `9KutLang` dan diberi **nomor catatan kaki**, dianjurkan
    dari quran.kemenag.go.id.
- **Hadis**: memakai "artinya". Arti hadis dan sumber asing yang dimaknai
  sendiri tidak diberi nomor kutipan (P 36, 40–41).
- **Daftar pustaka** (P 36, 46–47):
  - ≥ 25 rujukan, ≥ 3 berbahasa asing sebagai sumber utama;
  - hanya yang dirujuk; urut abjad; tanpa gelar;
  - gaya `9DaPus`: gantung 1,25 cm, tepat 12 pt, sebelum 6 pt, diakhiri titik.
- **Etika** (P 4): wajib mengutip karya ilmiah dosen, terutama pembimbing dan
  penguji, yang relevan.

## 6. Bahasa (P 6–8)

- Bahasa Indonesia ilmiah yang objektif, mengikuti ejaan yang berlaku (EYD
  Edisi V) dan KBBI.
- Kalimat efisien dan lengkap.
- Kata asing ditulis **miring setiap kali muncul**, kecuali munaqasyah,
  alhamdulillah, al-Qur’an, insya Allah, syar‘i, dan bismillah.
- Definisi *jāmi‘* dan *māni‘*.
- Hilangkan nuansa proposal ("akan", "rencana") di naskah hasil.
- Daftar kata yang ditolak ragam akademik ada di `gaya-bahasa.md`.

## 7. Konvensi per naskah (tidak diatur P, T, maupun L)

Tetapkan di bagian **Konvensi** pada `konsep-<nama>.md`.

| Konvensi | Bawaan |
|---|---|
| Penomoran keterangan | Arab per bab: "Tabel 2.1", "Gambar 3.4"; "Tabel II.1" kalau pembimbing meminta |
| Letak keterangan | tabel di atas, gambar di bawah, tengah, nomor tebal |
| Baris Sumber | di bawah gambar/tabel, tengah, tepat 14 pt, sesudah 10 pt |
| Tabel | garis penuh, lebar 14 cm |
| Gambar | lebar ≤ 14 cm, ≥ 300 ppi, huruf tercetak ≥ 9 pt |
| Rumus | tengah; nomor (2.1) rata kanan kalau dinomori |
| Umur rujukan | ≤ 5 tahun hanya kalau diminta pembimbing atau jurusan; bukan aturan P |
| Tahun sampul | pedoman tidak konsisten (P 23 tahun persetujuan, P 50 tahun yudisium); tanyakan pembimbing |
