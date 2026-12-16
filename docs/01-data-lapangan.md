# 01 · Data Lapangan

**Minggu:** PTS−4 · **Dinilai di:** PTS, kriteria *Pattern & data lapangan* (15 poin, bersama bagian pola di `03`)

> [!TIP]
> **Pilar CT yang dilatih: Pattern Recognition.** Pola hanya bisa ditemukan dari data yang nyata. Minggu ini kamu mengumpulkan bahan mentahnya: kejadian, angka, dan kutipan. Kamu belum menyimpulkan apa-apa; menghitung pola dilakukan di `03`.

## 1. Yang harus ada

Pilih **satu jalur**. Minimum terpenuhi kalau satu jalur lengkap. Dua jalur yang sama-sama setengah jadi (misalnya 2 narasumber dan 10 transaksi) **tidak** memenuhi minimum.

**Jalur A: minimal 3 narasumber**

- [ ] 3 orang berbeda (kode `N1`, `N2`, `N3`) yang benar-benar terlibat dengan jenis UMKM kasusmu: pemilik, karyawan, atau pelanggan tetap.
- [ ] Setiap narasumber menjawab **minimal 5 pertanyaan** tentang kejadian yang sudah terjadi (bukan pendapat atau rencana).
- [ ] Setiap narasumber punya **minimal 1 kutipan langsung**.

**Jalur B: minimal 20 data transaksi**

- [ ] **20 baris** transaksi nyata (kode `T01` sampai `T20`), dari catatan pemilik (dengan izin) atau dari pengamatanmu langsung.
- [ ] Setiap baris punya **minimal 5 kolom** terisi.

**Kedua jalur**

- [ ] Bagian "Sumber dan izin" terisi: dari mana data didapat, bagaimana caranya, dan izin yang diberikan.
- [ ] **Minimal 3 temuan awal**, masing-masing menyebut kode buktinya (misalnya `N2`, `T05`).
- [ ] Tidak ada data pribadi (lihat 2.3).

Data yang dikarang, oleh kamu sendiri atau oleh AI, tidak dihitung. Nilai plus: minimal satu narasumber (Jalur A) adalah **pemilik** UMKM nyata yang sejenis dengan kasusmu, dan izinnya tercatat. Plus ini menaikkan nilai satu tingkat, hanya kalau hitungan polamu di `03` cocok dengan data di file ini.

## 2. Cara mengerjakan

### 2.1 Wawancara singkat: tanya kejadian, bukan pendapat

Pakai tiga aturan dari Rob Fitzpatrick, *The Mom Test* (2013):

1. Bicarakan hidup dan pekerjaan mereka, bukan ide aplikasimu.
2. Tanyakan kejadian spesifik yang sudah terjadi, bukan pendapat atau rencana ke depan.
3. Lebih banyak mendengar daripada bicara.

Orang cenderung menjawab "iya, bagus" kalau ditanya pendapat, supaya sopan. Kejadian nyata lebih sulit dikarang. Bandingkan:

| Pertanyaan buruk (pendapat atau masa depan) | Pertanyaan baik (kejadian nyata) |
|---|---|
| "Bapak butuh aplikasi tiket servis?" | "Kapan terakhir ada jam pelanggan yang tertukar? Ceritakan dari awal." |
| "Janji ambil sering meleset, ya?" | "Minggu lalu, berapa pelanggan yang datang tapi jamnya belum jadi?" |
| "Berapa lama biasanya servis mesin?" | "Jam terakhir yang diservis mesinnya, masuk hari apa dan selesai hari apa?" |
| "Kalau ada aplikasinya, Bapak mau pakai?" | "Sekarang titipan jam dicatat di mana? Boleh saya lihat?" |

Tips praktis:

- 10 sampai 15 menit per narasumber cukup. Siapkan 6 sampai 8 pertanyaan, pakai minimal 5.
- Setiap jawaban yang menarik, susul dengan "Lalu apa yang Bapak/Ibu lakukan?" atau "Itu terjadi berapa kali bulan ini?"
- Catat angka, nama hari, dan kejadian. Jangan mencatat kesimpulanmu sendiri sebagai jawaban.
- Jangan menceritakan ide aplikasimu sampai wawancara selesai.

### 2.2 Mengumpulkan 20 transaksi

1. Tentukan kolom dulu (minimal 5), misalnya waktu, barang atau jasa, jumlah, harga, dan catatan masalah.
2. Ambil 20 transaksi **berturut-turut**, bukan memilih yang menarik saja. Pilihan yang disaring membuat pola palsu.
3. Tulis sumbernya: buku nota pemilik, rekap kasir, atau pengamatan langsung di jam tertentu.

