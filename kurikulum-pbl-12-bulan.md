# Kurikulum Project-Based Learning 12 Bulan
### Platform Omnichannel UMKM — React, NestJS, PostgreSQL, Redis, WAHA & n8n

**Versi 4.0 (Edisi AI-Augmented Engineering)** — upgrade dari v3.0. Perubahan utama: menyesuaikan kecepatan dan kedalaman proyek untuk era AI coding yang masif. Menerapkan **Kebijakan AI 3 Level** per fase, model **Weekly Slice Anchor** (Senin–Kamis *adaptive pacing*, Jumat Konsolidasi, Sabtu Sprint Review tanpa materi baru) di Bulan 2–4, mengompres pengulangan CRUD di Bulan 6 secara paralel antar 3 squad, serta menaikkan kelas masalah di Bulan 7–11 ke **Payment Gateway Webhook + Locking, Redis/BullMQ, WAHA, Ekspedisi, n8n + AI WhatsApp Order Ingestion (Human-in-the-Loop), Live Beta UMKM Asli, dan Load Testing (`k6`)**.

> **Product menjadi kendaraan belajar, bukan hadiah setelah peserta selesai belajar.**  
> Lihat ringkasan peta slice lengkap di [PETA-SLICE-BULAN-2-12.md](PETA-SLICE-BULAN-2-12.md).

---

## 1. Program Overview

| | |
|---|---|
| **Peserta** | 12 lulusan SMA/SMK, sudah belajar HTML, CSS, Git & JavaScript dasar selama 2 bulan pre-program (99% belum pernah ngoding proyek nyata sebelumnya) |
| **Durasi** | 12 bulan |
| **Tech stack** | React, TypeScript, NestJS, PostgreSQL, Redis + BullMQ, MinIO/S3, WAHA, n8n, Playwright, k6, Git, Figma |
| **Tools kolaborasi** | simanajemen.my.id (board tugas, timeline, backlog) |
| **Model kerja** | Tribe-like (ala tim software development), diterapkan dari bulan 1 — bukan model kelas akademik |
| **Produk** | Satu **Platform Omnichannel UMKM** bersama (Web Marketplace + WhatsApp AI Order Automation, dibangun seluruh tribe) |
| **Ritme belajar** | Bulan 2–4: **Weekly Slice Anchor** (Senin–Kamis *adaptive pacing* + Daily Commit/Exit Check, Jumat Konsolidasi tanpa materi baru, Sabtu Sprint Review tanpa materi baru). Bulan 5–12: Sprint 2 mingguan. Rasio **30% teori : 70% praktik** |
| **Materi yang sudah ada** | Pre-class 2 bulan (HTML, CSS, CLI/Git/GitHub, JavaScript) dan modul React bootcamp — dipakai sebagai referensi, tidak diulang (lihat Bulan 2-4) |

### Ringkasan 4 Fase

| Fase | Bulan | Fokus | Kondisi di akhir fase |
|---|---|---|---|
| **1. Pra-Coding & Team Foundations** | 1-3 | Bulan 1: bekal pra-coding (AI, CT & Algoritma, Design, Pitching). Bulan 2-3: **Mini Katalog UMKM** (React + TypeScript + API palsu `json-server`) dibangun slice demi slice (AI Level 1: Tutor + *Code Defense*) | Peserta punya fondasi berpikir komputasional, desain, dan komunikasi; mampu bekerja sebagai **anggota software team**; Katalog jalan di frontend dan kontrak API-nya tertulis |
| **2. Full-stack Foundations** | 4-5 | Bulan 4: API palsu diganti backend asli (NestJS, PostgreSQL) dengan kontrak yang sama; Bulan 5: riset UMKM asli, desain Figma, arsitektur Docker, backlog, Sprint 0 + CI dasar (AI Level 2: Co-pilot) | Bulan 4: Katalog full-stack end-to-end. Bulan 5: tribe siap bangun produk nyata & **6 slice pondasi Sprint 0 sudah ter-merge di repo bersama** |
| **3. Product & Systems Engineering** | 6-10 | Sprint 2 mingguan paralel antar 3 squad (AI Level 3: Coding Agent): Core MVP (M6) → Payment & Locking (M7) → Redis/BullMQ, WAHA & Ekspedisi (M8) → n8n + AI WA Ingestion HITL (M9) → Analytics Omnichannel & Live Beta UMKM (M10) | Platform Omnichannel UMKM feature-complete dan sudah menjalani **Live Beta** bersama UMKM asli |
| **4. Production Engineering & Launch** | 11-12 | Automated Testing (Unit/Int/Playwright), **Load Testing (`k6`)**, OWASP Security Audit, CI/CD penuh, Observability, Game Day, Production Release `v1.0.0` & Demo Day | Produk stabil, teruji beban, aman, live di production, terdokumentasi, dan didemokan ke publik |

> **Bulan = jendela indikatif, bukan deadline kaku.** Yang dijaga adalah *capability* dan *checkpoint* (lihat Bagian 15). Kalau progress peserta lebih lambat dari rencana, yang digeser/dipotong adalah **scope fitur**, bukan kualitas dan bukan pemahaman dasar.

---

## 2. Learner Profile

- 12 lulusan SMA/SMK, latar belakang beragam; sudah melewati pre-class 2 bulan (HTML 14 bab, CSS 21, CLI/Git/GitHub 10, JavaScript 21 bab termasuk async & Web API) plus modul React bootcamp, tapi hampir semuanya belum pernah ngoding proyek nyata.
- **Kemampuan awal tidak seragam.** Kurikulum ini tidak mengasumsikan semua peserta sama cepat. Konsekuensi desainnya:
  - Pairing & squad rolling di awal supaya peer-learning merata.
  - Tiap topik punya **jalur inti** (wajib semua) dan **jalur tambahan** (stretch untuk yang lebih cepat / dukungan ekstra untuk yang butuh).
  - Chapter dipakai buat memperdalam sesuai minat, bukan buat memisahkan "yang jago" dan "yang belum".
- Tiap topik baru butuh **porsi latihan lebih besar daripada teori**.
- Peserta belajar dari hampir nol, jadi program ini mengutamakan *rasa aman untuk salah, tanya, dan minta bantuan* — tanpa itu, pairing/review/demo gak akan jalan.

---

## 3. Learning Philosophy

### 3.1 Dari linear ke product-driven

Draft awal berbentuk linear:

```text
TypeScript → React → Backend → Database → Project → Deployment
```

Versi 3 memakai siklus, dengan **bulan pertama membangun fondasi berpikir sebelum ngoding**:

```text
Mindset & Skill Berpikir (Bulan 1)
  ↓
Product
  ↓
Capability yang dibutuhkan
  ↓
Concept
  ↓
Practice
  ↓
Feature / Vertical Slice
  ↓
Review
  ↓
Reflection
  ↓
Capability meningkat  ──► kembali ke Product
```

Peserta tetap belajar teknologi secara terstruktur, tapi tiap materi harus makin terhubung dengan kebutuhan membangun software. Pola yang dihindari: *"Bulan ini belajar teknologi X, lalu selesai."* Pola yang dipakai: *"Kita butuh capability X untuk menyelesaikan problem Y, jadi konsep X diajarkan dan langsung dipraktikkan."*

**Kenapa pra-coding dulu di Bulan 1?** Peserta belum pernah ngoding proyek nyata. Sebelum loncat ke kode, mereka butuh bekal berpikir: memecah masalah (computational thinking), merancang solusi (desain aplikasi & bisnis), menyampaikan ide (pitching), dan memakai AI sebagai teman belajar — bukan alat ajaib yang menggantikan pemahaman. Bekal ini membuat proses coding di Bulan 2 dan seterusnya jauh lebih bermakna: peserta tahu *kenapa* mereka ngoding, bukan cuma *bagaimana*.

### 3.1a Walking Skeleton — Ganti Mock Jadi Asli

Product-driven sejak hari pertama coding (Bulan 2) tidak berarti beginner langsung membangun full-stack. Caranya: bangun **slice tipis yang jalan dari awal**, dengan layer di bawahnya di-*mock*, lalu ganti mock dengan yang asli satu per satu.

```text
Bulan 2-3: React (asli) → json-server (mock)
Bulan 4  : React (asli) → NestJS (asli) → PostgreSQL (asli)   ← kontrak API tetap
```

Kenapa begini:
- Produk ada sejak minggu pertama coding, jadi tiap konsep punya alasan konkret.
- Beban kognitif dijaga: peserta hanya perlu paham satu layer baru pada satu waktu.
- Kontrak API (tabel endpoint) muncul secara alami dan jadi spesifikasi backend.
- Saat mock diganti asli, peserta *melihat* apa yang dikerjakan tiap layer.

Syaratnya: starter repo yang siap dari hari pertama coding (Bulan 2), konsep minimum tiap slice yang dijaga mentor (tulang punggung), dan mini-lesson 20-30 menit sebelum slice, bukan kuliah panjang.

### 3.2 Learning Loop per Topik

Sebisa mungkin setiap materi baru mengikuti pola:

```text
Why → Concept → Practice → Product application → Review → Reflection
```

Contoh (validation di API):

| Langkah | Isi |
|---|---|
| **Why** | Kenapa API perlu validation? Apa yang terjadi kalau user kirim data ngawur? |
| **Concept** | DTO + validation di NestJS |
| **Practice** | Latihan kecil: bikin DTO untuk `CreateProductDto`, coba kirim data salah |
| **Product application** | Implement validation di Product API |
| **Review** | Code review PR-nya (validasi udah lengkap? pesan error jelas?) |
| **Reflection** | Bug apa yang bisa terjadi tanpa validation? Ada yang ketinggalan di PR kita? |

Pola ini dipakai secara konsisten kalau relevan; gak semua topik butuh keenam langkah (topik kecil boleh diringkas).

### 3.3 Vertical Slice — Konsep Inti

**Vertical slice** = satu fitur kecil yang diselesaikan **end-to-end**, dari UI sampai database dan balik lagi, sampai bisa didemokan.

```text
Feature
  ↓
UI (React)
  ↓
API (NestJS controller + DTO)
  ↓
Business logic (service)
  ↓
Database (PostgreSQL)
  ↓
Testing / manual verification
  ↓
Demo
```

**Bukan begini:**

```text
Minggu 1 = frontend
Minggu 2 = backend
Minggu 3 = database
```

**Tapi begini** (progression slice yang dipakai dari Bulan 4 dan seterusnya):

```text
Create Product → List Product → Edit Product → Delete Product → Product Image
```

Kenapa penting: peserta belajar **delivery** (menyelesaikan sesuatu yang benar-benar jalan), bukan cuma syntax atau framework. Slice juga membuat squad & chapter alami saling bergantung: frontend, backend, dan data ketemu di satu fitur.

**Slice Checklist** (dipakai sebagai patokan "slice ini beres"):

- [ ] User bisa melakukan aksinya lewat UI
- [ ] UI memanggil API yang sesuai API contract
- [ ] Data divalidasi di API dan tersimpan/terbaca dari database
- [ ] Kasus error utama ditangani (input salah, data tidak ada, gagal jaringan)
- [ ] Sudah dicoba manual (happy path + minimal satu kasus gagal) dan hasilnya dicatat di PR
- [ ] PR sudah direview & di-merge
- [ ] Bisa didemokan

### 3.4 Prinsip Isi: "Teach what the product and learner capability currently require"

Mulai sederhana, naikkan kompleksitas bertahap sesuai kebutuhan produk dan kesiapan peserta. **Tidak dimasukkan** (kecuali ada kebutuhan produk yang jelas & peserta sudah siap):

- microservices, Kubernetes, distributed systems kompleks
- banyak design pattern & enterprise architecture
- tool/teknologi tambahan hanya supaya terlihat "seperti perusahaan"
- ceremony tambahan yang gak punya tujuan belajar/delivery yang jelas

**Filter keputusan** untuk setiap materi, aktivitas, ceremony, atau tool:

> *"Apakah ini membantu peserta menjadi lebih mampu membangun, memahami, menguji, mengirimkan, atau bekerja sama dalam sebuah software product?"*

Kalau jawabannya gak jelas, gak usah dimasukkan.

---

## 4. Graduate Capabilities

Setelah menyelesaikan program, peserta diharapkan mampu (dengan pendampingan minimal untuk masalah yang sudah dikenal, dan tahu cara mencari bantuan untuk yang belum dikenal):

### Technical
- memahami dan memakai TypeScript
- membangun UI dengan React
- membangun REST API dengan NestJS
- menggunakan PostgreSQL (SQL dasar, relasi, integrasi lewat ORM)
- menghubungkan frontend, backend, dan database dalam satu fitur
- memahami testing dasar (manual, unit, integration, E2E sederhana)
- memahami deployment dan production basics

### Software Engineering
- memakai Git workflow (branch, commit, PR, merge, resolve conflict)
- melakukan dan menerima code review
- debugging secara sistematis
- membuat task breakdown
- bekerja dengan API contract
- memahami basic architecture
- menulis dokumentasi teknis

### Team
- bekerja dalam squad, melakukan pairing
- memberi dan menerima feedback
- melakukan demo dan retrospective
- menyelesaikan task secara mandiri
- meminta bantuan dengan konteks yang jelas
- berkolaborasi lintas squad

### Product
- memahami problem user
- membuat requirement sederhana
- memahami trade-off
- menghubungkan technical work dengan product outcome
- melakukan iterative delivery

### Computational Thinking, Desain Produk/Bisnis & Komunikasi
- memecah masalah lewat computational thinking (dekomposisi, pengenalan pola, abstraksi, algoritma) dan menuangkannya ke flowchart sebelum ngoding
- membaca dan menggambar ERD sederhana untuk merancang struktur data
- memahami prinsip dasar desain aplikasi (UX, wireframe) dan desain bisnis (value proposition, model bisnis ringan, sudut pandang pelanggan)
- mempresentasikan/pitching hasil kerja secara ringkas dan meyakinkan (ala demo day/hackathon)
- memakai AI sebagai asisten secara bertanggung jawab: paham etika dasarnya, bisa menyusun prompt yang jelas, dan memakainya untuk bantu berpikir, riset, aktivitas harian, proyek kreatif, serta merancang alur/struktur aplikasi dan ide bisnis ringan — bukan untuk mengerjakan semuanya secara buta tanpa dipahami

### Production
- memahami testing dan CI/CD
- melakukan deployment
- memahami logging/monitoring
- memahami basic operational responsibility

> **Batasan klaim:** program ini memberi fondasi yang kuat dan pengalaman membangun produk nyata dalam tim. Hasilnya **bukan** "professional software engineer penuh" — peserta yang mulai dari nol dalam 12 bulan realistisnya siap lanjut belajar, magang, atau posisi entry-level *dengan pendampingan*, lengkap dengan portofolio nyata.

---

## 5. Product Context

**Platform Omnichannel UMKM** — marketplace/etalase web yang terhubung dengan **otomatisasi transaksi WhatsApp (WAHA + n8n + AI Ingestion)** agar UMKM Indonesia dapat berjualan lewat web maupun chat WA tanpa stok berantakan. Satu produk bersama, dibangun seluruh tribe.

| Aktor | Kebutuhan utama |
|---|---|
| **UMKM (merchant & staff/kasir)** | Daftar, kelola produk & foto, terima order dari Web **dan** chat WA secara tersinkronisasi, konfirmasi transaksi WA dalam 1 klik, cek laporan omzet omnichannel |
| **Buyer** | Cari & filter produk cepat, belanja multi-toko, cek ongkir ekspedisi, bayar lewat payment gateway sandbox, pantau resi, atau pesan langsung via WhatsApp |

**Roadmap fitur (indikatif berbasis MoSCoW, bukan kontrak per bulan):**

