---
last_used: 2026-11-30
---
# Bedah OOXML: menyunting .docx tanpa merusaknya

Satu `.docx` adalah arsip ZIP. Naskahnya ada di `word/document.xml`. Seluruh
perangkap di bawah ini pernah benar-benar terjadi pada naskah nyata, dan
masing-masing memakan waktu untuk dipulihkan.

## Penomoran paragraf

Satu konvensi, dipakai semua skrip:

```python
P = re.compile(r"<w:p[ >].*?</w:p>", re.S)
paras = P.findall(doc)        # paras[173] = paragraf ke-174
```

Paragraf kosong yang ditulis Word sebagai `<w:p/>` **tidak** masuk hitungan.
Jangan menukar pola ini, sebab seluruh nomor paragraf yang pernah dicatat pada
naskah akan bergeser dan rencana suntingan lama menjadi salah sasaran.

## Perangkap 1 — field sitasi `<w:sdt>` (yang paling merusak)

Mendeley dan Zotero menyisipkan sitasi sebagai *structured document tag*:

```xml
<w:sdt><w:sdtPr>…</w:sdtPr><w:sdtContent>
  <w:r><w:t>(Russell &amp; Norvig, 2021)</w:t></w:r>
</w:sdtContent></w:sdt>
```

Kalau satu kalimat disunting dengan mengganti rentang XML **dari run pertama
sampai run terakhir** pada paragraf semacam ini, `</w:sdtContent></w:sdt>` ikut
terhapus. Berkasnya tetap tersimpan, ZIP-nya tetap sah, XML-nya tetap *well
formed* — dan Word menolak membukanya dengan pesan yang tidak menyebut
sebabnya.

**Aturannya:** satu penggantian teks hanya boleh di dalam SATU run.

```python
p_baru, n = da.ganti_dalam_run(paras[173], "urutan tetap", "urutan yang diundi")
if not n:
    # Frasanya terpecah antarrun. Persempit sasarannya sampai utuh di satu run.
```

Cara mempersempit: baca runnya satu per satu, lihat di mana batasnya, lalu
mulai sasaran dari kata pertama **sesudah** batas itu. Contoh nyata — kalimatnya
terpecah dua, run pertama berakhir pada `… tolehan kepala dengan `, jadi
sasarannya dimulai dari `urutan tetap`, bukan dari awal kalimat.

Sebelum dan sesudah menyunting, cacah penandanya:

```python
doc.count("<w:sdt>"), doc.count("</w:sdtContent>"), doc.count("</w:sdt>")
```

Ketiga angkanya harus tidak berubah.

## Perangkap 2 — urutan anak `<w:rPr>` dikunci skema

Skema `CT_RPr` menetapkan urutannya. Menyisipkan `<w:i/>` di sembarang tempat
membuat Word menolak membuka berkasnya:

```
rStyle, rFonts, b, bCs, i, iCs, caps, smallCaps, strike, dstrike, outline,
shadow, emboss, imprint, noProof, snapToGrid, vanish, webHidden, color,
spacing, w, kern, position, sz, szCs, highlight, u, effect, bdr, shd,
fitText, vertAlign, rtl, cs, em, lang, eastAsianLayout, specVanish, oMath
```

`docx_alat._susun_rpr()` menempatkannya pada posisi yang benar. Jangan menyusun
`<w:rPr>` dengan tangan.

## Perangkap 3 — `<wp:extent>` tanpa `<a:ext>`

Ukuran cetak sebuah gambar ditulis di **dua** tempat:

```xml
<wp:extent cx="5040000" cy="6923808"/>        <!-- di wp:inline -->
…
<a:xfrm><a:ext cx="5040000" cy="6923808"/>    <!-- di pic:spPr -->
```

Menyetel yang pertama saja membuat gambar baru diregang ke rasio gambar lama,
dan ukuran cetaknya hilang tanpa pesan kesalahan. `atur_ukuran_gambar()`
menyetel keduanya.

Satuannya EMU: **360000 EMU = 1 cm**, **914400 EMU = 1 inci**.

