# AI Prompt Journal

**Minggu:** sepanjang proyek, dari kickoff sampai PAS · **Dinilai di:** PTS, kriteria *AI Prompt Journal* (30 poin) dan PAS, kriteria *AI Prompt Journal lanjutan* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Evaluation**, ditambah pilar apa pun yang sedang kamu kerjakan saat bertanya ke AI. AI boleh dipakai sebebasnya. Nilaimu datang dari **menemukan dan membuktikan** kesalahannya, bukan dari seberapa sering kamu bertanya.

## 1. Yang harus ada

**Sampai PTS (rilis `v-pts`)**

- [ ] **Minimal 5 entri**, termasuk **minimal 3 kesalahan AI** yang ditemukan dan dikoreksi dengan bukti (aturannya di bawah).

**Sampai PAS (rilis `v-pas`)**

- [ ] **Minimal 3 entri baru** setelah rilis `v-pts`, termasuk **minimal 1 kesalahan AI baru** yang ditemukan dan dikoreksi dengan bukti.

**Setiap entri** memuat tujuh bagian ini, dengan urutan ini: **Tanggal · Tujuan · Prompt · Ringkasan jawaban AI · Penilaian saya · Koreksi & alasan · Pilar CT.**

**Satu entri dihitung sebagai "kesalahan AI dikoreksi"** kalau memenuhi ketiganya:

1. Penilaian saya: `salah` atau `kurang`.
2. Koreksi & alasan menulis **jawaban yang benar** dan **bukti pemeriksaan** yang bisa diulang orang lain: output kode yang kamu jalankan, kode baris data dari `01` (misalnya T05), uji tangan, atau jawaban narasumber.
3. Koreksi itu **dipakai**: sebut file atau commit tempat hasil koreksinya ada.

Penilaian `salah` atau `kurang` tanpa bukti tidak dihitung sebagai kesalahan AI. Dosen boleh menanyakan entri mana pun saat tanya jawab PAS, jadi tulis hanya yang benar-benar kamu alami dan pahami.

Anjuran (tidak dinilai sebagai minimum): sebarkan entri PTS ke minimal 3 pilar CT berbeda, supaya AI dipakai di setiap tahap blueprint, bukan hanya untuk kode.

## 2. Cara mengerjakan

1. **Tulis entri saat itu juga**, bukan di akhir minggu. Prompt dan jawabannya cepat terlupa.
2. **Salin prompt persis** seperti yang kamu kirim. Sebut nama tool AI-nya di awal. Prompt yang sangat panjang boleh dipotong dengan `[...]`, asal bagian pentingnya tetap ada.
3. **Ringkas jawaban AI** dengan kalimatmu sendiri, maksimal 5 kalimat. Kode boleh ditempel kalau pendek.
4. **Periksa sebelum menilai.** Jalankan kodenya, hitung ulang dari datamu, atau telusuri pseudocode-nya dengan satu contoh. Jangan menilai `benar` hanya karena jawabannya terdengar meyakinkan.
5. **Pilih satu pilar CT** yang paling dilatih di entri itu: Decomposition, Pattern Recognition, Abstraction, Algorithm Design, atau Evaluation.
6. Isi tabel rekap di bagian 5 setiap kali menambah entri.

Kesalahan AI yang sering ditemukan mahasiswa:

- Salah menghitung dari tabel yang ditempel ("7 dari 20", padahal 5).
- Mengarang jawaban narasumber atau data yang terdengar masuk akal.
- Flowchart dengan keputusan yang hanya punya satu cabang, atau cabang tanpa label.
- Memakai nama atribut yang tidak ada di model datamu.
- Kode yang lulus untuk contoh biasa tetapi gagal di kasus tepi: input kosong, data dihapus, hari libur.
- Menyebut sumber atau angka statistik yang tidak bisa dicek.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini adalah satu entri fase PTS. Kesalahan AI-nya halus: kodenya berjalan tanpa error dan lulus untuk contoh biasa.

### J03 · Nomor tiket otomatis untuk FW1

