# DataKu — E-Modul Interaktif Informatika

![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Kelas](https://img.shields.io/badge/Kelas-VIII%20SMP-1B6CA8)

**Belajar mengolah dan menyajikan data dari HP atau laptop.**

DataKu merupakan e-modul interaktif berbasis web untuk pembelajaran **Penyajian Data Menggunakan Lembar Kerja** pada mata pelajaran Informatika kelas VIII SMP (Fase D). Media ini dikembangkan sebagai produk tugas UAS mata kuliah Teknologi Pembelajaran, berdasarkan proposal pengembangan media dengan model ADDIE.

DataKu membantu peserta didik memahami materi dan berlatih mengolah data secara mandiri melalui simulasi lembar kerja, latihan grafik, kuis, serta umpan balik otomatis. Media ini dapat diakses melalui peramban tanpa instalasi aplikasi dan tanpa database.

## Tujuan Pembelajaran

Setelah menggunakan DataKu, peserta didik diharapkan mampu:

1. Menjelaskan konsep data terstruktur, field, dan record.
2. Mengenali komponen lembar kerja, alamat sel, range, serta memformat tabel.
3. Mengolah data menggunakan rumus, fungsi dasar, dan pengurutan data.
4. Memilih dan membuat grafik sesuai tujuan penyajian data.
5. Menarik kesimpulan berdasarkan data dan menerapkan langkah berpikir komputasional.

## Materi Pembelajaran

| Unit | Materi | Cakupan |
| --- | --- | --- |
| 1 | Data Terstruktur & Lembar Kerja | Data, tabel, field, record, sel, range, input dan format data |
| 2 | Rumus & Fungsi Dasar | Operator hitung, SUM, AVERAGE, MAX, MIN, COUNT, dan pengurutan data |
| 3 | Grafik & Proyek Mini | Grafik batang, garis, lingkaran, interpretasi data, dan berpikir komputasional |

## Fitur Utama

- **Peta Belajar:** tiga unit dengan indikator kemajuan belajar.
- **Materi Interaktif:** 15 segmen materi dengan contoh kontekstual dan cek cepat.
- **Lab Rumus:** delapan misi latihan dengan mini lembar kerja, pemeriksaan rumus, serta petunjuk tiga tingkat.
- **Lab Grafik:** tiga studi kasus untuk memilih grafik, menuliskan alasan, dan melihat pratinjau grafik.
- **Kuis:** lima soal pada setiap unit dan sepuluh soal kuis akhir, disertai skor otomatis dan saran pengulangan materi.
- **Proyek Mini & Refleksi:** latihan menarik kesimpulan berdasarkan data dan refleksi setiap unit.
- **Penyimpanan Kemajuan:** hasil belajar tersimpan di peramban melalui LocalStorage.
- **Pusat Guru:** panduan penggunaan, kunci jawaban, LKPD cetak, dan pengaturan tautan pengiriman hasil.
- **Desain Responsif:** tampilan disesuaikan untuk HP, tablet, dan laptop, dengan maskot Bit sebagai pendamping belajar.

## Teknologi yang Digunakan

| Teknologi | Kegunaan |
| --- | --- |
| HTML5 | Struktur halaman dan materi |
| CSS3 | Desain antarmuka dan tata letak responsif |
| JavaScript | Navigasi, interaksi, evaluator rumus, kuis, dan umpan balik |
| SVG | Visualisasi grafik dan ilustrasi |
| LocalStorage | Penyimpanan progres dan hasil belajar pada perangkat |

## Cara Menjalankan

1. Unduh repository melalui **Code → Download ZIP**, kemudian ekstrak file.
2. Buka file `index.html` menggunakan Google Chrome atau peramban modern lainnya.
3. Pilih **Mulai Belajar**, lalu ikuti alur materi, lab latihan, dan kuis.

Untuk pengembangan, buka folder proyek di Visual Studio Code. Ekstensi Live Server dapat digunakan untuk menjalankan website melalui server lokal.

## Struktur File

```text
DataKu/
├── index.html   # Halaman, desain, materi, dan logika interaktif
└── README.md    # Dokumentasi proyek
```

## Catatan Pengembangan

- Data latihan merupakan data fiktif untuk pembelajaran, bukan data asli peserta didik.
- Simulasi lembar kerja mendukung rumus dan fungsi dasar sesuai cakupan materi, bukan seluruh fitur Microsoft Excel atau Google Sheets.
- Progres tersimpan pada peramban/perangkat yang digunakan, bukan pada server.
- Pengiriman hasil melalui Google Form memerlukan tautan formulir dari guru. Hasil dapat disalin atau diunduh secara manual.
- Pemeriksaan alasan grafik menggunakan kata kunci; jawaban uraian tetap memerlukan penilaian guru. Pusat Guru tidak dilindungi login sehingga media ini bukan sistem ujian formal.
- Implementasi menggunakan SVG sebagai pengganti Chart.js. Validasi ahli dan uji coba lapangan belum dilaporkan dalam paket produk ini.

## Pengembang

| Identitas | Keterangan |
| --- | --- |
| Nama | Akhilla Tjandra Ratri |
| NIM | K3524021 |
| Program Studi | Pendidikan Teknik Informatika dan Komputer |
| Fakultas | Fakultas Keguruan dan Ilmu Pendidikan |
| Universitas | Universitas Sebelas Maret |
| Mata Kuliah | Teknologi Pembelajaran |
| Dosen Pengampu | Aris Budianto, S.T., M.Eng. |
| Tahun | 2026 |

---

**DataKu © 2026 — Dikembangkan untuk keperluan pembelajaran Informatika kelas VIII SMP.**