## Perangkap 4 — `<w:numId w:val="0"/>` yang hilang

Judul subbab yang nomornya ditulis tangan (`e. Alur Fungsi Aplikasi`) akan
mendapat nomor otomatis dari Word kalau `<w:numId w:val="0"/>` tidak ada pada
`<w:numPr>`-nya, sehingga tercetak `e. e.Alur Fungsi Aplikasi`. Nilai `0`
berarti "matikan penomoran otomatis untuk paragraf ini".

`periksa.py` bagian struktur menangkapnya.

## Perangkap 5 — pola `<w:t[^>]*>` yang terlalu longgar

```python
T_SALAH = re.compile(r"<w:t[^>]*>(.*?)</w:t>", re.S)   # kena <w:tcPr>, <w:tbl>
T_BENAR = re.compile(r"<w:t(?:\s[^>]*)?>(.*?)</w:t>", re.S)
```

Yang salah ikut mengenai `<w:tcPr>` dan `<w:tbl>`, lalu membaca penanda tabel
sebagai teks naskah.

## Perangkap 6 — jangkar paragraf yang tidak tunggal

`doc.replace(paras[i], p_baru, 1)` salah sasaran kalau ada paragraf lain yang
XML-nya identik — lazim terjadi pada paragraf kosong dan pada sel tabel yang
isinya sama. Selalu periksa lebih dahulu:

```python
if doc.count(paras[i]) != 1:
    raise SystemExit("jangkar tidak tunggal")
```

`pasang_di_doc()` sudah melakukannya.

## Perangkap 7 — `[Content_Types].xml` harus entri pertama

Saat merakit ulang arsipnya, berkas itu harus ditulis paling dahulu. Kalau
tidak, Word menolak membukanya:

```python
isi.sort(key=lambda q: q.name != "[Content_Types].xml")
```

## Perangkap 8 — pelolosan karakter dua arah

Teks di dalam `<w:t>` sudah dalam bentuk XML. Membandingkan frasa dari rencana
suntingan dengan isi `<w:t>` apa adanya akan gagal pada kalimat yang memuat
`&`, `<`, atau `>`. Buka dulu (`buka()`), bandingkan, lalu loloskan kembali
(`lolos()`) sebelum menulis. Untuk huruf miring, pemetaan indeksnya juga harus
dihitung pada teks yang sudah diloloskan — satu `&` menempati lima karakter.

## Perangkap 9 — penyisipan paragraf menggeser indeks

Kerjakan penyisipan **paling akhir** dan **dari belakang ke depan**. Kalau
tidak, seluruh nomor paragraf pada butir setelahnya bergeser di tengah jalan.
`sunting.py` sudah mengurutkannya menurun.

## Perangkap 10 — `xml:space="preserve"`

Setiap `<w:t>` yang isinya dimulai atau diakhiri spasi harus memuat
`xml:space="preserve"`, kalau tidak spasinya hilang dan dua kata menyatu.
Pakai saja selalu.

## Perangkap 11 sampai 18: merapikan format naskah orang lain

Kedelapan perangkap ini ditemukan pada 25 November 2026, saat format naskah 95
halaman diseragamkan tanpa mengubah teksnya. Rincian angkanya ada di
`format-paragraf.md`.

### 11. Nomor judul dipisah tab dari judulnya

Judul yang tercetak "A.   Latar Belakang" ditulis Word sebagai `A.` + `<w:tab/>`
+ `Latar Belakang`. Kalau hanya `w:t` yang dibaca, teksnya menjadi
"A.Latar Belakang", sehingga pola `^[A-Z]\.\s` tidak cocok dan judul itu
diperlakukan sebagai isi paragraf. Baca `w:tab` dan `w:br` sebagai pemisah
(`docx_alat._isi()` sudah melakukannya).

### 12. Daftar pustaka Mendeley berada di dalam `w:sdt` tingkat badan