| Epic / Fitur | Prioritas | Isi | Kira-kira |
|---|---|---|---|
| **Core Marketplace MVP (Paralel 3 Squad)** | **Must-Have** | Auth/RBAC, onboarding toko UMKM, Product CRUD multi-merchant + upload object storage (MinIO/R2/S3), Storefront publik, search/filter/pagination + DB indexing + Deploy Staging pertama | Bulan 6 |
| **Transaksi Nyata & Payment Gateway** | **Must-Have** | Multi-merchant Cart, Checkout dengan DB Transaction & *row-level locking* (`SELECT ... FOR UPDATE`), Payment Gateway Sandbox (Midtrans/Xendit) + Webhook Signature Verification & Idempotency | Bulan 7 |
| **Async Architecture, WAHA & Ekspedisi** | **Must-Have** | Background Jobs (**Redis + BullMQ**, retry, DLQ), notifikasi **WAHA** & generate Invoice PDF via worker, serta **Shipping Adapter** (RajaOngkir/Biteship sandbox + Mock + Redis Cache) untuk ongkir & resi | Bulan 8 |
| **n8n Workflow + AI WA Order Ingestion (HITL)** | **Must-Have** | Self-hosted **n8n** menerima webhook WAHA → buffer percakapan → **LLM Structured Output** ekstrak item/qty → Internal API NestJS (HMAC + Idempotency-Key) → konfirmasi penjual (**Human-in-the-Loop**) via WA/Dashboard → potong stok & catat omzet. Plus **AI Product Listing Helper** (foto → auto-draft listing) | Bulan 9 |
| **Analytics Omnichannel, Multi-Staff & Live Beta** | **Must-Have** | Laporan omzet Web vs WhatsApp, alert stok menipis, role Staff/Kasir + Audit Log, dan **Live Beta** bersama 3–5 UMKM asli | Bulan 10 |
| **Production Hardening & Launch** | **Must-Have** | Unit/Integration/Playwright E2E, **Load Testing (`k6`)**, Security Audit (OWASP), CI/CD penuh, Observability (Sentry/Logs), Backup/Restore, Game Day, & Release `v1.0.0` | Bulan 11–12 |
| Fitur pelengkap lain (jika kapasitas ada) | **Could-Have** | Rating/review, kupon diskon, pencarian semantik lanjutan | Pasca-MVP |

> **Catatan Scope Bulan 2–4 vs Bulan 5+:** Di Bulan 2–4 peserta membangun *Mini Katalog UMKM* secara mandiri per orang untuk fondasi React + TS + NestJS + PostgreSQL (AI Level 1–2). Mulai Bulan 5 seluruh 12 peserta bergabung di **1 repo produk asli bersama** dengan pembagian 3 squad paralel dan AI Level 3 (*Coding Agent*).

**Di luar scope** (kecuali tribe sepakat dan kapasitas ada): payment gateway live menggunakan uang sungguhan (cukup sandbox resmi), aplikasi mobile native, pemisahan jadi layanan-layanan terpisah (microservices), Kubernetes.

**Product Owner:** di awal dipegang mentor/guru atau squad riset; mulai Bulan 9-10 peran ini dirotasi ke peserta, mentor jadi advisor.

---

## 6. Tribe / Squad / Chapter Model

Diterapkan dari hari pertama, bukan cuma pas project besar.

| | Tribe | Squad | Chapter |
|---|---|---|---|
| **Isi** | Seluruh 12 peserta | Tim kecil 4 orang (3 squad) | Lintas squad, minat/keahlian sama |
| **Tujuan** | Satu produk bersama | Menyelesaikan slice/fitur end-to-end | Menaikkan capability teknis anggotanya |
| **Ritme** | Showcase tiap 2 minggu | Update harian/async, pairing, code review, sprint | 1 sesi/minggu, 30-60 menit |
| **Output** | Produk & keputusan tribe (standar, tools) | Fitur yang jalan, PR | Konvensi, catatan bersama, kemampuan anggota |

### Squad
- **Bulan 1-4 (fondasi):** rolling/gonta-ganti tiap 1-2 minggu supaya semua saling kenal & saling ajarin. Mulai Bulan 3, pairing juga mempertimbangkan siapa yang lebih kuat di area tertentu biar saling mengisi.
- **Mulai Bulan 5:** direstruktur jadi **3 squad cross-functional @ 4 orang**, lebih stabil (gak rolling lagi). Komposisi ideal: tiap squad punya kombinasi minat backend, frontend, dan design/QA. Tetap **semua ngoding lintas layer** — spesialisasi bukan silo, siapa pun bisa (dan perlu) menyelesaikan slice end-to-end.
- **Sekitar Bulan 8:** rotasi peran/chapter singkat dipertimbangkan (misal yang biasa di frontend mencoba QA sebentar) supaya gak cuma jago di satu bidang.

### Chapter
- Mulai kebentuk di **Bulan 4**, berdasarkan minat yang keliatan selama fondasi. Ada 4: **Backend, Frontend, Design, QA & DevOps.**
- Anggota punya satu chapter utama dan boleh ikut chapter kedua (terutama setelah rotasi Bulan 8).
- **Chapter = capability accelerator**, bukan kelas tambahan dan bukan rapat mingguan biasa. Materinya muncul berdasarkan kebutuhan sprint (detail di Bagian 11).

---

## 7. Operating Principles

1. **Product-first.** Produk (Mini Katalog UMKM) hidup sejak minggu pertama coding (Bulan 2), dan materi ditarik oleh slice yang membutuhkannya, bukan diajarkan per bulan teknologi. Konsep yang belum dibutuhkan slice tidak diajarkan.
2. **Pra-coding foundations.** Bulan 1 membangun fondasi berpikir (computational thinking, desain, pitching, AI literacy) yang membuat proses coding di bulan-bulan selanjutnya lebih bermakna.
3. **Vertical slice.** Fitur diselesaikan end-to-end, bukan per layer.
4. **Small batches.** Task kecil, PR kecil, slice kecil — supaya cepat direview dan cepat belajar dari feedback.
5. **Setiap sprint = delivery unit + learning unit.** Ada dimensi *Product*, *Engineering*, dan *Team* (Bagian 10).
6. **Ceremony seminimal mungkin, dengan tujuan jelas.** Satu ceremony = satu tujuan belajar/delivery. Kalau gak jelas, dihapus.
7. **Ownership di peserta.** Keputusan teknis skala squad diambil squad; standar tribe diputuskan bersama; mentor menjaga guardrail dan bertindak sebagai coach (Bagian 13).
8. **Minta bantuan dengan konteks.** Format singkat: *"Aku mau ngapain, sudah coba apa, error/hasilnya apa, dugaanku apa."* Stuck lebih dari ±20 menit → tanya pasangan → squad → chapter → mentor.
9. **Tidak ada ujian akademik dan tidak ada ranking.** Yang dilihat adalah bukti capability (Bagian 12).
10. **Timeline fleksibel, kualitas tidak.** Kalau telat, potong scope, bukan potong review/testing/pemahaman.
11. **Keputusan penting dicatat.** Decision log ringan (tanggal, keputusan, alasan) — misal pilihan Tailwind vs CSS module, TypeORM vs Prisma, konvensi penamaan.
12. **Kebijakan AI 3 Level (anti blind vibe-coding).** Bulan 2–3: AI = *Tutor* (wajib lulus *Code Defense* saat PR review); Bulan 4–5: AI = *Co-pilot* (ERD, kontrak API, & skenario uji tetap didesain manusia); Bulan 6–12: AI = *Coding Agent* secara penuh dengan standar penilaian tinggi pada arsitektur, concurrency, edge-case, automated test, & debugging.
13. **Weekly Slice Anchor (Bulan 2–4).** Senin–Kamis berjalan adaptif sesuai daya serap kelas dengan syarat wajib harian: *1 Daily Working Commit* + *Exit Check 3 baris* di komentar Draft PR GitHub. **Jumat** = hari konsolidasi & PR review (tanpa materi baru). **Sabtu** = Sprint Review / Demo & Retro (tanpa materi baru).

---

## 8. Capability Matrix

Capability seperti Git, debugging, code review, teamwork, dan product thinking **tidak pernah "selesai dipelajari"** — levelnya naik sepanjang 12 bulan.

**Legenda level:**

| Level | Arti |
|---|---|
| **Intro** | Diperkenalkan, dilakukan dengan bimbingan |
| **Core** | Fokus belajar bulan itu: diajarkan terstruktur + dilatih intensif |
| **Applied** | Dipakai membangun produk; belajar terjadi lewat pemakaian |
| **Developing** | Diperdalam sambil dipakai, menuju level lebih mandiri |
| **Continuous** | Dilatih terus di setiap sprint, gak ada titik "selesai" |

| Capability | M1 | M2 | M3 | M4 | M5 | M6-10 | M11-12 |
|---|---|---|---|---|---|---|---|
| Computational Thinking & Algoritma (flowchart) | Core | Applied | Applied | Applied | Applied | Applied | Applied |
| Desain Produk & Bisnis (UX ringan, value proposition) | Core | | Intro | | Core | Applied | |
| Pitching & komunikasi publik | Core | | | | Core | Continuous | Continuous |
| AI Literacy (etika, prompt engineering, AI sebagai asisten) | Core | Applied | Applied | Applied | Applied | Continuous | Continuous |
| Git & PR workflow | Intro | Core | Core | Core | Core | Continuous | Continuous |
| Debugging | | Core | Core | Core | Core | Continuous | Continuous |
| Code review | | Intro | Core | Core | Core | Continuous | Continuous |
| Pairing & teamwork | Core | Core | Core | Core | Core | Continuous | Continuous |
| Task breakdown & planning | Intro | Intro | Core | Core | Core | Continuous | Continuous |
| Komunikasi, demo & feedback | Intro | Core | Core | Core | Core | Continuous | Continuous |
| Ownership & delivery mandiri | | Intro | Intro | Core | Core | Continuous | Continuous |
| TypeScript | | Core | Core | Applied | Applied | Applied | Applied |
| React | | Core | Core | Applied | Applied | Applied | Applied |
| HTTP / REST API | | Intro | Core | Core | Core | Applied | Applied |
| Node.js & NestJS | | | | Core | Applied | Applied | Applied |
| PostgreSQL & data modeling | | | | Core | Core | Applied | Applied |
| Arsitektur & API contract | | | Intro | Intro | Core | Applied | Developing |
| ERD & data modeling (sebelum masuk DB asli) | Intro | | Intro | Applied | Core | Applied | Applied |
| Design & UX (Figma) | Intro | | | Intro | Core | Applied | Applied |
| Product thinking & requirement | Intro | Intro | Intro | Intro | Core | Continuous | Continuous |
| Testing & QA (manual → otomatis) | | | Intro | Intro | Intro | Developing | Core |
| Security awareness | | | | Intro | | Developing | Core |
| Deployment & CI/CD | | | | | Intro | Developing | Core |
| Logging, monitoring & operasi | | | | | | Intro | Core |
| Dokumentasi teknis | | Intro | Intro | Intro | Core | Applied | Core |

**Catatan:** Bulan 1 sepenuhnya pra-coding, sehingga React/TS/HTTP baru masuk di Bulan 2. CT, AI Literacy, dan Desain sudah Core di Bulan 1 karena itu fondasi berpikir yang dibangun sebelum ngoding. Class/OOP TypeScript sengaja baru ditarik di Bulan 4 saat NestJS membutuhkannya.

### Keterkaitan: Graduate Capability → Matrix → Bulan → Aktivitas → Bukti

Bagian ini memastikan tujuan akhir, capability matrix, isi bulanan, aktivitas squad/chapter, produk, dan bukti belajar **nyambung**, bukan berdiri sendiri.

| Graduate Capability | Baris matrix | Dilatih terutama di | Aktivitas squad / chapter | Bukti (Bagian 12) |
|---|---|---|---|---|
| CT, AI Literacy, Desain, Pitching | CT & Algo, AI Literacy, Desain Produk, Pitching | M1 (Core), dipakai terus | Workshop, output mingguan (flowchart, wireframe, pitch deck, ERD) | Output Bulan 1, kebiasaan di bulan-bulan selanjutnya |
| TypeScript, React | TypeScript, React | M2-3, dipakai terus | Slice Katalog + PR (Chapter Frontend mulai M4) | PR, showcase Katalog, penjelasan kode |
| REST API, NestJS, PostgreSQL, FE↔BE↔DB | HTTP/API, NestJS, PostgreSQL | HTTP sisi client M2-3; NestJS & PostgreSQL M4; dipakai M6-10 | Slice Katalog: json-server → NestJS → PostgreSQL; Chapter Backend | Katalog full-stack M4, trace request, PR slice |
| Testing dasar | Testing & QA | M11 (Intro sejak M3: test manual slice) | Test untuk slice sendiri, bug bash, Chapter QA & DevOps | Test di PR, bug report, partisipasi bug bash |
| Deployment & production basics | Deployment, Logging & operasi | M11-12 (Intro sejak M5, staging sejak M8) | Pipeline, deploy, game day, Chapter QA & DevOps | Deploy yang dilakukan sendiri, runbook, mini postmortem |
| Git workflow, code review, debugging | Git, Code review, Debugging | M2 dan seterusnya | PR kecil, review lintas squad, debug clinic | Riwayat PR & komentar review, kemampuan menjelaskan bug |
| Task breakdown, API contract, arsitektur, dokumentasi | Task breakdown, Arsitektur, Dokumentasi | M3-5, dipakai terus | Sprint planning, API contract, README/docs | Backlog buatan sendiri, dokumen teknis |
| Bekerja dalam squad, pairing, feedback, demo, retro | Teamwork, Komunikasi | M1 dan seterusnya | Pairing, sprint demo, retro, peer feedback | Peer feedback, catatan retro, demo |
| Memahami user, requirement, trade-off | Product thinking | M5 (Intro sejak M1) | Riset UMKM, persona, prioritisasi backlog | Problem statement, persona, keputusan scope |
| Ownership & mandiri | Ownership & delivery | M4 dan seterusnya | Slice dipegang sampai selesai | Slice yang selesai, kemampuan menjelaskan keputusan |

---

## 9. 12-Month Learning Roadmap

Format tiap bulan: **Tujuan → Fokus capability → Rencana mingguan → Aktivitas squad → Aktivitas chapter → Hasil produk → Bukti belajar → Checkpoint keluar.** Detail mingguan dari draft awal dipertahankan dan ditambah kolom *latihan & kaitan ke produk*.

---

# Phase 1 — Pra-Coding & Team Foundations (Bulan 1-3)

> **Tujuan fase:** Bulan 1 membangun fondasi berpikir dan soft-skill sebelum ngoding. Bulan 2-3 peserta mulai mampu bekerja sebagai anggota software team, dan **produknya sudah hidup sejak minggu pertama coding**. Bukan "bulan TypeScript, lalu bulan React", tapi satu produk kecil (Mini Katalog UMKM) yang tumbuh slice demi slice, dan teknologi ditarik saat slice membutuhkannya.

---

## Bulan 1 — Fondasi Pra-Coding: AI, Computational Thinking, Desain, & Pitching

**Tujuan:** Sebelum menulis satu baris kode pun, peserta punya bekal berpikir komputasional, kemampuan merancang solusi (desain aplikasi & bisnis), kemampuan menyampaikan ide (pitching), dan keterampilan memakai AI sebagai asisten belajar. Semua output Bulan 1 bersifat **project-based** — tiap minggu ada artefak nyata yang dihasilkan.

**Fokus capability:** Computational Thinking & Algoritma (Core), AI Literacy (Core), Desain Produk & Bisnis (Core), Pitching (Core), pairing & teamwork (Core), ERD (Intro), Git (Intro — untuk kolaborasi dokumen/artefak), task breakdown (Intro), product thinking (Intro).

**Squad:** 3 squad rolling @4 orang, ganti tiap 1-2 minggu. Meskipun belum ngoding, peserta sudah bekerja dalam tim kecil sejak hari pertama — membiasakan kolaborasi, pembagian peran, dan komunikasi.

### Minggu 1 — AI Literacy: Pengenalan, Etika, dan AI sebagai Teman Belajar

Peserta pertama kali berkenalan dengan AI secara mendalam: apa itu AI, apa yang bisa dan tidak bisa dilakukan, etika penggunaan, dan cara memakai AI sebagai asisten — bukan pengganti pemahaman.

| Sesi | Topik | Materi Inti | Output / Praktik |
|---|---|---|---|
| 1 | **Pengenalan AI & Etika** | Apa itu AI (ringkas, non-teknis), jenis AI yang relevan (generative AI, chatbot), apa yang AI bisa dan tidak bisa, bias & halusinasi, etika: kapan boleh pakai AI dan kapan harus pakai otak sendiri, plagiarisme vs bantuan | Diskusi kelompok: kasus-kasus etis (boleh/tidak boleh pakai AI untuk X?). Output: **"Piagam Etika AI Tribe"** — kesepakatan bersama tentang cara pakai AI yang bertanggung jawab selama program. |
| 2 | **Computational Thinking & Problem Solving dengan AI** | Pengenalan 4 pilar CT: dekomposisi, pengenalan pola, abstraksi, algoritma. Cara AI bisa membantu proses CT (brainstorming, memvalidasi logika), tapi tetap peserta yang berpikir | Latihan: ambil masalah sehari-hari (misal "merencanakan perjalanan" atau "mengelola stok toko"), pecah pakai 4 pilar CT. Coba minta bantuan AI untuk satu langkah, bandingkan dengan hasil berpikir sendiri. Output: **dokumen dekomposisi masalah** (tulis tangan/digital). |
| 3 | **Prompt Engineering Dasar: Cara Mengobrol dengan AI** | Anatomi prompt yang baik (konteks, instruksi, format output), teknik: zero-shot vs few-shot, iterasi prompt, cara memvalidasi jawaban AI, prompt untuk debugging dan penjelasan konsep | Workshop: peserta mencoba berbagai prompt untuk masalah yang sama, bandingkan hasilnya. Latihan: ubah prompt buruk jadi prompt baik. Output: **"Cheat Sheet Prompt Engineering"** per squad. |
| 4 | **AI untuk Aktivitas Harian & Proyek Kreatif** | Contoh penggunaan: AI untuk riset, merangkum informasi, brainstorming ide, membuat rencana, membuat konten sederhana. Batasan: selalu verifikasi output AI, jangan copy-paste tanpa paham | Mini-project: tiap squad pilih satu "masalah UMKM kecil" (misal: bikin deskripsi produk, rencana pemasaran sederhana, jadwal harian toko) dan selesaikan **dengan bantuan AI** — tapi harus bisa menjelaskan setiap langkah. Output: **presentasi mini** (5 menit per squad) tentang bagaimana mereka memakai AI dan apa yang mereka pelajari. |

