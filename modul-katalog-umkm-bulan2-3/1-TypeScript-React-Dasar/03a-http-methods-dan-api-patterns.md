# 3.0a HTTP Methods & API Patterns — PATCH, DELETE, & ApiError

## Tujuan Sesi Ini

Memahami perbedaan metode HTTP dalam standar REST API (**GET, POST, PUT, PATCH, DELETE**), memahami kode status HTTP yang lazim ditemui (`200`, `201`, `204`, `400`, `404`, `500`), dan membuat kelas error khusus **`ApiError`** untuk menangani kegagalan jaringan secara elegan.

---

## Aktivitas Terbimbing di Kelas (Blok 1 — Mini-Lesson ±25 Menit + Coding Terbimbing)

Mentor akan memandu demonstrasi konsep:
- Perbedaan krusial antara **PATCH** (mengubah sebagian kolom saja) vs **PUT** (menimpa seluruh objek).
- Perbedaan respons **DELETE**: `json-server 0.17.4` membalas `200 OK` berisi `{}`, sedangkan banyak server produksi (seperti NestJS di Bulan 4) membalas **`204 No Content`** tanpa isi body sama sekali—dan cara menanganinya agar tidak memicu error parsing JSON.
- Mengenal struktur kelas (*class*) TypeScript sederhana melalui `ApiError`.
- Menulis fungsi klien jaringan `updateProduct` dan `deleteProduct` di `src/api/products.ts`.

*(Bahan bacaan pendalaman opsional: Modul React Bootcamp Bab 2.4 tentang HTTP Methods Lanjutan).*

---

## Ringkasan Konsep Kunci & Analogi

### 1. Membedakan PUT vs PATCH

> **Analogi Sehari-hari:**  
> Bayangkan sebuah mobil di bengkel:  
> - **PUT (Ganti Total):** Mengganti seluruh mobil dengan unit baru. Kamu harus mengirimkan kembali semua data komponen (roda, mesin, spion, bodi), meskipun yang rusak sebenarnya hanya spionnya. Jika ada kolom yang lupa kamu kirimkan, kolom itu bisa terhapus di database.  
> - **PATCH (Tambal Sebagian):** Hanya mengganti spion kanan yang retak. Kamu cukup mengirimkan data yang berubah saja: `{ "price": 25000 }`. Kolom nama, deskripsi, dan foto tetap aman tidak disentuh.  
> Untuk aplikasi Katalog UMKM, **kita memilih PATCH** karena pedagang biasanya hanya ingin mengubah harga atau stok barang!

### 2. Mengapa Butuh Class `ApiError`?

> **Analogi Tiket Tilang Polisi:**  
> Objek `Error` standar bawaan JavaScript hanya memiliki pesan teks (`message: "Gagal"`). Kita tidak tahu apakah error itu karena internet mati, salah ketik kode, atau barang memang tidak ada di server.  
> Class `ApiError` seperti **surat tilang resmi berstempel**: selain membawa pesan tertulis, ia memiliki nomor pasal pelanggaran (**`status: 404`** atau **`status: 500`**). Dengan begitu, komponen React kita bisa membaca: *"Jika statusnya 404, tampilkan pesan 'Produk Tidak Ditemukan' ke pengguna"*.

### 3. Tipe Data Update: Eksplisit vs Partial

Saat mengedit produk, field mana pun boleh kosong jika tidak diubah. Kita bisa menuliskannya secara eksplisit dengan tanda tanya (`?`):

```ts
// src/api/products.ts

// Versi Eksplisit (Sangat mudah dibaca):
export interface UpdateProductInput {
  name?: string
  description?: string
  price?: number
  stock?: number
  status?: ProductStatus
  category_id?: number
  merchant_name?: string
}
```

> **Konsep Tambahan (Alternatif Cepat):**  
> Di TypeScript, ada *Utility Type* bawaan bernama `Partial`. Kamu juga bisa menulis:  
> `export type UpdateProductInput = Partial<CreateProductInput>`  
> Artinya: *"Jadikan semua field di CreateProductInput menjadi opsional (boleh diisi, boleh tidak)"*.

---

## Langkah demi Langkah: Memperluas API Client

### Langkah 1: Buat Class `ApiError` (`src/errors/ApiError.ts`)

Buat berkas `src/errors/ApiError.ts`:

```ts
// src/errors/ApiError.ts

// Class error khusus yang membawa nomor kode status HTTP dari server
export class ApiError extends Error {
  status: number

  constructor(status: number, message: string) {
    super(message)
    this.name = 'ApiError'
    this.status = status
  }
}
```

