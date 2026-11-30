# Peta Garis Besar Slice — Kurikulum PBL Bulan 2 hingga Bulan 12 (Edisi AI-Augmented Engineering)

Dokumen ini merangkum seluruh **vertical slice**, **sprint**, **layer teknis**, **aturan penggunaan AI per fase**, dan **checkpoint keluar** dari Bulan 2 sampai Bulan 12 untuk kohort **12 peserta (3 squad @ 4 orang)** pada proyek **Platform Omnichannel UMKM**.

> **Prinsip Utama Kurikulum Era AI:** Di era AI coding yang masif, menulis CRUD dan boilerplate sudah menjadi komoditas. Karena itu, fase pengulangan CRUD dikompres ketat, dan waktu yang dihemat dialokasikan ke **masalah engineering kelas produksi**: *concurrency & data consistency*, *payment webhook & idempotency*, *async message queue*, *workflow automation (n8n + WAHA + AI ingestion dengan Human-in-the-Loop)*, *live beta bersama UMKM asli*, dan *load testing*.

---

## 1. Gambaran Besar Evolusi (Bulan 2 → Bulan 12)

```mermaid
flowchart LR
    B23["Bulan 2-3<br/>Mini Katalog UMKM<br/>React + TS + json-server<br/>(Slice 0-8, Repo Pribadi)"]
    B4["Bulan 4<br/>Ganti Mock Jadi Asli<br/>NestJS + PostgreSQL<br/>(Slice 9-12, Repo Pribadi)"]
    B5["Bulan 5<br/>Kickoff Produk Asli<br/>Riset, Figma, Sprint 0<br/>(1 Repo Bersama, 3 Squad)"]
    B6["Bulan 6<br/>Core MVP Paralel<br/>Auth, Produk, Storefront<br/>(3 Squad Paralel)"]
    B7["Bulan 7<br/>Transaksi & Payment<br/>Locking + Webhook<br/>Idempotency"]
    B8["Bulan 8<br/>Async & Ekspedisi<br/>Redis, BullMQ,<br/>WAHA, Ongkir"]
    B9["Bulan 9<br/>n8n + AI WA Ingestion<br/>Structured Output<br/>+ HITL Konfirmasi"]
    B10["Bulan 10<br/>Analytics, Staff &<br/>Live Beta UMKM Asli"]
    B1112["Bulan 11-12<br/>k6 Load Test, Security,<br/>CI/CD, Game Day,<br/>Launch & Demo Day"]

    B23 --> B4 --> B5 --> B6 --> B7 --> B8 --> B9 --> B10 --> B1112
```

### Kebijakan Penggunaan AI & Mode Kerja per Fase

