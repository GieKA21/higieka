---
last_used: 2026-11-30
name: naskah-kti
description: "Menyusun, memeriksa, dan merevisi naskah skripsi/tesis .docx mana pun yang mengikuti Pedoman Karya Tulis Ilmiah (KTI) Indonesia - ragam bahasa akademik, huruf miring istilah asing, keterangan dan penomoran gambar/tabel, ukuran cetak dan resolusi gambar, penyeragaman format paragraf dan tabel (indentasi tiap tingkat, spasi, tabel bergaris penuh) tanpa mengubah teks, pemeriksaan isi menurut Pedoman KTI UIN Alauddin 2023 (sistematika per jenis penelitian, sitasi Mendeley, daftar pustaka, transliterasi), kerangka BAB I-III untuk judul baru, serta bedah OOXML yang tidak merusak field sitasi Mendeley/Zotero. Aturan khusus kampus dipisah ke berkas profil, jadi satu paket dipakai untuk judul apa pun. Use for Indonesian thesis manuscript drafting and editing, docx audit, academic register check, figure print-size and DPI verification. Pemicu: naskah, skripsi, KTI, revisi dosen pembimbing, docx, gambar/flowchart naskah, judul baru."
---

# Naskah KTI

Satu naskah skripsi gagal di meja dosen pembimbing karena hal-hal yang dapat
diukur: kata yang salah ragam, istilah asing yang miring di satu tempat dan
tegak di tempat lain, gambar yang resolusinya turun tanpa pemberitahuan,
keterangan yang terpisah dari gambarnya. Skill ini mengubah semua itu menjadi
pemeriksaan yang berjalan sendiri, dan menyediakan cara menyunting .docx yang
tidak merusak berkasnya.

**Berlaku untuk judul apa pun.** Yang berbeda antarkampus hanyalah angka dan
nama gaya paragraf, dan semuanya terkumpul di satu berkas profil JSON — bukan
di dalam skrip. Perangkap OOXML dan ragam bahasa akademik sama saja.

**Jawab selalu dalam bahasa Indonesia.** Naskahnya berbahasa Indonesia dan
penggunanya menulis dalam bahasa Indonesia.

## Empat jalur

- **"Periksa draf ini"**, termasuk draf orang lain → **Memeriksa draf**. Satu
  perintah, draf aslinya tidak disentuh, hasilnya satu `LAPORAN.md`.
- **Judul baru, belum ada naskahnya** → lompat ke **Menyusun naskah baru**.
  Keluarannya `.docx` siap cetak, bukan kerangka: memakai gaya, margin, header,
  footer, dan penomoran halaman milik templat kampus.
- **Sudah ada naskahnya, mau direvisi** → **Menyunting naskah yang ada**.
- **"Rapikan formatnya saja"**, termasuk untuk naskah orang lain → **Merapikan
  format**. Teksnya tidak boleh berubah satu karakter pun.

## Memeriksa draf

```powershell
powershell -ExecutionPolicy Bypass -File periksa-draf.ps1 -Draf "D:\...\Draf.docx"
# bila jenis, tahap, atau fakultasnya diketahui, sebutkan supaya tidak ditebak:
powershell -ExecutionPolicy Bypass -File periksa-draf.ps1 -Draf "D:\...\Draf.docx" -Jenis kualitatif -Tahap proposal -Fakultas agama
```

Perintah itu menyalin draf ke folder hasil, lalu menjalankan tiga pemeriksaan
pada salinannya: `scripts/periksa_pedoman.py` (isi menurut pedoman),
`scripts/periksa.py` (gambar, huruf miring, ragam bahasa, keterangan), dan,
bila ada Microsoft Word, `alat-format/ukur-word.ps1` + `cek_format.py` (angka
format). Hasilnya `LAPORAN.md` beserta rincian per pemeriksaan. Panduan
lengkapnya, termasuk membaca laporannya, ada di `PERIKSA-DRAF.md`.

Untuk **membetulkan** draf sesudah diperiksa (melengkapi pernyataan keaslian,
persetujuan, kata pengantar, daftar isi, daftar tabel dan gambar, pedoman
transliterasi, abstrak; nomor halaman; judul bab; konvensi `swt.`/`QS`), pakai
`perbaiki-draf.ps1 -Draf "..." -Periksa`. Hasilnya berkas baru `-REVISI-N`.
Rinciannya di `PERBAIKI-DRAF.md`.

