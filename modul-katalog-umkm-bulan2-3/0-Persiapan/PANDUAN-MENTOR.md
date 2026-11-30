# Panduan Mentor — 0. Persiapan

**Kapan:** Hari pertama Bulan 2 (setelah menyelesaikan Bulan 1 Fondasi Pra-Coding), sebelum Slice 0. Alokasi: 1 hari belajar (250 menit, terbagi dalam ritme harian 3 blok).

---

## Ritme Harian Belajar (Senin - Jumat)

Program berjalan dalam jadwal 250 menit/hari dengan model kerja tim software engineering (tribe/squad):

| Blok | Waktu | Durasi | Format Aktivitas |
|---|---|---|---|
| **Blok 1** | 08.00 - 10.00 | 120 menit | **Standup harian (10-15m):** 3 pertanyaan (apa yang selesai kemarin, kendala apa, apa target hari ini).<br>**Guided Reading / Mini-lesson (maks 25m):** Baca konsep bersama atau mentor jelaskan poin kunci.<br>**Coding Terbimbing:** Mentor live-code langkah kecil, murid langsung menirukan di laptop masing-masing. |
| *Istirahat* | 10.00 - 10.30 | 30 menit | Rehat santai, rileksasi mata dan pikiran. |
| **Blok 2** | 10.30 - 11.20 | 50 menit | **Pairing & Debug Clinic:** Praktik berpasangan (driver/navigator bergantian tiap 25m). **Tanpa materi baru.** Sesi khusus mengurai error instalasi, Git, atau environment. |
| *Istirahat* | 11.20 - 13.00 | 100 menit | Istirahat siang, makan, dan ibadah. |
| **Blok 3** | 13.00 - 14.20 | 80 menit | **Daily Ship & Exit Check (20-30m):** Di hari Senin–Kamis, murid push minimal **1 working commit** pada **Draft PR** branch Slice minggu itu + menulis **3 baris Exit Check** di komentar Draft PR. Di hari **Jumat (Konsolidasi — Tanpa Materi Baru)**, murid menuntaskan 1 tugas konsolidasi mingguan dan mengubah Draft PR menjadi **Ready for Review**.<br>**PR Code Review & Lightning Demo (50m):** Review PR oleh rekan satu squad/pasangan, lalu demo singkat pencapaian hari ini.<br>*(Catatan Hari Persiapan: karena belum masuk Unit 01a, Blok 3 langsung diisi praktik Draft PR pertama dari `03` dan simulasi format bantuan `04`).* |
| **Malam** | Fleksibel | Bebas | **Tidak ada tugas wajib.** Hanya bacaan santai atau eksplorasi opsional bagi yang berminat. |

### Sabtu: Sprint Review & Retrospektif (Tanpa Materi Baru)

- **Aturan Wajib:** Hari Sabtu tetap hari belajar aktif di kelas, **khusus untuk evaluasi & demo — tidak boleh ada penambahan materi baru.**
- **Sprint Review (09.00 - 10.00):** Demo live tiap squad (**3 squad @ 12-15 menit**: presentasi fitur slice di browser + tab Network API + tanya jawab/review kode singkat).
- **Sprint Retrospektif (10.15 - 11.30):** Evaluasi ritme kerja tim menggunakan papan Mad/Sad/Glad atau I Like/I Wish/What If, lalu susun action item untuk minggu berikutnya. *(Setelah sesi Sabtu selesai, tidak ada PR tambahan untuk hari Minggu.)*

---

## Model Tim & Kolaborasi

- **Squad Rolling:** **12 murid** dibagi menjadi **3 squad** (masing-masing **4 orang**). Susunan squad diacak ulang secara berkala (tiap 1–2 minggu) agar murid terbiasa bekerja dengan berbagai rekan kerja.
- **Kepemilikan Repo vs Squad:** Pada Bulan 2–3, setiap murid merakit dan bekerja di repositori latihan miliknya sendiri (`katalog-umkm`) agar semua berlatih end-to-end, sementara **squad** berfungsi sebagai grup pairing harian, review PR wajib, dan panggung demo Sprint Review.
- **Pairing (Driver & Navigator):** Saat Blok 2, satu orang mengetik (*driver*) dan rekan pasangannya membaca instruksi serta mengecek typo (*navigator*). Tukar peran setiap 25 menit.
- **Tanpa Nilai Angka:** Evaluasi sepenuhnya berbasis **Checklist Kapabilitas** (status: *Siap*, *Hampir Siap*, atau *Perlu Pendampingan*), kualitas PR/code review, dan keaktifan saat demo.

---

## Urutan Mengajar Bab Persiapan

