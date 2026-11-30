---
last_used: 2026-11-30
---
# BAB I  PENDAHULUAN

## A. Latar Belakang Masalah

Pencatatan kehadiran mahasiswa pada kegiatan akademik masih banyak dikerjakan
secara manual, yaitu dengan daftar hadir tertulis yang diedarkan di dalam
ruang kelas. Cara tersebut membuka peluang pencatatan oleh orang lain dan
memerlukan waktu yang tidak sebanding dengan nilai informasinya. Pengenalan
wajah menjadi alternatif yang banyak diteliti karena wajah dapat diindra oleh
kamera yang telah tersedia pada telepon pintar, tanpa perangkat tambahan
[@guaichico2025].

Sejumlah penelitian memperlihatkan ketepatan yang tinggi pada keadaan yang
terkendali. Sistem presensi berbasis MobileFaceNet yang diuji pada data wajah
mahasiswa mencapai ketepatan 98,9 persen, dan waktu pencatatan kehadiran
berkurang sepertiga dibandingkan pencatatan melalui laman akademik
[@guaichico2025]. Sistem berbasis peladen yang memeriksa wajah bermasker
memperoleh ketepatan sekitar 81,8 persen, yang menunjukkan bahwa penutup wajah
masih menurunkan ketepatan secara terukur [@kamil2023].

Ketepatan pengenalan, bagaimanapun, bukan satu-satunya syarat. Sistem yang
tidak memeriksa keaktifan wajah dapat dilewati dengan menyajikan foto atau
tampilan layar, sehingga kehadiran seseorang tercatat oleh orang lain
[@surantha2024]. Penelitian yang menambahkan pemeriksaan keaktifan pada
perangkat bergerak berdaya komputasi terbatas memperoleh ketepatan 96 persen
pada subjek hidup, namun hanya 70 persen pada penyajian palsu tingkat ketiga
[@surantha2024]. Angka tersebut memperlihatkan bahwa pemeriksaan keaktifan
mengurangi peluang penyalahgunaan tanpa menutupnya sepenuhnya.

Ukuran yang dipakai untuk menilai sistem semacam ini juga belum seragam.
Penelitian yang melaporkan *false acceptance rate* sebesar 0 persen beserta
*false rejection rate* sekitar 5 persen menyatakan sendiri bahwa penolakan
tersebut muncul pada perubahan pencahayaan dan ekspresi wajah [@ajayi2025].
Pelaporan satu angka tanpa menyebut jumlah identitas yang diuji menyulitkan
pembandingan antarpenelitian.

!tabel: Perbandingan Penelitian Terdahulu | Diolah peneliti, 2026

| Penulis dan Tahun | Metode | Hasil | Perbedaan dengan Penelitian Ini |
|---|---|---|---|
| [@surantha2024] | MobileNetV2, deteksi keaktifan | 96% subjek hidup, 70% penyajian palsu tingkat C | Dijalankan pada papan Raspberry Pi, bukan pada telepon pintar pengguna |
| [@kamil2023] | SVM, deteksi masker | 81,8% pengenalan wajah | Pemrosesan di peladen, memerlukan jaringan |
| [@guaichico2025] | MTCNN dan MobileFaceNet | 98,9% pada data sendiri | Tanpa pemeriksaan keaktifan |
| [@ajayi2025] | HOG dan SVM | FAR 0%, FRR 5% | Jumlah identitas penguji tidak disebutkan |

Berdasarkan uraian di atas, penelitian ini mengusulkan sistem presensi
berbasis pengenalan wajah yang pemeriksaan keaktifannya dijalankan pada
perangkat pengguna, dengan pelaporan ketepatan yang menyebut jumlah identitas
yang diuji.

## B. Rumusan Masalah

Berdasarkan uraian latar belakang masalah di atas, rumusan masalah pada
penelitian ini adalah sebagai berikut.

### 1. Bagaimana merancang sistem presensi berbasis pengenalan wajah yang pemeriksaan keaktifannya dijalankan pada perangkat pengguna?

### 2. Bagaimana ketepatan sistem tersebut diukur sehingga dapat dibandingkan dengan penelitian terdahulu?

## C. Tujuan Penelitian

Sejalan dengan rumusan masalah di atas, penelitian ini bertujuan sebagai
berikut.

### 1. Merancang dan membangun sistem presensi berbasis pengenalan wajah beserta pemeriksaan keaktifan yang berjalan pada perangkat pengguna.

### 2. Mengukur ketepatan sistem tersebut beserta jumlah identitas yang diuji, sehingga hasilnya dapat dibandingkan.

## D. Kutipan dan Ayat

Berikut contoh kutipan langsung, yang memakai gaya kutipan milik templat.

> Pengenalan wajah merupakan salah satu tugas paling penting dalam bidang
> penglihatan komputer, dengan penerapan yang beragam mulai dari keamanan dan
> sistem presensi sampai layanan cerdas.

Berikut contoh baris ayat, yang memakai gaya ayat berarah kanan ke kiri.

~ [AYAT: isi dari mushaf, jangan ditulis dari ingatan]

{{DAFTAR PUSTAKA}}