### Minggu 2 — Computational Thinking & Algoritma

Minggu ini mendalami cara berpikir komputasional dan menuangkannya ke bentuk visual (flowchart, pseudocode) — skill yang akan sangat berguna saat mulai ngoding di Bulan 2.

| Sesi | Topik | Materi Inti | Output / Praktik |
|---|---|---|---|
| 1 | **Dekomposisi & Pengenalan Pola** | Memecah masalah besar jadi bagian kecil, mengenali pola yang berulang. Contoh: proses belanja online (cari produk → pilih → keranjang → bayar → kirim) | Latihan: ambil 3 proses bisnis UMKM nyata (menerima order, mengelola stok, melayani pelanggan), dekomposisi langkah-langkahnya. Output: **peta dekomposisi** (bisa pakai sticky notes, papan tulis, atau digital). |
| 2 | **Abstraksi & Algoritma** | Menyederhanakan masalah (abstraksi), menulis langkah-langkah solusi secara runtut (algoritma). Pengenalan pseudocode sederhana | Latihan: dari hasil dekomposisi sesi 1, tulis algoritma (dalam bahasa Indonesia/pseudocode) untuk satu proses. Misal: "Algoritma Menerima Order". Perbandingan: solusi berbeda untuk masalah yang sama. |
| 3 | **Flowchart** | Simbol-simbol flowchart (start/end, proses, decision, input/output), cara membaca dan menggambar flowchart, tools (draw.io, Mermaid, atau kertas) | Workshop menggambar flowchart: setiap squad mengambil satu fitur dari "Platform UMKM impian" dan menggambar flowchart alurnya. Misal: flowchart "User mendaftar sebagai UMKM" atau "Buyer checkout". Output: **flowchart per squad** (minimal 2 per squad). |
| 4 | **ERD Dasar (Pengenalan)** | Apa itu ERD, entitas, atribut, relasi (1-1, 1-N, N-N). Kenapa penting sebelum bikin database. Contoh: ERD sederhana toko online | Latihan: gambar ERD sederhana untuk "Mini Katalog UMKM" (entitas: Produk, Kategori, penjual). Belum harus sempurna — ini pengenalan. Output: **ERD draft pertama** per squad (akan direfined di bulan-bulan berikutnya). |

### Minggu 3 — Desain Aplikasi & Desain Bisnis

Peserta belajar berpikir dari sudut pandang pengguna (UX) dan dari sudut pandang bisnis — dua perspektif yang bikin coding jadi bermakna.

| Sesi | Topik | Materi Inti | Output / Praktik |
|---|---|---|---|
| 1 | **Desain Aplikasi — Prinsip UX Dasar** | Apa itu UX vs UI, prinsip: kemudahan pakai, konsistensi, feedback ke user, hierarki visual. Contoh baik vs buruk dari aplikasi nyata | Analisis: tiap squad pilih 2 aplikasi/website yang mereka pakai sehari-hari, identifikasi 3 hal bagus dan 3 hal buruk dari sisi UX. Output: **"UX Review"** singkat per squad (presentasi ke tribe 5 menit). |
| 2 | **Wireframe & Merancang Tampilan** | Apa itu wireframe (bukan desain cantik, tapi struktur), low-fi vs hi-fi, tools (kertas, Figma dasar), cara berpikir "halaman per halaman" | Workshop wireframe: setiap squad menggambar wireframe **3 halaman utama** Platform UMKM (misal: halaman daftar produk, detail produk, form tambah produk). Pakai kertas dulu, lalu pindah ke Figma (opsional). Output: **wireframe 3 halaman** per squad. |
| 3 | **Desain Bisnis — Value Proposition & Model Bisnis Ringan** | Apa itu value proposition, canvas sederhana (siapa pelanggannya, masalahnya apa, solusinya apa, keunggulannya apa). Model bisnis ringan: bagaimana platform UMKM bisa berguna (bukan cari untung, tapi dampak) | Workshop: tiap squad mengisi **Value Proposition Canvas** untuk Platform UMKM dari sudut pandang UMKM dan Buyer. Diskusi: kenapa UMKM mau pakai platform ini? Kenapa buyer mau beli di sini? Output: **Value Proposition Canvas** per squad. |
| 4 | **Sudut Pandang Pelanggan UMKM + AI untuk Merancang Ide Bisnis** | Empati pelanggan: persona sederhana (siapa UMKM-nya, apa masalahnya sehari-hari). Memakai AI untuk brainstorming fitur dan validasi ide bisnis | Latihan: buat **persona UMKM sederhana** (nama fiktif, jenis usaha, masalah utama, harapan dari platform). Pakai AI untuk brainstorming 10 fitur yang bisa membantu persona ini, lalu pilih 3 yang paling penting. Output: **persona + daftar fitur prioritas** per squad. |

### Minggu 4 — Pitching & Showcase Bulan 1

Bulan 1 ditutup dengan pitching — peserta belajar menyampaikan hasil kerja secara ringkas dan meyakinkan.

| Sesi | Topik | Materi Inti | Output / Praktik |
|---|---|---|---|
| 1 | **Pitching Dasar — Struktur & Teknik** | Struktur pitch: Problem → Solusi → Demo/Bukti → Hasil/Dampak → Call to Action. Teknik: storytelling sederhana, bahasa yang jelas, durasi (5-7 menit), tips nervousness | Latihan: tiap peserta menyampaikan pitch 2 menit tentang "kenapa Platform UMKM ini penting" (impromptu, belum pakai slide). Feedback dari pasangan. |
| 2 | **AI untuk Merancang Alur & Struktur Aplikasi** | Memakai AI untuk membantu merancang: user flow (alur pengguna), sitemap aplikasi, struktur fitur. Validasi hasil AI dengan flowchart & ERD yang sudah dibuat | Workshop: tiap squad memakai AI untuk merancang **user flow** Platform UMKM (dari landing page sampai checkout), lalu **memvalidasi** dengan menggambar flowchart manual. Output: **user flow + flowchart tervalidasi** per squad. |
| 3 | **Persiapan Pitch Deck & Gladi Resik** | Menyusun pitch deck sederhana (5-7 slide): cover, masalah, solusi (wireframe), alur (flowchart), data model (ERD), value proposition, rencana (apa yang akan dibangun di Bulan 2-12) | Tiap squad menyusun **pitch deck** menggunakan semua artefak yang sudah dibuat: wireframe, flowchart, ERD, value proposition, persona. Gladi resik presentasi. |
| 4 | **Showcase Bulan 1 — Pitch Day** | — | Tiap squad mempresentasikan pitch 7-10 menit + tanya jawab ke seluruh tribe. Format ala **demo day hackathon**: problem → solusi → bukti (wireframe, flowchart, ERD) → rencana. Peer feedback: tiap squad memberi apresiasi + saran ke squad lain. Output: **pitch deck final** + **rekaman/catatan feedback**. |

### Aktivitas Bulan 1
- **Squad:** update singkat harian (standup 10-15 menit atau tulis di board), pairing dalam workshop, retro di akhir minggu 2 dan 4.
- **Chapter:** belum ada (spesialisasi belum terlihat). Semua aktivitas tribe-level.
- **Git (Intro):** peserta diperkenalkan Git untuk mengelola artefak (dokumen, flowchart, wireframe) — bukan untuk kode, tapi membiasakan workflow (commit, push, kolaborasi).
- **Showcase akhir bulan:** lihat Minggu 4 Sesi 4 (Pitch Day).
- **Hasil:** Piagam Etika AI, cheat sheet prompt engineering, flowchart, ERD draft, wireframe, value proposition canvas, persona UMKM, user flow, pitch deck.
- **Bukti belajar:** artefak mingguan, showcase pitch, kemampuan menjelaskan hasil berpikir (CT, desain, bisnis) secara lisan, peer feedback.

**Checkpoint keluar Bulan 1:** tiap peserta bisa (1) memecah masalah menjadi langkah-langkah runtut menggunakan 4 pilar computational thinking; (2) menggambar flowchart alur fitur sederhana; (3) menggambar ERD dasar (entitas, atribut, relasi); (4) menggambar wireframe halaman sederhana; (5) menjelaskan value proposition Platform UMKM dari sudut pandang UMKM dan buyer; (6) memakai AI sebagai asisten dengan prompt yang jelas dan tetap memvalidasi hasilnya; (7) melakukan pitching 5-7 menit dengan struktur Problem → Solusi → Demo → Hasil.

---

## Cara Kerja Bulan 2-4: Walking Skeleton, "Ganti Mock Jadi Asli"

Setelah fondasi berpikir di Bulan 1, peserta mulai coding. Mereka tidak dilempar langsung ke full-stack. Produk dibangun dengan **layer palsu di bawahnya yang diganti asli bertahap** (Bagian 3.1a).

```text
Bulan 2-3:  React + TS (asli)  →  json-server (API palsu)
Bulan 4  :  React + TS (asli)  →  NestJS (asli)  →  PostgreSQL (asli)
                                   ↑ memenuhi kontrak API yang sama dengan json-server
```

**Produk:** *Mini Katalog UMKM* (daftar produk, tambah, edit, hapus, kategori, cari/filter). Ini sekaligus prototipe untuk Platform UMKM di Bulan 5.

**Aturan main:**
- **Repo per orang** (fork dari starter repo mentor). Squad rolling = grup pairing & review, bukan pemilik kode. Dengan begitu semua peserta membangun full-stack sendiri dan tidak ada yang cuma "kebagian satu layer".
- **Starter repo dari mentor:** Vite + React + TypeScript, oxlint + Prettier, `db.seed.json` berisi seed produk UMKM (field `snake_case`), `json-server` (**versi di-pin** ke 0.17.4; sintaks query pagination/filter mengikuti README starter karena bisa beda antar versi), PR template, satu perintah `npm run dev` yang menjalankan web + API palsu.
- **Loop tiap slice:** Mini-lesson 20-30 menit (konsep yang dibutuhkan slice ini) → kerja slice + pairing → PR & review → demo kecil → refleksi 5 menit (*apa yang hampir bikin bug?*).
- **Mini-lesson bukan kuliah.** Isinya Why → Concept → contoh kecil, sisanya praktik. Konsep yang belum dibutuhkan slice **tidak** diajarkan.
- **Tulang punggung konsep (urutan minimum).** Tiap slice punya konsep minimum yang wajib dikuasai sebelum lanjut (tabel di bawah). Slice boleh ditambah/dikurangi, tapi urutan konsep ini dijaga mentor supaya beginner tidak loncat terlalu jauh.
- **Flowchart sebelum ngoding.** Kebiasaan dari Bulan 1 diterapkan: sebelum memulai slice, peserta menggambar flowchart alur logika slice tersebut. Ini bukan formalitas — ini cara berpikir yang sudah dilatih.

### Tangga Slice Bulan 2-4

| # | Slice | Bulan | Konsep minimum yang ditarik | Layer |
|---|---|---|---|---|
| 0 | Katalog tampil (data hardcode) | 2 | Tipe dasar, `interface`, union/literal, komponen, props, `map` + `key`, conditional rendering | React |
| 1 | Katalog dari API (List) | 2 | `useEffect`, fetch, HTTP GET, status code, `Promise<T>`, loading/error state, generic `fetchJson<T>` | React ↔ json-server |
| 2 | Tambah Produk (Create) | 2 | Form terkontrol, `useState`, HTTP POST, `Omit`/`Partial`, kirim & tampilkan hasil | React ↔ json-server |
| 3 | Edit & Hapus | 2 | PATCH/PUT/DELETE, custom error class, `try/catch` bertipe, memecah module | React ↔ json-server |
| 4 | Detail Produk & navigasi | 2 | React Router, route param, lifting state | React |
| 5 | Kategori | 3 | Data relasi di `db.json`, component composition, styling standar tribe, custom hook `useProducts` | React ↔ json-server |
| 6 | Form yang layak | 3 | Validasi form, pesan error, context dasar | React |
| 7 | Cari, filter, halaman | 3 | Query params, debounce, state di URL, pagination, loading/error yang rapi | React ↔ json-server |
| 8 | Katalog siap tampil + **kontrak API tertulis** | 3 | Responsif dasar, README, merapikan kode, menulis tabel endpoint | React |
| 9 | List & Create — **mock diganti NestJS** | 4 | Node dasar, NestJS (module/controller/service/DTO), class TS, validation | React ↔ NestJS |
| 10 | Edit & Hapus + error konsisten | 4 | Exception NestJS, format error API, CORS | React ↔ NestJS |
| 11 | Data pindah ke PostgreSQL | 4 | SQL dasar, tabel, ORM (TypeORM/Prisma), `.env`, seed & migrasi | React ↔ NestJS ↔ PostgreSQL |
| 12 | Kategori & filter lewat JOIN | 4 | Relasi 1-N, `JOIN`, filter/search/pagination di server | React ↔ NestJS ↔ PostgreSQL |

### Bahan Belajar yang Sudah Ada (bacaan wajib sebelum slice, bukan sekadar rujukan)

| Sumber | Sudah menutup | Dipakai untuk |
|---|---|---|
| **Pre-class** (HTML 14 bab, CSS 21, CLI/Git/GitHub 10, JavaScript 21 bab termasuk async & Web API) | HTML/CSS, CLI, Git dasar, JS termasuk fetch/async | Slice 0-8: dirujuk saat peserta butuh menyegarkan JS/Git/CSS; **tidak** diajarkan ulang |
| **Modul React** (5 bab, 25 sub-bab — lihat pemetaan di bawah) | React dari dasar sampai routing & pola lanjutan | Tiap slice punya **bacaan wajib** dari bab tertentu yang harus dibaca peserta *sebelum* mini-lesson. Mini-lesson menjembatani konsep ke kasus Katalog UMKM, bukan mengulang isi bab. |

### Pemetaan Spesifik: Slice → Sub-bab Modul React

Pemetaan ini berdasarkan isi konkret tiap sub-bab (`modul-react-programmer-pit`), bukan hanya nama folder.