**Tanggal:** `<tanggal sesi kerja>`, minggu PTS−1

**Tujuan:** Mendapatkan cara membuat nomor tiket berikutnya untuk FW1, lalu menuliskannya di pseudocode FW1.

**Prompt:**

> (tool AI: `<nama tool>`) Saya membuat aplikasi tiket servis jam untuk kios kecil. Data tiket disimpan di localStorage sebagai array objek dengan atribut noTiket, panggilan, ciriJam. Buatkan fungsi JavaScript buatNoTiket(daftarTiket) yang menghasilkan nomor tiket berikutnya dengan format D-001, D-002, dan seterusnya. Nomor tiket tidak boleh dipakai ulang.

**Ringkasan jawaban AI:** AI memberi fungsi yang mengambil panjang daftar tiket, menambah 1, lalu menambahkan nol di depan. Menurut AI, nomornya "selalu bertambah sehingga tidak akan dipakai ulang".

```js
function buatNoTiket(daftarTiket) {
  const urut = daftarTiket.length + 1;
  return "D-" + String(urut).padStart(3, "0");
}
```

**Penilaian saya:** salah

**Koreksi & alasan:**

Nomor hanya bertambah selama tidak ada tiket yang dihapus. Saya menyalin fungsi dari AI ke file `uji-tiket.js`, menambahkan tiga baris di bawah ini (satu tiket dihapus), lalu menjalankan `node uji-tiket.js`:

```js
let daftar = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];
daftar = daftar.filter((t) => t.noTiket !== "D-002"); // D-002 dihapus (salah input)
console.log(buatNoTiket(daftar)); // nomor baru
```

Output: `D-003`. Nomor itu sudah dipakai jam lain. Di kios, label kertas D-003 masih terikat di jam lama, jadi dua jam berlabel sama: persis masalah jam tertukar di pola P3.

Ada dua cara memperbaiki, dan masing-masing sendirian masih bolong:

- "Nomor terbesar di data + 1": kalau tiket terakhir (D-003) yang dihapus, nomor D-003 keluar lagi.
- Penghitung `nomorTerakhir` yang hanya naik: kalau cadangan JSON diimpor di HP lain, penghitung di HP itu masih 0, jadi nomor D-001 keluar lagi padahal sudah ada di data.

Koreksinya memakai keduanya: nomor baru = yang terbesar di antara `nomorTerakhir` dan nomor di data, ditambah 1. `nomorTerakhir` disimpan di koleksi data yang sama (misalnya koleksi `pengaturan`), supaya ikut terekspor. Saya menjalankan `node koreksi-tiket.js`:

```js
const assert = require("node:assert");

// Versi koreksi: lanjut dari yang terbesar di antara penghitung dan nomor yang ada di data
function nomorDari(noTiket) {
  return Number(noTiket.slice(2)); // "D-017" menjadi 17
}

function buatNoTiket(daftarTiket, nomorTerakhir) {
  let terbesar = nomorTerakhir;
  for (const t of daftarTiket) {
    terbesar = Math.max(terbesar, nomorDari(t.noTiket));
  }
  const urut = terbesar + 1;
  return { noTiket: "D-" + String(urut).padStart(3, "0"), nomorTerakhir: urut };
}

const tiga = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];

// 1. D-002 dihapus
let daftar = tiga.filter((t) => t.noTiket !== "D-002");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 2. Tiket terakhir (D-003) dihapus: nomor D-003 tidak boleh keluar lagi
daftar = tiga.filter((t) => t.noTiket !== "D-003");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 3. Cadangan diimpor di HP lain: penghitung di HP itu masih 0
assert.strictEqual(buatNoTiket(tiga, 0).noTiket, "D-004");

// 4. Lewat 999
assert.strictEqual(buatNoTiket([{ noTiket: "D-999" }], 999).noTiket, "D-1000");
assert.strictEqual(buatNoTiket([{ noTiket: "D-1000" }], 0).noTiket, "D-1001");

console.log("semua uji lulus");
```

