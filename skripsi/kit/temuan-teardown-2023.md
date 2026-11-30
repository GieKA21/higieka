---
last_used: 2026-11-30
---
# Teardown Pedoman PKTI 2023 dan templat resminya

Pembongkaran tanggal 30 November 2026 atas tiga sumber berikut. Berkas ini
melengkapi `format-paragraf.md`, `konvensi-pkti.md`, dan `indentasi-tingkat.md`.

1. **P**: *Pedoman Penulisan Karya Tulis Ilmiah UIN Alauddin Makassar 2023*,
   teks lengkapnya di `sumber/pedoman-2023-teks.txt`. Nomor halaman yang dikutip
   adalah nomor cetak.
2. **T**: `template-otomatis-pkti-uinam-2023.docx`, dibongkar XML-nya: section,
   header/footer, gaya, penomoran, settings, dan teks penjelasan di dalamnya.
3. **L**: Lampiran 1–30. Yang dibongkar Lampiran 2 (sampul), 9 (abstrak), dan
   22 (daftar isi).

Urutan kekuatan: **P > T dan L > arahan pembimbing naskah itu > N5** (N5 hanya
untuk hal yang tidak diatur P, T, maupun L).

Status pada tabel:

- **Dipakai**: sudah ada di skill dan sudah diterapkan.
- **Baru**: ditemukan dalam teardown ini.
- **Kurang**: P, T, maupun L tidak mengaturnya; harus diputuskan per naskah.

## 1. Sudah dipakai (diverifikasi ulang)

| No | Aspek | Ketentuan | Sumber |
|---|---|---|---|
| 1 | Kertas, margin | A4; atas 4, kiri 4, bawah 3, kanan 3 cm; header 2,7, footer 1,7 cm | P 34, T |
| 2 | Huruf | Cambria 12 pt, satu jenis dan satu ukuran | P 48, T |
| 3 | Spasi isi | tepat 24 pt; baris pertama paragraf 1,25 cm | P 35, T |
| 4 | Indentasi tingkat | A. 0/0,63; 1. 0,5/1,0; a. 0/0,5; 1) 0,5/1,0; a) 0/0,5; (1) 0,5/1,25 (lihat `indentasi-tingkat.md`) | T |
| 5 | Jarak subbab | sebelum 12 pt, sesudah 6 pt | P 35 |
| 6 | Kutipan > 3 baris | tepat 12 pt, sebelum dan sesudah 6 pt, kiri 1 cm, tanpa tanda kutip | P 37 |
| 7 | Catatan kaki | 10 pt, tepat 12 pt, sebelum 6 pt, baris pertama 1,25 cm, nomor *superscript*, mulai lagi dari 1 tiap bab | P 36, 42 |
| 8 | Daftar pustaka | tepat 12 pt, gantung 1,25 cm, sebelum 6 pt, diakhiri titik, urut abjad, tanpa gelar | P 36, 46–47 |
| 9 | Abstrak, riwayat hidup | tepat 14–16 pt; abstrak 1 halaman (paling banyak 2) | P 27, 36 |
| 10 | Judul | halaman berjudul dan bab: KAPITAL tebal; subbab Title Case tebal miring; anak subbab tebal | P 35, 49 |
| 11 | Pemerian | BAB I → A. → 1. → a. → 1) → a) → (1) → (a); kurung tutup = titik | P 51–53 |
| 12 | Nomor halaman | bagian awal Romawi kecil tengah bawah; isi kanan atas; halaman pertama bab tengah bawah | P 51, T |
| 13 | Sitasi | wajib Mendeley; Saintek, Kesehatan, FEBI: APA 7 (catatan dalam kurung); fakultas agama dan Pascasarjana: MHRA 3 (catatan kaki) | P 33–34 |
| 14 | Ayat dan hadis | sumber `QS al-Baqarah/2: 4.` sebelum ayat; ayat Calibri 16 pt; "Terjemahnya" plus nomor catatan kaki; hadis "artinya" | P 40–41 |
| 15 | Sistematika | per jenis penelitian (Lampiran 22–28); kajian pustaka di BAB I; BAB V Kesimpulan dan Implikasi Penelitian | P 12–23, L |
| 16 | Daftar tabel/ilustrasi | wajib kalau ada ≥ 5 tabel atau ilustrasi | P 26 |
| 17 | Jumlah pustaka | skripsi ≥ 25, sedikitnya 3 literatur asing sebagai sumber utama | P 46 |
| 18 | Kata asing | miring, kecuali munaqasyah, alhamdulillah, al-Qur’an, insya Allah, syar‘i, bismillah | P 7 |
| 19 | Sampul | judul KAPITAL tanpa singkatan, piramida terbalik, "Oleh:", nama KAPITAL, NIM; warna Saintek biru tua | P 49–50 |
| 20 | Tebal minimal | skripsi 60 halaman (40 untuk bahasa Arab/Inggris) | P 4–6 |
| 21 | Kegunaan penelitian | ilmiah dan praktis, **bukan** formal ("syarat gelar") atau personal | P 14–15 |