| Slice | Bacaan wajib (modul React) | Konsep kunci dari bacaan | Catatan |
|---|---|---|---|
| **Pra-Slice 0** (orientasi) | **1.1** Pengenalan React & Setup Environment | SPA vs MPA, Virtual DOM, Vite vs CRA, folder structure, JSX dasar | Peserta membaca di hari pertama coding (Bulan 2) sebelum mulai; bagian CRA bisa di-skip (kita pakai Vite) |
| **Slice 0** | **1.2** JSX & Rendering Elements, **1.3** Components & Props, **1.4** Styling dalam React, **4.1** Pengenalan TypeScript pada React | JSX lengkap, conditional rendering, list rendering, functional component, props (destructuring, default, children), CSS classes/modules, TS pada React | 4.1 dari Bab 4 ditarik ke sini karena kita pakai TS dari awal |
| **Slice 1** | **1.5** State & useState, **2.3** Component Lifecycle & useEffect, **2.4** API Integration & Async Operations | State vs props, useState, re-rendering, lifecycle phases, useEffect, dependency array, cleanup, fetch API, loading/error state | Bab 2.3 dan 2.4 adalah bacaan paling krusial sebelum slice ini |
| **Slice 2** | **2.1** Event Handling & Forms | SyntheticEvent, controlled components, form handling, multiple inputs, validasi input sederhana | |
| **Slice 3** | **2.2** Conditional Rendering & Lists (pendalaman), **2.5** State Management Lanjutan | Teknik conditional rendering lebih lanjut, key dan optimasi, useReducer (pengenalan), lifting state | 2.5 optional — cukup bagian lifting state |
| **Slice 4** | **3.4** React Router Routing Dasar | BrowserRouter, Route, Link, useParams, useNavigate | |
| **Slice 5** (Bulan 3) | **1.4** Styling dalam React, **4.2** Advanced Styling, **3.2** Custom Hooks | Utility-first CSS (Tailwind v4), component composition (`Button`, `Input`), Rules of Hooks, ekstraksi custom hook (`useCategories`, `useProducts`) | Standar styling tribe diputuskan di awal; memisahkan business logic dari komponen UI |
| **Slice 6** (Bulan 3) | **2.1** Event Handling & Forms (form validation), **4.1** TypeScript pada React, **3.1** useContext & Context API | Validasi murni (`validate.ts`), tipe `FormErrors` opsional, aksesibilitas (`aria-invalid`), Prop Drilling, arsitektur Context 3-file (`Context`, `Provider`, `Hook`), floating toast UI | Mengganti validasi HTML `required` dengan validasi client-side yang terstruktur dan feedback toast |
| **Slice 7** (Bulan 3) | **2.3** useEffect & Lifecycle (cleanup), **3.3** Performance Optimization, **3.5** React Router Advanced (Search Params) | Debounce pattern 400ms (`useDebouncedValue`), URL sebagai Single Source of Truth (`useSearchParams`), server query (`_sort`, `_order`, `_page`, `_limit`), pagination header `X-Total-Count` | Bab terpadat di Bulan 3: filter, pencarian, dan pagination tersimpan di URL, tahan refresh & shareable |
| **Slice 8** (Bulan 3) | **4.2** Advanced Styling (Responsive Design), Dokumentasi Teknis API & Code Review | Mobile-First breakpoints (`sm:`, `md:`, `lg:`), touch target 44px, penulisan spesifikasi endpoint di `docs/kontrak-api.md`, perbedaan mock vs NestJS | Hasil akhir: Mini Katalog UMKM v2 siap pakai + kontrak tertulis resmi untuk Chapter Backend di Bulan 4 |

> **Aturan pakai:** Peserta membaca bab yang dipetakan **sebelum** sesi mini-lesson slice itu. Mini-lesson hanya menjembatani konsep ke kasus Katalog UMKM (20-30 menit), bukan menjelaskan ulang seluruh isi bab. Kalau ada peserta yang belum baca, mentor tetap jalan — bacaan menjadi tanggungan peserta, bukan alasan memperlambat tribe.

### Peta Materi v1 → v3 (tidak ada yang hilang)

| Materi di draft awal | Sekarang muncul di |
|---|---|
| Setup TS/`tsconfig`, basic types, `any`/`unknown` | Slice 0 (starter sudah ter-setup; mentor jelaskan `tsconfig` seperlunya) |
| Type inference, union & intersection, object typing, `interface` vs `type` | Slice 0 |
| Function typing, optional/default param, enum & literal types | Slice 0-2 (fungsi bantu; `ProductStatus` sebagai literal union; enum dibahas singkat) |
| Generics & constraint | Slice 1 (`fetchJson<T>`), diperdalam di Slice 3 |
| Utility types (`Partial`, `Pick`, `Omit`, `Record`), modules | Slice 2-3 (`Omit<Product, 'id'>`, `Partial<Product>`, pecah `api/` & `types/`) |
| Error handling (custom error, `try/catch`), async/await + `Promise<T>` | Slice 1 & 3 |
| Class, access modifier, inheritance, abstract class, `implements` | **Bulan 4 minggu 1** (Slice 9): service/controller NestJS memakai class; ditarik saat dibutuhkan |
| Console app "Inventaris UMKM" + squad showcase | Diganti showcase Mini Katalog (akhir Bulan 2 dan 3) |
| React: component/JSX/props, state, form, conditional & list rendering, `useEffect`/fetch, Router | Slice 0-4 |
| React lanjutan: styling, composition, custom hooks, state kompleks/context, form validation, konsumsi API asli, pagination, mini-app lebih lengkap | Slice 5-8 |
| **Pra-coding (baru di v3)**: AI Literacy, CT & Algoritma, Desain Aplikasi & Bisnis, Pitching | **Bulan 1** (full 4 minggu, project-based) |

Tiap slice di atas memakai Learning Loop (Bagian 3.2) dan Slice Checklist (Bagian 3.3), disesuaikan skalanya untuk pemula.

---

## Bulan 2 — Katalog Produk Hidup: TypeScript + React lewat Slice 0-4

**Tujuan:** JS sudah dikuasai lewat pre-class, jadi Bulan 2 langsung membangun. TypeScript dan React masuk lewat Katalog, bukan sebagai bulan materi terpisah. Bersamaan itu peserta membangun kebiasaan tim: Git workflow, pairing, review, debugging, memecah tugas. Bekal berpikir dari Bulan 1 (CT, flowchart, ERD, AI) langsung diterapkan: **sebelum mulai slice, peserta gambar flowchart dulu**.

**Fokus capability:** TypeScript (Core), React (Core), Git & PR workflow (Core), pairing (Core), debugging (Core), HTTP dari sisi client (Intro), code review (Intro), task breakdown (Intro).

**Squad:** 3 squad rolling @4 orang, ganti tiap 1-2 minggu; pairing driver/navigator bergantian. Repo tetap milik masing-masing orang.

Sejak hari pertama coding, praktik teknis memakai versi mini dari engineering workflow:

```text
Flowchart → Learn → Practice → Implement → Commit → Review → Revise → Merge → Showcase
```

Artinya: tiap slice = flowchart dulu → branch kecil + PR + minimal satu reviewer (pasangan/squad lain) sebelum di-merge. PR template 3 pertanyaan: *Apa yang dibuat? Cara mencobanya? Bagian mana yang masih bikin bingung?*

### Minggu 1 — Orientasi React + Slice 0

Peserta pertama kali pakai React dan TypeScript. Minggu ini membangun pondasi konsep sebelum langsung ke slice. **Bacaan wajib modul React:** 1.1, 1.2, 1.3, 1.4, dan 4.1.

| Sesi | Unit Belajar | Mini-lesson | Kerja & kaitan ke produk |
|---|---|---|---|
| 1 | **Orientasi React** (→ modul `01a`) | Apa itu React, SPA vs MPA, Virtual DOM (ringkas bab 1.1); tur folder starter, Vite `npm run dev` | Peserta menjalankan starter repo pertama kali, eksplorasi folder structure, pahami apa yang sudah disiapkan. |
| 2 | **JSX & Komponen Bertipe** (→ modul `01b`) | JSX lengkap, functional component, props, destructuring, children (bab 1.2-1.3); TypeScript di React: props bertipe, `interface`, `type` (bab 4.1) | Peserta menulis `ProductCard` dan `ProductList` pertama, menerapkan tipe `Product`. **PR pertama** (memakai Git dari pre-class). |
| 3 | **Styling Kartu Produk** (→ modul `01c`) | CSS classes, `className`, inline style, responsive dasar (bab 1.4) | Kartu produk punya styling yang layak. Review lintas pasangan pertama. |
| 4 | **Slice 0 — Katalog Tampil** (→ modul `01d`) | `map` + `key`, conditional rendering, empty state, union/literal type | Menampilkan `Product[]` hardcode sebagai kartu produk yang sudah ter-style. Merapikan, commit, PR. |

**Evaluasi mini akhir minggu 1:** latihan mandiri ~2 jam — modifikasi `ProductCard` (tambah field, ubah styling, coba conditional rendering baru).

### Minggu 2 — State, Fetch, & Form + Slice 1-2

Ini minggu terpadat: peserta belajar state, useEffect, fetch, dan form sekaligus. **Bacaan wajib modul React:** 1.5, 2.3, 2.4, 2.1.

| Sesi | Unit Belajar | Mini-lesson | Kerja & kaitan ke produk |
|---|---|---|---|
| 1 | **State & useState** (→ modul `02a`) | Konsep state vs props, `useState`, re-rendering (bab 1.5); latihan kecil: counter, toggle | Peserta paham kapan pakai state vs props. Latihan mandiri di starter. |
| 2 | **useEffect & Lifecycle** (→ modul `02b`) | Lifecycle phases, `useEffect`, dependency array, cleanup function (bab 2.3) | Peserta latihan: komponen yang log mount/unmount, timer sederhana. |
| 3 | **Slice 1 — Katalog dari API** (→ modul `02c`) | HTTP method/status code, DevTools Network, `fetch`, `Promise<T>`, generic `fetchJson<T>`, loading/error state (bab 2.4) | Katalog ambil data dari `json-server`. **Debug clinic** 20 menit: baca error TS, cek tab Network, isolasi bug. |
| 4 | **Event Handling & Form** (→ modul `02d`) | SyntheticEvent, controlled components, `onChange`, multiple inputs (bab 2.1) | Peserta latihan form kecil terpisah (input nama + preview). Task breakdown pertama di board. |
| 5 | **Slice 2 — Tambah Produk** (→ modul `02e`) | `Omit`/`Partial`, HTTP POST, form terkontrol lengkap | Form tambah produk lewat POST ke `json-server`. PR + review. |

### Minggu 3 — CRUD Lengkap + Slice 3

Fokus: menyelesaikan CRUD dan mulai menangani error dengan lebih rapi. **Bacaan wajib modul React:** 2.2, 2.5 (bagian lifting state).

| Sesi | Unit Belajar | Mini-lesson | Kerja & kaitan ke produk |
|---|---|---|---|
| 1 | **HTTP Methods & API Patterns** (→ modul `03a`) | PATCH vs PUT, DELETE, REST convention, status code 204, custom error class (pendalaman bab 2.4) | Peserta menulis `updateProduct` dan `deleteProduct` di `api/products.ts`. |
| 2-3 | **Slice 3 — Edit & Hapus** (→ modul `03b`, 2 sesi) | `ApiError` class, `Partial<T>`, state lokal `isEditing`, pola update/filter di state (bab 2.2 pendalaman) | Edit inline dan hapus produk dengan konfirmasi. Sesi 1: edit. Sesi 2: hapus + error handling. PR + review. |
| 4 | **State Management Patterns** (→ modul `03c`) | Lifting state, kapan state di parent vs child, pola `setItems(current => ...)` (ringkasan bab 2.5) | Peserta merapikan alur data di `ProductsPage` → `ProductList` → `ProductCard`. **Retro pertama** di akhir sesi. |

### Minggu 4 — Routing, Konsolidasi + Slice 4

Penutup Bulan 2. **Bacaan wajib modul React:** 3.4.

| Sesi | Unit Belajar | Mini-lesson | Kerja & kaitan ke produk |
|---|---|---|---|
| 1 | **React Router Dasar** (→ modul `04a`) | `BrowserRouter`, `Routes`, `Route`, `Link`, `useParams` (bab 3.4); SPA navigation vs full reload | Peserta latihan routing minimal di sandbox kecil sebelum implementasi di Katalog. |
| 2 | **Slice 4 — Detail & Navigasi** (→ modul `04b`) | Route param bertipe, fetch satu produk, dependency array `[id]` | Halaman detail produk. Tiga halaman Katalog: list, detail, tambah. PR + review. |
| 3 | **Konsolidasi & Refactor** (→ modul `04c`) | Code smell sederhana, rapikan import, hapus kode mati, tulis README | Peserta merapikan seluruh kode, tulis README singkat. |
| 4 | **Showcase** | — | Tiap peserta/pasangan mendemokan "Mini Katalog UMKM v1" ke tribe, saling kasih peer feedback (bukan dinilai per individu). Pakai teknik pitching dari Bulan 1. |

### Aktivitas Bulan 2
- **Penerapan bekal Bulan 1:** flowchart sebelum slice, AI sebagai asisten debugging/belajar (dengan etika yang sudah disepakati), ERD sebagai referensi struktur data.
- **Squad:** update singkat harian (standup 10-15 menit atau tulis di board), pairing, PR + review, retro di akhir minggu 2 dan 4.
- **Chapter:** belum ada (spesialisasi belum terlihat). Diganti *debug clinic* tribe-level kalau dibutuhkan.
- **Showcase akhir bulan:** lihat minggu 4 sesi 4.
- **Hasil:** Katalog Produk (list, tambah, edit, hapus, detail) dengan API palsu.
- **Bukti belajar:** riwayat PR & komentar review, showcase, kemampuan menjelaskan kode sendiri saat pairing, catatan retro, latihan evaluasi mini, flowchart per slice.

**Checkpoint keluar Bulan 2:** tiap peserta bisa (1) branch → commit → PR → revisi sesuai review → merge, tanpa dibantu; (2) memakai tipe dasar TS di kode sendiri (tanpa `any` sembarangan); (3) membuat komponen React dengan state, list, dan fetch dari API; (4) menjelaskan apa yang terjadi di tab Network saat Katalog dibuka; (5) menjelaskan konsep SPA, component, props, state, dan useEffect dengan kata-kata sendiri; (6) menggambar flowchart alur logika slice sebelum ngoding.

---

## Bulan 3 — Katalog Lengkap: React Lanjutan lewat Slice 5-8

**Tujuan:** Katalog makin nyata (kategori, form layak, cari/filter, halaman). Peserta makin lancar bikin UI interaktif dan makin paham kontrak antara frontend dan API. Bulan 3 ditutup dengan **kontrak API tertulis** yang menjadi spesifikasi backend Bulan 4.

**Fokus capability:** React (Core), HTTP/REST dari sisi client (Core), code review (Core), task breakdown (Core), komunikasi & demo (Core), arsitektur & API contract (Intro), testing manual (Intro).

Squad rolling masih jalan; mulai dipasangkan berdasarkan siapa yang lebih kuat di area tertentu biar saling isi.

### Minggu 1 — Kategori, Tailwind CSS & Custom Hook (Slice 5)

Keputusan standar styling tribe diambil sebelum minggu ini dimulai. **Bacaan wajib modul React:** 1.4, 4.2, 3.2.

| Sesi | Unit Belajar | Mini-lesson | Kerja & kaitan ke produk |
|---|---|---|---|
| 1 | **Styling Tailwind & Komponen UI** (→ modul `01a`) | Utility-first CSS, setup `@tailwindcss/vite`, component composition (`Button`, `Input`, `Badge`), HTMLAttributes, varian bertipe TS | Migrasi `index.css` ke Tailwind v4; bangun komponen atomik UI dengan varian. |
| 2 | **Konsep & Pola Custom Hook** (→ modul `01b`) | Mengapa custom hook? Rules of Hooks, pemisahan logika stateful vs UI, contoh `useCategories` | Buat `src/types/category.ts`, `src/api/categories.ts`, dan `useCategories.ts` (dengan cleanup flag `ignore`). |
| 3 | **Slice 5 — Kategori & useProducts** (→ modul `01c`) | Ekstraksi `useProducts` dari `ProductsPage`, dropdown kategori di form, badge nama kategori di kartu produk | `ProductsPage` menjadi sangat ringkas; relasi `category_id` aktif secara dinamis. PR + review. |
| 4 | **Pemantapan & Ketahanan API** (→ modul `01d`) | Graceful degradation (penanganan error terisolasi saat `/categories` gagal), pembuatan `Badge.tsx` | Uji ketahanan aplikasi jika API kategori down; latihan mandiri & peer review. |

### Minggu 2 — Validasi Form & Notifikasi Global Context (Slice 6)

Fokus ke UX pengisian data dan umpan balik sistem. **Bacaan wajib modul React:** 2.1, 4.1, 3.1.

| Sesi | Unit Belajar | Mini-lesson | Kerja & kaitan ke produk |
|---|---|---|---|
| 1 | **Validasi Form & Arsitektur Input** (→ modul `02a`) | Kelemahan HTML `required`, pemisahan validasi murni (`validate.ts`), tipe `FormErrors` opsional, aksesibilitas (`aria-invalid`) | Peserta menulis fungsi validasi murni yang menolak harga <= 0, stok negatif, dan nama kosong. |
| 2 | **Context API & Notifikasi Global** (→ modul `02b`) | Prop Drilling problem, arsitektur Context 3-file (`Context`, `Provider`, `Hook`), auto-dismiss `setTimeout`, mount di `main.tsx` | Membangun `ToastContext`, `ToastProvider`, dan `useToast` dengan container floating toast di bawah layar. |
| 3 | **Slice 6 — Validasi & Context** (→ modul `02c`) | Pencegahan submit (`early return`), integrasi `validate()` di `ProductForm` & `ProductEditForm`, pemicu toast create/edit/delete | Form memblokir input salah dengan pesan visual merah; toast muncul otomatis saat aksi sukses. PR + review. |
| 4 | **Pemantapan & Multi-variant Toast** (→ modul `02d`) | Toast tipe `success`, `error`, `info`, real-time error clearance saat user mengetik | Menambah warna toast; membersihkan error seketika saat user memperbaiki input. **Retro sprint 2**. |

