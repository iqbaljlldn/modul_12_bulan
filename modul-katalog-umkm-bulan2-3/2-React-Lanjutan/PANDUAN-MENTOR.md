# Panduan Mentor — 2. React Lanjutan (Bulan 3)

**Peserta:** 12 orang, dibagi menjadi 3 squad rolling berbasis kekuatan (masing-masing 4 orang).  
**Durasi:** 4 minggu / 24 hari kelas aktif (20 hari materi & praktik Senin–Jumat + 4 hari Sabtu Sprint Review tanpa materi baru, mencakup Slice 5–8).  
**Rasio Waktu:** 30% konsep/mini-lesson : 70% praktik langsung dan coding terbimbing.  
**Tooling Utama:** **Node.js 26**, Vite + React + TypeScript, Tailwind CSS v4 (`@tailwindcss/vite`), `json-server@0.17.4` (dikunci, jangan upgrade ke `1.x`), dan `oxlint`.

---

## Keputusan Penting Sebelum Minggu 1

> **Standar Styling Tribe: Tailwind CSS v4 vs CSS Module?**  
> Modul ini disusun menggunakan **Tailwind CSS v4** dengan plugin `@tailwindcss/vite`.  
> Jika tribe kamu memutuskan memilih CSS Module, konsep arsitektur (*component composition*, *custom hook*, *context*, *url state*) tetap 100% sama — kamu hanya perlu menyesuaikan contoh kode styling di unit `01a`. Putuskan ini **sebelum hari pertama Minggu 1** dan catat di `docs/decision-log.md`.

> **Kepemilikan Repo vs Squad di Bulan 3:**  
> Kode proyek `katalog-umkm` tetap dikerjakan di **repositori pribadi masing-masing** agar seluruh ke-12 peserta menguasai semua lapisan (*custom hook*, *context*, *URL state*, *responsive layout*). **Squad (3 squad @ 4 orang)** mulai dirotasi berbasis kekuatan agar saling mengisi, berperan sebagai partner pairing harian, **PR code reviewer dengan checklist dasar** sebelum merge, penyusun konsensus `docs/kontrak-api.md` & `docs/decision-log.md`, serta tim presenter pada Sprint Review Sabtu.

---

## 1. Ritme Harian Belajar (Senin - Jumat)

Jadwal harian residensial berdurasi 250 menit dibagi menjadi 3 blok terstruktur:

| Blok | Waktu | Durasi | Format Aktivitas Mentor & Murid |
|---|---|---|---|
| **Blok 1** | 08.00 - 10.00 | 120 menit | **Standup Harian (10-15m):** Tiap murid menyampaikan progres kemarin, rencana hari ini, dan kendala/blocker.<br>**Guided Reading / Mini-lesson (maks 25m):** Mentor memandu membaca bagian inti unit hari ini di kelas atau membedah konsep via diagram.<br>**Coding Terbimbing:** Mentor mendemokan langkah arsitektur secara live di layar proyektor, murid mengetik dan memverifikasi di laptop masing-masing. |
| *Istirahat* | 10.00 - 10.30 | 30 menit | Istirahat penyegaran, camilan, dan rileksasi mata. |
| **Blok 2** | 10.30 - 11.20 | 50 menit | **Pairing & Debug Clinic (Tanpa Materi Baru):** Murid berpasangan (driver mengetik, navigator menyimak, tukar peran tiap 25m). Mentor berkeliling membantu debugging TypeScript, Tailwind, React Hooks, atau Git. |
| *Istirahat* | 11.20 - 13.00 | 100 menit | Istirahat siang, makan, ibadah, dan rehat. |
| **Blok 3** | 13.00 - 14.20 | 80 menit | **Senin–Kamis — Daily Ship & Exit Check (20-30m):** Murid push minimal **1 working commit** pada **Draft PR** branch Slice minggu ini sesuai progres materi yang didapat hari itu, lalu menulis **3 baris Exit Check** di komentar Draft PR GitHub *(apa yang jalan hari ini, 1 hal yang masih bingung/error, dan 1 jawaban cek pemahaman)*.<br>**Jumat (Konsolidasi — Tanpa Materi Baru):** Buffer penyelesaian materi Senin–Kamis, mengerjakan **1 tugas konsolidasi mingguan (`tugas/minggu-<n>-slice-<x>.md`)**, mengubah Draft PR jadi **Ready for Review**, dan **PR Cross-Review** memakai **Checklist Dasar** + lightning demo. |
| **Malam** | Fleksibel | Bebas | **Tidak ada tugas wajib.** Menjaga ritme istirahat murid. Hanya bahan bacaan santai atau tantangan opsional di `LATIHAN-TAMBAHAN.md` bagi yang selesai lebih cepat. |