Output: `semua uji lulus`. Keempat uji mewakili hapus di tengah, hapus tiket terakhir, impor di HP lain, dan nomor di atas 999. Koreksi ini dipakai di pseudocode FW1 (`04-algorithm.md`) dan menjadi kasus uji U01 di `05-testing.md`.

**Pilar CT:** Evaluation

## 4. Cek sebelum commit

- [ ] Setiap entri punya ketujuh bagian, dengan prompt yang disalin persis.
- [ ] Setiap penilaian `salah` atau `kurang` punya bukti pemeriksaan yang bisa diulang dan menyebut file atau commit tempat koreksinya dipakai.
- [ ] Tabel rekap sesuai dengan isi entri.
- [ ] Menjelang PTS: minimal 5 entri, termasuk 3 kesalahan AI dikoreksi. Menjelang PAS: minimal 3 entri baru, termasuk 1 kesalahan AI baru.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### Rekap

| Fase | Jumlah entri | Kesalahan AI dikoreksi (kode entri) | Pilar CT yang tercakup |
|---|---|---|---|
| PTS | 5 | J01, J03, J04 | Pattern Recognition, Evaluation, Algorithm Design |
| PAS | - | - | - |

### Fase PTS

#### J01 · Menyusun draf awal data lapangan Jalur A

**Tanggal:** 16 Desember 2026, minggu PTS−4

**Tujuan:** Menyusun kerangka isian Jalur A (3 narasumber, 5 pertanyaan kejadian nyata, 1 kutipan langsung, dan temuan awal) untuk file `docs/01-data-lapangan.md`.

**Prompt:**

> (tool AI: Gemini) Buka file docs/01-data-lapangan.md di panel Explorer (di dalam folder docs/). Susun isi data lapangan untuk kasus Fotocopy & Print (3 narasumber dengan masing-masing 5 pertanyaan kejadian nyata dan 1 kutipan langsung, bagian "Sumber dan izin", serta 3 temuan awal dengan kode buktinya—dan tanpa data pribadi nyata seperti nama lengkap, nomor HP, atau alamat).

**Ringkasan jawaban AI:** AI memberikan langkah membuka file di Explorer, aturan privasi dan larangan mengarang data, serta draf struktur bagian 5 pada `docs/01-data-lapangan.md` untuk Jalur A dengan bagian 5.3B Transaksi dihapus.

**Penilaian saya:** kurang

**Koreksi & alasan:** Draf awal menyertakan placeholder `(ganti dengan ...)` pada jawaban ringkas dan kutipan langsung karena AI tidak memiliki akses ke kejadian nyata di lapangan. Saya mengisi jawaban ringkas dan kutipan langsung berdasarkan fakta kejadian nyata `N1`, `N2`, dan `N3` serta merapikan isiannya di file `docs/01-data-lapangan.md`.

**Pilar CT:** Pattern Recognition

#### J02 · Memastikan bagian mana di 01-data-lapangan.md yang wajib diisi

**Tanggal:** 16 Desember 2026, minggu PTS−4

**Tujuan:** Memastikan bagian mana saja di `docs/01-data-lapangan.md` yang perlu diubah dan diisi agar sesuai ketentuan penilaian.

**Prompt:**

> (tool AI: Gemini) baik, tolong kasih tau saya bagian mana yang perlu saya rubah di codingan 01-data-lapangan

**Ringkasan jawaban AI:** AI menjelaskan bahwa perubahan difokuskan pada bagian `5. Isianmu` (`5.1`, `5.2`, `5.3A`, `5.4`), menghapus `5.3B Transaksi`, serta memastikan tidak ada tanda placeholder maupun data pribadi.

**Penilaian saya:** benar

**Koreksi & alasan:** Penjelasan sesuai dengan struktur template `docs/01-data-lapangan.md` bagian 1, 2.3, 4, dan 5, dan dipakai sebagai acuan saat mengisi `docs/01-data-lapangan.md`.

**Pilar CT:** Evaluation