| Fase | Bulan | Kepemilikan Repo | Mode Penggunaan AI | Ritme & Deliverable |
|---|---|---|---|---|
| **Fase 1: Frontend Foundations** | 2–3 | **Repo per orang** (`katalog-umkm`); 3 squad rolling untuk pairing, PR review & demo | **Level 1 — AI sebagai Tutor:** Dilarang *blind copy-paste*. Wajib lulus *Code Defense* (bisa menjelaskan setiap baris PR) saat review Jumat. | **Weekly Slice Anchor:** Senin–Kamis *Daily Working Commit* + *Exit Check 3 baris* di Draft PR → Jumat konsolidasi + **Ready for Review** → Sabtu Sprint Review (tanpa materi baru). |
| **Fase 2A: Backend Foundations** | 4 | **Repo per orang** (NestJS + PostgreSQL); Chapter mulai aktif | **Level 2 — AI sebagai Co-pilot:** Boleh untuk *scaffolding* & *boilerplate*, tetapi ERD, API Contract, dan skenario uji wajib dirancang manual dulu. | **Weekly Slice Anchor** (Draft PR mingguan + *Daily Exit Check* → Konsolidasi Jumat → Demo Sabtu). |
| **Fase 2B: Kickoff Product** | 5 | **1 Repo Produk Asli bersama**; 3 squad cross-functional @ 4 orang (stabil) | **Level 2 — AI sebagai Co-pilot & Research Synthesizer:** Riset lapangan & wawancara tetap 100% manusia; AI membantu sintesis catatan & *technical spike*. | Riset UMKM, Figma, Arsitektur + **Sprint 0** (6 slice pondasi), **DoD v1**, PR lintas squad. |
| **Fase 3: Product & Systems Engineering** | 6–10 | **1 Repo Produk Asli bersama** (3 squad cross-functional bekerja **paralel per domain**) | **Level 3 — AI sebagai Coding Agent (Masif):** Bebas menggunakan AI secara penuh; standar penilaian naik ke **Spec-Driven Development, System Design, Edge-Case Handling, Automated Test, & Debugging**. | **Sprint 2 mingguan** (`Sprint 6.1–10.2`), Tribe Showcase + Retro setiap akhir sprint. |
| **Fase 4: Production Engineering & Launch** | 11–12 | **1 Repo Produk Asli bersama** (staging & production live) | **Level 3 — AI untuk Test Automation, Audit & Runbook:** Verifikasi tetap berbasis bukti metrik nyata (k6, Sentry, logs, user nyata). | **DoD v2** (test otomatis + load test) & **DoD v3** (production live + runbook + postmortem + rilis v1.0.0). |

---

## 2. Bulan 2 — Mini Katalog UMKM v1: TypeScript & React Dasar (`Slice 0–4`)

**Produk:** Mini Katalog UMKM v1 (`React + TypeScript + Vite + json-server@0.17.4`).  
**Tooling:** Node.js 26, `oxlint`, `tsc -b`.  
**Tujuan:** Membangun mental model React, TypeScript, state, HTTP, dan alur Git/PR sebelum peserta melepas kendali dengan AI agent.

| Minggu | Slice | Branch PR Mingguan | Layer | Konsep Kunci yang Ditarik | Deliverable Konsolidasi Jumat |
|---|---|---|---|---|---|
| **1** | **Slice 0 — Katalog Tampil (Data Statis)** | `feat/slice-0-katalog-statis` | React + TS | SPA vs MPA, JSX, `interface`, literal union (`'active' \| 'draft'`), props bertipe, `.map()` + `key`, conditional rendering, CSS Grid | `tugas/minggu-1-slice-0.md` + PR Review + Misi Squad 1 |
| **2** | **Slice 1 — Katalog dari API (List)** & **Slice 2 — Form Tambah Produk (Create)** | `feat/slice-1-2-fetch-dan-form` | React ↔ `json-server` | `useState` immutable, `useEffect` + cleanup `ignore`, `fetchJson<T>`, loading/error state, controlled form, `HTTP POST`, `CreateProductInput` (`Omit`) | `tugas/minggu-2-slice-1-2.md` + PR Review + Misi Squad 2 |
| **3** | **Slice 3 — Edit Inline, Hapus & Error Handling** | `feat/slice-3-crud-lengkap` | React ↔ `json-server` | `HTTP PATCH` & `DELETE`, `ApiError` (status code), `Partial`, `.map()`/`.filter()`, isolasi state lokal (`isEditing`) vs lifting state | `tugas/minggu-3-slice-3.md` + PR Review + Misi Squad 3 |
| **4** | **Slice 4 — Halaman Detail, 404 & Audit Kode** | `feat/slice-4-routing-dan-audit` | React ↔ `json-server` | `react-router-dom` (`BrowserRouter`, `<Link>`, `useParams`), penanganan `404 Not Found`, reset state saat `:id` berubah, audit `oxlint` & `build` | `tugas/minggu-4-slice-4.md` + **Showcase Mini Katalog v1 (Sabtu)** |

---

## 3. Bulan 3 — Mini Katalog UMKM v2: React Lanjutan & Kontrak API (`Slice 5–8`)

