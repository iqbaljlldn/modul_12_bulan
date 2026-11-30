# 0.3 Alur Git, Draft PR & Daily Exit Check

Kamu sudah mempraktikkan alur branch dan PR untuk dokumen desain pada Bulan 1 (`04e`). Mulai Bulan 2–3, kita menerapkan alur kerja tim engineering sungguhan dengan pola **1 Slice Mingguan = 1 Pull Request (dimulai dari Draft PR sejak Senin)**.

## Kenapa tidak langsung push ke `main`

Cabang `main` harus selalu dalam kondisi bisa dijalankan (*buildable*). Kalau semua perubahan langsung di-push ke `main`, bug mudah masuk dan sulit melacak sumber error-nya. Solusinya: selalu bekerja di **branch Slice mingguan**, buka **Draft PR** sejak commit pertama, lalu merge ke `main` di hari Jumat setelah lolos cek kualitas dan review rekan squad.

## Alur lengkap (Siklus Senin–Jumat)

```mermaid
flowchart LR
    M["Senin: Update main & buat branch feat/slice-X"] --> D["Push commit pertama & buka Draft PR"]
    D --> C["Senin-Kamis: Daily Working Commit + Exit Check di komentar PR"]
    C --> F["Jumat: Lint/Build hijau & klik Ready for Review"]
    F --> R["Review rekan squad"]
    R --> G["Kamu merge ke main sebelum Sabtu"]
```

Langkah perintah di terminal:
1. **Senin:** `git checkout main && git pull origin main` *(pastikan berangkat dari `main` terbaru)*
2. `git checkout -b feat/slice-0-katalog-statis` *(buat 1 branch untuk target Slice minggu ini)*
3. **Senin–Kamis (setiap sore Blok 3 — Daily Ship & Exit Check):**
   - Pastikan kode progres hari itu jalan (tidak crash) lalu jalankan `npm run lint` dan `npm run build`
   - `git add . && git commit -m "feat: pesan singkat progres hari ini"`
   - `git push -u origin feat/slice-0-katalog-statis` *(cukup `git push` di hari berikutnya)*
   - Di hari Senin, klik **Create draft pull request** di GitHub (pilih panah kecil di samping tombol *Create pull request*).
   - Tulis **3 baris Daily Exit Check** di kolom komentar Draft PR tersebut (format di bawah).
4. **Jumat (Konsolidasi Slice — Tanpa Materi Baru):**
   - Tuntaskan seluruh fitur Slice + 1 catatan tugas konsolidasi mingguan (`tugas/minggu-<n>-slice-<x>.md`)
   - Pastikan `npm run lint` dan `npm run build` lulus **0 error**
   - Klik tombol **Ready for review** di halaman PR GitHub
   - Minta **minimal 1 rekan satu squad** mereview PR-mu
5. Jika ada komentar perbaikan → revisi di branch yang sama → commit & push lagi *(PR otomatis ikut terbarui)*
6. Setelah di-approve → **KAMU sendiri yang menekan tombol Merge** di GitHub sebelum sesi Sprint Review hari Sabtu!

> [!NOTE]
> **Mengapa sekarang pembuat PR yang menekan Merge?**  
> Di Bulan 1 (saat masih mengelola dokumen awal), rekanmu membantu menekan merge. Mulai fase coding di Bulan 2, **pembuat PR sendiri yang melakukan merge setelah di-approve** — supaya kamu bertanggung jawab mengecek kondisi akhir branch (lint, build, dan conflict) sebelum masuk ke `main`.

## Penamaan branch & pesan commit

Gunakan konvensi penamaan yang rapi dan seragam di seluruh tribe:
- **Nama branch (1 per minggu/slice):** `feat/slice-0-katalog-statis`, `feat/slice-5-tailwind-kategori-hooks`
- **Awalan pesan commit:**
  - `feat:` untuk fitur atau potongan slice baru (contoh: `feat: buat komponen ProductCard bertipe`)
  - `fix:` untuk perbaikan bug (contoh: `fix: cegah input harga bernilai negatif`)
  - `docs:` untuk catatan konsolidasi atau kontrak API (contoh: `docs: lengkapi tugas konsolidasi minggu 1`)

## Format Daily Exit Check (Komentar Draft PR — Senin–Kamis)

Setiap sore di Blok 3, tidak perlu membuat file laporan `.md` terpisah per sesi. Cukup tambahkan **1 komentar singkat** di halaman Draft PR GitHub-mu dengan format 3 baris ini:

```markdown
**Exit Check — [Hari, Tanggal] (Unit yang dipelajari hari ini)**
1. **Yang sudah jalan hari ini:** ...
2. **Yang masih bingung / error:** ... *(tulis "Tidak ada" jika aman)*
3. **Cek pemahaman:** [jawaban singkat 1-2 kalimat atas pertanyaan cek pemahaman unit hari ini]
```

> **Kenapa format ini sangat ampuh?** Mentor dan rekan squad bisa melihat progres harianmu secara transparan tanpa membebanimu menulis banyak file laporan terpisah. Pertanyaan nomor 2 **bukan tanda kamu gagal** — justru sinyal dini agar mentor bisa langsung membantumu di Blok 2 besok pagi!

## Isi Deskripsi Pull Request (Template Wajib 3 Pertanyaan)

Saat pertama membuka Draft PR di GitHub (atau di `.github/pull_request_template.md`), isi deskripsi utama PR dengan 3 hal ini:
1. **Apa yang dibuat di Slice ini?**
2. **Cara mencobanya di browser?**
3. **Bagian mana yang minta perhatian khusus dari reviewer?**

## Checklist review wajib (Pembuat PR & Reviewer — Jumat)

Karena proyek latihanmu **belum memakai CI otomatis di GitHub**, pengecekan kualitas dilakukan secara **manual di terminal** sebelum PR di-merge:
- [ ] Kode bisa dijalankan di browser sesuai *"Cara mencobanya"* di deskripsi PR
- [ ] `npm run build` dan `npm run lint` lolos **tanpa error** di terminal lokal
- [ ] Nama variabel (`camelCase`), tipe/komponen (`PascalCase`), dan field API (`snake_case`) konsisten
- [ ] Ada penanganan untuk kondisi loading, data kosong, atau error (jika slice memanggil API)
- [ ] Komentar *Daily Exit Check* Senin–Kamis dan 1 file tugas konsolidasi mingguan sudah lengkap

Komentar review ditulis **spesifik dan sopan**:
- ❌ *"Kodenya jelek."*
- ✅ *"Bagian `handleSubmit` ini bisa dipecah jadi fungsi validasi terpisah biar lebih mudah dibaca — mau coba?"*

## Kalau ada conflict

Conflict artinya ada perubahan yang bertumpuk di baris file yang sama. Ini normal di kerja tim. Selesaikan **di branch-mu sendiri** dengan perintah yang aman:
```bash
git fetch origin
git merge origin/main
```
Perbaiki bagian yang ditandai conflict di VS Code, jalankan ulang `npm run lint` dan `npm run build`, lalu commit dan push kembali.

## Cek pemahaman

1. Apa perbedaan **Draft PR** (Senin–Kamis) dengan **Ready for review** (Jumat)?
2. Mengapa pembuat PR (bukan reviewer) yang bertanggung jawab menekan tombol *Merge* setelah di-approve?
3. Apa yang terjadi kalau kamu push commit baru ke branch yang Draft PR-nya sudah terbuka di GitHub?

---

Lanjut ke: **[04-format-minta-bantuan.md](04-format-minta-bantuan.md)**
