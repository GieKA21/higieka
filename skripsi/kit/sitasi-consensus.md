---
last_used: 2026-11-30
---
# Sitasi: Consensus untuk menemukan, Crossref untuk melengkapi

Satu aturan yang tidak boleh dilanggar: **tidak ada entri pustaka yang ditulis
dari ingatan.** Setiap entri berasal dari pencarian yang benar-benar
dijalankan, dan setiap entri harus dapat ditelusuri penguji sampai DOI atau
URL-nya.

Itu bukan kehati-hatian berlebihan. Rujukan yang dikarang selalu ketemu:
penguji mencarinya, tidak ada, dan sejak titik itu seluruh naskah dicurigai.

## Mengapa dua alat

| Alat | Memberi | Tidak memberi |
|---|---|---|
| **Consensus** | pencarian bermakna atas 400 juta makalah, peringkat relevansi, abstrak, tahun, jurnal | daftar penulis utuh — hanya "Nama et al." |
| **Crossref** (`api.crossref.org`) | seluruh penulis, volume, nomor, halaman, DOI | pencarian bermakna; ia mencocokkan judul |

Daftar pustaka APA **tidak boleh** memuat "et al.", jadi keluaran Consensus
saja tidak cukup. `pustaka.py --periksa` menolak entri yang daftar penulisnya
masih terpotong.

## Alur yang dipakai

**Satu.** Cari dengan Consensus. Batas tahun diberlakukan di sini:

```
search(query="face recognition attendance liveness detection", year_min=2022)
```

Tulis kuerinya dalam bahasa Inggris dengan istilah akademik, bukan bahasa
Indonesia — korpusnya berbahasa Inggris. Pilih yang benar-benar relevan, bukan
yang sekadar muncul; abstraknya dibaca lebih dahulu.

**Dua.** Lengkapi tiap makalah lewat Crossref:

```
https://api.crossref.org/works?query.bibliographic=<judul+dengan+plus>
    &rows=1&select=title,author,container-title,volume,issue,page,published,DOI
```

**Panggil satu per satu.** Dua permintaan bersamaan sudah cukup untuk
mendapatkan HTTP 429. Cocokkan judul yang dikembalikan dengan judul yang
dicari — Crossref mengembalikan hasil terdekat, dan yang terdekat tidak selalu
yang benar. Pada satu pencarian nyata, hasil kedua berjudul hampir sama
persis tetapi karya yang sama sekali lain.

**Tiga.** Tulis ke `pustaka.json`. **Empat.** `python pustaka.py pustaka.json
--periksa`. **Lima.** Pakai kuncinya di dalam naskah.

## Bentuk pustaka.json

```json
{
  "aturan": { "gaya": "apa7", "tahun_minimal": 2022 },
  "entri": {
    "surantha2024": {
      "penulis": [["Surantha", "Nico"], ["Sugijakko", "Boy"]],
      "tahun": 2024,
      "judul": "Lightweight face recognition-based portable attendance system with liveness detection",
      "wadah": "Internet of Things",
      "volume": "25",
      "nomor": "",
      "halaman": "101089",
      "doi": "10.1016/j.iot.2024.101089",
      "jenis": "jurnal",
      "sumber_temu": "consensus",
      "metadata": "crossref",
      "diperiksa": "2026-10-07"
    }
  }
}
```

Nama kunci: nama belakang penulis pertama huruf kecil + tahun
(`surantha2024`). Kalau bentrok, tambahkan huruf: `ajayi2025a`, `ajayi2025b`.

`penulis` berpasangan `["Belakang", "Depan"]`, urut sesuai makalahnya. `jenis`
boleh `jurnal`, `prosiding`, `buku`, `skripsi`, atau `lain`.

**`diperiksa` diisi hanya setelah rekamannya benar-benar dibuka.** Tanggal di
situ adalah pernyataan bahwa entri itu sudah diverifikasi; mengisinya tanpa
memeriksa membuat seluruh berkas tidak bermakna.

