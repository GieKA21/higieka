---
last_used: 2026-11-30
---
# Format naskah PKTI UIN Alauddin: dua acuan dan cara mengoreksinya

Berkas ini berlaku untuk **naskah mana pun** di lingkungan UIN Alauddin
Makassar. Setiap angka di bawah ini memiliki sumber, dan sumber itu menentukan
apa yang dilakukan kalau naskah yang dikoreksi berbeda.

## Dua acuan, dengan urutan kekuatan

| Kode | Acuan | Kedudukan |
|---|---|---|
| **P** | Pedoman Penulisan Karya Tulis Ilmiah UIN Alauddin Makassar 2023 (`pedoman-pkti-2023.pdf`; nomor halaman di bawah adalah nomor cetak) | **aturan dasar**; selalu menang |
| **T** | templat resmi `template-otomatis-pkti-uinam-2023.docx` beserta lampirannya, diukur dengan Word | penjabaran resmi P; dipakai untuk angka yang P serahkan ke templat |
| **N5** | naskah `Seminar-Hasil-As-Shadiq-Nur-REVISI-5.docx`, diukur dengan Word pada 25 November 2026 | contoh **format** yang sudah lolos pembimbing; dipakai **hanya** untuk hal yang tidak diatur P maupun T |

Aturannya:

1. Kalau P menyebut angka, angka itu yang dipakai, walaupun N5 berbeda.
2. Kalau P menyerahkan ke templat ("sudah ditanam di template"), T yang dipakai.
3. Kalau P dan T tidak mengatur, N5 yang dipakai. Contohnya tabel, keterangan
   gambar dan tabel, baris Sumber, dan ukuran logo sampul.
4. **Isi N5 tidak pernah menjadi acuan.** Yang diambil dari N5 hanya angka
   format: indentasi, spasi, ukuran huruf, garis tabel, dan tata letak sampul.
   Kalimat, judul, susunan subbab, istilah, sitasi, angka hasil, kerangka BAB,
   dan pilihan topiknya tidak boleh disalin atau dijadikan pembanding untuk
   menilai isi naskah lain. Isi naskah dinilai dengan `gaya-bahasa.md`,
   `huruf-miring.md`, dan `naskah-baru.md`, bukan dengan N5.

## Halaman dan huruf

| Unsur | Format | Sumber |
|---|---|---|
| Kertas | A4 21 × 29,7 cm (A4 atau A4s, konsisten), HVS 70 g | P hal. 48 |
| Margin | atas 4, kiri 4, bawah 3, kanan 3 cm (tulisan Arab: kiri dan kanan bertukar) | P hal. 34 |
| Lebar kolom teks | 14 cm (21 − 4 − 3); karena itu gambar dan tabel 14 cm | turunan P |
| Huruf | Cambria 12 pt, satu jenis dan satu ukuran | P hal. 48 |
| Nomor halaman bagian awal | angka Romawi kecil, tengah bawah | P hal. 51 |
| Nomor halaman isi | angka, kanan atas, header 2,7 cm; halaman judul bab: tengah bawah, footer 1,7 cm | P hal. 51 |

## Judul dan penomoran tingkat

Urutan pemerian: BAB I → A. → 1. → a. → 1) → a) → (1) → (a) (P hal. 51–53).
Kurung tutup berfungsi sebagai titik, jadi `1).` salah.

"Nomor" = posisi nomor dari margin kiri, "teks" = posisi teks (dan baris
kedua). Seluruh tingkat rata kanan-kiri, spasi tepat 24 pt.

**Untuk memasang atau memeriksa indentasi kiri, pakai
`indentasi-tingkat.md`.** Berkas itu memuat nilai Word (Left/Hanging) dan XML
(twip) yang siap pakai, alasan indentasi melenceng kalau nomor dipasang langsung
di paragraf, dan aturan bahwa indentasi tidak menumpuk antartingkat.

| Tingkat | Gaya templat | Nomor | Teks | Sebelum / sesudah | Huruf | Sumber |
|---|---|---|---|---|---|---|
| Judul bab | `1BAB` | tengah | — | 0 / 12 pt | KAPITAL tebal | P hal. 35, 49; T |
| Subbab **A.** | `2Subbab` | 0 | 0,63 | 12 / 6 pt | Title Case, **tebal miring** | P hal. 35, 49; T |
| Anak subbab **1.** | `4Anak Subbab 1` | 0,5 | 1,0 | 6 / 0 pt | tebal, tidak miring | P hal. 49; T |
| Cucu subbab **a.** | `5Cucu Subbab a` | 0 | 0,5 | 6 / 0 pt | tebal | T |
| Cicit subbab **1)** | `6Cicit Subbab 1)` | 0,5 | 1,0 | 6 / 0 pt | tebal | T |
| Piut subbab **a)** | `7Piut Subbab a)` | 0 | 0,5 | 6 / 0 pt | tebal | T |
| Anggas subbab **(1)** | `8Anggas Subbab (1)` | 0,5 | 1,25 | 6 / 0 pt | tebal | T |

