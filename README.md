# Fotocopy & Print: Antrean & Pencatatan Layanan Cetak

## 1. Identitas

Repo ini harus **Public** dengan nama `ct-umkm-<NIM>`, supaya dosen bisa membukanya tanpa undangan. Nama lengkap tidak perlu ditulis di sini karena sudah ada di Edlink.

| | |
|---|---|
| NIM | 23120110027 |
| Nama panggilan (opsional) | Hapinus |
| Repo | https://github.com/hapinusw-collab/ct-umkm-23120110027 |

## 2. Kasus

Salin dari bank studi kasus, lalu tulis ulang masalahnya dengan kalimatmu sendiri.

| | |
|---|---|
| Nomor kasus | Fotocopy & Print |
| Jenis UMKM | Fotocopy & Print |
| Kelompok kasus | Antrean, layanan cetak, dan pencatatan transaksi/stok |
| Masalah utama (bank kasus) | Layanan fotokopi, cetak dokumen/foto, penjilidan, laminating, dan penjualan perlengkapan cetak sering mengalami penumpukan antrean, perbedaan waktu proses tiap layanan, serta pencatatan pesanan dan bahan baku yang kurang rapi. |
| Masalah utama (kalimatku) | Pelanggan dan kasir/operator dirugikan karena antrean menumpuk dan estimasi selesai tidak jelas terutama pada jam sibuk saat berbagai jenis pesanan cetak dan fotokopi datang bersamaan. |
| Tantangan Bonus | Estimasi waktu selesai otomatis berdasarkan jenis layanan dan jumlah halaman/salinan serta peringatan stok menipis untuk kertas dan tinta/toner. |

## 3. Data lapangan: rencana dan realisasi

Pilih satu jalur: **minimal 3 narasumber** atau **minimal 20 data transaksi**. Detail dan contoh ada di [`docs/01-data-lapangan.md`](docs/01-data-lapangan.md).

Jalur yang saya pilih: narasumber

| Kode | Siapa (peran, tanpa nama) | Hubungan dengan kasus | Rencana (cara, minggu) | Realisasi |
|---|---|---|---|---|
| N1 | Operator / penjaga toko fotocopy & print | Pelaku utama operasional dan antrean harian | Wawancara & observasi langsung, PTS-4 | `<isi: belum / selesai, lihat docs/01>` |
| N2 | Pelanggan cetak & fotokopi reguler | Pengguna layanan yang terdampak antrean dan waktu tunggu | Wawancara singkat di lokasi, PTS-4 | `<isi: realisasi>` |
| N3 | Pengelola usaha fotocopy & print | Penanggung jawab alur kerja, harga, dan stok bahan | Wawancara terstruktur, PTS-4 | `<isi: realisasi>` |

Kalau memilih jalur transaksi, isi satu baris saja: kode `T`, sumber catatan (misalnya buku nota pemilik), rencana pengambilan, realisasi.

## 4. Tautan

| | |
|---|---|
| Aplikasi live (Netlify) | `<isi saat PAS−6: https://nama-situs.netlify.app>` |
| Video demo (maksimal 3 menit) | `<isi saat PAS−1: link YouTube unlisted atau Google Drive>` |
| Timestamp video per FW | `<isi saat PAS−1: menit:detik saat setiap FW mulai tampil, misalnya FW1 0:10, FW2 0:45, FW3 1:30, Bonus 2:20>` |
| Rilis PTS | tag `v-pts` di menu **Releases** repo ini |
| Rilis PAS | tag `v-pas` di menu **Releases** repo ini |

**Link live harus berasal dari situs Netlify yang terhubung ke repo ini** (di dasbor Netlify: **Import from Git**, lalu **GitHub → Connect**, pilih repo ini; build command dikosongkan, publish directory diisi root `.`; nama menu bisa sedikit berbeda). Dengan cara ini setiap push otomatis memperbarui situs, kecuali push yang hanya mengubah `docs/` atau `README.md` (aturan hemat kredit di bawah), sehingga kode di link live selalu sama dengan kode di repo. Unggah manual (drag and drop folder) hanya untuk keadaan darurat, dan beri tahu dosen kalau terpaksa memakainya.

**Link live harus bisa dibuka tanpa login.** Situs Netlify baru bisa berstatus privat: hanya pemilik akun yang bisa membukanya. Setelah situs tayang, tekan **Make public** di pengaturan situs Netlify, lalu buka link live di jendela samaran browser. Halaman aplikasi harus langsung tampil, bukan halaman login Netlify. Di Netlify baru, pengaturannya ada di **Manage → General → Visitor access → Project visibility → Edit visibility → Public → Save**.