### 2.3 Izin dan privasi

Repo kamu **public**. Siapa pun bisa membacanya.

- Minta izin lisan, jelaskan bahwa data dipakai untuk tugas kuliah dan akan tampil di internet tanpa nama. Tulis hasilnya: `Izin: ya (lisan)`.
- Pakai kode: narasumber `N1`, pelanggan `P-01`, transaksi `T01`.
- **Jangan** menulis nama lengkap, nomor HP, alamat rumah, plat nomor, atau foto wajah. Jangan mengunggah foto nota yang memuat nama atau nomor pelanggan.
- Nama usaha hanya ditulis kalau pemiliknya mengizinkan. Kalau tidak, tulis jenis dan wilayahnya, misalnya "laundry kiloan dekat kampus".

Dasar hukumnya: UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi.

> [!CAUTION]
> **Data pribadi nyata di repo menurunkan nilai.** Kalau nama lengkap, nomor HP, alamat rumah, plat nomor, atau foto wajah narasumber atau pelanggan ada di file mana pun di repo, kriteria *Pattern & data lapangan* di PTS langsung bernilai Kurang. Di PAS, data pribadi nyata di repo atau di video membuat kriteria *Prototipe* langsung Kurang.

### 2.4 Peran AI minggu ini

AI boleh membantu menyusun daftar pertanyaan atau memeriksa apakah pertanyaanmu menanyakan pendapat. AI **tidak boleh** mengarang jawaban atau transaksi. Catat pemakaiannya di `prompt-journal.md`.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto** (kios servis jam kecil; masalahnya: jam pelanggan tertukar dan janji ambil sering meleset). Kasus ini tidak ada di bank kasus. **Data fiktif untuk keperluan pembelajaran.** Contoh ini memakai Jalur B.

**Jalur:** B (transaksi)

**Sumber dan izin:** buku nota Pak Darto, 20 tiket berturut-turut sejak Senin pekan pertama pengamatan. Disalin di kios dengan izin lisan Pak Darto (`Izin: ya (lisan)`). Nama dan nomor HP pelanggan tidak disalin. Hari ditulis sebagai "hari ke-": hari ke-1 = Senin, hari ke-7 = Minggu (kios tutup).

<details>
<summary><b>Lihat 20 baris transaksi contoh</b></summary>

| Kode | Masuk (hari ke-) | Pekerjaan | Ciri jam | Janji ambil (hari ke-) | Selesai (hari ke-) | Biaya (Rp) | Catatan |
|---|---|---|---|---|---|---|---|
| T01 | 1 | Baterai | analog perak, rantai | 1 | 1 | 25.000 | |
| T02 | 1 | Mesin | analog hitam, kulit | 3 | 4 | 150.000 | pelanggan datang hari ke-3, belum jadi |
| T03 | 2 | Tali | digital hitam, karet | 2 | 2 | 35.000 | |
| T04 | 2 | Kaca | analog emas, rantai | 4 | 3 | 60.000 | |
| T05 | 2 | Baterai | digital biru, karet | 2 | 2 | 25.000 | |
| T06 | 3 | Mesin | analog hitam, kulit | 5 | 8 | 150.000 | tertukar dengan T02 |
| T07 | 3 | Baterai | analog putih, kulit | 3 | 3 | 25.000 | |
| T08 | 4 | Kaca | digital hitam, karet | 6 | 5 | 60.000 | |
| T09 | 4 | Baterai | analog perak, rantai | 4 | 4 | 25.000 | |
| T10 | 4 | Tali | analog cokelat, kulit | 4 | 4 | 40.000 | |
| T11 | 5 | Mesin + Kaca | analog perak, rantai | 8 | 10 | 200.000 | pelanggan tanya lewat WA 2 kali |
| T12 | 5 | Baterai | digital hitam, karet | 5 | 5 | 25.000 | |
| T13 | 6 | Kaca | analog emas, kulit | 8 | 8 | 60.000 | |
| T14 | 6 | Baterai | analog hitam, kulit | 6 | 6 | 25.000 | |
| T15 | 8 | Mesin | analog hitam, kulit | 10 | 11 | 150.000 | hampir tertukar dengan T16 |
| T16 | 8 | Kaca | analog hitam, kulit | 10 | 9 | 60.000 | hampir tertukar dengan T15 |
| T17 | 9 | Tali | digital putih, karet | 9 | 9 | 35.000 | |
| T18 | 9 | Baterai | analog emas, rantai | 9 | 9 | 25.000 | |
| T19 | 10 | Mesin | digital hitam, karet | 12 | 13 | 150.000 | |
| T20 | 11 | Baterai | analog perak, kulit | 11 | 11 | 25.000 | |