1. **`01-tentang-modul-ini.md` (Blok 1 awal):** Jelaskan cara belajar *Product-Driven*: produk hidup lewat irisan kecil (*slice*), dan sambungkan dengan artefak **Bulan 1** (Wireframe Figma `03b` serta backlog `03e`). Tegaskan batas *scope* Bulan 2–3 fokus pada **Must-Have** (Katalog & Kelola Produk) sebelum fitur *Could-Have* (WAHA, Chatbot, Ekspedisi) masuk pasca-Bulan 4.
2. **`02-setup-starter.md` (Blok 1 sisa & Blok 2):** Awali 10–15 menit dengan menjelaskan **istilah baru yang belum ada di pre-program** (*Node.js, `npm`, `package.json` vs `package-lock.json` vs `node_modules/`, `-D` devDependencies, Vite, `tsc`, `json-server`, `oxlint`, dan `localhost` + port*). Setelah itu, pandu **SEMUA 12 murid** merakit proyek `katalog-umkm` dari nol via `npm create vite@latest` sampai `npm run dev` dan GitHub push berhasil. Pastikan mereka mengetik `json-server@0.17.4` (bukan latest). Ini titik paling sering macet.
3. **`03-alur-git-dan-pr.md` (Blok 3 awal):** Praktikkan langsung alur branch → commit deskriptif (`feat:`/`docs:`) → push → buat PR di GitHub → cek manual `npm run lint` & `npm run build` → code review oleh rekan satu squad → merge oleh pembuat PR.
4. **`04-format-minta-bantuan.md` (Blok 3 akhir):** Simulasikan menulis format 4 poin minta bantuan dan tempel panduannya di papan pengumuman kelas.

---

## Catatan Kritis Lingkungan Kerja & Tooling

### 1. Kunci Versi `json-server` (0.17.x)
Saat `npm install -D`, wajib mengunci `"json-server": "0.17.4"`. **JANGAN pakai versi 1.x.**
- Versi 1.x mengubah perilaku query parameter (`_limit`, `_sort`, `_order`) dan menghilangkan header pagination `X-Total-Count` yang menjadi fondasi materi di Bulan 2 dan 3.
- Pastikan murid tidak menjalankan `npm install json-server` tanpa `@0.17.4`.

### 2. Versi Node.js (Kompatibel Vite 8)
- Direkomendasikan memakai **Node.js 26** (Vite 8 mensyaratkan `engines.node`: **`^20.19.0` atau `>=22.12.0`**).
- Jika ada murid dengan Node `< 20.19` atau versi lama yang gagal menjalankan Vite, segera bantu instalasi **Node 26** lewat `nvm`/`fnm` di Blok 2 (Debug Clinic).

### 3. Skrip Menjalankan Dev Server & Kualitas Kode
- Ingatkan murid untuk mengetik `npm run dev` (menjalankan web Vite di port `5173` dan mock API `json-server` di port `3001` secara bersamaan melalui `concurrently`).
- Jika murid hanya menjalankan `npm run dev:web`, API palsu tidak aktif dan `fetch` akan gagal.
- Kenalkan juga `npm run lint` (`oxlint`) dan `npm run build` (`tsc -b && vite build`) sejak Hari 0 karena proyek latihan belum memakai CI otomatis di GitHub.

---

## Checklist Kesiapan Masuk Slice 0

| Indikator Kapabilitas | Siap | Hampir Siap | Perlu Pendampingan |
|---|---|---|---|
| Proyek `katalog-umkm` dirakit & jalan di laptop (`http://localhost:5173` tampil). | Tampil tanpa kendala. | Perlu 1x bantuan restart terminal. | Node/npm error dan belum jalan mandiri. |
| Mock API aktif (`http://localhost:3001/products` mengembalikan data JSON). | Bisa cek mandiri di tab browser. | Perlu diingatkan port 3001. | Dev server API tidak nyala. |
| Mampu membuat branch baru dan membuka PR di GitHub. | Buat branch, cek lint/build, & buka PR mandiri. | Masih bingung memilih target branch atau lupa cek lint. | Masih push langsung ke branch `main`. |
| Mengetahui format 4 poin minta bantuan saat stuck. | Menulis format bantuan lengkap. | Menjelaskan secara lisan saja. | Langsung memanggil mentor tanpa info error. |

**Strategi Pendampingan:**
- Murid dengan status *Perlu Pendampingan* dipasangkan dengan rekan yang sudah *Siap* pada Blok 2 hari berikutnya.
- Mentor mendampingi langsung setup terminal dan Git environment sebelum memulai `01a`.
