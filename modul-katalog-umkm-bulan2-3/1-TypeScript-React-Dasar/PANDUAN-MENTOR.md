# Panduan Mentor — 1. TypeScript & React Dasar (Bulan 2)

**Peserta:** 12 orang, dibagi menjadi 3 squad rolling (masing-masing 4 orang).  
**Durasi:** 4 minggu / 24 hari kelas aktif (20 hari materi & praktik Senin–Jumat + 4 hari Sabtu Sprint Review tanpa materi baru).  
**Rasio Waktu:** 30% konsep/mini-lesson : 70% praktik langsung dan coding terbimbing.

---

## 1. Ritme Harian Belajar (Senin - Jumat)

Jadwal harian residensial berdurasi 250 menit dibagi menjadi 3 blok terstruktur:

| Blok | Waktu | Durasi | Format Aktivitas Mentor & Murid |
|---|---|---|---|
| **Blok 1** | 08.00 - 10.00 | 120 menit | **Standup Harian (10-15m):** Tiap murid menyampaikan progres kemarin, rencana hari ini, dan kendala/blocker.<br>**Guided Reading / Mini-lesson (maks 25m):** Mentor memandu membaca bagian penting bersama di kelas (jangan jadikan bacaan rumah syarat mutlak) atau menjelaskan konsep lewat analogi sehari-hari.<br>**Coding Terbimbing:** Mentor mendemokan langkah kecil secara live di layar proyektor, lalu murid mengetik dan memverifikasi di laptop masing-masing langkah demi langkah. |
| *Istirahat* | 10.00 - 10.30 | 30 menit | Istirahat penyegaran, camilan, dan rileksasi mata. |
| **Blok 2** | 10.30 - 11.20 | 50 menit | **Pairing & Debug Clinic (Tanpa Materi Baru):** Murid berpasangan (driver mengetik, navigator menyimak, tukar peran tiap 25m). Mentor berkeliling membantu murid yang mengalami error TypeScript/Vite/Git. Fokus menuntaskan rintangan teknis. |
| *Istirahat* | 11.20 - 13.00 | 100 menit | Istirahat siang, makan, ibadah, dan rehat. |
| **Blok 3** | 13.00 - 14.20 | 80 menit | **Senin–Kamis — Daily Ship & Exit Check (20-30m):** Murid push minimal **1 working commit** pada **Draft PR** branch Slice minggu ini sesuai progres materi yang didapat hari itu, lalu menulis **3 baris Exit Check** di komentar Draft PR GitHub *(apa yang jalan hari ini, 1 hal yang masih bingung/error, dan 1 jawaban cek pemahaman)*.<br>**Jumat (Konsolidasi — Tanpa Materi Baru):** Buffer penyelesaian materi Senin–Kamis, mengerjakan **1 tugas konsolidasi mingguan (`tugas/minggu-<n>-slice-<x>.md`)**, mengubah Draft PR jadi **Ready for Review**, dan **PR Cross-Review** antaranggota squad + lightning demo. |
| **Malam** | Fleksibel | Bebas | **Tidak ada tugas wajib.** Menjaga ritme istirahat murid. Hanya bahan bacaan pengantar santai atau latihan stretch opsional bagi yang berminat. |

### Sabtu: Sprint Review & Retrospektif Mingguan (Tanpa Materi Baru)

- **Aturan Wajib:** Hari Sabtu adalah hari kelas aktif khusus evaluasi & demo — **tidak boleh ada materi baru di hari Sabtu.**
- **Sprint Review (09.00 - 10.00):** Demo live tiap squad (3 squad @12-15 menit). Setiap akhir minggu (`01d`, `02e`, `03c`, `04c`) memuat **Misi Squad Mingguan**: seluruh anggota squad memastikan repo masing-masing sudah di-review lewat PR, lalu membagi peran demo (Driver Demo, Inspector DevTools/Kode, Storyteller Bug). Mentor mengundi repo anggota mana yang ditampilkan di proyektor agar seluruh squad saling peduli progres rekannya.
- **Sprint Retrospektif (10.15 - 11.30):** Evaluasi ritme kerja tim menggunakan papan **Mad / Sad / Glad** atau **I Like / I Wish / What If**. Mentor memfasilitasi tanpa menghakimi, menyepakati perbaikan kerja sama untuk minggu berikutnya. *(Setelah sesi Sabtu selesai, tidak ada PR tambahan untuk hari Minggu.)*

