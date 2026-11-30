# higieka.web.id

Situs portofolio pribadi As Shadiq Nur.

## Struktur

Situs ini berupa satu halaman statis tanpa tahap build dan tanpa dependensi
selain berkas font yang dimuat dari Google Fonts.

| Berkas         | Keterangan                                   |
| -------------- | -------------------------------------------- |
| `index.html`   | Seluruh halaman: markup, gaya, skrip, ikon    |
| `CNAME`        | Domain khusus untuk GitHub Pages              |
| `.nojekyll`    | Menyajikan berkas apa adanya, tanpa Jekyll    |
| `robots.txt`   | Izin perayapan mesin pencari                  |
| `sitemap.xml`  | Peta situs                                    |
| `kkn/index.html` | Rancangan dashboard admin LKH KKN: berkas yang dimuat, tabel pendaftar yang dibaca langsung dari Google Sheet, serta pembuat kode buka akses absen |
| `kkn/Templat-Impor-LKH-KKN.xlsx` | Templat Excel impor data, diunduh dari halaman rancangan |
| `pukat/index.html` | Pukat: sistem pengumpulan korpus media sosial berbasis Apify; menjalankan run dengan token pengguna, memantau, mengolah, dan mengekspor korpus langsung di peramban |
| `kkn/daftar/index.html` | Pemberitahuan bahwa pendaftaran KKN dilakukan melalui sistem resmi `kkn.uin-alauddin.ac.id` |
| `kkn/buka-absen/index.html` | Pengalih ke layar Buka absen pada `/kkn/#buka-absen` |
| `skripsi/` | Ruang Skripsi: audit berbasis kit PKTI 2023, pustaka pedoman, serta salinan revisi format DOCX; pemrosesan lokal di peramban |

## Menjalankan secara lokal

```sh
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Deploy

Situs di-host di GitHub Pages dan tayang otomatis setiap ada perubahan pada
branch `main`. Yang dipublikasikan adalah akar repositori, tanpa perintah build.

Domain `higieka.web.id` diarahkan lewat DNS di panel registrar (nameserver
`dns1.nyanhosting.id` dan `dns2.nyanhosting.id`): empat catatan A untuk akar
domain (`185.199.108.153` sampai `185.199.111.153`) dan satu CNAME `www` ke
`giekaaa.github.io`. Berkas `CNAME` di akar repositori menetapkan domain itu
pada GitHub Pages; jangan dihapus.

Situs ini dipindahkan dari Netlify pada 14 November 2026. GitHub Pages tidak
mendukung tajuk HTTP khusus dan tidak menyimpan isian formulir.

## Ruang Skripsi

`https://higieka.web.id/skripsi/` menyajikan build dari [GieKA21/ruang-skripsi](https://github.com/GieKA21/ruang-skripsi). Kembangkan dan verifikasi kode sumber di repositori itu, jalankan `npm run build`, lalu salin seluruh isi `dist/` ke `skripsi/` melalui PR di repositori ini. Hapus aset lama yang tidak dipakai saat memperbarui; jangan menyunting bundel hasil build secara manual. Halaman utama, DNS, `CNAME`, dan `.nojekyll` tidak perlu diubah.