**Produk:** Mini Katalog UMKM v2 + dokumen spesifikasi `docs/kontrak-api.md` untuk Chapter Backend Bulan 4.  
**Squad:** 3 squad @ 4 orang dirotasi berbasis kekuatan; menerapkan **Checklist Code Review Dasar** & *Code Defense*.

| Minggu | Slice | Branch PR Mingguan | Layer | Konsep Kunci yang Ditarik | Deliverable Konsolidasi Jumat |
|---|---|---|---|---|---|
| **1** | **Slice 5 — Kategori, Tailwind CSS v4 & Custom Hooks** | `feat/slice-5-tailwind-kategori-hooks` | React ↔ `json-server` | `@tailwindcss/vite`, component composition (`Button`, `Input`, `Badge`), Rules of Hooks, `useCategories` (*graceful degradation*) & `useProducts` | `tugas/minggu-1-slice-5.md` + PR Review + Misi Squad 1 |
| **2** | **Slice 6 — Validasi Form Murni & Context Toast** | `feat/slice-6-validasi-dan-toast` | React | Pure function `validate` & `validateEdit`, `FormErrors`, `aria-invalid`, Context API 3-file (`ToastContext`, `ToastProvider`, `useToast`) demi Vite Fast Refresh, real-time error clearance | `tugas/minggu-2-slice-6.md` + PR Review + Misi Squad 2 + Retro Tengah Bulan |
| **3** | **Slice 7 — Cari, Filter, Urutkan & Pagination di URL** | `feat/slice-7-cari-filter-pagination` | React ↔ `json-server` | `useDebouncedValue` (400ms + `clearTimeout`), URL sebagai *Single Source of Truth* (`useSearchParams`), `URLSearchParams`, header `X-Total-Count`, `reloadToken`, *Empty State* | `tugas/minggu-3-slice-7.md` + PR Review + Misi Squad 3 |
| **4** | **Slice 8 — Responsif Mobile-First, Kontrak API & Showcase v2** | `feat/slice-8-responsif-dan-kontrak-api` | React + Dokumentasi Teknis | Mobile-first Tailwind (`sm:`, `md:`, `lg:`, touch target 44px), audit `src/api/*`, penulisan `docs/kontrak-api.md` (termasuk perbedaan mock vs NestJS) & `docs/decision-log.md` | `tugas/minggu-4-slice-8.md` + **Konsensus Squad Kontrak API** + **Showcase v2 & Survei Chapter (Sabtu)** |

> **Checkpoint Keluar Bulan 3:** Mini Katalog UMKM v2 jalan penuh (tahan F5 & responsif HP), `oxlint` & `npm run build` 0 error, `docs/kontrak-api.md` resmi disepakati, dan ORM Bulan 4 (TypeORM atau Prisma) diputuskan.

---

## 4. Bulan 4 — Ganti Mock Jadi Asli: Node.js, NestJS & PostgreSQL (`Slice 9–12`)

**Tujuan:** Mengganti `json-server` dengan server NestJS + PostgreSQL **tanpa merusak kontrak API Bulan 3** (frontend cukup mengganti `VITE_API_URL` di `.env`). **Chapter mingguan** (Backend, Frontend, Design, QA & DevOps) mulai berjalan.