---

### Langkah 2: Perbarui Klien Fetch (`src/api/http.ts`)

Buka `src/api/http.ts`. Kita sesuaikan agar melempar `ApiError` dan menangani respons `204 No Content`:

```ts
// src/api/http.ts
import { API_URL } from '../config'
import { ApiError } from '../errors/ApiError'

export async function fetchJson<T>(path: string, init?: RequestInit): Promise<T> {
  const response = await fetch(`${API_URL}${path}`, init)

  // 1. Jika gagal, lemparkan ApiError dengan membawa nomor status HTTP
  if (!response.ok) {
    throw new ApiError(response.status, `Permintaan gagal dengan kode status ${response.status}`)
  }

  // 2. Tangani DELETE: status 204 No Content tidak memiliki isi data JSON
  if (response.status === 204) {
    return undefined as T
  }

  // 3. Untuk status 200/201, baca isi data JSON seperti biasa
  return (await response.json()) as T
}
```

---

### Langkah 3: Tambahkan `updateProduct` dan `deleteProduct` (`src/api/products.ts`)

Buka `src/api/products.ts`. Perhatikan bagian `// TODO:` dan lengkapi kodenya:

```ts
// src/api/products.ts
import type { CreateProductInput, Product } from '../types/product'
import { fetchJson } from './http'

// Tipe data input pembaruan produk (semua kolom opsional)
export type UpdateProductInput = Partial<CreateProductInput>

export function getProducts(): Promise<Product[]> {
  return fetchJson<Product[]>('/products')
}

export function createProduct(input: CreateProductInput): Promise<Product> {
  return fetchJson<Product>('/products', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ ...input, created_at: new Date().toISOString() }),
  })
}

// TODO 1: Implementasikan updateProduct dengan metode 'PATCH'
export function updateProduct(id: number, input: UpdateProductInput): Promise<Product> {
  return fetchJson<Product>(`/products/${id}`, {
    method: 'PATCH',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(input),
  })
}

// TODO 2: Implementasikan deleteProduct dengan metode 'DELETE'
export function deleteProduct(id: number): Promise<void> {
  return fetchJson<void>(`/products/${id}`, {
    method: 'DELETE',
  })
}
```

---

## Analisis Bug & Prediksi (Aktivitas Blok 2)

Diskusikan bersama rekan pairing:

1. **Prediksi Error 204 (Persiapan Backend Bulan 4):**  
   `json-server 0.17.4` masih mengembalikan `200 OK` berisi `{}` saat `DELETE`. Namun saat diganti backend NestJS di Bulan 4, server produksi lazim mengembalikan `204 No Content` tanpa isi teks apa pun. Jika di `fetchJson` kita lupa mengecek `if (response.status === 204)` dan langsung memanggil `await response.json()`, error apa yang akan terjadi?
2. **Kuis Status Code:**  
   Sebutkan kode status HTTP untuk:
   - Berhasil mengambil data: `...`
   - Berhasil membuat data baru: `...`
   - Berhasil menghapus tanpa mengembalikan body data: `...`
   - Barang yang dicari tidak ada di database: `...`

---

## Daily Ship & Exit Check (Blok 3, 20-30 Menit)

Buat branch mingguan **`feat/slice-3-crud-lengkap`** dan buka **Draft PR** ke `main` di GitHub:

1. **Working Commit:** Tambahkan `ApiError`, `updateProduct` (`PATCH`), dan `deleteProduct` (`DELETE`) di `src/api/`, lalu uji `curl -X PATCH http://localhost:3001/products/1 -H "Content-Type: application/json" -d "{\"price\": 22000}"` untuk memverifikasi perubahan di `db.json`. Pastikan `npm run lint` & `npm run build` hijau, lalu commit & push ke Draft PR.
2. **Exit Check (3 Baris di Komentar Draft PR GitHub):**
   - **Yang jalan hari ini:** *(misal: `ApiError` + `updateProduct`/`deleteProduct` teruji via cURL)*
   - **Yang masih bingung / error:** *(tulis jujur jika ada, atau "Tidak ada")*
   - **Cek pemahaman (jawab singkat):**
     1. Mengapa kita memakai `PATCH` dan bukan `PUT` saat memperbarui harga/stok?
     2. Mengapa kita membuat class `ApiError` yang menyimpan `status: number`?

---

Lanjut ke: **[03b-edit-hapus-dan-error.md](03b-edit-hapus-dan-error.md)** *(Slice 3)*
