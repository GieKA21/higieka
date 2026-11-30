---
last_used: 2026-11-30
---
# Indentasi kiri per tingkat: angka pasti dan cara memasangnya

Berkas ini **satu-satunya acuan indentasi kiri**. Kalau berkas lain tampak
berbeda, berkas ini yang benar. Semua angka diukur dari templat resmi
`template-otomatis-pkti-uinam-2023-kosong.docx` (styles.xml) dan dicocokkan
dengan hasil ukur Word.

## 1. Tabel pasang

Semua posisi diukur **dari margin kiri** (margin kiri halaman 4 cm), bukan dari
judul di atasnya.

| Tingkat | Gaya templat | Nomor di | Teks dan baris ke-2 di | Word: Left | Word: Special | XML `w:ind` |
|---|---|---|---|---|---|---|
| Judul bab | `1BAB` | tengah | tengah | 0 cm | (none) | `left="0" firstLine="0"` |
| **A.** | `2Subbab` | 0 cm | 0,63 cm | 0,63 cm | Hanging 0,63 cm | `left="360" hanging="360"` |
| **1.** | `4Anak Subbab 1` | 0,5 cm | 1,0 cm | 1,0 cm | Hanging 0,5 cm | `left="568" hanging="284"` |
| **a.** | `5Cucu Subbab a` | 0 cm | 0,5 cm | 0,5 cm | Hanging 0,5 cm | `left="284" hanging="284"` |
| **1)** | `6Cicit Subbab 1)` | 0,5 cm | 1,0 cm | 1,0 cm | Hanging 0,5 cm | `left="568" hanging="284"` |
| **a)** | `7Piut Subbab a)` | 0 cm | 0,5 cm | 0,5 cm | Hanging 0,5 cm | `left="284" hanging="284"` |
| **(1)** dan **(a)** | `8Anggas Subbab (1)` | 0,5 cm | 1,25 cm | 1,25 cm | Hanging 0,75 cm | `left="709" hanging="425"` |
| Isi paragraf | `3Paragraf` | — | baris pertama 1,25 cm, sisanya 0 | 0 cm | First line 1,25 cm | `left="0" firstLine="709"` |
| Kutipan langsung | `9KutLang` | — | 1,0 cm | 1,0 cm | (none) | `left="567" firstLine="0"` |
| Daftar pustaka | `9DaPus` | — | baris pertama 0, sisanya 1,25 cm | 1,25 cm | Hanging 1,25 cm | `left="709" hanging="709"` |

Cara membaca kolom:

- **Word: Left** adalah posisi teks dan baris kedua. Itu bukan posisi nomor.
- **Posisi nomor** = Left − Hanging.
- Satuan XML adalah twip: 1 cm = 567 twip.
- Tidak ada `w:right`. Kalau perlu ditulis, isinya `right="0"`.

## 2. Tiga aturan yang paling sering dilanggar

1. **Indentasi tidak menumpuk.** Tingkat bawah tidak masuk lebih dalam dari
   tingkat atasnya. Angkanya berselang-seling:
   - A. di 0/0,63;
   - 1. di 0,5/1,0;
   - a. kembali ke 0/0,5;
   - 1) di 0,5/1,0;
   - a) di 0/0,5;
   - (1) di 0,5/1,25.

   Butir **a.** di bawah **1.** tetap bernomor di 0 cm, **bukan** 1,0 + 0,5.
2. **Isi paragraf tidak ikut menjorok.** Paragraf uraian di bawah judul mana
   pun (A., 1., a., dan seterusnya) tetap memakai `3Paragraf`: kiri 0, baris
   pertama 1,25 cm. Jangan menyamakan kiri paragraf dengan posisi teks
   judulnya.
3. **Butir daftar di dalam uraian** (bukan judul) memakai angka tingkatnya
   tetapi **tanpa huruf tebal**, misalnya daftar a., b., c. dengan nomor di 0
   dan teks di 0,5.