## 2. Baru ditemukan

| No | Aspek | Temuan | Sumber | Yang harus dilakukan |
|---|---|---|---|---|
| B1 | Judul bab dua baris | "BAB I", lalu **ganti baris di paragraf yang sama** (Shift+Enter, `<w:br/>`), lalu "PENDAHULUAN". Jarak antarbaris tepat 24 pt | P 35 butir 3a; T `1BAB` | Jangan menulis "BAB I PENDAHULUAN" satu baris, dan jangan dua paragraf terpisah |
| B2 | Pemerian berpasangan | Kalau ada A. harus ada B.; kalau ada 1. harus ada 2.; kalau ada a. harus ada b., dan seterusnya | T (teks penjelasan) | Periksa setiap tingkat; butir tunggal dijadikan paragraf biasa atau ditambah pasangannya |
| B3 | Ketikan kembali ke margin | "Setiap ketikan kembali ke margin, kecuali enumerasi dan alinea baru" | P 34 butir d | Dasar aturan bahwa indentasi tidak menumpuk dan paragraf uraian tidak ikut menjorok |
| B4 | Letak judul halaman | Judul halaman berjudul simetris di tengah atas, 4 cm dari tepi atas, termasuk Kata Pengantar, Daftar Tabel/Ilustrasi, Bab, Daftar Pustaka, Glossary | P 35 butir 2 | Judul tidak diberi spasi sebelum tambahan, dan setiap judul memulai halaman baru |
| B5 | Templat menyimpang dari P | Gaya `2Subbab` tidak memuat *after* 6 pt, dan `9KutLang` tidak memuat *after* 6 pt, padahal P memintanya | T vs P 35, 37 | Pasang `after=120` langsung; P yang menang |
| B6 | Section templat | Templat hanya punya satu section, jadi tidak ada penomoran Romawi bagian awal dan tidak ada pemisahan per bab | T | Buat section: sampul (tanpa nomor), bagian awal (`lowerRoman`, mulai ii), dan satu section per bab (`titlePg`, nomor mulai 1 di BAB I) |
| B7 | Daftar isi (contoh resmi) | Lihat rincian di bawah tabel | L 22 | Pakai angka Lampiran 22; gaya TOC1/TOC2 di T (1,5/1,5 dan 2,0/0,5) berbeda dari contoh |
| B8 | Sampul (contoh resmi) | Lihat rincian di bawah tabel | L 2, P 23, 50 | Pakai urutan dan ukuran Lampiran 2 kecuali pembimbing meminta lain |
| B9 | Abstrak (contoh resmi) | Lihat rincian di bawah tabel | L 9, P 27, 36 | Ikuti bentuknya, dengan spasi P |
| B10 | Gaya 9KutLang | Dipakai juga untuk **terjemah ayat** dan **kutipan hasil wawancara**; label "Terjemahnya:" bergaya `3Paragraf` | T | Terjemah ayat = 9KutLang ditambah catatan kaki |
| B11 | Arti hadis dan sumber asing | **Tidak** diberi nomor kutipan kalau hasil pemaknaan penulis sendiri | P 36 butir e | Hanya terjemah ayat yang wajib catatan kaki |
| B12 | Kutipan beralinea | Alinea baru di dalam kutipan langsung dibuat dengan Enter. Elipsis: `Ctrl+Alt+.`; empat titik di akhir kutipan | P 37 | — |
| B13 | Bahasa dokumen | Gaya berlabel id-ID, tetapi *docDefaults* masih en-US | T | Set bahasa Indonesia supaya pemeriksa ejaan benar |
| B14 | Gaya keterangan dan tabel | T **tidak** punya gaya Caption maupun gaya tabel skripsi (`Table Grid1` hanya sisa, Times New Roman 10 pt) | T | Keterangan dan tabel mengikuti pembimbing/N5 (bagian 3) |
| B15 | Tahun di sampul | P 23 menyebut "tahun persetujuan pembimbing", sedangkan P 50 menyebut "tahun penyelesaian studi/yudisium" | P 23 vs 50 | Pedoman tidak konsisten; tanyakan pembimbing |

### Rincian B7: daftar isi (Lampiran 22)

- **Judul DAFTAR ISI**: tengah, tebal, tepat 18 pt, sesudah 12 pt.
- **Semua entri**: tepat 14 pt.
- **Bagian awal dan baris BAB**: kiri 1,75, gantung 1,75, sebelum/sesudah 3 pt.
  Baris BAB berbentuk "BAB I" + tab + judul.
