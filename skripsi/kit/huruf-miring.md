---
last_used: 2026-11-30
---
# Huruf miring untuk istilah asing

Pedoman KTI menuntut istilah bahasa asing dicetak miring. Dua arah
kesalahannya **sama beratnya**: istilah asing yang tegak, dan kata Indonesia
atau nama diri yang justru dimiringkan.

## Yang dimiringkan

- Istilah teknis bahasa asing yang belum terserap: *embedding*, *spoofing*,
  *liveness detection*, *cosine similarity*, *equal error rate*, *yaw*,
  *pitch*, *prototyping*, *subset*, *d-prime*, *presentation attack*,
  *informed consent*, *low-fidelity*.
- Nama jenis atau konsep dari pustaka asing: *goal-based agent*,
  *model-based reflex*, *simple reflex agent*, *learning agent*.
- Judul rujukan berbahasa asing, di badan naskah maupun di dalam tabel.
- Pengenal di dalam kode: nama fungsi, nama berkas, nama direktori
  (*useFaceQualityGate*, *LKHScreen.tsx*, *hooks*, *utils*, *components*).
  Seragamkan: entah semuanya miring, entah semuanya tegak. Setengah-setengah
  yang paling kelihatan.
- Istilah asing yang kebetulan serupa kata Indonesia, supaya maknanya
  terpisah. Contoh: *modal* dalam arti jendela antarmuka dimiringkan, sebab
  "modal" juga kata Indonesia yang berarti uang pokok.

## Yang tetap tegak

- **Nama merek dan nama produk**: iOS, iPhone, macOS, Android, React Native,
  TensorFlow Lite, Google ML Kit, Expo, Word.
- **Nama antarmuka pemrograman**: Geolocation API, MediaDevices API. Ini nama
  diri, bukan istilah.
- **Singkatan dan akronim**: CNN, LPQ, FAR, FRR, API, KKN, LKH. Bentuk
  panjangnya boleh miring, singkatannya tidak.
- **Istilah yang sudah terserap** ke dalam bahasa Indonesia: token, data,
  sistem, aplikasi, server, digital, format, standar. Rujukannya KBBI — kalau
  ada entrinya, ia kata Indonesia dan tidak dimiringkan.
- **Nama orang**, termasuk di dalam sitasi.
- **Tanda baca dan penghubung antarbagian** pada daftar: koma, " dan ", tanda
  kurung. Perangkap yang sering kena — memiringkan satu istilah secara borongan
  ikut memiringkan koma dan kata "dan" di sekitarnya, dan itu kelihatan di
  hasil cetak.

## Kasus ambang yang sudah diputuskan

Catat setiap keputusan, sebab tanpa catatan ia akan ditanyakan ulang dan
dibolak-balik. Yang sudah final pada naskah ini:

| Istilah | Keputusan | Alasan |
|---|---|---|
| *modal* | miring | memisahkannya dari kata Indonesia "modal" |
| *tab* | miring | istilah antarmuka, bukan kata Indonesia |
| token | tegak | telah lazim dalam bahasa Indonesia |
| Geolocation API | tegak | nama antarmuka, nama diri |
| celah penelitian (research gap) | istilah baku, jangan diubah | lihat `gaya-bahasa.md` |
| judul penelitian di dalam tanda kutip | tegak seluruhnya | memiringkan sebagian judul lebih buruk daripada seluruhnya tegak |
| sub-loop | tegak | memiringkan sebagian kata berimbuhan salah |

## Daftar pustaka dikecualikan

Aturan di daftar pustaka berbeda — judul jurnal di sana memang dimiringkan
menurut gaya sitasinya. `periksa.py` berhenti di paragraf `DAFTAR PUSTAKA` dan
tidak melaporkan apa pun sesudahnya.

## Apa yang dapat dan tidak dapat dideteksi otomatis

`periksa.py --bagian miring` bekerja dengan **membandingkan**: ia mengumpulkan
setiap frasa yang pernah dimiringkan di badan naskah, lalu mencari kemunculan
frasa yang sama yang masih tegak.

Karena itu ia **tidak dapat** menemukan istilah asing yang belum pernah
dimiringkan satu kali pun. Tidak ada pembanding, tidak ada temuan. Untuk itu
naskahnya harus dibaca, dan yang paling sering terlewat adalah: judul rujukan
berbahasa Inggris di dalam tabel penelitian terdahulu, keterangan gambar, dan
teks yang **baru ditambahkan sesudah** penyapuan huruf miring terakhir.

Kejadian nyata: satu kalimat yang disisipkan pada revisi ke-33 memuat "sudut
yaw" tegak, padahal *yaw* dimiringkan tiga kali di tempat lain. Penyapuannya
terjadi pada revisi ke-29, empat revisi sebelumnya. **Setiap kali menambah
teks, jalankan ulang pemeriksaan huruf miring.**

## Kolom gaya pada laporan

Laporan menampilkan nama gaya paragraf di sebelah tiap temuan. Itu untuk
penyaringan cepat: judul subbab, keterangan gambar, dan judul rujukan
berbahasa Indonesia di dalam tabel lazimnya memang tidak dimiringkan, jadi
temuan pada gaya semacam itu sering sah. Yang harus diperbaiki adalah
kemunculan pada gaya paragraf badan naskah — pada templat PKTI UIN Alauddin
namanya `3Paragraf`.

## Mencatat keputusan

`pengecualian-miring.txt`, satu istilah per baris, `#` untuk komentar. Istilah
di situ dilewati sepenuhnya oleh pemeriksaan:

```bash
python periksa.py naskah.docx --abai ../pengecualian-miring.txt
```

## Cara menerapkannya

Lewat `sunting.py`, bukan dengan tangan:

```json
{
  "miring": {"173": ["yaw"], "278": ["yaw", "pitch", "embedding"]},
  "tegak":  {"86": ["Geolocation API", "MediaDevices API", ", "]}
}
```

`atur_miring()` bekerja **per karakter**, bukan per run, lalu memecah run hanya
pada batas yang benar-benar berubah. Dengan begitu frasa yang terpecah
antarrun tetap tertangani, format lain pada run itu terjaga, dan `<w:i/>`
disisipkan pada posisi yang benar menurut skema. Jangan menyusun `<w:rPr>`
dengan tangan — urutan anaknya dikunci, lihat `bedah-ooxml.md`.

Perhatikan entri `", "` pada contoh di atas: itu bukan salah tulis. Memiringkan
satu daftar istilah secara borongan ikut memiringkan pemisahnya, dan
mengembalikan pemisah itu menjadi tegak memerlukan sasarannya sendiri.