Tanpa Windows atau Word (misalnya di Claude chat), jalankan pemeriksaan
pustaka-baku saja:

```bash
python scripts/periksa_pedoman.py draf.docx --jenis rnd --tahap hasil
python scripts/periksa.py draf.docx --profil profil-pkti-uinam.json --abai kosong.txt
```

`--abai kosong.txt`: `pengecualian-miring.txt` berisi keputusan huruf miring
satu naskah tertentu dan tidak boleh dipakai untuk naskah orang lain.

Jenis penelitian, tahap, dan fakultas **ditebak** kalau tidak disebut, dan
tebakannya tertulis di kepala laporan. Kalau jenisnya ditebak, subbab yang
tidak ada hanya menjadi CATAT. Tanyakan jenisnya kepada penulis bila ragu.
Laporkan temuan BERAT lebih dahulu, beserta nomor halaman pedomannya, dan
jangan mengubah draf orang lain tanpa diminta.

## Sitasi: tidak ada yang boleh dikarang

Naskah tidak pernah memuat sitasi sebagai teks bebas, melainkan sebagai
**kunci** yang harus terdaftar:

```
... ketepatan 96 persen pada subjek hidup [@surantha2024].
```

`susun.py` **membatalkan penyusunan** kalau ada kunci yang tidak ada di
`pustaka.json`. Sitasi tanpa sumber karena itu mustahil masuk — bukan karena
diperiksa belakangan, melainkan karena tidak ada jalan untuk menuliskannya.

`pustaka.json` diisi dari pencarian yang benar-benar dijalankan: **Consensus**
untuk menemukan (dengan `year_min`), **Crossref** untuk melengkapi penulis,
volume, halaman, dan DOI. Consensus hanya memberi "Nama et al.", dan daftar
pustaka APA tidak boleh memuat *et al.* — `pustaka.py` menolak entri yang
penulisnya masih terpotong. Alur lengkapnya di
`references/sitasi-consensus.md`.

Bentuk Indonesia dipakai otomatis: `(Surantha & Sugijakko, 2024)`,
`(Kamil dkk., 2023)` — **`dkk.`, bukan `et al.`**

## Menyusun naskah baru

Naskah ditulis sebagai satu berkas Markdown, lalu disusun menjadi `.docx`.
Dialek Markdown-nya ada di docstring `scripts/susun.py`; contoh lengkap yang
benar-benar jalan ada di `contoh/draf-contoh.md`.

```bash
cd scripts
T=../../naskah/template-pkti-uinam-2023-kosong.zip
P=../profil-pkti-uinam.json

# 1. Periksa pustakanya lebih dahulu. Naskah tidak dibangun di atas
#    rujukan yang belum lengkap - susun.py menolak kalau ada keluhan.
python pustaka.py pustaka.json --periksa
python pustaka.py pustaka.json --silang ../draf.md

# 2. Susun. Nomor Gambar dan Tabel diberi sendiri menurut babnya.
python susun.py ../draf.md ../../naskah/Draf-01.docx \
       --templat $T --pustaka pustaka.json --profil $P

# 3. Periksa hasilnya, lalu buka sekali dengan Word.
python periksa.py ../../naskah/Draf-01.docx --profil $P
```

Lebar gambar **dihitung dari margin templat**, tidak ditebak. Pada templat PKTI
UIN Alauddin hasilnya tepat 14,00 cm — dari situlah angka itu berasal.

Setiap penyusunan menulis **laporan pengerjaan** `<keluaran>-LAPORAN.md`:
jumlah bab, judul, paragraf, gambar, tabel, seluruh sitasi yang dipakai beserta
sebaran tahunnya, daftar peringatan, dan daftar hal yang tetap harus dinilai
manusia.

Baca `references/naskah-baru.md` untuk kerangka BAB I–III, cara menurunkan
celah penelitian dari tabel penelitian terdahulu, dan satu batas yang
menentukan: struktur dan format boleh ditemplatkan, tetapi **isi klaim dan
angka pengujian harus dari data mahasiswanya sendiri** — ditinggalkan sebagai
penanda `[ISI SENDIRI: …]`, bukan dikarang.

## Menyunting naskah yang ada

## Lima aturan yang tidak boleh dilanggar

