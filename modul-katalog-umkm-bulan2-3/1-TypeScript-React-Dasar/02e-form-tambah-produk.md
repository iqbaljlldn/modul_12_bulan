# 2.0e Slice 2 — Tambah Produk (Form & HTTP POST)

## Tujuan Slice Ini

Menambahkan formulir interaktif di aplikasi agar pemilik UMKM dapat **menambahkan produk baru** ke katalog. Data yang diisi akan dikirimkan ke mock API server lewat metode **HTTP POST**, tersimpan permanen di `db.json`, dan langsung muncul di daftar kartu tanpa perlu me-reload halaman browser.

---

## Aktivitas Terbimbing di Kelas (Blok 1 — Mini-Lesson ±25 Menit + Coding Terbimbing)

Mentor akan memandu demonstrasi konsep:
- Memahami metode **HTTP POST** untuk membuat data baru di server.
- Kontrak tipe data input: mendefinisikan apa saja yang diisi pengguna vs apa yang otomatis dibuat oleh server (seperti `id`).
- Konversi tipe data formulir: mengapa nilai elemen HTML `<input>` selalu berupa `string` dan bagaimana mengubahnya ke `number` secara aman via fungsi pembantu `toInput()`.
- Pengalaman pengguna (*User Experience*): mematikan tombol (*disable*) saat proses simpan sedang berlangsung untuk mencegah klik ganda (*double submit*).

*(Bahan bacaan pendalaman opsional: Modul React Bootcamp Bab 2.1 tentang Form Handling Lanjutan).*

---

## Ringkasan Konsep Kunci & Analogi

### 1. Tipe Data Formulir: Eksplisit vs Utility Type

Saat pengguna menambah produk baru, mereka **tidak menentukan ID** (karena ID unik dibuat otomatis oleh server) dan **tidak mengetik tanggal pembuatan** (`created_at`).  
Mari kita buat tipe data khusus untuk kiriman formulir di `src/types/product.ts`:

```ts
// src/types/product.ts

// Versi Eksplisit (Mudah dibaca dan dipahami pemula):
export interface CreateProductInput {
  name: string
  description: string
  price: number
  stock: number
  status: ProductStatus
  category_id: number
  merchant_name: string
}
```

> **Konsep Tambahan (Alternatif Cepat):**  
> Di TypeScript, ada jalan pintas bernama *Utility Type* `Omit`. Kamu juga bisa menulisnya dengan:  
> `export type CreateProductInput = Omit<Product, 'id' | 'created_at'>`  
> Artinya: *"Ambil seluruh tipe Product, tetapi kecualikan kolom id dan created_at"*. Kedua cara ini sah dan menghasilkan kontrak tipe yang sama persis!

### 2. Mengapa Nilai State Form Berupa String?

> **Analogi Kasir:**  
> Papan ketik mesin kasir selalu menerima ketikan tuts berupa simbol karakter/teks (string). Meskipun pengguna mengetik angka di `<input type="number">`, browser JavaScript tetap mengembalikan nilai `event.target.value` sebagai string (contoh: `"25000"`).  
> Sebelum dikirim ke API backend, kasir harus mengubah teks tersebut menjadi angka murni (`Number("25000") = 25000`). Jika kolom dibiarkan kosong, `Number("")` menghasilkan `0`.

---

## Langkah demi Langkah Mengembangkan Slice 2

### Langkah 1: Tambahkan Fungsi `createProduct` di Klien API

Buka berkas `src/api/products.ts` dan tambahkan fungsi pemanggil HTTP POST:

```ts
// src/api/products.ts
import type { CreateProductInput, Product } from '../types/product'
import { fetchJson } from './http'

// ...fungsi getProducts() tetap di atas...

export function createProduct(input: CreateProductInput): Promise<Product> {
  return fetchJson<Product>('/products', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    // created_at diisi sementara di sisi klien (di Bulan 4 backend yang akan mengisinya)
    body: JSON.stringify({ ...input, created_at: new Date().toISOString() }),
  })
}
```

---

### Langkah 2: Buat Komponen Formulir `ProductForm.tsx`

Buat berkas `src/components/ProductForm.tsx`. Perhatikan bagian `// TODO:` dan lengkapi logika konversi inputnya:

```tsx
// src/components/ProductForm.tsx
import { useState } from 'react'
import type { ChangeEvent, FormEvent } from 'react'
import type { CreateProductInput, ProductStatus } from '../types/product'

// Nilai input mentah dari elemen HTML form
interface FormValues {
  name: string
  description: string
  price: string
  stock: string
  status: ProductStatus
  merchant_name: string
}

const emptyValues: FormValues = {
  name: '',
  description: '',
  price: '',
  stock: '',
  status: 'active',
  merchant_name: '',
}

// Fungsi konversi nilai teks HTML menjadi objek CreateProductInput yang siap kirim
function toInput(values: FormValues): CreateProductInput {
  return {
    name: values.name.trim(),
    description: values.description.trim(),
    // TODO 1: Konversikan price dan stock dari string ke number
    price: Number(values.price),
    stock: Number(values.stock),
    status: values.status,
    category_id: 1, // Kategori sementara diisi 1 (Kuliner), akan dinamis di Bulan 3
    merchant_name: values.merchant_name.trim(),
  }
}

interface ProductFormProps {
  onSubmit: (input: CreateProductInput) => Promise<void>
}

function ProductForm({ onSubmit }: ProductFormProps) {
  const [values, setValues] = useState<FormValues>(emptyValues)
  const [isSubmitting, setIsSubmitting] = useState(false)
  const [errorMessage, setErrorMessage] = useState<string | null>(null)

  function handleChange(
    event: ChangeEvent<HTMLInputElement | HTMLTextAreaElement | HTMLSelectElement>,
  ) {
    const { name, value } = event.target
    setValues((current) => ({ ...current, [name]: value }))
  }

  async function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault()
    setIsSubmitting(true)
    setErrorMessage(null)

    try {
      // TODO 2: Panggil prop onSubmit dengan data yang sudah dikonversi via toInput(values)
      await onSubmit(toInput(values))
      // Kosongkan form kembali setelah berhasil
      setValues(emptyValues)
    } catch (error) {
      setErrorMessage(error instanceof Error ? error.message : 'Terjadi kendala saat menyimpan')
    } finally {
      setIsSubmitting(false)
    }
  }

  return (
    <form className="product-form" onSubmit={handleSubmit} style={{ marginBottom: '32px' }}>
      <h2>Tambah Produk UMKM Baru</h2>

      <div>
        <label>
          Nama Produk:
          <input name="name" value={values.name} onChange={handleChange} required />
        </label>
      </div>

      <div>
        <label>
          Deskripsi:
          <textarea name="description" value={values.description} onChange={handleChange} />
        </label>
      </div>

      <div style={{ display: 'flex', gap: '16px' }}>
        <label style={{ flex: 1 }}>
          Harga (Rp):
          <input
            name="price"
            type="number"
            min="0"
            value={values.price}
            onChange={handleChange}
            required
          />
        </label>

        <label style={{ flex: 1 }}>
          Stok:
          <input
            name="stock"
            type="number"
            min="0"
            value={values.stock}
            onChange={handleChange}
            required
          />
        </label>
      </div>

      <div style={{ display: 'flex', gap: '16px' }}>
        <label style={{ flex: 1 }}>
          Status Publikasi:
          <select name="status" value={values.status} onChange={handleChange}>
            <option value="active">Aktif (Tersedia)</option>
            <option value="draft">Draft (Disimpan Sementara)</option>
          </select>
        </label>

        <label style={{ flex: 1 }}>
          Nama UMKM:
          <input
            name="merchant_name"
            value={values.merchant_name}
            onChange={handleChange}
            required
          />
        </label>
      </div>

      {errorMessage !== null && <p role="alert" style={{ color: 'red' }}>{errorMessage}</p>}

      <button type="submit" disabled={isSubmitting} style={{ marginTop: '12px' }}>
        {isSubmitting ? 'Menyimpan ke Server...' : 'Simpan Produk'}
      </button>
    </form>
  )
}

export default ProductForm
```

---

### Langkah 3: Hubungkan Formulir ke `ProductsPage.tsx`

Buka `src/pages/ProductsPage.tsx`. Tambahkan handler untuk menerima data dari formulir dan langsung memasukkan produk baru ke daftar tanpa fetch ulang:

```tsx
// src/pages/ProductsPage.tsx
import { createProduct, getProducts } from '../api/products'
import ProductForm from '../components/ProductForm'
import type { CreateProductInput, Product } from '../types/product'

// ...di dalam fungsi komponen ProductsPage, sebelum blok if (isLoading):

async function handleCreateProduct(input: CreateProductInput) {
  // 1. Kirim ke server lewat HTTP POST
  const newProduct = await createProduct(input)
  
  // 2. Perbarui state lokal secara instan (Optimistic-like feel tanpa reload)
  setProducts((currentProducts) => [...currentProducts, newProduct])
}

// ...di bagian JSX pengembalian, letakkan form sebelum komponen <ProductList>:
return (
  <section>
    <ProductForm onSubmit={handleCreateProduct} />
    <hr style={{ margin: '24px 0', border: 'none', borderTop: '1px solid #e2e8f0' }} />
    <p>Menampilkan {products.length} produk dari server</p>
    <ProductList products={products} />
  </section>
)
```

---

## Analisis Bug & Prediksi (Aktivitas Blok 2)

Diskusikan bersama rekan pairing:

1. **Prediksi Jebakan Tipe Data (`as any`):**  
   Jika di fungsi `toInput` seorang murid lupa menulis fungsi `Number(...)` dan malah memaksa dengan:
   ```ts
   price: values.price as any
   ```
   Apa akibat buruk yang tetap lolos ke database `db.json` (misalnya ketika backend di Bulan 4 nanti melakukan kalkulasi atau validasi angka), serta apa yang tampil di layar jika suatu saat inputnya bukan angka valid? *(Ingat: hindari `as any` di TypeScript!)*