### Minggu 3 — Cari, Filter, Urutkan, Pagination & URL State (Slice 7)

Bab terpadat di Bulan 3: optimasi performa dan skalabilitas data. **Bacaan wajib modul React:** 2.3, 3.3, 3.5.

| Sesi | Unit Belajar | Mini-lesson | Kerja & kaitan ke produk |
|---|---|---|---|
| 1 | **Debounce & Optimasi Input** (→ modul `03a`) | Bahaya live search tanpa debounce, race conditions, timer `setTimeout` + cleanup di `useEffect`, hook `useDebouncedValue` | Membedakan `urlFilters.q` (instan di input) vs `activeFilters.q` (debounced 400ms ke API). |
| 2 | **URL State & Server Query** (→ modul `03b`) | URL sebagai Single Source of Truth (`useSearchParams`), shareable link, tahan refresh, membaca header `X-Total-Count`, `fetchPage` | Memperbarui `http.ts` dan `products.ts` dengan query string `URLSearchParams`. |
| 3 | **Slice 7 — Cari, Filter, Pagination** (→ modul `03c`) | Filter bar terkontrol (`ProductFilters`), tombol navigasi halaman (`Pagination`), `reloadToken` pada mutasi data di `useProducts` | Menggabungkan search, dropdown kategori, sorting harga, pagination 6 produk/halaman di `ProductsPage`. PR + review. |
| 4 | **Pemantapan & Edge Cases** (→ modul `03d`) | Aturan reset `page: 1` saat ganti filter, empty state pencarian kosong, uji tombol browser Back/Forward | Menangani skenario pencarian tanpa hasil; tombol reset filter; deep linking test. |

### Minggu 4 — Desain Responsif, Kontrak API Tertulis & Showcase (Slice 8)

Penutup Bulan 3 dan jembatan ke Backend Bulan 4. **Bacaan wajib modul React:** 4.2 & Dokumentasi API.

| Sesi | Unit Belajar | Mini-lesson | Kerja & kaitan ke produk |
|---|---|---|---|
| 1 | **Desain Responsif & Layout Mobile** (→ modul `04a`) | Pendekatan Mobile-First di Tailwind (`sm:`, `md:`, `lg:`), kenyamanan sentuhan jari 44px, grid adaptif kartu produk | Menguji dan merapikan layout katalog di Chrome DevTools Device Mode (iPhone SE 375px, Pixel, iPad). |
| 2 | **Slice 8 — Kontrak API Tertulis** (→ modul `04b`) | Mengapa kontrak API krusial bagi backend? Audit endpoint di `src/api/`, menulis `docs/kontrak-api.md`, perbedaan mock vs NestJS | Mengisi tabel spesifikasi endpoint (method, path, body, response, error). Mencatat keputusan di `docs/decision-log.md`. |
| 3 | **Audit Kualitas Kode** (→ modul `04c`) | Menjalankan `npm run lint` (`oxlint`) & `npm run build`, membersihkan dead code, persiapan skrip demo showcase 5 menit | Squad membersihkan seluruh warning, gladi resik presentasi alur produk dan presentasi kontrak API. |
| 4 | **Showcase Mini Katalog UMKM v2** | — | Tiap squad mendemokan aplikasi v2 dan mempresentasikan dokumen Kontrak API ke Chapter Backend. Survei peminatan peran. |

### Aktivitas Bulan 3
- **Penerapan bekal Bulan 1:** flowchart sebelum slice, wireframe sebagai referensi desain UI, AI sebagai asisten.
- **Squad:** update harian, pairing berbasis kekuatan, **code review dengan checklist dasar** (nama jelas? tipe benar? ada bug yang kelihatan? bisa dijalankan?), retro tiap akhir minggu 2 dan 4.
- **Chapter:** belum resmi. Di akhir bulan dilakukan *survei minat singkat* (backend / frontend / design / QA & DevOps) sebagai bahan pembentukan chapter di Bulan 4.
- **Persiapan Bulan 4:** mentor + calon Chapter Backend memutuskan **ORM (TypeORM atau Prisma) — pilih satu**, dicatat di decision log.
- **Hasil:** Mini Katalog UMKM v2 + kontrak API tertulis.
- **Bukti belajar:** PR + review yang lebih substansial, showcase, kemampuan menjelaskan alur state/data dan isi kontrak API.
- **Capability snapshot** pertama (akhir Bulan 3, Bagian 12.2).

**Checkpoint keluar Bulan 3:** tiap peserta bisa (1) membangun antarmuka web modern dengan component composition atomik, Tailwind CSS v4, dan custom hooks; (2) menerapkan arsitektur validasi form murni serta sistem notifikasi global menggunakan Context API (arsitektur 3 file); (3) mengimplementasikan pencarian ber-debounce 400ms, filter kategori dinamis, pengurutan, dan paginasi yang tersinkronisasi penuh ke URL search params (tahan refresh & shareable); (4) menyusun dan menjelaskan dokumen spesifikasi teknis Kontrak API (`docs/kontrak-api.md`) sebagai acuan resmi Chapter Backend di Bulan 4; (5) menjalankan audit kualitas kode (`oxlint` dan `npm run build` lulus 0 error), memberikan code review yang konstruktif di PR, dan mendemokan produk secara percaya diri pada showcase akhir bulan.

---

# Phase 2 — Full-stack Foundations (Bulan 4-5)

> Frontend, backend, dan database **tidak diajarkan sebagai tiga dunia terpisah.** Bulan 4 mengganti API palsu Katalog dengan backend asli, slice demi slice. Bulan 5 bukan cuma dokumentasi: di akhirnya sudah ada slice produk asli yang jalan.

---

## Bulan 4 — Ganti Mock Jadi Asli: Node.js, NestJS, PostgreSQL

**Tujuan:** paham cara kerja REST API dari sisi server, membangun backend yang memenuhi **kontrak API Bulan 3**, menghubungkannya ke PostgreSQL, dan menjalankan Katalog yang sama secara **end-to-end**.

```text
Sebelum:  React → HTTP → json-server (db.json)
Sesudah:  React → HTTP → NestJS → PostgreSQL → NestJS → HTTP → React
```

Frontend hampir tidak berubah (cukup ganti base URL via variabel environment). Justru itu buktinya bahwa kontrak API bekerja, dan peserta merasakan apa yang sebenarnya dilakukan tiap layer.

**Fokus capability:** HTTP/REST server side (Core), Node.js & NestJS (Core), PostgreSQL (Core), validation & error handling, debugging lintas layer, ownership (Core), testing manual (Intro), TypeScript class/OOP dasar (Applied, ditarik saat NestJS membutuhkannya).

Mulai bulan ini **Chapter** kebentuk berdasarkan minat yang keliatan selama fondasi (survei akhir Bulan 3 + pengamatan mentor). Selain squad harian ada sesi Chapter mingguan (30-60 menit). Squad tetap rolling; repo tetap milik masing-masing orang (backend di folder/repo terpisah dari frontend Katalog).

**ERD dari Bulan 1 diterapkan:** ERD draft yang digambar peserta di Bulan 1 sekarang menjadi acuan schema database asli. Peserta melihat langsung hubungan antara "gambar di papan" dan "tabel di PostgreSQL".

| Minggu | Slice | Mini-lesson (dipicu slice) | Kerja & kaitan ke produk |
|---|---|---|---|
| 1 | **Slice 9 — List & Create, mock diganti NestJS** | Client-server dari sisi server, Node dasar, npm; NestJS (module, controller, service, DTO, DI — konsepnya saja); **class TS** (property, constructor, access modifier, `implements`; inheritance/abstract secukupnya); DTO + validation | `GET /products` dan `POST /products` mengikuti kontrak Bulan 3, data masih di memori. Frontend cukup ganti base URL. |
| 2 | **Slice 10 — Edit & Hapus + error konsisten** | Exception NestJS (`NotFoundException`, dll.), format error konsisten, CORS, uji endpoint dengan REST client | `PATCH` dan `DELETE`, pesan error dari API tampil rapi di UI. |
| 3 | **Slice 11 — Data pindah ke PostgreSQL** | SQL dasar (SELECT, INSERT, UPDATE, DELETE), tabel & tipe data, ORM (TypeORM **atau** Prisma, sesuai keputusan Bulan 3), `.env`, seed & migrasi. **ERD lanjutan (reinforcement dari Bulan 1):** ERD yang digambar sekarang langsung jadi schema database asli | Repository in-memory diganti PostgreSQL; seed dari `db.json`. Slice 9-10 kini "naik ke database" tanpa mengubah kontrak. |
| 4 | **Slice 12 — Kategori & filter lewat JOIN**, showcase | Relasi 1-N, `JOIN` sederhana, filter/search/pagination di server (menggantikan fitur `json-server`) | Hasil: **Mini Katalog UMKM Full-stack**. Showcase ke tribe. |

Tiap slice mengikuti Learning Loop (Bagian 3.2) dan Slice Checklist (Bagian 3.3): ada PR, review, dan demo kecil.

### Aktivitas Bulan 4
- **Squad:** update harian, pairing (rolling 1-2 minggu), PR + review, retro tiap akhir minggu 2 dan 4.
- **Chapter (sesi mingguan, topik dipicu kebutuhan slice):**
  - *Backend:* DTO & validation, cara membaca error di NestJS, struktur module/service, kesalahan umum dari PR.
  - *Frontend:* base URL & environment, penanganan error API di UI, merapikan API client.
  - *Design:* pengenalan wireframe & dasar Figma (persiapan Bulan 5).
  - *QA & DevOps:* REST client, menulis test case manual & bug report, `.env` & environment variable.
- **Hasil:** Mini Katalog UMKM Full-stack (React ↔ NestJS ↔ PostgreSQL) yang memenuhi kontrak API yang sama dengan versi mock.
- **Bukti belajar:** PR tiap slice, showcase, kemampuan **menelusuri satu request** dari klik tombol sampai baris di database dan kembali ke UI, kemampuan memutuskan bug ada di layer mana (UI / API / DB), kemampuan menjelaskan apa yang berubah dan apa yang tetap saat mock diganti asli.

**Checkpoint penting (akhir Bulan 4):** pastikan mayoritas peserta paham alur data frontend ↔ backend ↔ database sebelum lanjut ke project UMKM yang sesungguhnya. Indikator konkret: peserta bisa menjelaskan (di papan tulis/verbal) perjalanan request "Create Product" dan bisa menemukan layer yang bermasalah saat ada bug. Kalau ada yang keteteran, kasih sesi pairing/mentoring tambahan di awal Bulan 5 — **bukan remedial formal**, cukup pairing sama yang lebih kuat di chapter-nya.

---

## Bulan 5 — Kickoff Product: Riset, Desain, Arsitektur + Sprint 0 (First Vertical Slice)

**Tujuan:** menyiapkan fondasi produk nyata *sambil* membangun sesuatu yang benar-benar jalan. Bulan ini **bukan** bulan dokumentasi saja. Mini Katalog UMKM dan kontrak API dari Bulan 2-4 dipakai sebagai referensi dan bahan mentah (misal untuk slice List Product di Sprint 0).

> **Target akhir Bulan 5:** tribe siap membangun produk nyata dan sudah memiliki setidaknya satu vertical slice dari produk asli yang berjalan.

**Fokus capability:** product thinking & requirement (Core), design & UX (Core), arsitektur & API contract (Core), dokumentasi (Core), dan latihan bekerja dalam satu repo bersama; deployment (Intro).

**Squad** direstruktur jadi **3 squad cross-functional @ 4 orang** (kombinasi backend, frontend, design/QA), mulai lebih stabil. Chapter tetap jalan lintas squad: Backend, Frontend, Design, QA & DevOps.

**Penerapan bekal Bulan 1:** Desain Aplikasi & Desain Bisnis yang dikenalkan di Bulan 1 sekarang **diterapkan penuh** di Minggu 1-2 (riset & desain) — bukan materi baru, tinggal dipraktikkan skala produk asli. Wireframe, value proposition canvas, persona dari Bulan 1 jadi starting point. Pitching direinforce di Minggu 4 sebelum demo Sprint 0, dan jadi standar tiap showcase besar berikutnya (M10, M12).

| Minggu | Materi (dari draft awal) | Yang dijalankan paralel / tambahan |
|---|---|---|
| 1 | **Riset** — wawancara/survei ke UMKM asli (termasuk mengamati pola chat jual-beli mereka di WhatsApp), analisis kompetitor, susun problem statement & user persona (dikerjain lintas squad, digabung jadi satu requirement tribe). Persona UMKM dari Bulan 1 di-update dengan data riset asli. | Pembentukan squad baru. Mentor + Chapter Backend & QA/DevOps menyiapkan **starter repo** + `docker-compose.yml` (PostgreSQL, Redis, MinIO/S3, WAHA, n8n) & template `.env`. |
| 2 | **Desain** — wireframe → hi-fi mockup (Figma: Storefront, Dashboard UMKM, Inbox Transaksi WA), design system dasar (warna, komponen, tipografi). Wireframe dari Bulan 1 jadi starting point. | Anggota yang berminat backend/frontend menyisihkan ±30-40% waktu buat *technical spike* & setup di repo asli, supaya gak menunggu desain selesai. |
| 3 | **Arsitektur** — database schema (berdasarkan ERD yang sudah di-iterasi sejak Bulan 1; siapkan kolom `order_source` [`WEB` \| `WHATSAPP`], `idempotency_key`, `payment_status`, `weight_gram`, `shipping_address`, `courier_code`, `tracking_number`), API contract, struktur folder & coding convention, serta **CI dasar (lint + typecheck + build di PR)** aktif sejak Sprint 0. | Mulai **Sprint 0**: tiap squad ambil satu-dua slice kecil di repo produk asli (lihat di bawah). |
| 4 | Setup tools di simanajemen.my.id (board tugas, timeline), breakdown backlog jadi sprint 2 mingguan (Epic → Feature → Story/Task untuk 3 squad paralel), sprint planning pertama. | Sprint 0 selesai & **didemokan** (pakai teknik pitching dari Bulan 1); disambung sprint planning untuk Sprint 6.1 (Bulan 6). |

### Sprint 0 — Slice Pertama di Repo Produk Asli
Tujuannya bukan fitur besar, tapi membuktikan bahwa 3 squad bisa bekerja bareng di satu repo dengan standar yang sama. Contoh pembagian (2 slice per squad atau bertahap, semuanya memakai schema & API contract asli):

1. Health check endpoint (status DB + Redis) + halaman status (bukti FE ↔ BE tersambung di repo asli)
2. List kategori produk (seed data → API → UI)
3. List wilayah/lokasi (seed data → API → UI)
4. Halaman "Daftar UMKM" read-only (sesuai hi-fi)
5. Halaman "Daftar Produk" read-only (**List Product** produk asli, sesuai hi-fi)
6. Halaman contoh komponen design system + App Shell (layout publik & dashboard)

### Output Bulan 5 (dipertahankan dari draft awal + ditambah)
- problem statement, user persona (update dari Bulan 1)
- UI/design (Figma) + design system dasar
- architecture (diagram sederhana)
- database schema (evolusi dari ERD Bulan 1)
- API contract (boleh Swagger/OpenAPI dari NestJS atau dokumen tabel endpoint — standar diputuskan tribe)
- coding conventions (Bagian 14)
- backlog (Epic → Feature → Story) di simanajemen.my.id
- **Definition of Done v1** (Bagian 10)
- sprint structure
- **Sprint 0: minimal satu vertical slice produk asli berjalan & ter-merge**

**Bukti belajar:** kontribusi ke problem statement/persona/desain, PR Sprint 0, kemampuan menjelaskan peran schema/API contract/konvensi, kemampuan memecah fitur dari backlog.

**Checkpoint keluar Bulan 5 ("Ready to Build"):** (1) requirement & desain cukup untuk Epic pertama; (2) schema & API contract Epic Auth tersedia; (3) konvensi & DoD v1 disepakati; (4) semua squad pernah merge PR ke repo produk asli; (5) backlog dan Sprint 1 terencana; (6) sisa peserta yang keteteran dari Bulan 4 sudah dapat pairing tambahan.

---

# Phase 3 — Product & Systems Engineering (Bulan 6-10)

Tiap squad kerja end-to-end secara **paralel per domain** di 1 repo produk asli bersama, dengan AI Level 3 (*Coding Agent*) aktif penuh. Standar penilaian pindah dari "bisa menulis CRUD" ke **Spec-Driven Development, System Design, Concurrency, Edge-Case Handling, Automated Test, dan Debugging sistem terdistribusi**.

```text
Epic → Feature → User Story / Task → Sprint → Vertical Slice → Review
```

