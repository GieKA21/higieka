---
last_used: 2026-11-30
---
# Gambar: ukuran cetak, resolusi, dan pembuatan flowchart

Dosen pembimbing menuntut teks **di dalam** gambar tercetak sebesar teks badan
naskah (11–12 pt) dan **sama besar pada semua gambar**, walaupun gambarnya
berbeda ukuran. Itu diatur satu hubungan, bukan oleh perkiraan mata:

```
pt_cetak = px_teks x lebar_cetak_cm x 28,346 / px_lebar_gambar
```

Contoh yang dipakai: kanvas 1000 CSS px, dirender Chrome dengan
`--force-device-scale-factor=2` menjadi 2000 px, ditempatkan selebar 14 cm.
Maka 29 CSS px tercetak **11,5 pt** terhadap badan naskah Cambria 12 pt.

## Patokan yang dipakai

| Besaran | Nilai | Sebab |
|---|---|---|
| Lebar cetak | **14,0 cm** | seragam untuk semua gambar; rumus di atas bergantung padanya |
| Lebar piksel | **2000 px** | 2000 px pada 14 cm = 363 ppi |
| Resolusi minimum | **300 ppi** | di bawah itu huruf di dalam gambar pecah saat dicetak |
| Tinggi maksimum | **20,0 cm** | lebih dari itu tidak muat satu halaman A4 bersama keterangan dan baris Sumber |

Foto diri pada halaman sampul adalah pengecualian yang sah — kecualikan
berkasnya dengan `--kecuali-gambar image1.jpeg`.

## Tiga perangkap, ketiganya pernah kena

### 1. Jangan pernah memangkas gambar secara horizontal

Gambar yang lebih **sempit** mencetak hurufnya lebih **besar** — lihat
rumusnya, `px_lebar_gambar` ada di penyebut. Satu pemangkasan otomatis dari
2000 px menjadi 1766 px diam-diam mengubah 11,5 pt menjadi 13,0 pt. Pangkas
hanya secara vertikal, dan kunci lebarnya.

### 2. Word menurunkan resolusi gambar tanpa memberi tahu

Nilai baku *compress pictures* Word adalah **220 ppi**, yaitu **1212 px pada
lebar 14 cm**. Kalau angka 1212 muncul di laporan, Word sudah menurunkannya.

Ini pernah lolos dari pemeriksaan dengan cara yang halus: satu gambar yang
seharusnya sudah ditukar ternyata masih gambar lama, dan **rasio aspeknya
kebetulan sama persis** dengan gambar baru, sehingga ukuran cetaknya cocok dan
pemeriksaan ukuran melaporkan "sesuai". Yang membuktikan gambarnya tertukar
adalah **jumlah pikselnya**, bukan ukuran cetaknya.

Matikan juga pemadatan gambar di Word: File → Options → Advanced → Image Size
and Quality → centang *Do not compress images in file*.

### 3. `<wp:extent>` dan `<a:ext>` harus disetel bersamaan

Lihat `bedah-ooxml.md` perangkap 3. Melewatkan `<a:ext>` membuat gambar baru
diregang ke rasio gambar lama.

## Gambar terdorong ke halaman berikutnya

Gambar yang tidak muat di sisa halaman didorong ke halaman berikutnya bersama
keterangan dan baris Sumbernya, sehingga halaman sebelumnya menyisakan ruang
kosong yang besar. Kekurangannya sering hanya beberapa milimeter. Contoh nyata:
sisa ruang 15,2 cm, sedangkan gambar, keterangan, dan Sumber memerlukan
15,7 cm.

Urutan penanganannya:

1. **Pangkas pinggir putih atas dan bawah berkas gambarnya.** Isi diagram dan
   lebar cetaknya tidak berubah, jadi ukuran huruf di dalam gambar juga tidak
   berubah. Pada contoh tadi, 2000 × 1968 px menjadi 2000 × 1922 px (6 px
   pinggir disisakan), dan tingginya turun dari 13,78 cm menjadi 13,45 cm.
   Pemangkasan itu sudah cukup untuk memasukkan gambar ke halaman sebelumnya.
   Gunakan `alat-format/gambar_rapat.py`, yang juga menyetel `<wp:extent>` dan
   `<a:ext>` bersamaan.