## Kunci sitasi di dalam naskah

Naskah tidak pernah memuat sitasi sebagai teks bebas:

```
... ketepatan 96 persen pada subjek hidup [@surantha2024].
Menurut [@surantha2024|t], ketepatannya menurun pada penyajian palsu.
```

menjadi:

```
... ketepatan 96 persen pada subjek hidup (Surantha & Sugijakko, 2024).
Menurut Surantha dan Sugijakko (2024), ketepatannya menurun ...
```

`susun.py` **membatalkan penyusunan** kalau ada kunci yang tidak terdaftar.
Sitasi yang tidak ada sumbernya karena itu tidak mungkin masuk ke naskah —
bukan karena diperiksa belakangan, melainkan karena tidak ada jalan untuk
menuliskannya.

Bentuk Indonesia dipakai otomatis: satu penulis `(Surantha, 2024)`, dua
penulis `(Surantha & Sugijakko, 2024)`, tiga ke atas `(Kamil dkk., 2023)` —
**`dkk.`, bukan `et al.`**

## Batasan yang harus dinyatakan terus terang

**Consensus hampir seluruhnya berbahasa Inggris.** Naskah skripsi Indonesia
lazimnya memerlukan sebagian rujukan berbahasa Indonesia, dan rujukan itu
tidak akan ditemukan di sana. Jurnal Indonesia dicari lewat Garuda, Sinta,
atau Google Scholar, lalu entrinya ditulis dengan tangan ke `pustaka.json`.
`pustaka.py` tetap memeriksanya dengan aturan yang sama.

**Banyak jurnal Indonesia tidak ada di Crossref**, atau ada tetapi tanpa DOI.
Untuk entri semacam itu isi `url` sebagai gantinya; yang penting penguji dapat
menelusurinya.

**Makalah prosiding sering tidak lengkap di Crossref.** Periksa langsung ke
laman penerbitnya.

**Batas tahun bukan jaminan mutu.** Makalah 2025 pada jurnal yang tidak
jelas lebih lemah daripada makalah 2022 pada jurnal bereputasi. Consensus
menampilkan jumlah sitasi dan nama jurnalnya — pakai keduanya.

**Buku teori sering lebih tua dari batas tahun, dan itu sah.** Russell &
Norvig untuk teori agen, Pressman & Maxim untuk rekayasa perangkat lunak:
rujukan teori baku tidak diukur dengan kebaruan. Setel `tahun_minimal` untuk
rujukan empiris, lalu kecualikan buku teori secara sadar — catat alasannya di
`konteks-proyek.md`.

## Memeriksa

```bash
python pustaka.py pustaka.json --periksa          # kelengkapan dan batas tahun
python pustaka.py pustaka.json --daftar           # pratinjau DAFTAR PUSTAKA
python pustaka.py pustaka.json --silang draf.md   # kunci vs entri, dua arah
```

`--silang` melaporkan dua arah: kunci yang dipakai tetapi belum terdaftar, dan
entri yang terdaftar tetapi tidak pernah disitasi. **Yang kedua juga temuan
penguji** — daftar pustaka yang memuat rujukan tak terpakai memperlihatkan
bahwa daftarnya disusun belakangan, bukan dari bacaan.

`susun.py` hanya memuat entri yang benar-benar disitasi ke dalam DAFTAR
PUSTAKA, dan memperingatkan sisanya.

## Yang tetap harus dinilai manusia

Skrip memastikan rujukannya **ada**. Ia tidak dapat memastikan rujukannya
**mendukung kalimat yang menyitasinya**. Itu hanya dapat dipastikan dengan
membaca makalahnya, dan itulah yang akan ditanyakan penguji: "mengapa Anda
menyitasi ini di sini?"

Baca sekurang-kurangnya abstrak setiap rujukan yang dipakai. Angka yang
dikutip dari abstrak — "96 persen", "FAR 0 persen" — salin apa adanya, dan
sebutkan keadaan pengujiannya kalau abstraknya menyebutkan.