**Hemat kredit Netlify.** Paket gratis Netlify memberi kredit yang cukup untuk sekitar 20 deploy produksi per bulan. Kalau kredit habis, situsmu berhenti tampil sampai bulan berikutnya. `netlify.toml` di repo ini sudah mengatur agar commit yang hanya mengubah `docs/` atau `README.md` tidak memicu deploy. Commit sesering apa pun, tetapi **push sekali di akhir setiap sesi kerja**, bukan setiap commit. Sisa kredit terlihat di pojok kiri atas dasbor Netlify.

Cara membuat rilis: buka repo di github.com, klik **Create a new release** di kolom kanan (kalau sudah pernah ada rilis: **Releases**, lalu **Draft a new release**). Di kotak tag ketik `v-pts` (atau `v-pas`), pilih **Create new tag**, isi judul, lalu klik **Publish release**. Rilis menyimpan keadaan repo saat itu; dosen menilai isi repo pada tag tersebut.

> [!IMPORTANT]
> **Setelah `v-pas` dibuat, jangan push sampai tanya jawab selesai. Dosen menilai commit `v-pas`.** Saat tanya jawab kamu membuka **Activity → Deploys** di Netlify dan menunjukkan deploy yang tayang beserta hash commit-nya. Itu deploy dari commit terakhirmu yang mengubah sesuatu di luar `docs/` dan `README.md`; commit sesudahnya yang hanya mengubah `docs/` atau `README.md` memang tidak di-deploy.

## 5. Fitur Wajib

Salin Fitur Wajib dari bank kasus **apa adanya**: setiap butir yang dipisah koma di kolom Fitur Wajib menjadi satu FW (FW1, FW2, dan seterusnya), dengan urutan yang sama. Koma di dalam tanda kurung bukan pemisah, karena isi kurung adalah rincian butir itu. Label sebelum titik dua (misalnya "POS sederhana:") adalah judul, jadi hitung butirnya sesudah titik dua. Tanda `+`, `&`, dan `/` menyambung bagian dari butir yang sama. Jangan memecah satu butir menjadi beberapa FW, dan jangan menggabungkan butir. Kode FW yang sama dipakai di semua file `docs/`. Perbarui status setiap kali kamu commit.

Status: **Belum** · **Sedang dikerjakan** · **Selesai** (berjalan di link live) · **Teruji** (lulus kasus uji di `docs/05-testing.md`).

- [ ] **FW1** `<isi: butir pertama Fitur Wajib>` · Status: `Belum` · Kasus uji: `(diisi PAS−2)`
- [ ] **FW2** `<isi: butir kedua>` · Status: `Belum` · Kasus uji: `(diisi PAS−2)`
- [ ] **FW3** `<isi: butir ketiga>` · Status: `Belum` · Kasus uji: `(diisi PAS−2)`
- [ ] **Bonus** `<isi: Tantangan Bonus, opsional>` · Status: `Belum` · Kasus uji: `(diisi PAS−2)`

Jumlah baris FW mengikuti jumlah butir di bank kasus; tambah atau hapus baris kalau jumlahnya bukan tiga. Tantangan Bonus opsional: menambah nilai PAS sampai 10 poin, dengan nilai akhir PAS maksimal 100. Bonus hanya dihitung kalau semua FW berjalan di link live. Centang kotak `[x]` hanya kalau status sudah **Teruji**, lalu ganti `(diisi PAS−2)` dengan kode kasus ujinya, misalnya `U01, U04`.

Contoh satu baris yang sudah selesai (kasus netral, bukan dari bank kasus). Hapus contoh ini setelah kamu paham formatnya:

- [x] **FW1** Tiket servis bernomor · Status: `Teruji` · Kasus uji: `U01, U06`

## 6. Cara menjalankan di komputer sendiri

Aplikasi ini web statis (HTML, CSS, JavaScript), tanpa backend dan tanpa build. Cara membuka repo di VS Code dan menyalakan Live Server ada di PDF **Panduan Mahasiswa**, lengkap dengan gambar. Ringkasnya:

1. Buka folder repo di **VS Code**.
2. Pasang ekstensi **Live Server** (penerbit: Ritwick Dey) dari panel Extensions.
3. Klik kanan `index.html`, pilih **Open with Live Server**. Browser terbuka di alamat `http://127.0.0.1:5500`.

Versi terminal (kalau Node.js sudah terpasang):

```bash
npx serve .