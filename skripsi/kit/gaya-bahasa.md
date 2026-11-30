---
last_used: 2026-11-30
---
# Ragam bahasa akademik Indonesia

Daftar yang dapat dibaca mesin ada di `scripts/daftar_gaya.py`. Berkas ini
menjelaskan alasannya dan cara memakainya. Kalau keduanya berbeda, perbaiki
`daftar_gaya.py` lebih dahulu, sebab itulah yang dijalankan skrip.

## Mengapa ini penting lebih dari yang terlihat

Dosen pembimbing membaca ragam bahasa, bukan hanya isi. Satu kejadian nyata:
dosen menandai sendiri dua kata pada satu subbab — "dilakukan **dengan
sengaja**" dan "angka akurasi yang **menyesatkan**" — lalu meminta "bahasa
akademik yang benar" untuk seluruh naskah.

Sebabnya bukan selera. Dalam bahasa Indonesia akademik, kata-kata semacam itu
terbaca seperti peneliti sedang **membela diri** atau **menilai**, bukan
melaporkan. Akibatnya penguji menyerang klaimnya, bukan metodenya — padahal
metodenya yang sedang diuji. Kalimat "akurasi 99% itu menyesatkan karena
datanya sedikit" mengundang perdebatan; "akurasi 99% memuat bias optimistik
karena ukuran sampelnya sembilan identitas" menutupnya, sebab ia menyebut nama
efek statistiknya.

## Empat jenis yang ditolak

**Subjektif dan defensif.** `sengaja`, `dengan sengaja`, `terpaksa`. Ganti
dengan sebab metodologisnya: "atas dasar pertimbangan metodologis", atau hapus
saja — biasanya kalimatnya tetap utuh tanpa kata itu.

**Menghakimi.** `menyesatkan`, `berhasil diidentifikasi`, `mengelabui`. Sebut
efek atau peristiwanya, jangan nilainya. `berhasil` pada "berhasil
diidentifikasi" tidak menambah informasi apa pun selain penilaian.

**Metafora.** `celah keamanan` → keterbatasan. `meruntuhkan` → menurunkan.
`menutup celah` → mengurangi peluang. `terbentur tepi` → melampaui tepi. Pada
naskah teknis metafora membuat klaimnya tidak terukur: "menutup celah" tidak
dapat dibantah maupun dibuktikan, "mengurangi peluang dari 100% menjadi 18,7%"
dapat.

**Penguat berlebihan.** `sangat`, `benar-benar`, `cukup`, `terlalu`. Boleh ada
hanya kalau disertai angkanya. "Prosesnya sangat lama" tidak sah; "prosesnya
4,2 detik" sah.

Di samping itu: `di mana` dan `dimana` bukan kata ganti penghubung dalam bahasa
Indonesia — gantinya `yaitu`, `yang`, atau `tempat`. `seringkali` tidak baku
(yang baku `sering kali`, terpisah). `sudah` ragam lisan; di naskah pakai
`telah`. `dikarenakan` tidak baku. Persona pertama `saya`, `kami`, `kita` tidak
dipakai di luar kata pengantar — gunakan `peneliti` atau bentuk pasif.

## Satu frasa yang justru harus dipertahankan

**`celah penelitian (research gap)`** adalah istilah baku metodologi. Kata
"celah" di sini bukan metafora. Jangan "diperbaiki". Frasa semacam ini tercantum
pada `KECUALI` di `daftar_gaya.py`.

## TOLAK dan PERIKSA

Daftarnya terbagi dua karena tingkat kepastiannya berbeda.

**TOLAK** hampir selalu salah pada naskah KTI. Laporkan seluruhnya, perbaiki
seluruhnya.

**PERIKSA** sering sah, sering juga tidak, dan menuntut penilaian atas
kalimatnya. `cukup` kabur kalau berarti "agak", tetapi sah kalau berarti
"memadai". `sangat` sah kalau ada angkanya. `lalu` di tengah kalimat ("A,
lalu B") sudah baku — hanya `Lalu` di **awal** kalimat yang ragam lisan,
karena itulah polanya diikat pada awal kalimat. Jangan sekali-kali mengganti
daftar PERIKSA secara borongan.

## Cara melaporkan temuan

Format ini dipakai supaya pengguna dapat mempertanggungjawabkan setiap
perubahan di sidang — ia perlu tahu persis apa yang berubah:

```
[nomor paragraf] kalimat asli, 90 karakter di sekitar temuannya
  -> usulan perbaikan
  alasan: satu baris
```

Jangan menulis ulang satu paragraf utuh kalau hanya satu frasanya yang
bermasalah.

## Yang juga perlu dibaca, di luar daftar kata

- **Kalimat lebih dari 40 kata.** Bukan larangan, tetapi tanda. Kalimat 58 kata
  biasanya memuat dua gagasan yang lebih baik dipisah.
- **Paragraf satu kalimat.** Dalam naskah KTI satu paragraf semestinya memuat
  gagasan utama beserta pendukungnya. Pengecualiannya sah: kalimat pengantar
  sebelum daftar bernomor, dan keterangan.
- **Klaim tanpa sitasi.** Setiap pernyataan tentang keadaan dunia di luar
  penelitian ini memerlukan rujukan.
- **Klaim yang melebihi datanya.** Ini yang paling sering diserang penguji, dan
  tidak ada skrip yang bisa menangkapnya. "FAR 0,00%" dari sembilan identitas
  bukan 0,00% — ia hanya berarti ukuran sampelnya tidak cukup untuk mengukur
  FAR. Nyatakan apa adanya, sebut keterbatasannya lebih dahulu sebelum penguji
  menyebutkannya.
- **Isi tabel dan keterangan gambar.** Keduanya sering terlewat karena orang
  memeriksa badan naskah saja.