| Minggu | Slice | Layer | Konsep Kunci yang Ditarik | Target Bukti Kerja |
|---|---|---|---|---|
| **1** | **Slice 9 — List & Create (Mock Diganti NestJS In-Memory)** | React ↔ **NestJS** | Node.js dasar, arsitektur NestJS (`Module`, `Controller`, `Service`, `DTO`, DI), TypeScript `class`, DTO + `class-validator` | `GET /products` & `POST /products` melayani frontend Katalog dengan data in-memory |
| **2** | **Slice 10 — Edit, Hapus & Format Error Konsisten** | React ↔ **NestJS** | Exception NestJS (`NotFoundException`, `BadRequestException`), format error JSON konsisten, konfigurasi CORS, uji endpoint lewat REST Client | `PATCH` & `DELETE` berjalan end-to-end; error API tampil rapi di UI React |
| **3** | **Slice 11 — Migrasi Data ke PostgreSQL** | React ↔ **NestJS** ↔ **PostgreSQL** | SQL dasar, ERD menjadi tabel asli, ORM terpilih (Prisma/TypeORM), `.env`, migrasi & seeding dari `db.seed.json` | Data persisten di PostgreSQL; Slice 9–10 tetap jalan tanpa ubah kontrak |
| **4** | **Slice 12 — Relasi Kategori (1-N), JOIN, Filter & Pagination Server** | React ↔ **NestJS** ↔ **PostgreSQL** | Relasi Foreign Key 1-N (`categories` ↔ `products`), SQL `JOIN`, query search/filter/sort/pagination asli di server | **Mini Katalog UMKM Full-stack** tuntas + Showcase ke Tribe |

> **Checkpoint Keluar Bulan 4:** Peserta mampu menelusuri 1 request *"Create Product"* dari klik tombol di React sampai baris tersimpan di PostgreSQL dan mampu mendiagnosis bug di layer UI, API, atau DB.

---

## 5. Bulan 5 — Kickoff Produk Asli: Riset, Desain, Arsitektur + `Sprint 0`

**Perubahan besar:** 12 peserta direstruktur menjadi **3 squad cross-functional @ 4 orang** yang stabil dan bekerja di **1 repositori produk asli bersama** (monorepo atau FE+BE terstruktur dengan Docker Compose untuk PostgreSQL, Redis, MinIO/S3, WAHA, dan n8n).

| Minggu | Fokus Utama | Aktivitas Paralel / Output |
|---|---|---|
| **1** | **Riset Lapangan UMKM** | Wawancara/observasi UMKM asli (termasuk mengamati pola chat jual-beli mereka di WhatsApp). Mentor + Chapter DevOps menyiapkan starter repo + `docker-compose.yml`. |
| **2** | **Desain UI/UX (Figma)** | Wireframe → Hi-Fi mockup (Storefront, Dashboard UMKM, Inbox WA Orders) + Design System dasar. Engineer menyisihkan 30–40% waktu untuk *technical spike*. |
| **3** | **Arsitektur & Mulai Sprint 0** | Schema DB lengkap (termasuk `order_source` (`WEB` \| `WHATSAPP`), `idempotency_key`, `weight_gram`, `shipping_address`, `courier_code`, `tracking_number`, `payment_status`), API contract, dan **CI dasar (lint + typecheck + build di setiap PR)** aktif sejak Sprint 0. |
| **4** | **Backlog Planning & Demo Sprint 0** | Pecah backlog di `simanajemen.my.id`, sepakati **DoD v1**, demo Sprint 0, & Planning Sprint 6.1. |

### Daftar 6 Vertical Slice `Sprint 0` (2 Slice per Squad)
1. **Health check endpoint (DB + Redis status) + halaman status**
2. **Master kategori produk** *(seed → API → UI)*
3. **Master wilayah/lokasi** *(seed → API → UI)*
4. **Halaman "Daftar UMKM" read-only** *(sesuai hi-fi Figma)*
5. **Halaman "Daftar Produk" read-only** *(sesuai hi-fi Figma)*
6. **Komponen Design System + App Shell (Layout publik & dashboard)**

> **Checkpoint Keluar Bulan 5 ("Ready to Build"):** Semua 3 squad sudah pernah merge PR ke repo bersama dengan CI hijau, lingkungan Docker lokal siap, schema & kontrak Bulan 6 disepakati.

---

## 6. Bulan 6–10 — Product & Systems Engineering (`Sprint 6.1–10.2`)

Setiap sprint berdurasi **2 minggu** (diakhiri **Tribe Showcase** + **Retro**). Karena peserta sudah membangun CRUD dasar di Bulan 2–4 dan memakai AI agent secara aktif, **3 squad bekerja paralel pada domain berbeda** sehingga fondasi MVP selesai dalam 1 bulan, dan 4 bulan berikutnya dipakai untuk engineering kelas produksi.