Catatan pengukuran: definisi gaya `2Subbab` di T adalah 0 / 0,63, tetapi
paragraf contoh di dalam T sendiri memakai indentasi langsung 0 / 0,5. Yang
dipakai adalah definisi gayanya (0 / 0,63), sama dengan N5.

Butir bernomor yang bukan judul, misalnya daftar di dalam uraian, memakai
indentasi tingkatnya tanpa huruf tebal.

## Paragraf, kutipan, ayat, catatan kaki, pustaka

| Unsur | Format | Sumber |
|---|---|---|
| Isi paragraf (`3Paragraf`) | baris pertama 1,25 cm, kiri 0, spasi tepat 24 pt, sebelum dan sesudah 0 | P hal. 34–35; T |
| Kutipan langsung > 3 baris (`9KutLang`) | kiri 1 cm, spasi tepat 12 pt, sebelum 6, sesudah 6, tanpa tanda kutip | P hal. 37; T |
| Kutipan tidak langsung | seperti isi paragraf (tepat 24, margin biasa) | P hal. 38 |
| Ayat Al-Qur'an (`Ayat al-Qur'an`) | paragraf tersendiri walau kurang dari satu baris, tanpa tanda kutip, **Calibri 16 pt**, spasi tunggal, sebelum 6, kanan ke kiri | P hal. 40; T |
| Sumber ayat | ditulis di teks sebelum ayat: `QS Āli ‘Imrān/3: 104.` | P hal. 40 |
| Terjemah ayat, arti hadis | alinea tersendiri, kiri 1 cm, tepat 12 pt, sebelum 6, sesudah 6, diberi nomor catatan kaki; label "Terjemahnya" untuk ayat, "artinya" untuk hadis | P hal. 36, 40–41 |
| Catatan kaki (`9Footnote`) | 10 pt, tepat 12 pt, sebelum 6, baris pertama 1,25 cm | P hal. 36; T |
| Abstrak | spasi tepat **14–16 pt**, satu halaman (paling banyak dua) | P hal. 27, 36 |
| Daftar pustaka (`9DaPus`) | rata kanan-kiri, **gantung 1,25 cm**, **tepat 12 pt**, **sebelum 6 pt**, diakhiri titik | P hal. 36, 47; T |
| Rumus | tengah, sebelum dan sesudah 6, spasi minimal 24 pt | N5 |
| Daftar terima kasih (kata pengantar) | nomor 0, teks 0,5 cm | N5 |
| Identitas abstrak (Nama, NIM, Judul) | gantung sesuai lebar label; N5 memakai 2,5 cm, contoh Lampiran 8 memakai 1,78 cm | N5 / T |

Contoh abstrak resmi (Lampiran 8) memakai spasi tepat 18 pt, yang melampaui
P (14–16 pt). P yang menang.

## Gambar dan tabel

P **tidak mengatur** bentuk tabel, keterangan, atau baris Sumber. Seluruh baris
ini bersumber N5. Kalau pembimbing naskah yang dikoreksi memberi arahan lain,
arahan pembimbing yang dipakai, dan perbedaannya dicatat.

| Unsur | Format | Sumber |
|---|---|---|
| Lebar gambar | 14 cm, resolusi ≥ 300 ppi | turunan P; `gambar-cetak.md` |
| Paragraf gambar | tengah, sebelum 10, sesudah 4, spasi tunggal | N5 |
| Keterangan gambar | di **bawah** gambar, tengah, sesudah 4, tepat 14 pt; "Gambar x.y" tebal | N5 |
| Keterangan tabel | di **atas** tabel, tengah, sebelum 10, sesudah 4, tepat 24 pt | N5 |
| Baris Sumber | tengah, tepat 14 pt, sesudah 10 (di bawah tabel tambah sebelum 4) | N5 |
| Tabel | garis penuh (empat sisi dan garis dalam), lebar 14 cm (7938 dxa), rata tengah halaman | N5 |
| Isi sel | 12 pt, tepat 12 pt, kiri 0, tanpa baris pertama, rata kiri termasuk kepala | N5 |
| Daftar tabel/ilustrasi | dibuat kalau ada lima tabel atau ilustrasi | P hal. 26 |

## Sampul dan halaman judul

| Unsur | Format | Sumber |
|---|---|---|
| Urutan isi | judul → logo → kalimat peruntukan → "Oleh:" → nama → NIM → fakultas → universitas → tahun | P hal. 23, 49–50 |
| Judul | KAPITAL seluruhnya, tebal, tanpa singkatan, tengah | P hal. 49 |
| Judul lebih dari satu baris | **piramida terbalik**: setiap baris lebih pendek daripada baris di atasnya. Penggal dengan Shift+Enter, jangan menunggu Word memenggal sendiri | P hal. 49; T Lampiran 2 |
| Baris lain | "demikian juga susunan kalimat lainnya": kalimat peruntukan juga piramida terbalik | P hal. 49 |
| Logo UIN Alauddin | **3,37 × 3,85 cm** (contoh resmi Lampiran 2), tengah terhadap margin, di bawah judul dan di atas "Skripsi". Naskah N5 memakai 4,48 × 5,30 cm; itu konvensi naskah tersebut saja | L 2 (P tidak menyebut ukuran) |
| Nama penulis | KAPITAL, tebal; NIM di bawahnya | P hal. 49 |
| Fakultas, universitas, tahun | KAPITAL, tebal. Tahun: P hal. 23 menyebut tahun persetujuan pembimbing, P hal. 50 tahun yudisium; tanyakan pembimbing | P hal. 23, 50 |
| Warna sampul Fakultas Sains dan Teknologi | biru tua (fakultas lain: lihat P hal. 50) | P hal. 50 |

Pemeriksaan piramida dilakukan pada PDF, bukan pada XML, sebab pemenggalan
baris baru diketahui setelah halaman disusun. N5 sendiri **belum** piramida
sempurna: baris kedua judulnya 13,13 cm, lebih panjang daripada baris pertama
(12,15 cm). Jadi yang diambil dari N5 hanya ukuran dan letak logonya.

## Perbedaan N5 dari P yang sudah diketahui

N5 tidak dipakai untuk ketiga hal ini. Naskah yang formatnya pernah disalin
dari N5 perlu diperiksa ulang pada bagian yang sama.

| Unsur | N5 | P (yang dipakai) |
|---|---|---|
| Daftar pustaka | gantung 1,0, spasi tunggal, sesudah 12 | gantung 1,25, tepat 12, sebelum 6 (hal. 36, 47) |
| Huruf ayat | Arial 16 | Calibri 16 (hal. 40). Kalau harakat tidak tampil benar di komputer penulis, Arial 16 boleh dipakai dengan catatan |
| Piramida judul sampul | baris 2 lebih panjang dari baris 1 | piramida terbalik (hal. 49) |

## Alur mengoreksi format naskah berikutnya

```
salin naskah ke folder kerja  ->  ukur dengan Word  ->  cek_format.py (laporan)
  ->  putuskan  ->  rapikan_format.py (+ tabel_lanjutan, gambar_rapat)  ->  ukur ulang
  ->  cek_format.py lagi (harus nol temuan format)  ->  bukti teks identik  ->  CATATAN-REVISI-N.md