### Sabtu: Sprint Review & Retrospektif Mingguan (Tanpa Materi Baru)

- **Aturan Wajib:** Hari Sabtu adalah hari kelas aktif khusus evaluasi & demo — **tidak boleh ada materi baru di hari Sabtu.**
- **Sprint Review (09.00 - 10.00):** Demo live tiap squad (**3 squad @ 12-15 menit**). Setiap akhir minggu (`01d`, `02d`, `03d`, `04c`) memuat **Misi Squad Mingguan**: keempat anggota memastikan PR repo masing-masing lolos review, membagi peran demo (Driver Demo, DevTools/Code Inspector, Storyteller Bug), dan mentor mengundi repo anggota yang ditampilkan di proyektor. Khusus Minggu 4, Sprint Review diperluas menjadi **Showcase Mini Katalog UMKM v2 + Presentasi Kontrak API ke calon Chapter Backend**.
- **Sprint Retrospektif (10.15 - 11.30):** Evaluasi ritme kerja tim pada akhir Minggu 2 (tengah bulan) dan Minggu 4 (akhir bulan) menggunakan papan **Mad / Sad / Glad** atau **I Like / I Wish / What If** *(Minggu 1 & 3 cukup retrospektif kilat 15 menit)*. Mentor memfasilitasi tanpa menghakimi. *(Setelah sesi Sabtu selesai, tidak ada PR tambahan untuk hari Minggu.)*

---

## 2. Peta Sesi 4 Minggu (Senin–Kamis *Adaptive Pacing* + Jumat Konsolidasi + Sabtu Review)

Kecepatan penyampaian unit di hari **Senin–Kamis** bersifat elastis (*adaptive pacing*) sesuai daya serap kelas, **selama Jumat dikunci tanpa materi baru** untuk konsolidasi & PR Review, dan **Sabtu Sprint Review** tetap menguji target Slice minggu tersebut:

```text
Minggu 1 — Anchor: Slice 5 (Tailwind v4, Kategori & Custom Hook) | Branch: feat/slice-5-tailwind-kategori-hooks
  Senin–Kamis (Elastis): 01a Tailwind & UI Atomik → 01b Custom Hook useCategories → 01c Slice 5 useProducts & Kategori → 01d Badge & Graceful Degradation
  Jumat (Tanpa Materi Baru): Buffer Slice 5, Debug Clinic, tugas/minggu-1-slice-5.md, Ready for Review & PR Cross-Review
  Sabtu (Tanpa Materi Baru): Sprint Review 1 (Target: UI Tailwind v4 rapi, relasi kategori & useProducts jalan)

Minggu 2 — Anchor: Slice 6 (Validasi Form & Context Toast) | Branch: feat/slice-6-validasi-dan-toast
  Senin–Kamis (Elastis): 02a Validasi Form Murni → 02b Context API 3 File → 02c Slice 6 Integrasi Validasi & Toast → 02d Varian Toast & Error Clearance
  Jumat (Tanpa Materi Baru): Buffer Slice 6, Debug Clinic, tugas/minggu-2-slice-6.md, Ready for Review & PR Cross-Review
  Sabtu (Tanpa Materi Baru): Sprint Review 2 & Retrospektif Tengah Bulan (Target: Validasi & Toast lengkap)

Minggu 3 — Anchor: Slice 7 (Cari, Filter, Sort, Pagination & URL State) | Branch: feat/slice-7-cari-filter-pagination
  Senin–Kamis (Elastis): 03a Debounce 400ms → 03b URL Search Params & X-Total-Count → 03c Slice 7 Filter & Pagination (2 hari) → 03d Empty State & History
  Jumat (Tanpa Materi Baru): Buffer Slice 7, Debug Clinic, tugas/minggu-3-slice-7.md, Ready for Review & PR Cross-Review
  Sabtu (Tanpa Materi Baru): Sprint Review 3 (Target: Search, Filter, Sort, Pagination tahan F5 & shareable)

Minggu 4 — Anchor: Slice 8 (Responsif, Kontrak API & Showcase v2) | Branch: feat/slice-8-responsif-dan-kontrak-api
  Senin–Kamis (Elastis): 04a Desain Responsif Mobile-First → 04b Slice 8 Kontrak API & Decision Log → 04c Audit Kualitas Kode (oxlint & build)
  Jumat (Tanpa Materi Baru): Finalisasi docs/kontrak-api.md & decision-log.md Squad, tugas/minggu-4-slice-8.md, PR Final & Gladi Resik
  Sabtu (Tanpa Materi Baru): Sprint Review 4 / Showcase Akhir Bulan 3 (Mini Katalog UMKM v2 + Presentasi Kontrak API + Survei Chapter)
```