## 3. Mengapa sering melenceng: indentasi penomoran otomatis berbeda dengan gaya

Gaya bernomor di templat menyimpan **dua** indentasi, dan keduanya tidak sama:

| Gaya | `w:ind` di gaya (benar) | `w:ind` di level penomoran (numbering.xml) |
|---|---|---|
| `2Subbab` | (tidak ada) | 360 / 360, dan inilah yang berlaku |
| `4Anak Subbab 1` | 568 / 284 | 644 / 360 (teks 1,14, nomor 0,5) |
| `5Cucu Subbab a` | 284 / 284 | 720 / 360 (teks 1,27, nomor 0,63) |
| `6Cicit Subbab 1)` | 568 / 284 | 1004 / 360 (teks 1,77, nomor 1,14) |
| `7Piut Subbab a)` | 284 / 284 | 360 / 360 (teks 0,63, nomor 0) |
| `8Anggas Subbab (1)` | 709 / 425 | 644 / 360 (teks 1,14, nomor 0,5) |

Urutan Word dalam menentukan indentasi:

- **Nomor dari gaya** (`numPr` ada di gaya, tidak di paragraf): indentasi
  gaya yang berlaku. Hasilnya benar.
- **Nomor dipasang langsung di paragraf** (`<w:numPr>` di `w:pPr`):
  indentasi level penomoran **mengalahkan** gaya. Hasilnya melenceng, misalnya
  butir a. menjadi teks 1,27 cm.
- **`w:ind` langsung di paragraf** mengalahkan keduanya.

Uji Word COM pada templat (30 November 2026):

| Paragraf | Left | Baris pertama |
|---|---|---|
| `5Cucu Subbab a`, nomor dari gaya | 0,50 cm | −0,50 cm |
| Gaya yang sama ditambah `numPr` langsung | **1,27 cm** | **−0,63 cm** |
| Gaya yang sama ditambah `numPr` dan `w:ind 284/284` langsung | 0,50 cm | −0,50 cm |
| `4Anak Subbab 1` ditambah `numPr` langsung | **1,14 cm** | **−0,63 cm**, seharusnya 1,00 / −0,50 |

**Karena itu, setiap paragraf bernomor yang dibuat atau diubah harus diberi
`<w:ind>` langsung** dengan angka pada tabel §1, walaupun gayanya sudah benar.
Jangan menyalin `w:ind` dari numbering.xml, dan jangan memindah-mindah gaya
tanpa memasang `w:ind`.

## 4. Nomor diketik manual atau otomatis

- **Otomatis** (`w:numPr`): pasang `w:ind` sesuai tabel. Level di templat
  memakai `suff="tab"` tanpa tab stop, sehingga teks sesudah nomor jatuh tepat
  di posisi Left. Jangan menambah tab stop.
- **Diketik manual** ("1." + karakter tab + teks): pasang `w:ind` yang sama.
  Tab sesudah nomor berhenti di posisi Left. Jangan memakai spasi berulang
  untuk meratakan.
- Jangan mencampur keduanya dalam satu daftar.

## 5. Memeriksa hasil

1. **Dengan Word**, yang paling dapat dipercaya: `alat-format/ukur-word.ps1`
   lalu `cek_format.py`. Pemeriksaan ini membaca indentasi efektif sesudah
   gaya, penomoran, dan format langsung digabung.
2. **Tanpa Word** (misalnya di Claude chat): untuk setiap paragraf bernomor,
   pastikan ada `w:ind` langsung di `w:pPr` dengan nilai tabel §1. Kalau
   `w:ind` langsung tidak ada dan nomornya berasal dari `numPr` di paragraf,
   paragraf itu **pasti** salah, walaupun gayanya benar.
3. **Lihat PDF-nya.** Nomor sejenis harus segaris vertikal di seluruh naskah,
   dan baris kedua butir harus sejajar dengan awal teksnya, bukan dengan
   nomornya.