- **Subbab**: kiri 2,25, gantung 0,5 (huruf di 1,75).
- **Anak subbab**: kiri 2,75, gantung 0,5.
- **Tab**: kanan 13,0 cm dengan titik-titik, lalu kanan 14,0 cm untuk nomor
  halaman.

### Rincian B8: sampul (Lampiran 2)

**Urutan:** JUDUL → **logo** → "Skripsi" → "Diajukan untuk Memenuhi Salah Satu
Syarat Memperoleh Gelar Sarjana … pada Fakultas … / UIN Alauddin Makassar" →
"Oleh:" → NAMA → NIM → FAKULTAS … → UNIVERSITAS ISLAM NEGERI ALAUDDIN MAKASSAR
→ tahun.

**Ukuran:**

| Unsur | Format |
|---|---|
| Judul | tebal, tepat 18 pt |
| Logo | 3,37 × 3,85 cm, mengambang di tengah margin, di ruang 150 pt di atas "Skripsi" |
| Kalimat peruntukan | tepat 14 pt |
| "Oleh:" | sebelum 24 pt, sesudah 12 pt |
| Nama | tebal |
| NIM | ditulis "NIM 20800118024", tanpa titik dua |
| Fakultas, universitas, tahun | tebal, tepat 18 pt, sebelum 138 pt |

### Rincian B9: abstrak (Lampiran 9)

- **Judul ABSTRAK**: bergaya 1BAB.
- **Identitas** (Nama, NIM, Judul): tebal, gantung 1,78 cm, tab 1,25 cm.
- **Garis pemisah**: garis horizontal selebar teks di bawah identitas.
- **Isi**: empat alinea, yaitu masalah, metode, hasil, lalu implikasi.
- **Spasi**: contohnya memakai tepat 18 pt, padahal **P 36 menetapkan 14–16 pt**.
  P yang menang.

## 3. Kurang: tidak diatur P, T, maupun L

Hal-hal ini harus ditetapkan **per naskah** (biasanya oleh pembimbing) dan
dicatat di berkas konsep naskahnya.

| No | Aspek | Keadaan | Bawaan yang disarankan |
|---|---|---|---|
| K1 | Penomoran keterangan | P tidak mengatur angka Arab atau Romawi | Arab mengikuti bab: "Tabel 2.1", "Gambar 3.4". Romawi ("Tabel II.1") hanya kalau pembimbing meminta |
| K2 | Letak keterangan | Tidak diatur | Tabel: di atas, tengah. Gambar: di bawah, tengah. "Tabel 2.1"/"Gambar 2.1" tebal, judulnya tegak |
| K3 | Baris Sumber | Tidak diatur | "Sumber: …" tengah, tepat 14 pt, sesudah 10 pt; isi dari sitasi yang ada atau "Diolah peneliti, tahun" |
| K4 | Tabel | Tidak diatur | Garis penuh, lebar 14 cm, isi 12 pt tepat 12 pt (boleh 10–11 pt kalau pembimbing setuju) |
| K5 | Gambar dan diagram | Ukuran huruf dan resolusi tidak diatur | Lebar ≤ 14 cm, ≥ 300 ppi, huruf tercetak ≥ 9 pt, satu jenis huruf untuk semua diagram |
| K6 | Rumus | Penomoran persamaan tidak diatur | Tengah; kalau bernomor, (2.1) rata kanan, konsisten |
| K7 | Umur rujukan | **Tidak ada** aturan "≤ 5 tahun" di P | Konvensi jurusan/pembimbing; tulis sebagai preferensi, bukan aturan pedoman |
| K8 | "dkk." atau "et al." | P tidak menyebut keduanya | Ikuti keluaran Mendeley APA 7 berbahasa Indonesia ("dkk."); konsisten |
| K9 | Integrasi keislaman | P: "konten integrasi" di BAB II, boleh juga di latar belakang. Nama subbab dan kitab tafsir **tidak** ditetapkan | Satu subbab di BAB II; terjemah dari quran.kemenag.go.id; tafsir bebas tetapi dirujuk dengan benar |
| K10 | Plagiasi | P hanya menyebut pernyataan keaslian; batas persentase atau Turnitin tidak diatur | Ikuti ketentuan fakultas atau perpustakaan |
| K11 | Daftar singkatan non-Arab | Tidak diatur (Lampiran 1 hanya memuat singkatan Arab) | Kalau perlu, tulis di halaman transliterasi dan singkatan |
| K12 | Kode program, *pseudocode* | Tidak diatur | Sebagai gambar (cuplikan) atau lampiran, huruf *monospace* |