### Bulan 6 — Core MVP Paralel (Kompresi Fondasi E-Commerce)

| Sprint | Squad A (Identity & Merchant) | Squad B (Catalog & Media) | Squad C (Storefront & Discovery) | Fokus Engineering Bersama |
|---|---|---|---|---|
| **Sprint 6.1** *(Minggu 1–2)* | Register, Login (JWT + Refresh Token), RBAC (`BUYER`, `MERCHANT`, `ADMIN`), Guard & Protected Routes | Product CRUD multi-merchant + otorisasi kepemilikan (`merchant_id`), soft delete, manajemen stok dasar | Halaman Storefront per toko UMKM (slug unik), katalog publik, halaman detail produk | PR lintas squad, kontrak API paralel, cegah IDOR (UMKM A tidak bisa edit produk UMKM B) |
| **Sprint 6.2** *(Minggu 3–4)* | Onboarding Profil UMKM (jam buka, alamat asal pengiriman, nomor WA bisnis) & Dashboard Shell | Upload multi-foto produk ke Object Storage (**MinIO / Cloudflare R2 / S3**), validasi MIME/ukuran, resize/kompresi dasar | Search full-text/ILIKE, filter kategori/wilayah/rentang harga, sorting, pagination URL state, **DB Indexing + `EXPLAIN ANALYZE`** | **Deploy Staging Pertama** di akhir Bulan 6; seed data ribuan produk untuk uji performa query |

> **Checkpoint Keluar Bulan 6:** Core Marketplace MVP (Auth + Toko + Produk + Upload Gambar + Search/Filter cepat) live di **Staging**.

---

### Bulan 7 — Transaksi Nyata, Concurrency & Payment Gateway

| Sprint | Target Slice (Product Capability) | Fokus Engineering Kritis | Pembagian 3 Squad |
|---|---|---|---|
| **Sprint 7.1** *(Minggu 1–2)* | **Multi-Merchant Cart & Checkout Engine:** Buyer bisa belanja dari 1 atau beberapa toko, stok tervalidasi real-time, harga di-*snapshot* saat order dibuat. | **Database Transaction (`ACID`)**, *pessimistic row locking* (`SELECT ... FOR UPDATE`) untuk **mencegah race condition / overselling** saat 2 pembeli checkout stok terakhir bersamaan, *stock reservation & auto-expiry*. | **Squad A:** Cart persistence (DB + sync React)<br>**Squad B:** Order engine + DB Transaction + Locking<br>**Squad C:** Checkout UI + Riwayat Order Buyer & Merchant |
| **Sprint 7.2** *(Minggu 3–4)* | **Payment Gateway Integration (Midtrans / Xendit Sandbox):** Pembayaran virtual account / QRIS / e-wallet sandbox + update status order otomatis. | **Webhook Verification** (verifikasi *signature key* agar anti-spoofing), **Idempotency** (webhook datang 2x tidak menggandakan mutasi/status), state machine pembayaran (`PENDING` → `PAID` \| `EXPIRED` \| `FAILED` + *stock rollback* otomatis saat expired). | **Squad A:** Adapter Payment Gateway + Generate Snap/Invoice URL<br>**Squad B:** Webhook Handler + Signature Check + Idempotency Ledger<br>**Squad C:** Status Pembayaran Real-Time UI + Simulasi Uji Callback & Rollback |

> **Checkpoint Keluar Bulan 7:** Simulasi 10 request checkout bersamaan pada barang berstok 1 hanya meloloskan 1 order; webhook pembayaran ganda terbukti aman (idempotent).

---

### Bulan 8 — Asynchronous Architecture, Ekspedisi & WAHA

*Bukan lagi opsional — di bulan ini peserta belajar memisahkan proses sinkron (HTTP cepat) dengan proses asinkron (Background Jobs).*