```

1. **Ukur.** `alat-format/ukur-word.ps1 -Docx naskah.docx -Out naskah.tsv`, lalu
   ekspor PDF dengan Word (`ExportAsFixedFormat(path, 17)`) untuk sampul dan
   margin.
2. **Laporkan dahulu.** `python -I alat-format/cek_format.py naskah.tsv
   --docx naskah.docx --pdf naskah.pdf`. Laporan itu memuat setiap paragraf
   yang menyimpang, nilainya, nilai acuan, dan sumber acuannya (P, T, atau N5).
   Serahkan laporannya sebelum mengubah apa pun kalau penulis belum meminta
   perbaikan.
3. **Perbaiki format saja.** Gunakan skrip di `alat-format/`. Tulis ke berkas
   baru `-REVISI-N+1`.
4. **Ukur ulang dan cek ulang.** Temuan format harus nol, kecuali yang sengaja
   dibiarkan dan dicatat alasannya, misalnya tabel yang tetap 10 pt karena
   lebar minimumnya melebihi 14 cm.
5. **Buktikan bahwa isi tidak tersentuh** (tabel di bawah).
6. **Catat** di `CATATAN-REVISI-N.md`: acuan yang diterapkan beserta sumbernya,
   jumlah per jenis, yang dibiarkan, dan yang perlu keputusan penulis.

Yang menyangkut **isi** (huruf miring, ragam bahasa, kepala kolom yang terlalu
panjang, piramida judul yang menuntut penggalan berbeda) dilaporkan, tidak
diubah diam-diam. Penggalan judul sampul mengubah susunan baris, bukan kata,
jadi boleh dikerjakan setelah penulis setuju.

## Urutan klasifikasi paragraf

Urutannya menentukan hasil, sebab satu paragraf dapat memenuhi dua ciri:

1. Lewati daftar isi, daftar gambar, dan daftar tabel (gaya `TOC*` dan
   `Table of Figures`). Daftar itu diperbarui lewat field Word.
2. Lacak bagian: depan → abstrak → isi → pustaka → lampiran.
3. **Ayat** lebih dahulu, di seluruh bagian (basmalah di kata pengantar juga).
4. Kutipan langsung dan terjemah (`9KutLang`).
5. Paragraf berindentasi gantung lebih dari 1200 twip adalah **keterangan
   rumus**. Periksa ini sebelum rumus.
6. Rumus (`m:oMath`).
7. Paragraf gambar, keterangan `Gambar x.y`, keterangan `Tabel x.y`, baris
   `Sumber:` (Sumber tabel kalau unsur sebelumnya `w:tbl`).
8. Tingkat judul menurut teks atau `numFmt` penomoran otomatisnya: `A.`, `1.`,
   `a.`, `1)`, `a)`, `(1)`.
9. Baris `Keterangan:` dan `Terjemahnya:`, baris BAB di sistematika
   penulisan, paragraf yang sengaja rata tengah.
10. Sisanya isi paragraf.

## Mengukur, bukan menebak

XML hanya memuat selisih terhadap gaya, dan gaya mewarisi gaya lain. Karena
itu format efektif diukur dengan Word:

- Buka **salinan**, read-only: `Documents.Open(path, $false, $true, $false)`.
- Panggil `Quit()` **hanya** kalau sebelumnya tidak ada dokumen terbuka.
- `Information(12)` benar untuk paragraf di dalam tabel.
- `Range.Font.Size` melaporkan ukuran huruf Latin. Ukuran huruf Arab (`szCs`)
  dibaca dari XML.

## Membuktikan bahwa yang berubah hanya formatnya

| Bukti | Cara |
|---|---|
| Teks identik | gabungkan seluruh `w:t` dan `m:t` naskah lama dan baru, lalu bandingkan |
| Field sitasi utuh | cacah `<w:sdt>`, `</w:sdtContent>`, dan `</w:sdt>` |
| Tabel dan gambar | cacah `w:tbl` dan `w:drawing`; tabel yang sengaja dipisah dihitung +1 |
| Tidak melewati margin | PDF ekspor Word; dengan pymupdf periksa setiap blok terhadap margin |
| Tidak ada halaman kosong | dari PDF yang sama, cari halaman yang isinya kurang dari sepertiga |
| Pemeriksa skill | `periksa.py --profil`; temuan isi sama, temuan format berkurang |

Sesudah itu **lihat** halaman yang memuat tabel dan gambar. Kepala tabel yang
terpotong dan baris Sumber yang naik ke atas tabel tidak terdeteksi oleh angka
mana pun.

## Aturan tabel yang sudah teruji

1. Garis penuh: gaya `TableGrid`, `tblBorders` eksplisit single sz 4 pada
   keenam sisi, buang `tcBorders` bernilai `nil`. Tebalkan kepala tabel hanya
   kalau gaya aslinya menebalkan.
2. Lebar 14 cm: skalakan `gridCol`, ubah `tcW` auto menjadi `dxa`, pasang
   `tblLayout fixed`.
3. `ind` 0 eksplisit pada paragraf sel.
4. Buang `tblpPr` (tabel mengambang).
5. Tabel lebih dari 15 baris boleh bersambung dengan kepala berulang.
6. 12 pt kalau kata terpanjang setiap sel muat (diukur dengan fonta Cambria
   terpasang ditambah 0,38 cm margin sel), dengan penataan ulang lebar kolom
   kalau perlu. Selain itu tetap 10 pt dan dicatat.
7. Baris "Usulan penelitian ini" pada tabel penelitian terdahulu menjadi tabel
   tersendiri tepat di bawahnya. Ini kebiasaan N5, bukan aturan P; terapkan
   hanya kalau naskahnya memang memiliki baris itu.