Daftar pustaka buatan Mendeley adalah **satu** `<w:sdt>` langsung di bawah
`<w:body>`, dan paragrafnya berada di `<w:sdtContent>`. Penelusuran
`body.findall("w:p")` tidak menemukannya sama sekali, jadi daftar pustaka
"terlewat" tanpa pesan apa pun. Telusuri juga isi `sdtContent`. Ubah hanya
`w:pPr` paragrafnya dan jangan menyentuh run-nya.

### 13. Rumus tampak sebagai paragraf kosong

Teks rumus berada di `<m:t>`, bukan di `<w:t>`. Paragraf rumus terbaca kosong,
lalu dilewati atau dihapus sebagai paragraf kosong. Kenali paragraf yang memuat
`m:oMath` lebih dahulu.

### 14. Indentasi gaya Normal masuk ke sel tabel

Kalau gaya Normal memuat baris pertama 1,25 cm, setiap paragraf di dalam sel
ikut menjorok. Akibatnya kolom sempit memotong kata kepala tabelnya ("o",
"M|inggu"). Tulis `<w:ind w:left="0" w:firstLine="0"/>` eksplisit pada paragraf
sel.

### 15. `tcW` bertipe `auto` membuat tabel melewati margin

Tabel dengan lebar sel `auto` dan tata letak *autofit* melebar mengikuti isinya,
sehingga keluar dari margin kanan walaupun `gridCol`-nya sudah 14 cm. Kunci
lebar setiap sel dari kisinya (`w:type="dxa"`) dan pasang
`<w:tblLayout w:type="fixed"/>`.

### 16. Tabel mengambang membalik urutan dengan baris Sumber

Tabel yang memuat `<w:tblpPr>` diposisikan secara mengambang. Paragraf
sesudahnya, yaitu baris Sumber, dapat tercetak **di atas** tabel itu. Buang
`tblpPr` agar tabelnya sebaris dengan teks.

### 17. `keepNext` pada semua baris tabel panjang

Kalau setiap baris memuat `keepNext`, Word berusaha menaruh seluruh tabel pada
satu halaman. Tabel yang lebih panjang dari satu halaman lalu didorong ke
halaman berikutnya, dan keterangannya tertinggal sendirian di halaman yang
nyaris kosong. Tabel lebih dari 15 baris dibiarkan bersambung, dengan baris
kepala berulang.

### 18. Menebalkan kepala tabel menambah lebar minimum kolom

Huruf tebal lebih lebar. Pada tabel 10 kolom, menebalkan seluruh kepala
menaikkan jumlah lebar minimum kolom melebihi 14 cm. Tata letak *fixed* lalu
memeras semua kolom, dan setiap kata terpenggal. Tebalkan kepala tabel hanya
kalau gaya aslinya memang menebalkannya.

Selain itu, `w:pPr` dan `w:tblPr` juga memiliki urutan anak yang dikunci skema,
sama seperti `w:rPr` (perangkap 2). Daftar urutannya ada di
`alat-format/rapikan_format.py` (`URUT_PPR`, `URUT_TBLPR`). Sisipkan anak baru
di posisinya, jangan di akhir.

## Memeriksa hasilnya tanpa Word

```python
import zipfile, xml.dom.minidom as md
z = zipfile.ZipFile("naskah.docx")
assert z.namelist()[0] == "[Content_Types].xml"
assert z.testzip() is None
for b in ("word/document.xml", "[Content_Types].xml",
          "word/_rels/document.xml.rels", "word/styles.xml"):
    md.parseString(z.read(b))
```

Ini menangkap kerusakan ZIP dan XML. Ia **tidak** menangkap kerusakan skema
seperti `<w:rPr>` yang urutannya salah atau `<w:sdt>` yang tidak lengkap —
untuk itu satu-satunya cara adalah membukanya dengan Word sekali. Kalau ada
LibreOffice, `soffice --headless --convert-to pdf` juga mengungkapnya.

## Membaca isi naskah sebagai teks biasa

```bash
pandoc -t markdown naskah.docx          # kalau pandoc ada
```

Atau dengan `docx_alat`:

```python
doc = da.baca_saja("naskah.docx")
for i, p in enumerate(da.paragraf(doc)):
    print(i, da.gaya(p), da.teks(p)[:80])
```