| Sprint | Target Slice (Product Capability) | Fokus Engineering Kritis | Pembagian 3 Squad |
|---|---|---|---|
| **Sprint 8.1** *(Minggu 1–2)* | **Background Jobs (Redis + BullMQ) & Notifikasi WhatsApp (WAHA):** Notifikasi order baru, pembayaran sukses, dan invoice PDF terkirim otomatis ke WA buyer & penjual tanpa memperlambat response checkout. | Arsitektur **Producer–Queue–Worker** (BullMQ + Redis), **Exponential Backoff Retry**, **Dead-Letter Queue (DLQ)** untuk job gagal, integrasi **WAHA** (nomor sandbox), & generator Invoice PDF di worker. | **Squad A:** Setup Redis + BullMQ + Worker & DLQ Dashboard<br>**Squad B:** WAHA Service Adapter + Template Notifikasi<br>**Squad C:** Invoice PDF Generator + Log Status Pengiriman Notifikasi di UI |
| **Sprint 8.2** *(Minggu 3–4)* | **Integrasi Ekspedisi 3rd-Party (RajaOngkir / Biteship Sandbox + Mock Fallback):** Cek ongkir otomatis di checkout, input/generate resi, dan tracking status paket. | **Shipping Adapter Pattern** (mudah switch provider / mock saat sandbox down), **Redis Caching** untuk hasil cek ongkir (hemat kuota API & latensi <50ms), *circuit breaker* / *graceful fallback* jika API ekspedisi timeout. | **Squad A:** Shipping Adapter + Mock Provider + Redis Cache<br>**Squad B:** Order Fulfillment Flow (input resi, ubah status kirim/selesai)<br>**Squad C:** UI Pilih Kurir/Ongkir di Checkout & Timeline Tracking Paket |

> **Checkpoint Keluar Bulan 8:** Mematikan container WAHA sementara tidak membuat checkout error; saat WAHA dinyalakan lagi, antrean pesan di BullMQ otomatis terkirim ulang.

---

### Bulan 9 — n8n Workflow Automation & AI WhatsApp Order Ingestion (HITL)

*Killer feature untuk realita UMKM Indonesia: mayoritas transaksi terjadi lewat chat WhatsApp. Sistem membaca percakapan WA secara cerdas, lalu menyinkronkan stok & omzet ke platform tanpa merusak integritas database.*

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
1. **n8n = Orchestrator, NestJS = Single Source of Truth.** n8n **dilarang** query langsung ke PostgreSQL; semua mutasi wajib lewat Internal API NestJS berproteksi **API Key / HMAC Signature** + **`Idempotency-Key`** (`wa_message_id`).
2. **Human-in-the-Loop (HITL) Wajib.** AI tidak boleh memotong stok secara buta. Setiap ekstraksi menghasilkan `PENDING_CONFIRMATION` lengkap dengan *confidence score*, lalu butuh konfirmasi 1-klik di Dashboard atau balas `YA` di WA penjual sebelum stok benar-benar berkurang.