</details>

**Temuan awal**

| Kode | Temuan | Bukti |
|---|---|---|
| TA1 | Ganti baterai dan ganti tali selalu selesai di hari yang sama dengan hari masuk. | T01, T03, T05, T07, T09, T10, T12, T14, T17, T18, T20 |
| TA2 | Janji ambil yang meleset selalu pekerjaan mesin. | T02, T06, T11, T15, T19 |
| TA3 | Jam yang tertukar atau hampir tertukar sama-sama analog hitam bertali kulit, dan semuanya menginap. | T02, T06, T15, T16 |

Perhatikan: temuan awal hanya menyebut apa yang terlihat. Menghitung dan menyimpulkan baru dilakukan di `03`.

## 4. Cek sebelum commit

- [ ] Satu jalur sudah lengkap: 3 narasumber dengan masing-masing 5 pertanyaan dan 1 kutipan, **atau** 20 baris transaksi dengan 5 kolom.
- [ ] Setiap pertanyaan menanyakan kejadian yang sudah terjadi, bukan pendapat atau rencana.
- [ ] Ada 3 temuan awal dan setiap temuan menyebut kode buktinya.
- [ ] Tidak ada nama lengkap, nomor HP, alamat, plat nomor, atau foto wajah di file ini.
- [ ] Bagian jalur yang tidak dipakai (5.3A atau 5.3B) sudah dihapus.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### 5.1 Jalur yang dipilih

A (narasumber)

### 5.2 Sumber dan izin

Data diperoleh melalui wawancara dan pengamatan langsung di tempat usaha fotocopy & print pada minggu PTS−4, dengan izin lisan dari masing-masing narasumber (`Izin: ya (lisan)`) setelah dijelaskan bahwa data dipakai untuk tugas kuliah dan ditampilkan di repository publik tanpa identitas pribadi.

### 5.3A Narasumber

#### N1

| | |
|---|---|
| Peran | Pemilik / pengelola usaha |
| Hubungan dengan kasus | Mengelola operasional harian usaha fotocopy & print, pengaturan kerja operator, serta stok bahan cetak |
| Cara dan lama | Tatap muka, 15 menit |
| Izin | ya (lisan) |

| No | Pertanyaan | Jawaban ringkas |
|---|---|---|
| 1 | Kapan terakhir terjadi antrean panjang di depan meja layanan, dan pesanan apa saja yang sedang dikerjakan saat itu? | antrean dari mulai jam 18.00 wib sampai jam 20.45 & Print dokumen dan foto dan belanja alat tulis |
| 2 | Dalam seminggu terakhir, berapa kali pesanan cetak atau fotokopi molor dari perkiraan waktu yang sempat disebut ke pelanggan? | Keterlambatan Pesanan tidak sering, bisa terlambat kalau stok bahan bakunya tiba tiba habis & penyebabnya stok habis dan mesin eror atau rusak dan pesanan pelanggan lain numpuk |
| 3 | Kapan terakhir kali stok kertas atau tinta/toner menipis mendadak saat pesanan sedang berjalan? | Stok menipis tidak pada tanggal 5 desember 2026, & dampaknya pelanggan kecewa yang sudah datang ke toko |
| 4 | Bagaimana urutan pengerjaan pesanan ketika ada pelanggan fotokopi lembaran dan pesanan cetak/edit/jilid masuk bersamaan? | langkah nyata yang dilakukan yaitu kami tetap menyambut secara bersamaan semua, melihat yang dan tetap kami duluan yang pertama datang, misalkan yang pertama datang itu lama proses pengerjaan, kami izin dulu kepelanggannya supaya bisa menunggu dulu dan kami langsung layanin pelanggan berikutnya. |
| 5 | Kapan terakhir terjadi kesalahan cetak, salah jumlah salinan, atau file pesanan yang perlu dicek ulang sebelum dicetak? | terjadi kesalahan Fotocopy dokumen, yang seharusnya kertas yang dipakai F4, malah yang digunakan ukuran A4, Jadi hasil dokumennya kepotong semua & cara mengatasinya saat itu: kami selalu mengedepankan kepuasan pelanggan, jadi tetap harus diganti tau di copy ulang |

Kutipan langsung: "kadang ada pesanan molor kalau stok kertas tiba‑tiba habis atau mesin error. Kalau lagi numpuk pesanan pelanggan juga suka telat"

#### N2

