# 4.0a React Router Dasar — Navigasi Multi-Halaman di SPA

## Tujuan Sesi Ini

Memahami cara kerja **routing** pada aplikasi React SPA (*Single Page Application*), membungkus aplikasi dengan `BrowserRouter`, menghubungkan URL dengan komponen melalui `Routes` dan `Route`, serta memahami perbedaan krusial antara komponen `<Link>` dengan tag HTML biasa `<a href>`.

---

## Aktivitas Terbimbing di Kelas (Blok 1 — Mini-Lesson ±25 Menit + Coding Terbimbing)

Mentor akan memandu demonstrasi konsep:
- Mengapa aplikasi SPA tetap membutuhkan URL yang bisa disalin (*copy-paste link*) dan tombol kembali (*back/forward*) browser yang berfungsi.
- Memasang pustaka `react-router-dom` di terminal.
- Membungkus komponen utama dengan `<BrowserRouter>` di `src/main.tsx`.
- Membaca parameter dinamis dari URL (seperti `:id`) menggunakan hook `useParams()`.
- Mengapa `<Link>` menavigasi tanpa reload halaman sedangkan `<a href>` memicu reload penuh.

*(Bahan bacaan pendalaman opsional: Modul React Bootcamp Bab 3.4 tentang React Router Routing Dasar).*

---

## Ringkasan Konsep Kunci & Analogi

### 1. Apa itu Router di Dunia SPA?

> **Analogi Meja Resepsionis Apartemen:**  
> Pada website kuno (MPA), jika kamu ingin melihat informasi kamar 302, pengelola gedung akan merobohkan seluruh gedung lalu membangun ulang gedung baru yang hanya berisi kamar 302 (seluruh halaman web direload penuh).  
> **React Router** bertindak seperti **resepsionis cerdas di lobi**: seluruh gedung apartemen tetap berdiri kokoh. Saat tamu menyebut nomor kamar di alamat URL (`/products/3`), resepsionis cukup memandu lampu sorot ke kamar yang dimaksud tanpa perlu ada renovasi gedung sedikit pun!

### 2. Komponen `<Link>` vs Tag HTML Biasa `<a href>`

> **Analogi Lift Internal vs Keluar Gerbang:**  
> - **Komponen `<Link to="...">`:** Seperti menaiki **lift berkecepatan tinggi di dalam gedung**: kamu berpindah antar lantai dengan sangat halus, musik gedung tidak berhenti berputar, dan tidak ada jeda layar putih.  
> - **Tag HTML `<a href="...">`:** Seperti **keluar dari gerbang apartemen, pulang ke rumah, lalu masuk lagi dari pintu depan**: browser membuang seluruh JavaScript dan CSS dari memori, mengunduh ulang seluruh file dari server, dan membuat pengguna menunggu layar putih.  
> **Aturan Wajib:** Selalu gunakan `<Link>` untuk navigasi halaman internal aplikasi!

---

## Langkah demi Langkah: Latihan Dasar Routing

### Langkah 1: Pasang Dependensi React Router

Buka terminal proyek dan pasang paket resmi React Router:

```bash
npm install react-router-dom
```

---

### Langkah 2: Pasang `BrowserRouter` di `src/main.tsx`

Buka `src/main.tsx`. `BrowserRouter` harus membungkus komponen `<App />` di level paling atas agar seluruh komponen anak memiliki akses ke riwayat navigasi browser:

```tsx
// src/main.tsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import './index.css'
import App from './App.tsx'

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    {/* Bungkus seluruh aplikasi dengan BrowserRouter */}
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>,
)
```

---

### Langkah 3: Konfigurasi Rute di `src/App.tsx`

Perhatikan bagian `// TODO:` di bawah ini. Kita mendefinisikan rute halaman beranda dan rute halaman detail berparameter `:id`:

```tsx
// src/App.tsx
import { Routes, Route, Link } from 'react-router-dom'
import ProductsPage from './pages/ProductsPage'

// Komponen mini contoh untuk memahami rute statis
function AboutPage() {
  return (
    <div>
      <h2>Tentang Mini Katalog UMKM</h2>
      <p>Aplikasi kurasi produk lokal karya pengusaha UMKM Nusantara.</p>
      <Link to="/">← Kembali ke Beranda</Link>
    </div>
  )
}

function App() {
  return (
    <main style={{ maxWidth: '1000px', margin: '0 auto', padding: '24px 16px' }}>
      <header style={{ marginBottom: '24px' }}>
        <h1>Katalog UMKM Nusantara</h1>
        <nav style={{ display: 'flex', gap: '16px' }}>
          <Link to="/">Daftar Produk</Link>
          <Link to="/about">Tentang Kami</Link>
        </nav>
      </header>

      {/* TODO: Definisikan rute menggunakan Routes dan Route */}
      <Routes>
        <Route path="/" element={<ProductsPage />} />
        <Route path="/about" element={<AboutPage />} />
        {/* Rute detail berparameter :id akan kita pasang di sesi berikutnya */}
      </Routes>
    </main>
  )
}

export default App
```

---

## Analisis Bug & Prediksi (Aktivitas Blok 2)

Diskusikan bersama rekan pairing:

1. **Prediksi Error Fatal:**  
   Jika seorang murid lupa menambahkan pembungkus `<BrowserRouter>` di `main.tsx` tetapi langsung menulis `<Routes>` atau `<Link>` di dalam `App.tsx`, apa pesan error merah yang akan meledak di console browser saat aplikasi dibuka?  
   *(Petunjuk: pesan error akan menyebutkan kata kunci "useRoutes() may be used only in the context of a <Router> component")*.
2. **Uji Coba Network Link vs a:**  
   Buka Developer Tools > tab Network.  
   - Klik navigasi yang menggunakan `<Link to="/about">`. Perhatikan: apakah ada file `.html` yang diunduh ulang?
   - Coba ganti sementara dengan `<a href="/about">`, klik link tersebut, dan amati apakah ada kedipan layar putih dan proses reload penuh.

---

## Daily Ship & Exit Check (Blok 3, 20-30 Menit)

Buat branch mingguan **`feat/slice-4-routing-dan-audit`** dan buka **Draft PR** ke `main` di GitHub:

1. **Working Commit:** Pasang `react-router-dom`, bungkus `<App />` dengan `<BrowserRouter>`, dan siapkan rute awal serta `<Link>` di proyekmu. Pastikan `npm run lint` & `npm run build` hijau, lalu commit & push ke Draft PR.
2. **Exit Check (3 Baris di Komentar Draft PR GitHub):**
   - **Yang jalan hari ini:** *(misal: `BrowserRouter`, `<Routes>`, dan navigasi `<Link>` tanpa reload)*
   - **Yang masih bingung / error:** *(tulis jujur jika ada, atau "Tidak ada")*
   - **Cek pemahaman (jawab singkat):**
     1. Mengapa tidak boleh memakai `<a href="...">` untuk navigasi internal SPA?
     2. Mengapa nilai hasil `useParams()` selalu bertipe `string | undefined` meski URL-nya `/products/15`?

---

Lanjut ke: **[04b-routing-dan-detail.md](04b-routing-dan-detail.md)** *(Slice 4)*