#### J03 · Memeriksa aturan perbedaan jawaban antar narasumber N1, N2, dan N3

**Tanggal:** 16 Desember 2026, minggu PTS−4

**Tujuan:** Memastikan apakah jawaban antar narasumber (`N1`, `N2`, `N3`) boleh disamakan saat melengkapi `docs/01-data-lapangan.md`.

**Prompt:**

> (tool AI: Gemini) APAKAH BOLEH SAMA JAWABANANYA

**Ringkasan jawaban AI:** AI menjawab bahwa jawaban antar narasumber tidak boleh disamakan karena harus berasal dari 3 orang berbeda, data yang disamakan/dikarang tidak dihitung, dan sudut pandang pemilik, operator, serta pelanggan tetap berbeda.

**Penilaian saya:** kurang

**Koreksi & alasan:** Penjelasan larangan menyamakan jawaban sudah tepat, tetapi draf awal sebelumnya sempat memberi contoh temuan awal yang sama persis (`N1, N2, N3`) untuk beberapa baris. Saya memeriksa ulang isian `N1`, `N2`, dan `N3` di `docs/01-data-lapangan.md` agar masing-masing memuat kejadian dan kutipan langsung yang berbeda sesuai peran dan buktinya.

**Pilar CT:** Evaluation

#### J04 · Menentukan langkah lanjutan setelah mengisi N1, N2, dan N3

**Tanggal:** 16 Desember 2026, minggu PTS−4

**Tujuan:** Mengetahui urutan langkah setelah data `N1`, `N2`, dan `N3` diisi sebelum melakukan *commit* dan *push* ke GitHub.

**Prompt:**

> (tool AI: Gemini) sesudah saya isi n1 n2 n3 apa langkah selanjutnya?

**Ringkasan jawaban AI:** AI mengurutkan langkah menghapus bagian `5.3B Transaksi`, mengisi `5.4 Temuan awal`, memeriksa tidak ada data pribadi, mengisi `docs/prompt-journal.md`, lalu *commit* dan *push* lewat Source Control VS Code.

**Penilaian saya:** kurang

**Koreksi & alasan:** Urutan langkah kerja dan *commit/push* sudah benar, tetapi poin penghapusan `5.3B Transaksi` berulang pada draf yang sudah tidak memuat blok `5.3B` tersebut. Bukti pemeriksaannya terlihat langsung pada isi `docs/01-data-lapangan.md` yang sudah tidak memiliki bagian `5.3B Transaksi`, dan alurnya dipakai untuk menyelesaikan `docs/01-data-lapangan.md` serta `docs/prompt-journal.md`.

**Pilar CT:** Algorithm Design

#### J05 · Memeriksa kualitas isian final 01-data-lapangan.md sebelum commit

**Tanggal:** 16 Desember 2026, minggu PTS−4

**Tujuan:** Mengecek kelengkapan dan ketepatan isi `docs/01-data-lapangan.md` sebelum disimpan dan di-*commit*.

**Prompt:**

> (tool AI: Gemini) ini isi codingannya, gk ada 5.3b

**Ringkasan jawaban AI:** AI menilai Jalur A sudah lengkap, bagian `5.3B` tidak ada, dan tidak ada data pribadi, lalu menyoroti kutipan `N2` yang menyalin ulang jawaban no. 1, typo/ejaan, serta konsistensi tanggal antara `5.2` dan jawaban `N1`/`N3`.

**Penilaian saya:** benar

**Koreksi & alasan:** Temuan AI mengenai duplikasi kutipan `N2`, typo seperti `fotocopoy` dan `asaat`, serta perbedaan keterangan waktu `minggu PTS−4` dengan tanggal `4` dan `5 desember 2026` sesuai dengan isi teks `docs/01-data-lapangan.md` yang diperiksa, dan dipakai untuk memperbaiki file `docs/01-data-lapangan.md` sebelum *commit*.

**Pilar CT:** Evaluation

### Fase PAS

Entri setelah rilis `v-pts` ditulis di sini, dengan format yang sama.