| Sprint | Target Slice (Product Capability) | Fokus Engineering Kritis | Pembagian 3 Squad |
|---|---|---|---|
| **Sprint 9.1** *(Minggu 1–2)* | **n8n Pipeline + AI Chat Ingestion:** Webhook WAHA masuk ke **n8n** (self-hosted Docker) → buffer konteks percakapan multi-turn → LLM ekstrak item, jumlah, alamat & *confidence score* (JSON Schema ketat) dengan mencocokkan katalog aktif UMKM → simpan sebagai `PENDING_CONFIRMATION` di NestJS. | Self-hosted **n8n**, *multi-turn conversation buffering* (trigger via keyword `#rekap`/`#deal` atau jeda pesan), **LLM Structured Output (JSON Schema)**, proteksi endpoint internal (HMAC + `Idempotency-Key`), penanganan ambiguitas produk & guardrails anti-prompt-injection. | **Squad A:** n8n Workflow (WAHA Webhook → Buffer → Fetch Katalog → LLM → POST Internal API)<br>**Squad B:** NestJS Internal Order API (`order_source = 'WHATSAPP'`), HMAC Guard, Idempotency & State Machine (`PENDING_CONFIRMATION` → `CONFIRMED` → `CANCELLED`)<br>**Squad C:** Dashboard **"Inbox Transaksi WA"** (tampil transkrip chat, hasil ekstraksi AI, badge *confidence*, tombol **Approve / Edit Item / Reject**) |
| **Sprint 9.2** *(Minggu 3–4)* | **2-Way WA Confirmation + AI Product Listing Helper:**<br>1) Penjual cukup balas `YA` / `BATAL` di WA untuk menyetujui transaksi WA (stok terpotong via DB Transaction + tercatat di omzet).<br>2) UMKM bisa upload foto produk dari HP → AI otomatis membuat draf judul, deskripsi jualan, dan rekomendasi kategori. | 2-way webhook routing di n8n, **stock rollback** saat order WA dibatalkan/direvisi, multimodal LLM (*image-to-listing*) dengan rate-limiting per merchant agar biaya token AI terkendali. | **Squad A:** n8n Flow Balasan Konfirmasi WA (`YA`/`BATAL`) + Error Alerting<br>**Squad B:** Stock Deduction & Rollback Transaction + Rate Limiter AI Endpoint<br>**Squad C:** UI **AI Product Listing Helper** (upload foto → preview & edit draf → simpan) + Uji End-to-End 10 Skenario Chat WA Nyata |

> **Checkpoint Keluar Bulan 9:** Transaksi lewat chat WA yang tidak baku (*"Bu yg pedes 2 ori 1 ya"*) berhasil diekstrak n8n+AI, dikonfirmasi penjual dalam <5 detik, stok di web langsung berkurang akurat, dan omzet masuk laporan — tanpa duplikasi meski webhook dikirim 2 kali.

---

### Bulan 10 — Analytics, Multi-Staff Operations & Live Beta UMKM Asli

*Tidak menunggu Bulan 12 untuk bertemu user nyata. Produk masuk fase **Live Beta** agar peserta merasakan sendiri komplain, edge-case, dan data pemakaian asli.*

| Sprint | Target Slice (Product Capability) | Fokus Engineering Kritis | Pembagian 3 Squad |
|---|---|---|---|
| **Sprint 10.1** *(Minggu 1–2)* | **Dashboard Analitik Omnichannel & Multi-Staff UMKM:** Laporan omzet gabungan (**Web vs WhatsApp**), produk terlaris, alert stok menipis, role **Staff/Kasir** terbatas per toko, dan **Audit Log** perubahan stok/order. | Query agregasi PostgreSQL (`GROUP BY`, `DATE_TRUNC`, materialized view/indexing), granular RBAC (Owner vs Staff), immutable audit log table, export laporan CSV/Excel. | **Squad A:** Aggregation API & Audit Log System<br>**Squad B:** Multi-Staff Invitation & Permission Middleware<br>**Squad C:** Dashboard Grafik Omnichannel (Web vs WA) & Alert Stok Menipis |
| **Sprint 10.2** *(Minggu 3–4)* | **Live Beta Launch (3–5 UMKM Asli):** Deploy versi Beta, onboarding 3–5 pelaku UMKM nyata (atau simulasi toko aktif 2 minggu penuh), kumpulkan feedback, triase bug produksi, dan lakukan iterasi cepat. | Feature flags dasar, error tracking (**Sentry** / structured logging), triase bug user nyata (*reproduce → fix → deploy*), membayar tech debt prioritas tinggi. | Seluruh 3 squad berkolaborasi dalam rotasi **On-Call Support & Bug-Fix Sprint** sambil menyiapkan daftar temuan untuk Bulan 11. |

