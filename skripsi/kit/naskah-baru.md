---
last_used: 2026-11-30
---
# Memulai naskah untuk judul baru

Skill ini semula dipakai untuk **menyunting** satu naskah yang sudah ada.
Berkas ini untuk keadaan sebaliknya: satu judul baru, belum ada naskahnya.

## Satu batas yang menentukan segalanya

Yang boleh dibuatkan kerangkanya: **struktur, format, dan pemeriksaan.** Urutan
subbab, penomoran, gaya bahasa, tata letak gambar, penomoran halaman — semuanya
sama untuk judul apa pun dan memang pantas ditemplatkan.

Yang **tidak** boleh diisi untuk orang lain: isi klaimnya, angka hasil
pengujian, sitasi, dan isi tafsir. Bukan sekadar soal aturan kampus — naskah
yang isinya tidak dikerjakan sendiri akan runtuh pada pertanyaan pertama
penguji, sebab penguji menanyakan *mengapa* pilihan itu diambil, dan jawaban
itu tidak ada di dalam naskah. Maka pola kerjanya: **kerangka lengkap dengan
penanda terisi jelas**, lalu penanda itu diisi oleh mahasiswanya sendiri dari
data dan bacaannya sendiri.

Penandanya ditulis supaya tidak mungkin lupa:

```
[ISI SENDIRI: nilai FAR dari pengujian, sebutkan jumlah identitas]
[SITASI DIPERLUKAN: klaim tentang tingkat adopsi presensi digital]
[TAFSIR: QS ... jilid dan halaman dari kitabnya langsung]
```

`periksa.py` tidak mencari penanda semacam ini. Cari dengan `grep "\[ISI
SENDIRI\|\[SITASI\|\[TAFSIR"` sebelum naskahnya diserahkan.

## Langkah satu: templat kosong, bukan naskah orang lain

Mulailah dari templat resmi kampusnya, bukan dari salinan skripsi yang sudah
ada. Templat memberi gaya paragraf, penomoran halaman per bab, dan margin yang
benar sejak awal; salinan skripsi orang lain membawa serta isinya, gaya yang
sudah dipelintir, dan risiko kemiripan.

Untuk UIN Alauddin templatnya ada di
`naskah\template-pkti-uinam-2023-kosong.zip`.

Sesudah itu, baca nama gaya paragrafnya dan tulis profilnya:

```bash
cd scripts
python -c "import sys;sys.path.insert(0,'.');import docx_alat as d,collections;\
print(collections.Counter(d.gaya(p) for p in d.paragraf(d.baca_saja('naskah.docx'))).most_common())"
```

Salin `profil-umum.json`, isi `gaya.badan` dan `gaya.judul` dari keluaran itu,
lalu setel `gambar.lebar_cm` menurut lebar daerah cetak pedomannya.

## Langkah dua: kerangka BAB I–III

Urutan ini berlaku umum untuk skripsi informatika Indonesia. Nomor subbabnya
mengikuti pedoman kampusnya.

**BAB I PENDAHULUAN**

| Subbab | Isi, dan kesalahan yang paling sering |
|---|---|
| Latar Belakang Masalah | bergerak dari umum ke khusus, berakhir pada **satu** masalah yang diteliti. Kesalahan lazim: masalahnya tidak pernah dinyatakan, hanya dibahas latarnya |
| Rumusan Masalah | kalimat tanya, dan **tiap nomor harus terjawab** oleh satu bagian naskah |
| Fokus dan Deskripsi Fokus | batas penelitian beserta definisi istilah kuncinya |
| Kajian Pustaka / Penelitian Terdahulu | bukan ringkasan satu-satu, melainkan **perbandingan** yang menghasilkan celah penelitian |
| Tujuan Penelitian | satu lawan satu dengan rumusan masalah; jumlahnya harus sama |
| Manfaat Penelitian | teoretis dan praktis, keduanya terukur |

**BAB II TINJAUAN TEORETIS** — hanya teori yang **dipakai** di BAB III dan IV.
Teori yang tidak dipakai lagi adalah temuan pertama yang dicari penguji. Setiap
subbab teori sebaiknya berakhir pada satu kalimat yang menyatakan bagaimana
teori itu dipakai pada penelitian ini.

**BAB III METODOLOGI PENELITIAN** — jenis dan lokasi, pendekatan, sumber data,
metode pengumpulan, instrumen (perangkat keras dan lunak, dengan tabel),
teknik pengolahan dan analisis, **rancangan sistem** (arsitektur, alur,
antarmuka), dan **rancangan pengujian** beserta nilai ambangnya.

Dua hal pada BAB III yang paling sering lemah: rancangan pengujian yang tidak
menyebut bagaimana angkanya dihitung, dan nilai ambang yang muncul tanpa
asalnya. Keduanya ditanyakan hampir pasti.