---

## 2. Peta Sesi 4 Minggu (Senin–Kamis *Adaptive Pacing* + Jumat Konsolidasi + Sabtu Review)

Kecepatan penyampaian unit di hari **Senin–Kamis** bersifat elastis (*adaptive pacing*) sesuai daya serap kelas — mentor boleh memperlambat 1 unit atau menggabungkan 2 unit ringan, **selama Jumat tetap dikunci tanpa materi baru** untuk konsolidasi & PR Review, dan **Sabtu Sprint Review** tetap menguji target Slice minggu tersebut:

```text
Minggu 1 — Anchor: Slice 0 (Katalog Statis) | Branch: feat/slice-0-katalog-statis
  Senin–Kamis (Elastis): 01a Orientasi React → 01b JSX & Komponen Bertipe → 01c Styling Kartu → 01d Slice 0 List Rendering
  Jumat (Tanpa Materi Baru): Buffer Slice 0, Debug Clinic, tugas/minggu-1-slice-0.md, Ready for Review & PR Cross-Review
  Sabtu (Tanpa Materi Baru): Sprint Review 1 & Retrospektif (Target: Slice 0 jalan & PR dimerge)

Minggu 2 — Anchor: Slice 1 & 2 (Fetch API & Tambah Produk) | Branch: feat/slice-1-2-fetch-dan-form
  Senin–Kamis (Elastis): 02a State & useState → 02b useEffect & Lifecycle → 02c Slice 1 Fetch API → 02d Controlled Form → 02e Slice 2 Form Tambah Produk
  Jumat (Tanpa Materi Baru): Buffer Slice 1-2, Debug Clinic, tugas/minggu-2-slice-1-2.md, Ready for Review & PR Cross-Review
  Sabtu (Tanpa Materi Baru): Sprint Review 2 & Retrospektif (Target: Slice 1 & 2 jalan tanpa reload)

Minggu 3 — Anchor: Slice 3 (CRUD Lengkap) | Branch: feat/slice-3-crud-lengkap
  Senin–Kamis (Elastis): 03a HTTP Methods & ApiError → 03b Slice 3 Hapus & Edit Inline (2 hari) → 03c State Management & Lifting State
  Jumat (Tanpa Materi Baru): Buffer Slice 3, Debug Clinic, tugas/minggu-3-slice-3.md, Ready for Review & PR Cross-Review
  Sabtu (Tanpa Materi Baru): Sprint Review 3 & Retrospektif (Target: Slice 3 CRUD selesai & teruji)

Minggu 4 — Anchor: Slice 4 (Routing, Audit & Showcase v1) | Branch: feat/slice-4-routing-dan-audit
  Senin–Kamis (Elastis): 04a React Router Dasar → 04b Slice 4 Detail Produk & 404 (2 hari) → 04c Code Audit (oxlint & build)
  Jumat (Tanpa Materi Baru): Gladi Resik Showcase v1, tugas/minggu-4-slice-4.md, Finalisasi PR & Review Squad
  Sabtu (Tanpa Materi Baru): Sprint Review 4 / Showcase Akhir Bulan 2 & Evaluasi Capaian
```

---

## 3. Strategi Mengajar Pemula & Mengurangi Beban Kognitif

1. **Kenalkan TypeScript Bertahap:**
   - **Minggu 1:** Tipe primitif (`string`, `number`, `boolean`), array (`Product[]`), dan `interface` sederhana. Hindari istilah teoritis berat.
   - **Minggu 2:** Tipe state (`useState<Product[]>`), event type (`ChangeEvent`, `FormEvent`). Jangan langsung memperkenalkan utility type yang rumit.
   - **Minggu 3:** Tulis tipe input secara eksplisit dulu (`CreateProductInput`, `UpdateProductInput`), baru kenalkan `Omit` atau `Partial` sebagai alternatif cerdas opsional.
   - **Minggu 3-4:** Class `ApiError` diperkenalkan dengan analogi kartu laporan/tiket tilang, bukan teori Object-Oriented yang rumit.