---

## 3. Jebakan Mental Model & Solusi Mentor

| Topik | Kebingungan Peserta | Cara Mentor Meluruskan |
|---|---|---|
| **Custom Hook** | "Kenapa kita bikin file terpisah kalau kodenya cuma dipakai di satu halaman?" | Jelaskan bahwa custom hook bukan cuma soal *reusability* (bisa dipakai ulang), tapi soal **Separation of Concerns**: memisahkan logika data yang rumit agar komponen UI tetap bersih dan mudah dipahami. |
| **Context API** | "Kenapa harus dipisah jadi 3 file (`Context`, `Provider`, `Hook`)? Kenapa gak 1 file aja?" | Buka linter/Vite HMR: tunjukkan bahwa `oxlint` / Vite Fast Refresh akan memberi peringatan jika file komponen mengekspor fungsi biasa. Tunjukkan juga bahwa hook `useToast` memberi pesan error yang jauh lebih ramah pemula jika Provider lupa dipasang. |
| **State di URL** | "Kenapa gak pakai `useState` aja, kan lebih gampang?" | Minta peserta membuka filter tertentu, lalu suruh mereka menekan tombol **F5 (Refresh)**. Begitu filter mereka hilang, mereka akan langsung paham nilai mahal dari URL Search Params. |
| **Dependency Array `useProducts`** | "Kenapa harus `[filters.q, filters.page, ...]` satu-satu? Kenapa gak `[filters]` aja?" | Ajak peserta mengganti ke `[filters]`, lalu buka tab Network. Tunjukkan bagaimana request HTTP terpanggil berulang kali tanpa henti karena referensi objek selalu baru di tiap render. |
| **Kontrak API** | "Ngapain nulis dokumen kontrak API kalau kodenya udah jalan?" | Tegaskan: bulan depan API palsu ini akan diganti server NestJS buatan Chapter Backend sendiri. Jika tidak ada kontrak tertulis yang pasti, aplikasi mereka dijamin akan hancur berantakan saat integrasi. |

---

## 4. Model Deliverable: Weekly Slice Anchor & Daily Exit Check

Agar murid tetap terpantau setiap hari tanpa terbebani membuat banyak file laporan administratif per sesi, kita menerapkan pola **Draft PR Mingguan**:

- **Senin–Kamis (Blok 3 — *Daily Ship & Exit Check*):** Murid mendorong minimal **1 working commit** pada branch Slice minggu ini sesuai materi yang dipelajari hari itu, lalu menulis **3 baris Exit Check** di komentar **Draft PR** GitHub *(format di `0-Persiapan/03-alur-git-dan-pr.md`)*.
- **Jumat (Konsolidasi — Tanpa Materi Baru):** Murid menuntaskan **1 file Tugas Konsolidasi Mingguan** di bawah ini, memastikan `npm run lint` & `npm run build` 0 error, klik **Ready for review**, dan menyelesaikan **PR Cross-Review** dengan **Checklist Dasar** antaranggota squad sebelum merge.

| Minggu | Target Slice & Branch PR | Daily Exit Check (Senin–Kamis) | Deliverable Jumat (Individual + Squad) |
|---|---|---|---|
| **Minggu 1** | **Slice 5** (`feat/slice-5-tailwind-kategori-hooks`) | Komentar Draft PR untuk unit yang dibahas (`01a`–`01c`) | `tugas/minggu-1-slice-5.md` *(di unit `01d`)* + Misi Squad 1 |
| **Minggu 2** | **Slice 6** (`feat/slice-6-validasi-dan-toast`) | Komentar Draft PR untuk unit yang dibahas (`02a`–`02c`) | `tugas/minggu-2-slice-6.md` *(di unit `02d`)* + Misi Squad 2 |
| **Minggu 3** | **Slice 7** (`feat/slice-7-cari-filter-pagination`) | Komentar Draft PR untuk unit yang dibahas (`03a`–`03c`) | `tugas/minggu-3-slice-7.md` *(di unit `03d`)* + Misi Squad 3 |
| **Minggu 4** | **Slice 8** (`feat/slice-8-responsif-dan-kontrak-api`) | Komentar Draft PR untuk unit yang dibahas (`04a`–`04b`) | `tugas/minggu-4-slice-8.md` + **Konsensus Squad** `docs/kontrak-api.md` & `docs/decision-log.md` *(di `04b`–`04c`)* + Showcase v2 |