## Langkah tiga: tabel penelitian terdahulu

Ini mesin yang menghasilkan celah penelitiannya, jadi dikerjakan lebih dahulu
daripada latar belakang. Kolomnya: penulis dan tahun, judul, metode, hasil, dan
**perbedaan dengan penelitian ini**. Kolom terakhir itu yang menjadi celah
penelitian; kalau kolom itu kosong atau berbunyi "berbeda objek", celahnya
belum ada.

Celah yang kuat berbentuk: beberapa penelitian sudah mengerjakan A, beberapa
lagi sudah mengerjakan B, belum ada yang mengerjakan A dan B bersamaan pada
keadaan C. Nyatakan juga sejauh mana penelusurannya dilakukan — "sejauh
penelusuran peneliti" — sebab klaim "belum ada" yang mutlak tidak dapat
dibuktikan.

## Langkah empat: sitasi

Jangan sekali-kali mengarang nama penulis, judul, nama jurnal, tahun, atau
nomor halaman. Rujukan yang dikarang **selalu** ketemu: penguji mencarinya,
tidak ada, dan sejak titik itu seluruh naskah dicurigai.

Cara kerja yang aman: kumpulkan dahulu pustakanya ke Mendeley atau Zotero dari
sumber yang benar-benar dibuka, baru menulis. Kalau satu klaim belum punya
rujukan, tulis `[SITASI DIPERLUKAN: ...]` dan teruskan menulis — jangan diisi
dengan nama yang "sepertinya ada".

Sitasi dari Mendeley masuk sebagai field `<w:sdt>`. Paragraf semacam itu
berbahaya disunting dengan skrip; lihat `bedah-ooxml.md`.

## Langkah lima (UIN dan kampus keagamaan): integrasi keislaman

Ayat, terjemahan Kemenag, tafsir, dan **kaitan eksplisit dengan
penelitiannya**. Bagian terakhir yang paling sering lemah — ayatnya ada,
tafsirnya ada, kaitannya tidak dinyatakan.

**Isi tafsir jangan pernah ditulis oleh siapa pun selain dari kitabnya.**
Menuliskannya berarti mengatasnamakan ulama atas kalimat yang tidak pernah
ditulisnya. Tinggalkan `[TAFSIR: ...]` beserta nama kitab, jilid, dan halaman
yang harus dicari.

Teknis: banyak komputer Windows tanpa fonta Arab; **Arial 16 pt** menampilkan
Arab dengan benar.

## Langkah enam: gambar

Dibuat paling akhir, sesudah isinya mantap — gambar yang digambar sebelum alur
sistemnya pasti akan digambar ulang. Rumus ukuran huruf tercetak, patokan
lebar, dan perintah Chrome ada di `gambar-cetak.md`.

Hemat waktu: tulis dahulu alurnya sebagai daftar langkah dalam teks, perlihatkan
kepada dosen pembimbing, baru gambar.

## Daftar periksa sebelum konsultasi pertama

```bash
cd scripts
python periksa.py ../../naskah/Draf-01.docx --profil ../profil-kampus.json
grep -c "ISI SENDIRI\|SITASI DIPERLUKAN\|TAFSIR" ...
```

- [ ] jumlah rumusan masalah = jumlah tujuan
- [ ] setiap rumusan masalah terjawab oleh satu bagian naskah
- [ ] tabel penelitian terdahulu memuat kolom perbedaan, dan kolom itu terisi
- [ ] setiap teori di BAB II dipakai di BAB III
- [ ] rancangan pengujian menyebut cara menghitung angkanya
- [ ] nilai ambang disertai asalnya
- [ ] `periksa.py` melaporkan 0 temuan DITOLAK
- [ ] tidak ada sitasi yang belum pernah dibuka sumbernya
- [ ] seluruh penanda `[ISI SENDIRI: …]` sudah terisi atau masih sengaja ada

## Menyalin skill ini untuk naskah lain

Tiga berkas yang diganti, sisanya tidak disentuh:

| Berkas | Yang dilakukan |
|---|---|
| `profil-umum.json` | salin, ganti nama, isi lebar cetak dan nama gaya |
| `references/konteks-proyek.md` | ganti seluruh isinya; polanya ada di `templat/konteks-proyek-kosong.md` |
| `pengecualian-miring.txt` | kosongkan, isi sambil jalan |

`bedah-ooxml.md`, `gaya-bahasa.md`, `huruf-miring.md`, `gambar-cetak.md`, dan
berkas ini berlaku untuk judul apa pun. `konvensi-pkti.md` khusus UIN Alauddin
— bandingkan dengan pedoman kampusnya, dan yang berbeda hanya rinciannya.