1. **Jangan pernah menulisi naskah di tempat.** Word mengunci berkas yang
   sedang terbuka, dan satu skrip yang salah menghapus pekerjaan berjam-jam.
   Setiap suntingan menghasilkan berkas baru `-REVISI-N+1`; yang lama dipindah
   ke `arsip-versi\`. **N terbesar selalu yang hidup.**
2. **Satu penggantian teks tidak boleh melintasi batas run.** Paragraf yang
   memuat field sitasi `<w:sdt>` akan kehilangan `</w:sdtContent></w:sdt>`
   kalau rentang XML-nya diganti dari run pertama sampai run terakhir, dan Word
   menolak membuka berkasnya. Pakai `ganti_dalam_run()`. Rinciannya di
   `references/bedah-ooxml.md`.
3. **Periksa sesudah menyunting, jangan menganggap berhasil.** Pemeriksaan
   yang pernah gagal menangkap masalah nyata: rasio aspek gambar lama
   kebetulan sama dengan gambar baru, sehingga pemeriksaan ukuran lolos
   padahal gambarnya tidak pernah tertukar. Yang membuktikan ada tidaknya
   perubahan adalah jumlah piksel dan isi berkasnya, bukan ukuran cetaknya.
4. **Jangan mengarang.** Sitasi, nama jurnal, tahun terbit, nomor halaman, isi
   tafsir, dan angka hasil pengujian tidak boleh ditebak. Kalau tidak dapat
   dipastikan dari berkas yang ada, katakan tidak dapat dipastikan.
5. **Keputusan yang sudah diambil jangan ditanyakan ulang.** Catat di
   `pengecualian-miring.txt` dan di `references/konteks-proyek.md`. Tiga kali
   pernah terjadi satu hal yang sama "diperbaiki" bolak-balik karena tidak
   tercatat.

## Alur kerja

```
periksa  ->  susun rencana  ->  uji rencana  ->  sunting  ->  periksa ulang  ->  buka di Word
```

```bash
cd scripts
P=../profil-pkti-uinam.json          # profil pedoman kampusnya

# 1. Potret keadaan sekarang. Tidak mengubah apa pun.
python periksa.py ../../naskah/Skripsi-REVISI-34.docx --profil $P

# 2. Tulis rencana.json (bentuknya ada di docstring sunting.py).

# 3. Uji dulu. Satu sasaran tidak ketemu = jangan diteruskan.
python sunting.py ../../naskah/Skripsi-REVISI-34.docx \
       ../../naskah/Skripsi-REVISI-35.docx rencana.json --profil $P --uji

# 4. Terapkan.
python sunting.py ../../naskah/Skripsi-REVISI-34.docx \
       ../../naskah/Skripsi-REVISI-35.docx rencana.json --profil $P

# 5. Periksa hasilnya, lalu buka sekali dengan Word.
python periksa.py ../../naskah/Skripsi-REVISI-35.docx --profil $P
```

Tanpa `--profil`, dipakai nilai bawaan yang berlaku umum untuk skripsi
Indonesia — tetap jalan, hanya tidak tahu nama gaya paragraf templatnya.
Argumen `--lebar`, `--ppi`, dan `--kata` selalu menang atas profil.

Satu suntingan satu rencana, satu rencana satu berkas baru, dan rencananya
disimpan. Dengan begitu pertanyaan "apa saja yang berubah di REVISI-31?"
terjawab oleh berkas, bukan oleh ingatan.

## Merapikan format

Untuk naskah UIN Alauddin, format dikoreksi terhadap **dua acuan** dengan
urutan kekuatan yang tetap:

1. **Pedoman KTI UIN Alauddin 2023 beserta templat resminya** adalah aturan
   dasar. Kalau pedoman menyebut angka, angka itu yang dipakai.
2. **Format naskah `Seminar-Hasil-As-Shadiq-Nur-REVISI-5`** (disebut N5) dipakai
   hanya untuk hal yang tidak diatur pedoman: tabel, keterangan gambar dan
   tabel, baris Sumber, dan ukuran logo sampul.
3. **Isi N5 tidak pernah menjadi acuan.** Kalimat, susunan subbab, istilah,
   sitasi, dan angkanya tidak disalin dan tidak dipakai untuk menilai isi naskah
   lain.

N5 sendiri menyimpang dari pedoman pada tiga hal: daftar pustaka, fonta ayat,
dan piramida judul sampul. Pada ketiganya pedoman yang dipakai. Tabel lengkap
beserta sumber setiap angka ada di `references/format-paragraf.md`.

```
ukur dengan Word  ->  cek_format.py (laporan + sumber aturan)  ->  rapikan_format.py
  ->  ukur ulang  ->  cek_format.py (nol temuan, kecuali yang dicatat)
  ->  buktikan teksnya identik  ->  lihat PDF-nya  ->  CATATAN-REVISI-N.md