**Roadmap indikatif (Edisi AI-Augmented Engineering):**

| Bulan | Target Fitur & Sistem (Epic) |
|---|---|
| **6** | **Core MVP Paralel (3 Squad):** Auth/RBAC & Onboarding Toko (Squad A), Product CRUD + Object Storage MinIO/R2/S3 (Squad B), Storefront Publik + Search/Filter/Pagination + DB Indexing (Squad C) + **Deploy Staging Pertama** |
| **7** | **Transaksi Nyata & Payment Gateway:** Multi-Merchant Cart, Checkout Engine (`ACID` DB Transaction + *row-level locking* `SELECT ... FOR UPDATE`), Payment Gateway Sandbox (Midtrans/Xendit) + Webhook Signature Verification & Idempotency |
| **8** | **Async Architecture, Ekspedisi & WAHA:** Background Jobs (**Redis + BullMQ**, Retry & Dead-Letter Queue), Notifikasi **WAHA** & Invoice PDF via Worker, serta **Shipping Adapter** (RajaOngkir/Biteship Sandbox + Mock + Redis Cache) untuk ongkir & resi |
| **9** | **n8n Workflow Automation & AI WhatsApp Order Ingestion (HITL):** Self-hosted **n8n** menerima webhook WAHA → buffer chat multi-turn → **LLM Structured Output** ekstrak item/qty → Internal API NestJS (HMAC + Idempotency-Key) → konfirmasi penjual (**Human-in-the-Loop**) via WA/Dashboard → potong stok & catat omzet. Plus **AI Product Listing Helper** (foto → auto-draft listing) |
| **10** | **Analytics Omnichannel, Multi-Staff & Live Beta UMKM Asli:** Dashboard omzet gabungan **Web vs WhatsApp**, role Staff/Kasir + Audit Log, dan **Live Beta 2 minggu bersama 3–5 UMKM asli** (Sentry, triase bug produksi, iterasi cepat) |

Ini roadmap indikatif, **bukan deadline absolut**. Kalau sebuah epic belum selesai, scope-nya dipotong per slice (mana yang *must*, mana yang *nice to have*) dan sisanya digeser — lihat aturan "kalau telat" di Bagian 10.

**Setiap sprint punya tiga dimensi:**

| Dimensi | Pertanyaan |
|---|---|
| **A. Product capability** | Apa yang sekarang bisa dilakukan user? |
| **B. Engineering capability** | Teknik/konsep engineering apa yang dipelajari? |
| **C. Team capability** | Praktik teamwork apa yang sedang dilatih? |

Dengan begitu setiap sprint adalah sekaligus **delivery unit + learning unit**.

**Ritme:** sprint planning di awal sprint → update harian/async tiap squad → sprint demo = **tribe showcase** tiap 2 minggu (progress ditunjukkan ke "product owner") → retro singkat di akhir sprint → sesi Chapter mingguan.

**Peran mentor:** lebih intens di Bulan 6-7 (arsitektur paralel & concurrency), lalu makin dilepas di Bulan 8-10 supaya peserta makin mandiri.

---

## Bulan 6 — Core MVP Paralel (Kompresi Fondasi E-Commerce)

**Epic:** Auth/RBAC, Onboarding Toko, Manajemen Produk + Object Storage, dan Storefront Publik + Search/Filter. **Mode mentor:** intens.

*Karena peserta sudah membangun CRUD + Kategori + Filter di Bulan 2–4 dan mulai memakai AI Level 3, fondasi MVP dieksekusi paralel oleh 3 squad dalam 1 bulan.*

| Sprint | A. Product | B. Engineering | C. Team |
|---|---|---|---|
| **6.1 Auth, Produk & Storefront** | **Squad A:** Register/Login (JWT + Refresh), RBAC (`BUYER`, `MERCHANT`, `ADMIN`).<br>**Squad B:** Product CRUD multi-merchant + soft delete & stok dasar.<br>**Squad C:** Storefront per slug toko, katalog publik, halaman detail produk. | Password hashing, JWT + Refresh Token, Auth & Ownership Guard (**anti-IDOR**: UMKM A tidak bisa ubah produk UMKM B), protected routes, kontrak API paralel | PR kecil dan disiplin, review lintas squad pertama di repo asli, DoD v1, menangani merge conflict nyata |
| **6.2 Onboarding, Object Storage, Search & Staging** | **Squad A:** Onboarding Profil UMKM (alamat asal kirim, nomor WA bisnis) & Dashboard Shell.<br>**Squad B:** Upload multi-foto produk.<br>**Squad C:** Search, filter kategori/wilayah/harga, sorting & pagination URL state. | Upload ke **Object Storage (MinIO/R2/S3)**, validasi MIME/ukuran, optimasi gambar, **DB Indexing + `EXPLAIN ANALYZE`** pada seed ribuan produk, **Deploy Staging Pertama** | Ketergantungan antar squad, protokol perubahan API contract, integrasi staging bersama |

**Chapter:** Backend (JWT/RBAC, anti-IDOR, indexing), Frontend (auth state, upload preview, URL state), Design (handoff Figma → komponen), QA & DevOps (object storage, deploy staging, secret management).

**Checkpoint Keluar Bulan 6:** Core Marketplace MVP live di **Staging** dengan performa query terukur.

---

## Bulan 7 — Transaksi Nyata, Concurrency & Payment Gateway

**Epic:** Multi-Merchant Cart, Checkout Engine (*anti-overselling*), & Payment Gateway Sandbox. **Mode mentor:** intens → mulai dikurangi.

| Sprint | A. Product | B. Engineering | C. Team |
|---|---|---|---|
| **7.1 Multi-Merchant Cart & Checkout Engine** | Buyer bisa belanja dari 1 atau beberapa toko; harga di-*snapshot* saat order; stok tervalidasi real-time; riwayat order buyer & merchant. | **Database Transaction (`ACID`)**, *pessimistic row locking* (`SELECT ... FOR UPDATE`) untuk mencegah **race condition / overselling** saat 2 pembeli checkout stok terakhir bersamaan, *stock reservation & auto-expiry*. | Integrasi lintas squad (Cart ↔ Product ↔ Order), uji skenario concurrency bersama |
| **7.2 Payment Gateway Integration (Midtrans / Xendit Sandbox)** | Buyer membayar via VA/QRIS/e-wallet sandbox; status order berubah otomatis saat bayar berhasil/kedaluwarsa. | **Payment Adapter**, **Webhook Signature Verification** (anti-spoofing), **Idempotency Ledger** (webhook datang 2x tidak menggandakan mutasi), state machine (`PENDING` → `PAID` \| `EXPIRED` \| `FAILED` + *stock rollback* otomatis). | Pembagian tugas Adapter vs Webhook vs UI, dokumentasi trade-off & skenario uji callback |

**Chapter:** Backend (ACID transaction, row locking, webhook idempotency), Frontend (cart sync, status pembayaran real-time), QA & DevOps (simulasi request paralel & replay webhook).

**Checkpoint Keluar Bulan 7:** Simulasi 10 request checkout bersamaan pada barang berstok 1 hanya meloloskan 1 order; webhook pembayaran ganda terbukti aman (idempotent).

---

## Bulan 8 — Asynchronous Architecture, Ekspedisi & WAHA

**Epic:** Background Jobs (Redis + BullMQ), Notifikasi WAHA & Invoice PDF, serta Integrasi Ekspedisi. **Mode mentor:** mulai dilepas.

| Sprint | A. Product | B. Engineering | C. Team |
|---|---|---|---|
| **8.1 Background Jobs (Redis + BullMQ) & WAHA** | Notifikasi order baru, pembayaran sukses, dan Invoice PDF terkirim otomatis ke WA buyer & penjual tanpa memperlambat response checkout. | Arsitektur **Producer–Queue–Worker** (Redis + BullMQ), **Exponential Backoff Retry**, **Dead-Letter Queue (DLQ)**, integrasi **WAHA** (nomor sandbox), generator Invoice PDF di worker. | Pemisahan tanggung jawab API sinkron vs Worker asinkron, monitoring antrean bersama |
| **8.2 Integrasi Ekspedisi 3rd-Party (RajaOngkir / Biteship Sandbox + Mock)** | Buyer melihat pilihan ongkir otomatis saat checkout; UMKM input/generate resi; buyer memantau timeline paket. | **Shipping Adapter Pattern** + Mock Fallback, **Redis Caching** untuk hasil cek ongkir (latensi <50ms & hemat kuota API), *circuit breaker / graceful fallback* saat API eksternal timeout. | **Mid-project reflection** (retro mendalam fase ini) & **rotasi peran/chapter singkat** |

**Chapter:** Backend (BullMQ, retry/DLQ, Redis cache, Adapter pattern), Frontend (UI pilih kurir, timeline tracking), QA & DevOps (resilience testing: matikan container WAHA/ekspedisi untuk uji fallback).

**Checkpoint Keluar Bulan 8:** Mematikan container WAHA sementara tidak membuat checkout error; saat WAHA dinyalakan lagi, antrean pesan di BullMQ otomatis terkirim ulang.

---

## Bulan 9 — n8n Workflow Automation & AI WhatsApp Order Ingestion (HITL)

**Epic:** Sinkronisasi transaksi chat WhatsApp ke stok & omzet platform menggunakan **n8n + WAHA + LLM Structured Output** dengan **Human-in-the-Loop (HITL)**, plus **AI Product Listing Helper**. **Mode mentor:** advisor; peran product owner mulai dirotasi ke peserta.

```mermaid
flowchart LR
    WA["Chat WA Pembeli ↔ Penjual<br/>(WAHA)"] -->|Webhook| N8N["n8n Workflow<br/>(Buffer & Orchestrator)"]
    N8N -->|Fetch Katalog| API["NestJS Core API"]
    N8N -->|Structured Output + Confidence| LLM["LLM Engine"]
    LLM --> N8N
    N8N -->|POST /internal/wa-orders<br/>HMAC + Idempotency-Key| API
    API -->|Simpan PENDING_CONFIRMATION| DB[(PostgreSQL)]
    N8N -->|Kirim Ringkasan| Seller["WA Penjual / Dashboard UMKM<br/>(Human-in-the-Loop)"]
    Seller -->|Balas YA / Klik Approve| API
    API -->|DB Transaction + Row Lock<br/>Potong Stok & Catat Omzet| DB
```

**Aturan Emas Arsitektur Bulan 9:**
1. **n8n = Orchestrator, NestJS = Single Source of Truth.** n8n **dilarang** query langsung ke PostgreSQL; semua mutasi wajib lewat Internal API NestJS berproteksi **HMAC/API Key** + **`Idempotency-Key`** (`wa_message_id`).
2. **Human-in-the-Loop (HITL) Wajib.** AI tidak boleh memotong stok secara buta; hasil ekstraksi disimpan sebagai `PENDING_CONFIRMATION` lengkap dengan *confidence score* dan butuh konfirmasi penjual (`YA` di WA / klik *Approve* di Dashboard).

| Sprint | A. Product | B. Engineering | C. Team |
|---|---|---|---|
| **9.1 n8n Pipeline + AI Chat Ingestion & Inbox WA** | **Squad A:** n8n (Docker) menerima webhook WAHA, buffer chat multi-turn, ekstrak item/qty/alamat via LLM.<br>**Squad B:** NestJS Internal Order API (`order_source = 'WHATSAPP'`).<br>**Squad C:** Dashboard **"Inbox Transaksi WA"** (transkrip chat, skor *confidence*, tombol **Approve / Edit / Reject**). | Self-hosted **n8n**, *multi-turn conversation buffering*, **LLM Structured Output (JSON Schema)**, HMAC Guard + `Idempotency-Key`, state machine (`PENDING_CONFIRMATION` → `CONFIRMED` → `CANCELLED`), guardrails anti-prompt-injection. | Kolaborasi lintas 3 layer (Automation Pipeline ↔ Core Backend ↔ Dashboard UI) dengan kontrak payload JSON ketat |
| **9.2 2-Way WA Confirmation & AI Product Listing Helper** | 1) Penjual cukup balas `YA`/`BATAL` di WA untuk menyetujui/membatalkan order WA (stok terpotong/rollback otomatis).<br>2) UMKM upload foto produk dari HP → AI buat draf judul, deskripsi, & kategori. | 2-way webhook routing di n8n, **stock deduction & rollback transaction**, multimodal LLM (*image-to-listing*), **rate-limiting AI endpoint** per merchant untuk kendali biaya token. | Uji end-to-end 10 skenario chat WA nyata (bahasa tidak baku, revisi pesanan, barang ambigu) |

**Checkpoint Keluar Bulan 9:** Chat WA tidak baku berhasil diekstrak n8n+AI, dikonfirmasi penjual <5 detik, stok web langsung berkurang akurat, dan omzet tercatat — tanpa duplikasi saat webhook diulang.

---

## Bulan 10 — Analytics Omnichannel, Multi-Staff & Live Beta UMKM Asli

**Epic:** Dashboard analitik gabungan Web vs WhatsApp, role Staff/Kasir + Audit Log, dan **Live Beta bersama 3–5 UMKM asli**. **Mode mentor:** advisor; squad memimpin planning sendiri.

| Sprint | A. Product | B. Engineering | C. Team |
|---|---|---|---|
| **10.1 Analytics Omnichannel & Multi-Staff** | Laporan omzet gabungan (**Web vs WhatsApp**), produk terlaris, alert stok menipis, undang role **Staff/Kasir** dengan izin terbatas, dan **Audit Log** perubahan stok/order. | Query agregasi PostgreSQL (`GROUP BY`, `DATE_TRUNC`, indexing), granular RBAC (Owner vs Staff), immutable audit log table, export CSV/Excel. | Squad memimpin sprint planning sendiri; product owner dirotasi ke peserta |
| **10.2 Live Beta Launch (3–5 UMKM Asli)** | Onboarding 3–5 UMKM asli (atau simulasi toko aktif 2 minggu) ke lingkungan Beta; kumpulkan feedback, triase bug nyata, dan iterasi cepat. | Feature flags dasar, **Sentry** / structured error logging, siklus *reproduce → fix → deploy*, bayar tech debt prioritas tinggi. | Rotasi **On-Call Support & Bug-Fix Sprint**; menyusun daftar temuan untuk hardening Bulan 11 |

**Checkpoint keluar Bulan 10 ("Feature Complete & Field-Tested"):** Seluruh fitur inti (Marketplace, Payment Webhook, Redis/BullMQ, Ekspedisi, WAHA + n8n AI Ingestion HITL, Analitik Omnichannel) berjalan end-to-end di lingkungan Beta bersama user nyata; bug & tech debt terdata.

**Bukti belajar (Fase 3 keseluruhan):** riwayat PR & review selama 5 bulan, demo tiap sprint, kemampuan menjelaskan keputusan arsitektur (concurrency, idempotency, async queue, HITL), peer feedback, catatan retro.

---

# Phase 4 — Production Engineering & Launch (Bulan 11-12)

Fase ini berfokus pada transisi ke cara berpikir produksi:

```text
Build → Test → Load Test → Secure → Deploy → Observe → Fix → Release → Demo
```

---

## Bulan 11 — Quality, Scale & Production Readiness (`DoD v2` & `DoD v3`)

**Tujuan:** produk teruji otomatis, tahan beban, aman dari celah OWASP umum, ter-deploy otomatis ke production, dan terpantau. **DoD v2** dan **DoD v3** berlaku penuh.

**Fokus capability:** automated testing (Core), load testing & performance (Core), security hardening OWASP (Core), CI/CD & deployment (Core), observability & incident response (Core).

| Minggu | Fokus | Aktivitas |
|---|---|---|
| 1 | **Automated Testing (Unit, Integration & Playwright E2E) + Feature Freeze** | Unit & integration test untuk logika kritis (DB Transaction locking, webhook idempotency, internal WA order API) + E2E (Playwright) untuk 3 alur utama (Auth, Checkout + Payment Callback, Approve Transaksi WA). **Feature freeze** di akhir minggu 1. |
| 2 | **Load Testing (`k6`) & Security Hardening (OWASP)** | Uji beban dengan **k6** (simulasi ratusan *concurrent users* browsing & checkout bersamaan), identifikasi bottleneck DB/API dan optimasi. Audit keamanan OWASP: IDOR antar toko, SQL/NoSQL injection, XSS, verifikasi signature webhook (Payment & WAHA/n8n), rate limiting, & secret hygiene. |
| 3 | **Full CI/CD Pipeline & Production Deployment** | Pipeline CI/CD penuh (lint + typecheck + test + build Docker) di setiap PR, pemisahan environment (`local`/`staging`/`production`), deploy otomatis ke staging, deploy production (domain + HTTPS + strategi rollback), n8n & WAHA terkonfigurasi aman di server produksi. |
| 4 | **Observability, Backup/Restore & Game Day ("Chaos Simulation")** | Structured logging + Sentry + health check + alerting otomatis jika API/Worker/n8n down, **uji backup & restore PostgreSQL secara nyata**. **Game Day:** mentor sengaja memicu gangguan di staging (DB penuh / Redis mati / webhook flood), squad mendeteksi, memperbaiki, lalu menulis *blameless mini postmortem* & runbook operasional. |