---

## 5. Checklist Kapabilitas Mingguan & Strategi Pendampingan

Evaluasi tetap tanpa nilai angka akademik, menggunakan observasi **Siap / Hampir Siap / Perlu Pendampingan**:

### Minggu 1 (Tailwind, Component Composition & Custom Hooks — Slice 5)
- [ ] **Siap:** Memahami props union/HTMLAttributes pada `Button`/`Input`/`Badge`, memisahkan fetching ke `useCategories`/`useProducts`, dan meneruskan `categories` ke kartu produk.
- [ ] **Hampir Siap:** Styling sudah rapi tapi masih sering memanggil `fetch` langsung di komponen halaman atau lupa meneruskan `...props`.
- [ ] **Perlu Pendampingan:** Bingung aturan *Top Level* Hooks atau masih menumpuk state `products` & `categories` tanpa pemisahan file.
  - *Aksi Pendampingan:* Pairing 1-on-1 di Blok 2 Hari 5 untuk membedah 1 file hook bersama.

### Minggu 2 (Validasi Form & Context API — Slice 6)
- [ ] **Siap:** Memisahkan validasi ke pure function (`validate`/`validateEdit`), memblokir submit invalid sebelum request API, dan memasang Context 3 file tanpa warning `oxlint`.
- [ ] **Hampir Siap:** Validasi jalan tapi error masih muncul setelah field diperbaiki, atau lupa membungkus `<App />` dengan `<ToastProvider>`.
- [ ] **Perlu Pendampingan:** Masih mengandalkan `required` HTML atau menyatukan Context + Provider dalam 1 file hingga Fast Refresh error.
  - *Aksi Pendampingan:* Simulasi langsung Prop Drilling vs Context di papan tulis pada Blok 2 Hari 10.

### Minggu 3 (Debounce, URL State & Server Query — Slice 7)
- [ ] **Siap:** Mengerti peran cleanup `clearTimeout`, membedakan `urlFilters.q` vs `activeFilters.q`, membaca header `X-Total-Count`, dan menjaga filter tetap utuh saat F5.
- [ ] **Hampir Siap:** Filter dan search jalan, tapi lupa mereset `page: 1` saat filter berganti atau terjadi loop fetch karena dependency array `[filters]`.
- [ ] **Perlu Pendampingan:** Bingung antara state lokal dengan `useSearchParams`, atau aplikasi error saat URL kosong.
  - *Aksi Pendampingan:* Buka tab Network bersama di Blok 2 Hari 14–15 untuk melacak parameter URL dan respons server langkah demi langkah.

### Minggu 4 (Mobile-First, Kontrak API & Showcase — Slice 8)
- [ ] **Siap:** Layout rapi di layar 375px tanpa horizontal scroll, dokumen `docs/kontrak-api.md` akurat sesuai kode `src/api/`, dan lolos `oxlint` + `npm run build` 0 error.
- [ ] **Hampir Siap:** Fitur lengkap di desktop tapi layout filter/pagination berantakan di HP, atau tabel kontrak API masih ada nama field yang salah ketik (`camelCase` vs `snake_case`).
- [ ] **Perlu Pendampingan:** Kesulitan menghubungkan kode frontend dengan dokumentasi endpoint untuk Chapter Backend.
  - *Aksi Pendampingan:* Review bersama per squad di Blok 2 Hari 18–19 sambil membuka `src/api/products.ts` dan `docs/kontrak-api.md` berdampingan.

---

## 6. Checkpoint Keluar Bulan 3

Sebelum meluluskan peserta ke **Bulan 4 (Backend Full-stack Foundations — NestJS & PostgreSQL)**, pastikan setiap peserta mampu:
1. Menjelaskan perbedaan peran `useState`, Custom Hook, Context API, dan URL Search Params dengan bahasa sendiri.
2. Membaca dan menjelaskan isi tabel `docs/kontrak-api.md` (mengapa `POST` butuh payload `CreateProductInput` lengkap, mengapa `GET /products` membaca header `X-Total-Count`).
3. Menjalankan `npm run lint` dan `npm run build` dengan hasil 0 error dan 0 warning.
4. Melakukan **PR Code Review dengan checklist dasar** pada kode rekan satu squad dengan umpan balik yang sopan dan terarah.
5. Mendemokan alur lengkap Mini Katalog UMKM v2 (Cari → Filter → Urutkan → Pagination → Validasi Form → Toast → Responsif HP).