```

1. **Ukur, jangan menebak.** `alat-format/ukur-word.ps1` membaca format efektif
   setiap paragraf dari Word sendiri. Membaca XML saja tidak cukup, karena
   formatnya diwarisi dari gaya.
2. **Laporkan dahulu.** `alat-format/cek_format.py` menandai setiap paragraf
   yang menyimpang beserta acuan dan sumbernya (P, T, atau N5), sekaligus
   memeriksa margin, logo, dan piramida judul sampul.
3. **Ubah hanya `w:pPr`, ukuran dan fonta run, serta `w:tblPr`/`w:tcPr`.** Jangan
   menulis ulang run, supaya field sitasi tetap utuh.
4. **Buktikan.** Teks lama dan baru dibandingkan karakter demi karakter, lalu
   field `<w:sdt>`, tabel, dan gambar dicacah. PDF ekspor Word diperiksa untuk
   melihat apakah ada isi yang melewati margin atau halaman yang nyaris kosong.
5. **Laporkan, jangan ubah, yang menyangkut isi**: huruf miring yang tidak
   konsisten, kata yang ditolak ragam akademik, dan kepala kolom yang terlalu
   panjang. Penggalan judul sampul agar menjadi piramida terbalik dikerjakan
   setelah penulis setuju. Daftar isi, daftar gambar, dan daftar tabel
   diperbarui penulis lewat field Word.
6. **Tentukan fakultasnya.** Fakultas agama memakai catatan kaki (MHRA), dan
   fakultas umum memakai catatan dalam kurung (APA 7). Lihat
   `references/konvensi-pkti.md`.
7. **Indentasi kiri hanya dari `references/indentasi-tingkat.md`.** Ringkasan
   aturannya:
   - Setiap paragraf bernomor diberi `w:ind` langsung:
     - A. `360/360`;
     - 1. dan 1) `568/284`;
     - a. dan a) `284/284`;
     - (1) `709/425`.
   - Isi paragraf `left 0, firstLine 709`.
   - Indentasi tidak menumpuk antartingkat.
   - Nomor yang dipasang langsung di paragraf tanpa `w:ind` mengambil indentasi
     numbering.xml, sehingga melenceng.
8. **Temuan teardown 2023 berlaku untuk semua naskah** (`references/temuan-teardown-2023.md`):
   - judul bab "BAB I" + `<w:br/>` + judul dalam satu paragraf;
   - pemerian wajib berpasangan;
   - `2Subbab` dan `9KutLang` diberi *after* 6 pt;
   - section Romawi dan section per bab dibuat sendiri;
   - daftar isi, sampul, dan abstrak memakai angka Lampiran 22, 2, dan 9.
9. **Fakta dan konvensi per naskah** ada di `konsep-skripsi.md` di folder naskahnya
   (`D:\AsShadiqNur\03-Skripsi-Teman\Skripsi-<Nama>\`, templatnya
   `_TEMPLAT-SKRIPSI-BARU`). Jangan mencampur fakta antarnaskah.
10. **Flowchart dan diagram baru dibuat dengan skill `diagram-design`**, diekspor
    ke PNG, dan dicek ukuran cetaknya menurut `references/gambar-cetak.md`:
    - huruf tercetak ≥ 9 pt;
    - lebar ≤ 14 cm;
    - ≥ 300 ppi;
    - satu jenis huruf untuk semua diagram.

Skripnya ada di `alat-format/` (baca `alat-format/BACA-DULU.md`). Folder itu
memerlukan `lxml`, `Pillow`, dan Microsoft Word, jadi hanya jalan di Claude
Code pada Windows. Delapan perangkap yang ditemukan saat mengerjakannya dicatat
sebagai perangkap 11–18 di `references/bedah-ooxml.md`.

## Yang diperiksa dan yang tidak

`periksa.py` melaporkan lima hal: **gambar** (lebar cetak, sinkronisasi
`<a:ext>` dengan `<wp:extent>`, resolusi ppi), **huruf miring** (istilah yang
miring di satu tempat dan tegak di tempat lain), **bahasa** (daftar kata yang
ditolak ragam akademik), **struktur** (keterangan yang terpisah dari gambarnya,
penomoran judul ganda, kalimat lebih dari 40 kata, paragraf satu kalimat), dan
**sitasi** (paragraf mana yang memuat field `<w:sdt>` sehingga berbahaya
disunting sembarangan).

Empat hal **tidak** dapat diperiksa skrip dan harus dibaca manusia:

- **Teks yang digambar di dalam gambar.** Sudah menjadi piksel. Penomoran
  gambar yang berubah TIDAK sampai ke sana, dan pemindaian XML maupun PDF
  membaca nol karakter dari dalamnya. Ini pernah membuat satu pembetulan
  penomoran dilaporkan "0 sisa" padahal lima gambar masih memuat nomor lama.
- **Istilah asing yang belum pernah dimiringkan satu kali pun.** Detektornya
  bekerja dengan membandingkan; kalau tidak ada pembanding, tidak ada temuan.
  Bacalah naskahnya.
- Benar tidaknya isi sitasi, nomor halaman, dan isi tafsir.
- Apakah klaim pada naskah memang didukung datanya.

## Peta rujukan

Baca yang diperlukan saja, jangan semuanya.

Berlaku untuk judul apa pun:

| Berkas | Isinya |
|---|---|
| `references/bedah-ooxml.md` | cara menyunting .docx tanpa merusaknya; delapan belas perangkap yang semuanya pernah kena |
| `references/format-pkti-uinam-2023.md` | **pegangan ringkas untuk judul apa pun**: halaman, judul bab dua baris, pemerian berpasangan, susunan BAB per jenis, sampul, abstrak, daftar isi, sitasi, konvensi per naskah |
| `references/temuan-teardown-2023.md` | teardown P/T/L 30 Nov 2026: yang sudah dipakai, temuan baru (B1–B15), dan hal yang tidak diatur pedoman (K1–K12) |
| `templat/konsep-skripsi-kosong.md` | berkas fakta dan konvensi per naskah; disalin ke `03-Skripsi-Teman\Skripsi-<Nama>\konsep-skripsi.md` |
| `references/indentasi-tingkat.md` | **indentasi kiri per tingkat**: nilai Word dan twip, aturan tidak menumpuk, perangkap numbering.xml, cara memeriksa |
| `references/format-paragraf.md` | dua acuan format (pedoman 2023 dan N5) dengan sumber setiap angka, sampul, perbedaan N5 dari pedoman, alur koreksi, dan bukti bahwa teks tidak berubah |
| `alat-format/` | `ukur-word.ps1`, `cek_format.py`, `rapikan_format.py`, `tabel_lanjutan.py`, `gambar_rapat.py` (perlu lxml, Pillow, pymupdf, dan Word) |
| `references/gaya-bahasa.md` | ragam akademik Indonesia: daftar kata, alasannya, cara melaporkan temuan |
| `references/huruf-miring.md` | kapan istilah asing dimiringkan, kapan tidak, dan cara mencatat keputusan |
| `references/gambar-cetak.md` | rumus ukuran huruf tercetak, patokan lebar dan resolusi, gambar yang terdorong ke halaman berikutnya, pembuatan flowchart |
| `references/naskah-baru.md` | memulai dari nol: kerangka BAB I–III, tabel penelitian terdahulu, daftar periksa |
| `references/sitasi-consensus.md` | alur Consensus → Crossref, bentuk `pustaka.json`, dan batasannya |
| `contoh/draf-contoh.md` | contoh dialek Markdown yang benar-benar dapat disusun |
| `contoh/pustaka-contoh.json` | empat entri nyata, lengkap dengan DOI |

Khusus satu naskah atau satu kampus — **ini yang diganti untuk judul lain**:

| Berkas | Isinya |
|---|---|
| `profil-*.json` | lebar cetak, resolusi, nama gaya paragraf, penanda akhir badan naskah |
| `references/konvensi-pkti.md` | pedoman UIN Alauddin 2023 dengan nomor halamannya: huruf, margin, spasi, pemerian, sitasi per fakultas, ayat, sampul; bandingkan dengan pedoman kampusnya |
| `references/pedoman-uinam-2023.md` | ISI pedoman 2023: tebal minimal, bahasa, proposal, sistematika, halaman bagian awal, kutipan, catatan kaki, daftar pustaka, warna sampul, ujian |
| `references/sistematika-per-jenis.md` | susunan BAB dan subbab untuk kuantitatif, kualitatif, pustaka, R&D, tindakan, evaluasi, studi tokoh (Lampiran 22-30) |
| `references/transliterasi-uinam.md` | transliterasi Arab-Latin dan singkatan baku (Lampiran 1) |
| `references/sumber/pedoman-2023-teks.txt` | teks lengkap pedoman untuk dicari kata per kata; huruf Arabnya rusak |
| `references/konteks-proyek.md` | keadaan satu naskah tertentu; polanya di `templat/konteks-proyek-kosong.md` |
| `pengecualian-miring.txt` | istilah yang keputusan miringnya sudah final |

## Jalan di mana saja

Seluruh skrip di `scripts/` memakai pustaka baku Python saja — tanpa
`python-docx`, tanpa `lxml`, tanpa jaringan — supaya jalan di lingkungan mana
pun. Pengecualiannya satu, yaitu `alat-format/`, yang memerlukan Word.

| Lingkungan | Yang bisa | Yang tidak bisa |
|---|---|---|
| **Claude Code** (komputer sendiri) | semuanya; `alat-format/` hanya di Windows dengan Word | — |
| **Claude chat** dengan eksekusi kode | unggah .docx dan templat, `periksa.py`, `sunting.py`, `susun.py`, `pustaka.py`, unduh hasilnya | menggambar ulang flowchart (perlu Chrome) |
| **Claude chat** tanpa eksekusi kode | telaah naskah, menyusun rencana suntingan, menulis draf Markdown, mencari sitasi | menjalankan skrip apa pun |

Skripnya memakai **pustaka baku Python saja dan tidak menyentuh jaringan**,
jadi keluarannya sama persis di mana pun. Pencarian sitasi dikerjakan oleh
Claude lewat alat Consensus dan Crossref, lalu hasilnya ditulis ke
`pustaka.json`; skripnya sendiri hanya memformat dan memeriksa. Itulah sebabnya
ia tetap jalan di dalam sandbox yang tanpa jaringan.

Di Claude chat: unggah `.docx`-nya (dan templat kosongnya kalau menyusun naskah
baru), lalu minta skripnya dijalankan. Hasilnya diunduh sebagai berkas baru —
yang justru sesuai dengan aturan nomor satu.

**Penggambaran gambar tetap di komputer sendiri.** Prosesnya HTML dengan SVG
di dalamnya → Chrome headless → PNG, dan Chrome tidak ada di dalam sandbox.
Lihat `references/gambar-cetak.md`.

## Memasang skill ini

- **Claude Code**: salin folder `naskah-kti\` ke `~\.claude\skills\`.
- **Claude chat (claude.ai)**: kemas folder `naskah-kti\` menjadi `.zip`, lalu
  unggah di Settings → Capabilities → Skills.
- **Kalau Skills tidak tersedia pada paket langganan**: masukkan `SKILL.md`
  beserta isi `references\` sebagai berkas pengetahuan pada sebuah Project.
  Isinya Markdown biasa, jadi tetap terbaca; yang hilang hanya pemuatan
  otomatisnya.
- **API**: paketnya berbentuk Agent Skill baku, jadi dapat dipakai apa adanya.

## Memakai untuk judul lain

Tiga berkas diganti, sisanya tidak disentuh:

1. Salin `profil-umum.json` → `profil-<kampus>.json`, isi `gambar.lebar_cm`
   serta `gaya.badan` dan `gaya.judul`. Nama gaya paragraf templatnya dibaca
   dengan perintah yang ada di dalam `profil-umum.json` sendiri.
2. Salin `templat/konteks-proyek-kosong.md` →
   `references/konteks-proyek.md`, lalu isi.
3. Kosongkan `pengecualian-miring.txt`, isi sambil jalan.

Untuk judul yang naskahnya belum ada sama sekali, mulai dari
`references/naskah-baru.md`.

## Judul tidak boleh sendirian di dasar halaman

Judul subbab, anak subbab, dan tingkat di bawahnya tidak boleh menjadi baris
terakhir sebuah halaman. Di bawah judul yang berada paling bawah harus ikut
sedikitnya satu paragraf isinya, sebaiknya minimal dua baris. Caranya: `keepNext`
dan `keepLines` pada paragraf judul serta `widowControl` pada paragraf isi
pertama (`scripts/rapikan_nomor.py` mengerjakannya). Periksa di PDF sesudah
setiap revisi; jangan memakai baris kosong atau pemisah halaman manual.