- **Tidak dipakai:** Kubernetes, orkestrasi kompleks, microservices.
- **Chapter:** QA & DevOps memimpin (k6, CI/CD, Playwright, observability); Backend (optimasi query, security, backup/restore); Frontend (build produksi, E2E, UX polish); Design (aksesibilitas & user manual).
- **Bukti belajar:** automated test hijau di CI, laporan hasil load test k6 sebelum vs sesudah optimasi, laporan audit OWASP, deploy mandiri, runbook, mini postmortem.

**Checkpoint keluar Bulan 11 ("Production Ready"):** Lolos target load test k6, 0 temuan security severity tinggi, alur kritis punya test otomatis di CI, produk + n8n + WAHA live di production, restore DB pernah terbukti berhasil, dokumentasi & runbook siap.

---

## Bulan 12 — Production Launch, Real Iteration & Demo Day

**Tujuan:** merilis versi `v1.0.0` ke publik, menjalankan satu siklus iterasi berbasis data nyata, merampungkan portofolio engineering, dan mempresentasikan produk secara live di Demo Day.

| Minggu | Fokus | Aktivitas |
|---|---|---|
| 1 | **Production Release (`v1.0.0`) & Live Monitoring** | Rilis resmi `v1.0.0` (git tag + changelog), pantau metrik real-time (error rate, queue latency, akurasi ekstraksi AI di n8n), tangani hotfix terukur jika ada insiden. |
| 2 | **Post-Launch Iteration & Engineering Portfolio** | Satu siklus perbaikan cepat berbasis data produksi nyata + **Code Freeze**. Tiap peserta menyusun **Architecture Case Study & Engineering Portfolio** (PR terbaik, ADR, hasil load test k6, postmortem yang pernah ditangani). |
| 3 | **Persiapan Demo Day** | Latihan presentasi (teknik pitching 5 babak dari Bulan 1), skenario **live demo end-to-end** (termasuk kirim chat WA sungguhan di atas panggung → n8n+AI proses → penjual approve → stok di web berkurang real-time) + video cadangan. |
| 4 | **Demo Day, Evaluasi Akhir & Career Roadmap** | Showcase final ke sekolah/orang tua/komunitas/UMKM asli/praktisi industri, refleksi akhir 12 bulan, peer feedback terakhir, dan **Individual Engineering Roadmap** pasca-kelulusan. |

- **Bukti belajar:** rilis `v1.0.0`, live demo end-to-end, *Architecture Case Study* portofolio, refleksi, peer feedback, roadmap individu.

---

## 10. Sprint & Delivery Workflow

### 10.1 Hierarki Kerja

```text
Epic → Feature → User Story / Task → Sprint → Vertical Slice → Review
```

### 10.2 Siklus Sprint (2 minggu)

```text
Planning → 2 minggu kerja → Demo (Tribe Showcase) → Retro
```

- **Planning (±60-90 menit):** squad memilih slice dari backlog, memecah jadi task, mengisi **Sprint Canvas** (Product / Engineering / Team — lihat Lampiran B).
- **Demo = Tribe Showcase (45-60 menit):** tiap squad menunjukkan slice yang jalan ke tribe & product owner. Ini satu-satunya "showcase" tribe (tiap 2 minggu), bukan dua acara terpisah.
- **Retro (±30 menit):** apa yang lancar, apa yang perlu dibenerin, satu perubahan konkret untuk sprint berikutnya.
- **Fase 1 (Bulan 1-3):** Bulan 1 memakai *mini-cycle* 1 minggu (satu topik per minggu). Bulan 2-3 memakai *mini-cycle* 1-2 minggu (mengikuti rolling squad) dengan bentuk yang sama tapi lebih ringan.
- **Fase 2 (Bulan 4-5):** transisi ke sprint 2 minggu penuh.

### 10.3 Ceremony — Semua Punya Tujuan

| Ceremony | Frekuensi | Tujuan (kenapa ada) |
|---|---|---|
| Update harian / async | Harian, 10-15 menit atau tulis di board | Tahu siapa macet & butuh bantuan; latihan komunikasi singkat |
| Pairing | Terus-menerus | Transfer skill, kurangi stuck, belajar menjelaskan |
| Code review | Setiap PR | Kualitas kode + belajar dari kode orang lain |
| Sesi Chapter | 1x/minggu, 30-60 menit | Menaikkan capability spesifik yang dibutuhkan sprint |
| Sprint planning | Tiap awal sprint | Memilih slice & latihan memecah tugas |
| Tribe showcase (sprint demo) | Tiap 2 minggu | Bukti delivery, feedback dari product owner & peer |
| Retro | Akhir sprint | Belajar dari cara kerja sendiri |
| Peer feedback | Akhir fase / tiap ±2 sprint | Feedback antar sesama, bukan hanya dari mentor |

**Sengaja tidak ditambahkan:** refinement meeting terpisah, PI planning, scrum of scrums, dan ceremony lain yang tujuannya belum jelas untuk konteks 12 peserta pemula.

### 10.4 Git Workflow (versi sederhana)

- `main` selalu dalam kondisi jalan; kerja di feature branch.
- PR kecil (ideal bisa direview dalam ±15 menit), dengan deskripsi 3 pertanyaan (lihat Lampiran B).
- Minimal 1 reviewer; modul bersama & perubahan API contract direview lintas squad.
- Author yang melakukan merge setelah approval; konflik diselesaikan dulu di branch sendiri.
- Pesan commit jelas dan singkat (misal `feat: add create product endpoint`).

### 10.5 Definition of Ready & Definition of Done (progresif)

**Definition of Ready** (story siap dikerjakan): tujuan user jelas, acceptance criteria singkat, endpoint/UI terkait ada di API contract/desain, ukuran cukup kecil untuk 1 sprint.

**Definition of Done** berkembang seiring kemampuan:

| Versi | Mulai | Isi |
|---|---|---|
| **DoD v1** | Bulan 5 | Slice Checklist (Bagian 3.3): jalan end-to-end, validasi & error dasar, dicoba manual, PR direview & di-merge, bisa didemokan, API contract diperbarui bila berubah |
| **DoD v2** | Bulan 11 minggu 1 | v1 + test otomatis untuk logika penting + tidak ada temuan security/performance yang jelas dari checklist review |
| **DoD v3** | Bulan 11 minggu 3 | v2 + siap deploy (konfigurasi aman, log berguna, pipeline tetap hijau) |

### 10.6 Aturan "Kalau Telat"

1. Potong **scope** (per slice: must vs nice to have), jangan potong review, testing, atau pemahaman.
2. Fitur yang belum selesai digeser ke sprint berikutnya atau dikeluarkan dari MVP, keputusannya dicatat.
3. Kalau satu squad tertinggal, bantu lewat pairing/chapter — bukan dengan menambah beban ceremony.
4. Bulan 10 (konsolidasi) dan Bulan 12 minggu 1 berfungsi sebagai penyangga alami.

---

## 11. Chapter Learning Model

**Chapter = capability accelerator.** Tugasnya membantu peserta di squad berbeda menaikkan capability yang *dibutuhkan produk saat ini*, bukan mengajarkan semua materi sekaligus.

### 11.1 Siklus Chapter (Just-in-Time)

```text
Sprint planning: ketahuan capability yang dibutuhkan
   ↓
Chapter session: konsep + latihan singkat
   ↓
Squad: implement di slice
   ↓
Code review: kumpulkan pola kesalahan yang muncul
   ↓
Chapter session berikutnya: bahas common mistakes dari PR nyata
```

### 11.2 Format Sesi (30-60 menit, 1x/minggu)

- 10-15 menit konsep/demo singkat (Why → Concept)
- 20-30 menit latihan langsung atau studi kasus dari kode tribe (Practice)
- 10 menit bahas kesalahan umum dari PR nyata (Review)
- Ditutup satu tindakan konkret yang dibawa ke squad (Product application)

### 11.3 Peta Topik Chapter (dipicu kebutuhan, bukan urutan kaku)

| Chapter | Topik | Biasanya muncul ketika... |
|---|---|---|
| **Backend** | HTTP/API, NestJS, SQL, validation, RBAC/anti-IDOR, DB Transaction & locking, webhook idempotency, Redis/BullMQ, Internal API (HMAC), testing, performance | Bulan 4: slice pertama; M6: auth & indexing; M7: locking & payment webhook; M8: BullMQ & Redis cache; M9: n8n internal API & HITL; M10: agregasi; M11: testing & hardening |
| **Frontend** | React, component design, state management, integrasi API, form/upload, URL state, real-time status, Inbox WA UI, aksesibilitas, Playwright E2E | Bulan 4: integrasi API; M6: auth/upload/URL state; M7: cart & payment status; M8: kurir & tracking; M9: Inbox Transaksi WA & AI listing; M11: E2E |
| **Design** | UX research, wireframe, UI, design system, usability, UX alur omnichannel (Web ↔ WA) | Bulan 4 (intro); M5: desain produk; M6-7: handoff; M9: UX konfirmasi WA HITL; M10: feedback UMKM Beta; M11: usability review |
| **QA & DevOps** | Testing, Docker Compose, CI/CD, staging/production deploy, object storage, resilience testing, n8n/WAHA ops, k6 load testing, OWASP, monitoring & Game Day | Bulan 4: test manual; M5: Docker & CI dasar; M6: staging pertama; M8: resilience testing; M9: n8n self-hosted ops; M10: Sentry; M11: k6, OWASP & production |

### 11.4 Prinsip
- Chapter **bukan silo**: fitur tetap dimiliki squad, bukan chapter.
- Anggota chapter yang lebih kuat bergantian memandu sesi (mengajar = cara belajar terbaik); mentor mendampingi.
- Hasil sesi ditulis singkat (cheat sheet/konvensi) dan disimpan di wiki tribe supaya berguna untuk semua.
- Chapter kecil (Design, QA & DevOps) boleh diperkuat anggota chapter kedua, terutama setelah rotasi Bulan 8.

---

## 12. Assessment & Evidence of Learning

Tetap **tidak ada ujian akademik tradisional** dan **tidak ada ranking antar peserta**. Pertanyaannya:

> *"Capability apa yang sudah dimiliki peserta, dan capability apa yang masih perlu dikembangkan?"*

bukan *"Siapa ranking 1?"*

### 12.1 Bukti Capability

| Bukti | Menunjukkan capability | Dikumpulkan |
|---|---|---|
| Output pra-coding (flowchart, ERD, wireframe, pitch deck) | CT, desain, komunikasi, AI literacy | Bulan 1 |
| Hasil fitur / slice | Delivery, ownership, kemampuan teknis end-to-end | Tiap sprint (Fase 3) |
| Pull request | Git workflow, kualitas kode, task breakdown | Terus-menerus (mulai Bulan 2) |
| Code review (yang diberikan & diterima) | Kemampuan membaca kode, feedback, keterbukaan belajar | Terus-menerus |
| Contribution history | Konsistensi kontribusi (dilihat bersama penjelasan, karena pairing membuat commit gak selalu mewakili individu) | Terus-menerus |
| Demo | Komunikasi, memahami produk | Tiap 2 minggu |
| Penjelasan teknis lisan | Pemahaman nyata di balik kode ("coba jelasin alur slice-mu") | Checkpoint |
| Kemampuan debugging | Berpikir sistematis, menelusuri layer | Checkpoint, sesi pairing |
| Penjelasan keputusan desain/arsitektur | Memahami trade-off | Sprint review, checkpoint |
| Peer feedback | Kolaborasi, ownership, sikap kerja tim | Akhir fase / ±2 sprint |
| Retrospective | Refleksi diri & tim | Tiap sprint |
| Bug report, test, dokumen teknis | Kualitas, produksi, dokumentasi | Fase 4 |

### 12.2 Capability Snapshot
Satu halaman per peserta yang menandai tiap baris Capability Matrix dengan skala: **Belum terlihat → Dengan bantuan → Mandiri → Bisa membimbing orang lain**, ditambah bukti dan langkah berikutnya. Diperbarui di **checkpoint: akhir Bulan 1, 3, 5, 10, dan 12** (ringan, 15-20 menit percakapan 1:1 dengan mentor; peserta menilai diri dulu). Snapshot dipakai untuk merencanakan bantuan dan menyusun *individual learning roadmap* di Bulan 12 — bukan untuk dipajang atau dibandingkan.

### 12.3 Format Peer Feedback
Sederhana dan spesifik: *satu hal yang bikin tim lebih kuat karena orang ini* + *satu hal yang bisa dicoba*. Berbasis kejadian nyata (PR, pairing, demo), bukan sifat pribadi.

---

## 13. Mentor / Facilitator Role

Mentor bukan pusat semua keputusan. Perannya bergeser dari pengajar → coach → advisor.

| Fase | Mode | Fokus mentor |
|---|---|---|
| 1 (M1-3) | Instruktur + coach | M1: memfasilitasi workshop pra-coding, membangun kebiasaan tim & rasa aman. M2-3: mengajar konsep inti coding, membangun kebiasaan (PR, review, retro), menciptakan rasa aman |
| 2 (M4-5) | Teacher-coach | Mengajar slice pertama backend, memandu riset/desain/arsitektur, menyiapkan starter repo |
| 3 (M6-10) | Coach → advisor (intens M6-7, dilepas M8-10) | Unblock, review arsitektur, menjaga guardrail, mendorong peserta memimpin planning |
| 4 (M11-12) | Advisor + quality gate | Menjaga standar kualitas, memandu game day, mendampingi rilis & demo |

**Tanggung jawab utama:** menyiapkan starter/skeleton & materi latihan; membaca progress lewat PR, board, dan retro; mengenali peserta yang diam atau tertinggal dan mendampingi lebih awal; menjaga ceremony tetap ringan; menjaga motivasi.

**Siapa memutuskan apa:**

| Level | Keputusan |
|---|---|
| **Squad** | Pembagian task, cara implementasi di dalam konvensi, siapa mengerjakan apa |
| **Tribe** (mentor memfasilitasi) | Standar & tools (styling, ORM, konvensi, format API contract), prioritas produk |
| **Mentor** (guardrail) | Keamanan, biaya infrastruktur, scope yang membahayakan timeline/kualitas, kondisi pembelajaran (apakah peserta terlalu tertekan) |

> Kalau mentornya hanya 1-2 orang untuk 12 peserta, prioritaskan: (1) pairing & Chapter lead dari peserta yang lebih kuat, (2) review PR yang bertujuan mengajar, (3) mengurangi ceremony dibanding menambahnya.

---

## 14. Collaboration & Tooling

### 14.1 Tools dan Kapan Masuk

| Tool | Fungsi | Masuk |
|---|---|---|
| Git + repo hosting | Versi kode, PR, review | Bulan 1 (untuk artefak), Bulan 2 (untuk kode) |
| simanajemen.my.id | Board tugas, timeline, backlog | Board sederhana Bulan 1; setup penuh Bulan 5 |
| Editor + linter/formatter (`oxlint` + Prettier) | Konsistensi kode | Bulan 2-3 |
| AI tools (ChatGPT, Coding Agent) | Level 1 Tutor (M2-3), Level 2 Co-pilot (M4-5), Level 3 Coding Agent (M6-12) | Bulan 1 (dengan kebijakan AI 3 level yang ketat) |
| Node.js/npm, `json-server` (API palsu), DevTools Network, REST client | Menjalankan starter, API palsu, uji API | Bulan 2 (npm, json-server, DevTools), Bulan 3-4 (REST client) |
| PostgreSQL + ORM (TypeORM **atau** Prisma) | Database relasional | Bulan 4 |
| Figma | Desain UI/UX & Design System | Intro Bulan 1 (wireframe), penuh Bulan 5 |
| Docker Compose, Swagger/OpenAPI, CI Dasar | Environment bersama, API contract, lint/build di PR | Bulan 5 (Sprint 0) |
| Object Storage (MinIO / Cloudflare R2 / S3) & Staging Hosting | Upload multi-foto produk & deploy staging | Bulan 6 |
| Payment Gateway Sandbox (Midtrans / Xendit) | Pembayaran virtual & uji webhook idempotency | Bulan 7 |
| Redis + BullMQ, WAHA, API Ekspedisi (RajaOngkir/Biteship Sandbox) | Background jobs, retry/DLQ, notifikasi WA, caching ongkir | Bulan 8 |
| n8n (self-hosted Docker) & LLM API (Structured Output + Multimodal) | Workflow automation WAHA, AI WA Order Ingestion (HITL), AI Listing Helper | Bulan 9 |
| Sentry / Structured Logging | Error tracking & observability Live Beta | Bulan 10 |
| Playwright, Jest/Vitest, `k6`, Full CI/CD & Production Hosting | Automated E2E/unit/integration test, load testing, production deploy | Bulan 11 |