2. Kalau belum muat, kecilkan lebarnya sedikit (13,8 atau 13,5 cm). Hitung
   ukuran huruf tercetaknya dengan rumus di atas dan pastikan tidak turun di
   bawah 9 pt.
3. Jangan memangkas secara horizontal (perangkap 1 di bawah), dan jangan
   memindahkan gambar menjauh dari kalimat yang merujuknya.

Sesudahnya, ekspor PDF dengan Word dan pastikan gambar memang berada di halaman
yang dituju. Jumlah halaman total biasanya tidak berubah.

## Teks di dalam gambar tidak terlihat alat apa pun

Teks yang digambar sudah menjadi piksel. Ia tidak terbaca oleh pemindaian
`document.xml`, tidak terbaca oleh ekstraksi teks PDF, dan tidak ikut berubah
ketika penomoran gambar diperbaiki.

Kejadian nyata: satu pembetulan penomoran melaporkan "0 angka lama tersisa" dan
itu **benar** untuk `document.xml` — tetapi lima gambar masih menampilkan nomor
lama, sebab nomornya ada di dalam gambar. Yang menemukannya adalah pengguna,
bukan pemeriksaan.

Flowchart juga saling merujuk **di dalam gambarnya** ("Dari Gambar 3.7"), bukan
hanya di badan naskah. Simpan peta rujukan antargambar sebagai catatan, sebab
tidak ada alat yang dapat membacanya. Contohnya ada di
`references/konteks-proyek.md`.

**Setiap kali nomor gambar atau tabel berubah, gambar ulang semua gambarnya.**
Jangan percaya pemindaian teks.

## Cara membuat gambarnya

Alurnya: HTML yang memuat SVG di dalamnya → Chrome headless → PNG → disisipkan
ke .docx.

```powershell
# Jalankan dari PowerShell dengan path LENGKAP.
& "C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --headless --disable-gpu --hide-scrollbars `
  --force-device-scale-factor=2 `
  --window-size=1000,1200 `
  --screenshot="keluaran.png" `
  "file:///C:/.../Gambar-3-4.html"
```

Dua hal yang membuatnya gagal:

- Dijalankan dari Bash, atau diberi path pendek bergaya `ASSHAD~2` → Chrome
  menolak dengan "Access is denied". Jalankan dari PowerShell dengan path
  lengkap `C:\Users\Nama Lengkap\…`.
- `--window-size` lebih kecil daripada kanvasnya → gambarnya terpotong.

Pemangkasan sesudahnya **hanya vertikal**, lebarnya dikunci 2000 px.

### Mengapa bukan Mermaid

Pernah dicoba dan dibuang. Tata letak otomatis Mermaid menghasilkan teks
**2,7–3,4 pt** — tidak terbaca sama sekali saat dicetak — dan
`mermaid.initialize()` diam-diam menimpa arahan tema `%%{init}%%`. Flowchartnya
digambar sebagai SVG dengan tata letak yang ditentukan sendiri.

Keuntungan sampingannya: posisi setiap simbol diketahui angkanya, jadi
tabrakan antarsimbol dapat diperiksa dengan skrip alih-alih dengan mata.

### Simbol flowchart ANSI/ISO 5807

| Bentuk | Arti |
|---|---|
| kapsul | terminal (mulai/selesai) |
| persegi panjang | proses |
| belah ketupat | keputusan |
| jajar genjang | masukan/keluaran |
| lingkaran berisi huruf | penghubung dalam satu halaman |
| segi lima | penghubung antarhalaman |
| persegi panjang bergaris ganda di sisi | proses terdefinisi (dirinci di gambar lain) |

Tiga hal yang ditanyakan penguji, dan semuanya dapat disiapkan lebih dahulu:

- **Setiap jalur harus berakhir di terminal.** Jalur yang menggantung adalah
  temuan pertama yang dicari orang.
- **Satu simbol semestinya punya satu garis keluar.** Simbol proses terdefinisi
  yang sekaligus memiliki penghubung antarhalaman **dan** garis kembali
  memiliki dua garis keluar — itu menyalahi konvensi. Kalau dipilih dengan
  sadar, nyatakan alasannya di badan naskah sebelum penguji menanyakannya.
- **Rujukan antargambar sebaiknya maju saja.** Gambar yang dirujuk mundur oleh
  gambar sesudahnya boleh ada, tetapi harus dijelaskan di teks.