| | |
|---|---|
| Peran | Operator / penjaga toko |
| Hubungan dengan kasus | Menjalankan mesin fotokopi/printer, menerima file/dokumen pelanggan, dan melayani antrean di kasir/meja |
| Cara dan lama | Tatap muka, 12 menit |
| Izin | ya (lisan) |

| No | Pertanyaan | Jawaban ringkas |
|---|---|---|
| 1 | Pada jam berapa saja di hari kerja terakhir antrean pelanggan paling sering menumpuk? | jam antrean dari jam 8 pagi buka toko sampai jam 10  dan kembali lagi antrean di jam 6 sore sampai jam 9 malam sampai tutup & kondisi antrean: pelanggan pada menunggu |
| 2 | Pesanan jenis apa yang paling sering membuat antrean di belakangnya ikut menunggu lebih lama kemarin/minggu lalu? | layanan Cetak foto & alasan waktu prosesnya lamanya karna harus di edit dulu fotonya  |
| 3 | Kapan terakhir ada pelanggan yang menanyakan status atau waktu selesai pesanannya karena belum beres? | kejadiannya ada beberapa minggu lalu, pesannya fotocopy buku cetak & respons saat itu, tetap kami duluann permohonan maaf dan dikasih tau alasannya kenapa bisa telat, kadang telatnya karna waktu tidak memadai dan banyak pesanan lain |
| 4 | Bagaimana catatan pesanan titipan atau pesanan yang ditinggal dikumpulkan saat operator sedang sibuk melayani? | Penanda pesanan klo ditinggalkan, saya pakai notes atau kertas yang sudah saya potong kecil kecil buat nulis titipan Pelanggan tersebut |
| 5 | Kapan terakhir kali kehabisan atau perlu mengganti kertas/tinta di tengah antrean? | kejadianya waktu malam hari, toner di mesin fotocopy kehabisan & dampaknya pelanggan pada kecewa |

Kutipan langsung: "jam antrean dari jam 8 pagi buka toko sampai jam 10 dan kembali lagi antrean di jam 6 sore sampai jam 9 malam sampai tutup & kondisi antrean: pelanggan pada menunggu"

#### N3

| | |
|---|---|
| Peran | Pelanggan tetap |
| Hubungan dengan kasus | Sering menggunakan jasa fotocopy dan cetak dokumen sehingga mengalami langsung antrean dan pengambilan pesanan |
| Cara dan lama | Tatap muka, 10 menit |
| Izin | ya (lisan) |

| No | Pertanyaan | Jawaban ringkas |
|---|---|---|
| 1 | Kapan terakhir kali Anda datang untuk fotokopi atau cetak dan harus menunggu antrean sebelum dilayani? | waktu kejadian di malam senin & lama menunggu pelanggan lain sudah duluan antrian |
| 2 | Pada kunjungan terakhir ketika pesanan perlu ditunggu atau ditinggal, bagaimana kejelasan perkiraan waktu selesainya? | pesanan saya pas waktu saya tunggu, mereka kasih tau alasan apa penyebab lama nunggu|
| 3 | Pernahkah Anda datang kembali untuk mengambil pesanan tetapi ternyata belum selesai atau belum dikerjakan? Ceritakan kejadiannya. | pernah terjadi waktu di asaat ramai & yang terjadi saat itu, mereka langsung bergegas membuatnya tau mencetaknya|
| 4 | Jenis layanan apa yang paling sering Anda minta saat datang ke tempat fotocopy & print dalam sebulan terakhir? | jenis layanan yaitu ngeprint dokumen, bisa 5 kali dalam seminggu |
| 5 | Kapan terakhir kali Anda harus menunggu lebih lama karena ada pesanan lain yang sedang berjalan? | tanggal 5 desember kemarin pesanan pelanggan lain banyak jadi agak menunggu |

Kutipan langsung: "Waktu itu malam Senin, saya datang dan harus nunggu karena pelanggan lain sudah duluan antre"

### 5.4 Temuan awal

| Kode | Temuan | Bukti |
|---|---|---|
| TA1 | Penumpukan antrean pada jam sibuk berkaitan dengan masuknya pesanan yang membutuhkan waktu pengerjaan lebih lama/berbeda alurnya saat pelanggan lain menunggu. | N1, N2, N3 |
| TA2 | Ketidakpastian estimasi waktu selesai memicu pelanggan menunggu lebih lama atau menanyakan kembali status pesanannya. | N1, N2, N3 |
| TA3 | Kesiapan bahan cetak (kertas/tinta) dan pencatatan pesanan memengaruhi kelancaran proses saat jam ramai. | N1, N2 |