Tool baru hanya masuk kalau lolos filter Bagian 3.4.

### 14.2 Konvensi (usulan awal, difinalkan di Bulan 5 minggu 3)

- Variabel & fungsi di kode: **camelCase** (`productName`, `calculateTotalPrice`)
- Tipe/class/komponen React: **PascalCase** (`Product`, `ProductCard`)
- Tabel & kolom database: **snake_case** (`order_items`, `created_at`)
- Field data di API/JSON: **snake_case**, mengikuti nama kolom (`category_id`, `created_at`); variabel di kode tetap camelCase
- Branch: `feat/nama-fitur`, `fix/nama-bug`
- Keputusan penting: dicatat di decision log

### 14.3 Kebiasaan Kolaborasi
- Board simanajemen.my.id adalah sumber kebenaran status kerja; update singkat harian bisa async di sini.
- Tanya dengan format bantuan (Bagian 7).
- Dokumentasi ditulis sambil jalan (README per modul, API contract), bukan di akhir.

---

## 15. Teaching Notes, Risks & Checkpoints

### 15.1 Catatan Pengajaran
- **Bulan 1 pra-coding punya tujuan jelas:** membangun fondasi berpikir yang membuat proses coding di Bulan 2 dan seterusnya jauh lebih bermakna. Bukan bulan "teori kosong" — tiap minggu ada output nyata (flowchart, wireframe, ERD, pitch deck). Peserta yang sudah bisa berpikir secara terstruktur (CT) dan punya gambaran produk (desain & bisnis) akan lebih cepat menyerap materi coding.
- **Kecepatan kurikulum ambisius** (dari nol ke React + NestJS + PostgreSQL dalam 4 bulan, dengan 1 bulan pra-coding), tapi feasible kalau porsi latihan jauh lebih besar dari teori — usahakan **30% teori : 70% praktik** dari awal. Produk hidup sejak Bulan 2 minggu 1 dan tiap konsep ditarik slice, jadi teori selalu punya konteks. **Kuncinya adalah scaffolding:** starter repo siap sebelum Bulan 2, mini-lesson 20-30 menit (bukan kuliah), dan tulang punggung konsep yang dijaga mentor.
- **Pre-class dan modul React adalah referensi, bukan materi yang diulang.** Kalau ada peserta yang belum kuat di JS/Git/React dasar, arahkan ke bab yang relevan dan pairing, bukan mengulang kelas.
- **Rolling squad di Bulan 1-4 penting** untuk peer-learning yang merata; jangan biarkan komposisi squad sama terus dari awal.
- **Checkpoint akhir Bulan 4 penting** — jangan maksa lanjut ke project besar kalau fondasi belum solid; cukup tambah sesi pairing/chapter ekstra bagi yang butuh.
- **Phase 4 dikompres menjadi 2 bulan** — ini bisa ketat. Kuncinya: fokus ke testing alur kritis (bukan semua), dan deployment ke platform sederhana (PaaS). Jangan buang waktu di setup infrastructure yang kompleks.
- **Rotasi peran** di tengah project (mulai Bulan 8) supaya peserta gak cuma jago di satu bidang.
- Jaga proporsi: peserta harus lebih banyak ngoding (atau membuat artefak di Bulan 1) daripada ikut ceremony.

### 15.2 Risiko & Mitigasi

| Risiko | Tanda-tanda | Mitigasi |
|---|---|---|
| Bulan 1 pra-coding terasa "belum ngoding" dan peserta tidak sabar | Peserta bertanya "kapan mulai ngoding?", motivasi turun | Jelaskan sejak awal kenapa fondasi berpikir penting. Output tiap minggu harus terasa nyata dan berguna. Tekankan bahwa flowchart, ERD, wireframe akan langsung dipakai saat mulai coding. |
| Kesenjangan kemampuan antar peserta | Beberapa selalu menunggu/tertinggal, yang cepat bosan | Pairing berbasis kekuatan, jalur inti + tambahan, Chapter, pairing ekstra tanpa label remedial |
| Beban kognitif Bulan 2 (produk langsung, banyak hal baru sekaligus) | Peserta terlihat kewalahan, PR mandek di slice awal | Starter repo siap, slice kecil, mini-lesson singkat, pairing, jalur inti vs tambahan; potong slice, bukan potong pemahaman |
| Konsep dasar terlewat karena kejar slice | Kode jalan tapi peserta gak bisa menjelaskan (tipe TS asal `any`, fetch gak paham) | Tulang punggung konsep, checkpoint penjelasan lisan tiap akhir bulan, refleksi 5 menit per slice |
| Mock vs asli tidak identik | Frontend rusak saat ganti json-server ke NestJS, format error/pagination beda | Kontrak API tertulis di Bulan 3, cek bareng sebelum Slice 9; bedanya dicatat sebagai bahan diskusi |
| Bulan 4 terlalu padat | Banyak yang gak bisa menjelaskan alur request | Slice kecil, kontrak API yang sudah jelas, checkpoint akhir Bulan 4, pairing tambahan di awal Bulan 5 |
| Phase 4 terlalu ketat (2 bulan) | Testing atau deployment terburu-buru, kualitas turun | Fokus ke alur kritis saja (3-5 alur utama), pilih PaaS sederhana, manfaatkan buffer Bulan 12 minggu 1 |
| Mentor jadi bottleneck | Banyak PR/pertanyaan menunggu mentor | Review lintas squad, Chapter lead peserta, format bantuan dengan konteks, keputusan level squad/tribe |
| Ceremony memakan waktu ngoding | Peserta kelelahan rapat, sprint demo panjang | Tinjau tabel 10.3; hapus yang tujuannya gak jelas |
| Konflik di satu repo | Banyak merge conflict, `main` sering rusak | PR kecil, ownership modul jelas, CI dasar, protokol perubahan API contract, review lintas squad |
| Scope creep | Backlog membengkak, fitur opsional mengalahkan kualitas | Must vs nice to have, feature freeze Bulan 11 minggu 1 |
| Motivasi/kepercayaan diri turun | Peserta diam, jarang push, absen | Rasa aman untuk salah, retro jujur, mentor cek personal secara ringan |
| Kesenjangan produk vs pembelajaran | Squad "sibuk kejar fitur", gak paham konsep | Dimensi Engineering di tiap sprint, Chapter membahas kesalahan umum, penjelasan lisan sebagai bukti |
| Demo Day berisiko | Produk rusak pas demo | Rehearsal, environment demo stabil, cadangan rekaman |

### 15.3 Checkpoint Program

| Checkpoint | Waktu | Pertanyaan kunci | Kalau belum tercapai |
|---|---|---|---|
| Pra-Coding Foundations | Akhir Bulan 1 | Bisa memecah masalah pakai CT, gambar flowchart/ERD/wireframe, pitch hasil kerja, pakai AI dengan etika? | Perpanjang latihan CT/desain di awal Bulan 2; integrasikan ke slice coding |
| Team Foundations | Akhir Bulan 3 | Bisa PR-review-merge, membangun Katalog multi-halaman yang ambil data dari API (json-server), memecah tugas, dan membaca/menulis kontrak endpoint? | Perpanjang pairing/latihan sebelum masuk backend; potong slice Bulan 3, bukan lompat ke NestJS |
| Full-stack | Akhir Bulan 4 | Bisa menjelaskan & men-debug alur FE ↔ BE ↔ DB? | Pairing/chapter tambahan di awal Bulan 5 |
| Ready to Build | Akhir Bulan 5 | Ada requirement, desain, schema, API contract, konvensi, backlog, dan ≥1 slice produk asli berjalan? | Tambah waktu Sprint 0 sebelum Sprint 1 |
| Feature Complete | Akhir Bulan 10 | Fitur *must* MVP jalan end-to-end di staging? | Potong scope, geser ke konsolidasi & awal Bulan 11 |
| Production Ready | Akhir Bulan 11 | Alur kritis teruji, bug besar tertangani, live, terpantau, ada backup teruji, dokumentasi tersedia? | Fokuskan Bulan 12 minggu 1-2 ke stabilisasi |
| Release & Demo | Bulan 12 | Rilis final, demo, refleksi & roadmap individu selesai? | — |

### 15.4 Definisi "Berhasil"
Bukan "semua peserta jadi expert", tapi: peserta bisa membangun, memahami, menguji, mengirimkan, dan bekerja sama dalam sebuah software product nyata — dan tahu langkah belajar berikutnya.

---

## Lampiran A — Ringkasan Perubahan dari Versi Sebelumnya

### v1 → v2

| Bagian | Versi 1 | Versi 2 | Alasan |
|---|---|---|---|
| Struktur | 8 fase per teknologi | 4 fase (Team Foundations, Full-stack Foundations, Product Development, Production Engineering) | Kemampuan tim berkembang bertahap; teknologi mengikuti kebutuhan produk |
| Bulan 1-2 | TS (2 minggu) lalu React, terpisah per topik | **Mini Katalog UMKM**: TS dan React ditarik lewat slice 0-8 dengan API palsu (`json-server`); Git workflow, PR/review, debugging, task breakdown dari hari 1; pre-class dan modul React jadi referensi | Produk hidup sejak minggu 1, bukan bulan teknologi. Console app "Inventaris UMKM" diganti Katalog |
| Bulan 3 | Backend, lalu database, lalu digabung di minggu 4 | **Ganti mock jadi asli**: slice yang sama diulang dengan NestJS lalu PostgreSQL, kontrak API dari Bulan 2 tetap; class TS ditarik saat NestJS membutuhkannya | Belajar delivery end-to-end; peserta melihat apa yang dikerjakan tiap layer |
| Bulan 4 | Riset, desain, arsitektur, backlog | Tetap + Sprint 0: minimal 1 slice produk asli jalan | Bulan 4 bukan cuma dokumentasi |
| Bulan 5-9 | Target fitur per bulan | Roadmap indikatif; sprint dengan 3 dimensi (Product/Engineering/Team) | Delivery unit + learning unit; fleksibel |
| Bulan 10-12 | Fitur+QA, deploy+dokumentasi, demo | Quality → Production → Release & Demo, dengan game day, backup, runbook | Transisi ke cara berpikir produksi |
| Chapter | Sharing teknis lintas squad | Capability accelerator berbasis kebutuhan sprint | Chapter tidak jadi kelas tambahan |
| Baru | — | Graduate Capabilities, Capability Matrix, jalur Assessment berbasis bukti, DoD progresif, Risiko & Checkpoint | Menghubungkan tujuan → aktivitas → bukti |
| Dipertahankan | Tribe/Squad/Chapter, pairing, review, showcase, retro, peer feedback, tabel harian TS & React, showcase tiap bulan, rasio 30:70, catatan rolling squad & checkpoint Bulan 3, rotasi peran | (sama, dengan penyempurnaan) | Versi 2 dari dokumen yang sama |

### v2.2 → v3

| Bagian | Versi 2.2 | Versi 3 | Alasan |
|---|---|---|---|
| **Bulan 1** | Slice 0-4 (TS + React), materi pra-coding sebagai jalur paralel | **Full pra-coding**: AI Literacy, CT & Algoritma, Desain Aplikasi & Bisnis, Pitching — 4 minggu penuh, project-based | Fondasi berpikir dulu sebelum ngoding; bekal ini membuat proses coding lebih bermakna |
| **Bulan 2** | Slice 5-8 (React Lanjutan) | Slice 0-4 (TS + React) — pindah dari Bulan 1 | Geser 1 bulan karena Bulan 1 sekarang pra-coding |
| **Bulan 3** | Backend (NestJS + PostgreSQL) | Slice 5-8 (React Lanjutan) — pindah dari Bulan 2 | Geser 1 bulan |
| **Bulan 4** | Kickoff Product + Sprint 0 | Backend (NestJS + PostgreSQL) — pindah dari Bulan 3 | Geser 1 bulan |
| **Bulan 5** | Auth & Dashboard (Sprint) | Kickoff Product + Sprint 0 — pindah dari Bulan 4 | Geser 1 bulan |
| **Bulan 6-10** | Bulan 5-9 lama | Product Development (Auth → CRUD → Search → Cart → Dashboard) — isi sama, geser 1 bulan | Mengisi slot yang bergeser |
| **Bulan 11** | Quality (1 bulan penuh) | **Quality + Production gabungan** (testing, bug bash, CI/CD, deploy, monitoring dalam 1 bulan) | Dikompres supaya total tetap 12 bulan |
| **Bulan 12** | Release & Demo (sama) | Release & Demo (sama) | Tidak berubah |
| **Jalur paralel** | Sesi paralel CT/desain/AI di samping slice | **Dihapus** — topik ini sekarang punya bulan sendiri (Bulan 1); di bulan coding tinggal *diterapkan* sebagai kebiasaan | Lebih fokus; tidak menambah beban ceremony di bulan coding |
| **Capability snapshot** | Akhir Bulan 2, 4, 9, 12 | Akhir Bulan 1, 3, 5, 10, 12 | Menyesuaikan checkpoint baru |

### v3 → v4 (Edisi AI-Augmented Engineering)

| Bagian | Versi 3 | Versi 4 | Alasan |
|---|---|---|---|
| **Kebijakan AI** | AI sebagai asisten umum | **Kebijakan AI 3 Level** (M2–3 Tutor + Code Defense, M4–5 Co-pilot, M6–12 Coding Agent) | Mengantisipasi penggunaan AI yang masif tanpa membuat peserta jadi *blind vibe coder* |
| **Ritme Bulan 2–4** | Tugas harian kaku per materi | **Weekly Slice Anchor** (Senin–Kamis *adaptive pacing* + Daily Commit/Exit Check, Jumat Konsolidasi, Sabtu Sprint Review tanpa materi baru) | Fleksibel terhadap daya serap kelas namun tetap menjaga disiplin commit & kualitas PR mingguan |
| **Bulan 6–8** | 3 bulan penuh mengulang Auth, Product CRUD, & Search/Filter | **Dikompres jadi Bulan 6 (paralel 3 squad)** + Deploy Staging; Bulan 7 = Transaksi Locking & Payment Gateway Webhook; Bulan 8 = Redis/BullMQ, WAHA & Ekspedisi | Di era AI, CRUD adalah komoditas; waktu dialihkan ke *concurrency, idempotency, & async systems* |
| **Bulan 9** | Cart & Checkout sederhana tanpa payment | **n8n Workflow Automation + AI WhatsApp Order Ingestion (HITL)** + AI Product Listing Helper | Menjawab realita UMKM Indonesia (transaksi via WA) sambil melatih batas *Workflow Orchestrator* vs *Core Backend* |
| **Bulan 10** | Statistik + *Could-Have* 2 minggu | **Analytics Omnichannel (Web vs WA), Multi-Staff + Audit Log, & Live Beta bersama 3–5 UMKM asli** | Peserta merasakan bug, feedback, dan tekanan operasi user nyata sebelum masuk Production Hardening |
| **Bulan 11–12** | Test dasar, CI/CD, 4 minggu stabilisasi/demo | Ditambah **Load Testing (`k6`)**, audit OWASP menyeluruh, **Production Release `v1.0.0` + 1 siklus iterasi nyata**, dan **Architecture Case Study** portofolio | Menyesuaikan kedalaman *production engineering* dengan skala sistem omnichannel yang dibangun |

---

## Lampiran B — Template Ringan

**Sprint Canvas** (diisi saat planning, 5 menit):

```text
Sprint: <nama>            Squad: <nama>
Product capability   : User sekarang bisa ...
Engineering capability: Kita belajar/menerapkan ...
Team capability      : Kita melatih ...
Slice yang dikerjakan: ...
Bukti selesai (DoD)  : ...
```

**PR Template:**

```text
Apa yang dibuat?
Cara mencobanya?
Bagian mana yang masih bikin bingung / minta perhatian reviewer?
```

**Format Bantuan:**

```text
Aku mau ...
Sudah coba ...
Hasilnya / error-nya ...
Dugaanku ...
```

**Capability Snapshot** (per peserta):

```text
Nama: ____   Checkpoint: M__
Capability | Level (Belum terlihat / Dengan bantuan / Mandiri / Bisa membimbing) | Bukti | Langkah berikutnya
```