2. **Uji Perlindungan Tombol:**  
   Buka form di browser. Buka tab Network di Inspect Element. Klik tombol "Simpan Produk". Perhatikan apakah tombol langsung berubah teks menjadi *"Menyimpan ke Server..."* dan tidak bisa diklik ulang selama request berlangsung.

---

## Tugas Konsolidasi Mingguan (Jumat — Blok 3, Tanpa Materi Baru)

Kerjakan secara mandiri di hari Jumat dan simpan **1 file ringkasan mingguan** di repo proyekmu pada:  
`tugas/minggu-2-slice-1-2.md`

### Instruksi Pengerjaan

1. Buat berkas baru sesuai path di atas dan tuliskan identitas diri (Nama, Squad, Tanggal).
2. Buka browser dan tambahkan 1 produk baru melalui form di aplikasi katalogmu (contoh: *"Kripik Singkong Balado 200g"*, Harga `15000`, Stok `30`).
   - Periksa tab Network browser: catat Request Method (`POST`) dan status respons (`201 Created`).
   - Buka berkas `db.json` di VS Code dan salin objek JSON produk barumu yang sudah mendapat `id` otomatis ke dalam berkas tugas.
3. Jawab 2 pertanyaan pemahaman:
   - Mengapa kita menambahkan produk baru ke state `products` dengan spread `[...currentProducts, newProduct]` daripada fetch ulang seluruh daftar?
   - Mengapa `disabled={isSubmitting}` pada tombol submit penting untuk mencegah duplikasi data?
4. Jalankan `npm run lint` dan `npm run build` (0 error), commit berkas ini, lalu ubah **Draft PR** branch `feat/slice-1-2-fetch-dan-form` menjadi **Ready for review** agar direview rekan squad sebelum kamu tekan Merge!

### Contoh Format Hasil (`minggu-2-slice-1-2.md`)

````markdown
# Tugas Konsolidasi Minggu 2 — Slice 1 & 2: Fetch & Form Tambah Produk
Nama: Hendra Wijaya
Squad: Squad 2
Tanggal: 13 November 2026

## 1. Verifikasi Data Baru di `db.json`
Status HTTP saat simpan: `201 Created`

Data tersimpan di `db.json`:
```json
{
  "name": "Kripik Singkong Balado 200g",
  "description": "Pedas manis renyah khas Padang kemasan higienis.",
  "price": 15000,
  "stock": 30,
  "status": "active",
  "category_id": 1,
  "merchant_name": "Camilan Berkah",
  "created_at": "2026-11-13T07:15:22.123Z",
  "id": 7
}
```

## 2. Jawaban Pertanyaan Pemahaman
1. Menggunakan sintaks spread memperbarui state di memori browser secara langsung tanpa memicu request jaringan tambahan. Ini membuat aplikasi terasa sangat cepat dan responsif bagi pengguna, sekaligus menghemat penggunaan kuota dan bandwidth server.
2. Atribut `disabled={isSubmitting}` mencegah pengguna yang tidak sabaran mengeklik tombol submit berkali-kali secara cepat. Tanpa proteksi ini, aplikasi bisa mengirimkan 2 atau 3 request POST secara bersamaan yang menyebabkan produk yang sama tersimpan ganda (*duplicate entry*) di database.
````

---

## Misi Squad Mingguan (Persiapan Sprint Review 2 — Sabtu)

Walaupun kode berada di **repositori pribadi** masing-masing, squad berkolaborasi memastikan seluruh anggota siap untuk Sprint Review Sabtu (**12-15 menit per squad**):

1. **PR Cross-Review Antaranggota:** Pastikan semua anggota squad sudah mengubah Draft PR `feat/slice-1-2-fetch-dan-form` menjadi Ready for Review dan saling cek apakah `useEffect` punya dependency array `[]` + cleanup `ignore`, serta tombol submit punya `disabled={isSubmitting}`.
2. **Gladi Resik Demo (Repo Diundi Mentor):** Pastikan `db.json` terisi rapi dan seluruh langkah `npm run dev`, `lint`, serta `build` berjalan bersih di laptop ke-4 anggota.
3. **Pembagian Peran Demo Squad:**
   - **Driver Demo:** Mendemokan loading state → daftar produk dari `json-server` → tambah produk baru tanpa reload halaman.
   - **Network Inspector:** Membuka tab **Network** di DevTools untuk membuktikan request `GET /products` dan `POST /products` (`201 Created`).
   - **Error & Bug Storyteller:** Menunjukkan simulasi saat `json-server` dimatikan (error state ramah) dan 1 pelajaran dari bug minggu ini.

---

Lanjut ke: **[03a-http-methods-dan-api-patterns.md](03a-http-methods-dan-api-patterns.md)** *(Minggu 3)*