> **Checkpoint Keluar Bulan 10 ("Feature Complete & Field-Tested"):** Seluruh fitur inti (Marketplace, Payment Webhook, Redis/BullMQ, Ekspedisi, WAHA + n8n AI Ingestion HITL, Analitik Omnichannel) sudah dipakai di lingkungan Beta nyata dan seluruh temuan bug/UX terdokumentasi.

---

## 7. Bulan 11–12 — Production Engineering, Release & Demo Day

**Mode:** Tidak lagi menambah fitur baru. Fokus penuh pada **keandalan, performa di bawah beban, keamanan, otomatisasi deploy, dan kesiapan rilis publik**.

### Bulan 11 — Quality, Scale & Production Readiness (`DoD v2` & `DoD v3`)

| Minggu | Fokus Slice / Aktivitas | Deliverable Utama |
|---|---|---|
| **1** | **Automated Testing (Unit, Integration & E2E) + Feature Freeze** | Unit & integration test untuk alur kritis (DB Transaction locking, webhook idempotency, internal WA order API) + E2E (Playwright) untuk 3 alur utama (Register/Login, Checkout + Payment Callback, Approve Transaksi WA). **Feature freeze** akhir minggu 1. |
| **2** | **Load Testing (`k6`) & Security Hardening (OWASP)** | Uji beban dengan **k6** (simulasi ratusan *concurrent users* browsing & checkout bersamaan), temukan bottleneck DB/API dan perbaiki. Audit keamanan OWASP: IDOR antar toko, SQL/NoSQL injection, XSS, validasi signature webhook (Payment & WAHA/n8n), rate limiting, & manajemen secret. |
| **3** | **Full CI/CD Pipeline & Production Deployment** | Pipeline CI/CD penuh (lint + typecheck + unit/integration test + build Docker image) di setiap PR, pemisahan environment (`local`/`staging`/`production`), deploy otomatis ke staging, deploy production (domain + HTTPS + zero-downtime / strategi rollback), n8n & WAHA terkonfigurasi aman di server produksi. |
| **4** | **Observability, Backup/Restore & Game Day ("Chaos Simulation")** | Structured logging + Sentry + health check + alerting (notifikasi otomatis ke grup dev jika API/Worker/n8n down), **uji backup & restore PostgreSQL secara nyata**, simulasi insiden staging (*Game Day*: DB penuh / Redis mati / webhook flood) + menulis *blameless postmortem* & runbook operasional. |

> **Checkpoint Keluar Bulan 11 ("Production Ready"):** Lolos target load test k6, 0 temuan security severity tinggi, test otomatis hijau di CI, produk + n8n + WAHA live di production, restore DB pernah terbukti berhasil, dan runbook siap.

---

### Bulan 12 — Production Launch, Real Iteration & Demo Day

| Minggu | Fokus Aktivitas | Deliverable Utama |
|---|---|---|
| **1** | **Production Release (`v1.0.0`) & Live Monitoring** | Rilis resmi `v1.0.0` (git tag + changelog), pantau metrik real-time (error rate, queue latency, tingkat akurasi ekstraksi AI di n8n), tangani hotfix terukur jika ada insiden. |
| **2** | **Post-Launch Iteration & Engineering Portfolio** | Satu siklus perbaikan cepat berbasis data produksi nyata + **Code Freeze**. Tiap peserta menyusun **Architecture Case Study & Engineering Portfolio** (PR terbaik, ADR, hasil load test k6, postmortem yang pernah mereka tangani). |
| **3** | **Persiapan Demo Day** | Latihan presentasi (teknik pitching 5 babak dari Bulan 1), skenario **live demo end-to-end** (termasuk kirim chat WA sungguhan di atas panggung → n8n+AI proses → penjual approve → stok di web berkurang real-time!) + video cadangan. |
| **4** | **Demo Day, Evaluasi Akhir & Career Roadmap** | Showcase final ke sekolah/orang tua/komunitas/UMKM asli/praktisi industri, refleksi akhir 12 bulan, peer feedback, dan **Individual Engineering Roadmap** pasca-kelulusan. |