2. **Gunakan Analogi Sehari-hari:**
   - *State:* Papan tulis kecil di meja kasir yang bisa dihapus dan ditulis ulang tanpa membuang mejanya.
   - *Props:* Surat pengantar atau dokumen data yang dikirim dari kantor pusat (induk) ke kantor cabang (anak).
   - *Hook (`use...`):* Kotak perkakas khusus yang dipinjam komponen dari gudang React untuk menjalankan fungsi tertentu.
   - *useEffect:* Tugas tambahan pelayan restoran setelah meja ditata rapi ("setelah meja siap, tolong ambil pesanan dari dapur").
   - *Controlled Component:* Setir mobil di tangan sopir (React yang mengendalikan isi kotak input setiap ketikan).
   - *React Router:* Switchboard resepsionis lobi yang mengarahkan tamu ke kamar yang tepat tanpa membangun ulang gedung.
   - *`<Link>` vs `<a>`:* Tombol lift di dalam gedung vs keluar pintu pagar lalu masuk lagi dari depan.

3. **Cegah Copy-Paste Tanpa Paham:**
   - Pada contoh kode inti (*guided coding*), baris kunci ditandai `// TODO:` agar mudah disorot saat live-coding di kelas; latihan menalar tanpa contekan berada di **Blok 2 (Analisis Bug & Prediksi)** dan **Blok 3 (Tugas Mandiri)**.
   - Mentor wajib memverifikasi bahwa murid memahami baris yang mereka tulis lewat pertanyaan prediksi output atau tebak bug.

4. **Kunci Versi Tooling:**
   - Pastikan proyek `katalog-umkm` murid mengunci `"json-server": "0.17.4"` (bukan versi 1.x yang mengubah `_limit`, `_sort`, `_order`, dan menghilangkan `X-Total-Count`).

---

## 4. Model Deliverable: Weekly Slice Anchor & Daily Exit Check

Agar murid tidak terbebani membuat banyak file laporan administratif tiap hari, kita memisahkan **ritme harian** (di Draft PR GitHub) dari **deliverable mingguan** (1 file konsolidasi di hari Jumat):

- **Senin–Kamis (Blok 3 — *Daily Ship & Exit Check*):** Murid mendorong minimal **1 working commit** pada branch Slice minggu itu sesuai materi yang dipelajari hari itu, lalu menulis **3 baris Exit Check** di komentar **Draft PR** GitHub *(lihat format di `0-Persiapan/03-alur-git-dan-pr.md`)*.
- **Jumat (Konsolidasi — Tanpa Materi Baru):** Murid menyelesaikan **1 file Tugas Konsolidasi Mingguan** di bawah ini, memastikan `npm run lint` & `npm run build` 0 error, klik **Ready for review**, lalu PR di-review minimal 1 rekan squad sebelum merge.

| Minggu | Target Slice & Branch PR | Daily Exit Check (Senin–Kamis) | Tugas Konsolidasi Jumat |
|---|---|---|---|
| **Minggu 1** | **Slice 0** (`feat/slice-0-katalog-statis`) | Komentar Draft PR untuk unit yang dibahas (`01a`–`01c`) | `tugas/minggu-1-slice-0.md` *(di unit `01d`)* + Misi Squad 1 |
| **Minggu 2** | **Slice 1–2** (`feat/slice-1-2-fetch-dan-form`) | Komentar Draft PR untuk unit yang dibahas (`02a`–`02d`) | `tugas/minggu-2-slice-1-2.md` *(di unit `02e`)* + Misi Squad 2 |
| **Minggu 3** | **Slice 3** (`feat/slice-3-crud-lengkap`) | Komentar Draft PR untuk unit yang dibahas (`03a`–`03b`) | `tugas/minggu-3-slice-3.md` *(di unit `03c`)* + Misi Squad 3 |
| **Minggu 4** | **Slice 4** (`feat/slice-4-routing-dan-audit`) | Komentar Draft PR untuk unit yang dibahas (`04a`–`04b`) | `tugas/minggu-4-slice-4.md` *(di unit `04c`)* + Showcase v1 Squad |

---

## 5. Checklist Kapabilitas Mingguan & Strategi Pendampingan

Evaluasi dilakukan tanpa nilai angka melalui observasi berkala pada akhir tiap minggu:

### Minggu 1 (Orientasi & Slice 0)
- [ ] **Siap:** Mampu membuat komponen fungsional dengan props bertipe `interface`, melakukan list rendering dengan `.map()`, dan menyertakan `key` yang unik tanpa error linter.
- [ ] **Hampir Siap:** Mampu membuat komponen tapi masih sering lupa mengetik tipe props atau lupa menambahkan `key` pada list.
- [ ] **Perlu Pendampingan:** Belum paham alur JSX dan bingung membedakan sintaks HTML biasa dengan React.
  - *Aksi Pendampingan:* Pairing intensif 1-on-1 di Blok 2 Hari 5. Minta murid mendemokan pembuatan kartu sederhana dari nol dengan panduan mentor.

### Minggu 2 (State, Lifecycle, Fetch, Form — Slice 1 & 2)
- [ ] **Siap:** Menggunakan `useState` dengan update immutable, memanggil API dengan `useEffect` lengkap dengan state loading/error, dan membuat form controlled multi-input.
- [ ] **Hampir Siap:** Paham `useState` untuk nilai primitif, tapi masih melakukan mutasi langsung pada array/objek state, atau lupa menambahkan dependency array di `useEffect`.
- [ ] **Perlu Pendampingan:** Tidak memahami siklus render, fetch dilakukan berulang tanpa henti (*infinite loop*), form tidak bisa diketik karena state salah pasang.
  - *Aksi Pendampingan:* Berikan tugas remedial kecil di Blok 2: membuat tombol toggle sederhana dan counter array sebelum menyentuh API.

### Minggu 3 (CRUD Lengkap — Slice 3)
- [ ] **Siap:** Membedakan kapan state ditaruh di lokal (`isEditing`) vs di parent (`products`), mengimplementasikan update immutable (`map`/`filter`), dan menangani error status code via `ApiError`.
- [ ] **Hampir Siap:** Operasi edit/hapus berhasil di server tapi UI belum sinkron tanpa reload manual, atau form edit membuka di semua kartu sekaligus.
- [ ] **Perlu Pendampingan:** Kesulitan membaca error TypeScript pada utility type, alur data antar komponen membingungkan.
  - *Aksi Pendampingan:* Gambar alur data bersama di papan tulis pada Blok 2 Hari 14 dan lakukan live refactoring bersama pasangan pairing.

### Minggu 4 (Routing, Konsolidasi, & Showcase — Slice 4)
- [ ] **Siap:** Mengatur `BrowserRouter`, menggunakan `<Link>` untuk navigasi SPA, membaca parameter `:id` via `useParams`, dan menangani status 404 dengan pesan informatif.
- [ ] **Hampir Siap:** Routing berjalan, tapi masih menggunakan `<a href>` di beberapa tempat atau lupa mengonversi `id` dari string ke number.
- [ ] **Perlu Pendampingan:** Aplikasi error saat navigasi langsung lewat address bar, tidak paham kenapa halaman detail blank saat produk tidak ditemukan.
  - *Aksi Pendampingan:* Simulasi live debugging halaman detail bersama mentor di Blok 2 Hari 18.

---

## 6. Checkpoint Keluar Bulan 2 (Kesiapan Melangkah ke Bulan 3)

Sebelum melanjutkan ke Bulan 3 (`2-React-Lanjutan`), pastikan murid memiliki profil kapabilitas berikut:

| Kriteria Kapabilitas Utama | Bukti Nyata yang Diperiksa |
|---|---|
| **Alur Kolaborasi Git & PR** | Murid dapat membuat branch fitur, commit dengan pesan jelas, membuka PR, membaca komentar review, dan merge mandiri. |
| **Mental Model Komponen & Props** | Mampu menjelaskan perbedaan data yang datang dari luar (props) dengan data internal yang bisa berubah (state) dengan bahasa sendiri. |
| **Siklus Asinkron API & Feedback Pengguna** | Kode aplikasi selalu menangani minimal 3 fase data: loading, error (termasuk status 404), dan data berhasil tampil. |
| **Integritas CRUD di UI & Server** | Dapat mendemokan live: tambah produk baru, edit harga/stok inline, dan hapus produk tanpa memerlukan refresh halaman penuh. |
| **Navigasi Berbasis URL (SPA)** | Pengguna dapat membuka halaman detail produk tertentu via tautan atau reload URL langsung tanpa kehilangan konteks data. |

> Jika ada murid yang masih berstatus *Perlu Pendampingan* pada 2 atau lebih kriteria di atas saat showcase akhir Bulan 2, jadwalkan program pairing terarah pada 2 hari pertama Bulan 3 tanpa memberikan tekanan nilai akademik.
