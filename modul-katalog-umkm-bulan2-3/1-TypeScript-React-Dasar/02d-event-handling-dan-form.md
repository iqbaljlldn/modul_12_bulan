# 2.0d Event Handling & Form — Interaksi Pengguna di React

## Tujuan Sesi Ini

Memahami cara menangani interaksi pengguna (mengetik, mengklik, mengirim formulir) di React, menguasai pola **Controlled Component** (formulir terkontrol), dan menerapkan teknik satu fungsi pengelola (*handler*) untuk menangani banyak kolom input formulir sekaligus.

---

## Aktivitas Terbimbing di Kelas (Blok 1 — Mini-Lesson ±25 Menit + Coding Terbimbing)

Mentor akan memandu demonstrasi singkat:
- Perbedaan penanganan event HTML klasik (`onclick="fn()"`) dengan React SyntheticEvent (`onClick={fn}`).
- Mengapa `event.preventDefault()` wajib dipanggil pada event `onSubmit`.
- Cara kerja *Controlled Component*: nilai input diatur sepenuhnya oleh state React melalui atribut `value` dan event `onChange`.
- Menggunakan computed property name JavaScript `[name]: value` untuk menghemat kode handler formulir.

*(Bahan bacaan pendalaman opsional: Modul React Bootcamp Bab 2.1 tentang Event Handling dan Forms).*

---

## Ringkasan Konsep Kunci & Analogi

### 1. Apa itu Controlled Component?

> **Analogi Sehari-hari:**  
> - **Input HTML Biasa (Uncontrolled):** Seperti mobil dengan mode autopilot sendiri. Pengguna mengetik huruf, dan elemen DOM menyimpannya sendiri di memorinya tanpa memberi tahu siapa pun. Komponen React tidak tahu apa isi teksnya sampai form disubmit.  
> - **Formulir Terkontrol (Controlled):** Seperti **setir kemudi di tangan sopir handal**. Setiap kali jari pengguna menekan tuts keyboard (event `onChange`), React membaca huruf tersebut, menyimpannya di memori state, lalu React yang menuliskan kembali huruf tersebut ke dalam kotak teks (`value={state}`). React memegang kendali mutlak atas apa yang boleh dan tidak boleh tampil di layar!

### 2. Mengapa Butuh `event.preventDefault()`?

> **Analogi Rem Tangan:**  
> Sejak era awal web tahun 1990-an, perilaku bawaan formulir HTML saat tombol kirim (*submit*) ditekan adalah: mengumpulkan data, mengirimkan ke server, dan **memuat ulang (*reload*) seluruh halaman web dari nol**.  
> Di aplikasi SPA modern, kita tidak ingin halaman berkedip putih atau mereload ulang! Memanggil `event.preventDefault()` ibarat **menarik tuas rem tangan**: kita menghentikan kebiasaan kuno browser dan mengambil alih pengiriman data lewat JavaScript asinkron.

### 3. Trik Sakti: Satu Handler untuk Seluruh Input

Jika sebuah formulir memiliki 6 kolom input, kita tidak perlu membuat 6 fungsi `handleChangeName`, `handleChangePrice`, dll.  
Kita cukup memanfaatkan atribut `name` pada elemen input dan fitur *computed property name* JavaScript `[name]: value`:

```tsx
function handleChange(event: ChangeEvent<HTMLInputElement | HTMLTextAreaElement>) {
  const { name, value } = event.target
  // Memperbarui properti objek state yang namanya cocok dengan atribut name input
  setValues((current) => ({ ...current, [name]: value }))
}
```

---

## Latihan Interaktif: Form Input Produk Sederhana

Perhatikan komponen di bawah. Lengkapi bagian `// TODO:` agar formulir dapat mencatat input pengguna dan menampilkannya secara langsung:

```tsx
// src/components/SimpleFormPreview.tsx
import { useState } from 'react'
import type { ChangeEvent, FormEvent } from 'react'

interface SimpleFormValues {
  productName: string
  merchantName: string
}

function SimpleFormPreview() {
  const [formValues, setFormValues] = useState<SimpleFormValues>({
    productName: '',
    merchantName: '',
  })

  function handleChange(event: ChangeEvent<HTMLInputElement>) {
    const { name, value } = event.target
    // TODO 1: Perbarui state formValues secara aman menggunakan spread operator
    setFormValues((prev) => ({ ...prev, [name]: value }))
  }

  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    // TODO 2: Hentikan perilaku bawaan reload halaman browser
    event.preventDefault()
    alert(`Data terkirim: ${formValues.productName} dari ${formValues.merchantName}`)
  }

  return (
    <div className="preview-container">
      <form onSubmit={handleSubmit}>
        <div>
          <label htmlFor="productName">Nama Barang:</label>
          <input
            id="productName"
            name="productName"
            value={formValues.productName}
            onChange={handleChange}
            placeholder="Contoh: Madu Hutan"
            required
          />
        </div>

        <div>
          <label htmlFor="merchantName">Nama UMKM:</label>
          <input
            id="merchantName"
            name="merchantName"
            value={formValues.merchantName}
            onChange={handleChange}
            placeholder="Contoh: Berkah Tani"
            required
          />
        </div>

        <button type="submit">Kirim Data</button>
      </form>

      {/* Pratinjau langsung isi formulir */}
      <div className="live-preview" style={{ marginTop: '16px', background: '#f7fafc', padding: '12px' }}>
        <h4>Pratinjau Nyata:</h4>
        <p>Produk: {formValues.productName || '(belum diisi)'}</p>
        <p>Penjual: {formValues.merchantName || '(belum diisi)'}</p>
      </div>
    </div>
  )
}

export default SimpleFormPreview
```

---

## Analisis Bug & Prediksi (Aktivitas Blok 2)

Diskusikan bersama rekan pairing:

1. **Temukan Bug:**  
   Seorang rekan mengetik kode input berikut:
   ```tsx
   <input value={name} />
   ```
   Saat ia mencoba mengetikkan huruf apa pun di keyboard laptopnya di dalam kotak input tersebut, hurufnya **sama sekali tidak mau bertambah atau berubah**. Jelaskan mengapa hal itu terjadi!
2. **Prediksi Dampak Lupa Rem Tangan:**  
   Jika baris `event.preventDefault()` di fungsi `handleSubmit` dihapus, apa yang terjadi pada URL browser dan apa yang terjadi pada state aplikasi saat tombol submit diklik?

---

## Daily Ship & Exit Check (Blok 3, 20-30 Menit)

Lanjutkan di branch mingguan **`feat/slice-1-2-fetch-dan-form`**:

1. **Working Commit:** Praktikkan controlled form (`value` + `onChange` dengan `[name]: value` + `event.preventDefault()`) di proyekmu, pastikan `npm run lint` & `npm run build` hijau, lalu commit & push ke Draft PR.
2. **Exit Check (3 Baris di Komentar Draft PR GitHub):**
   - **Yang jalan hari ini:** *(misal: form controlled multi-input dengan satu `handleChange`)*
   - **Yang masih bingung / error:** *(tulis jujur jika ada, atau "Tidak ada")*
   - **Cek pemahaman (jawab singkat):**
     1. Sebutkan 2 atribut kunci yang membuat elemen `<input>` menjadi *Controlled Component*!
     2. Bagaimana sintaks `[name]: value` mempermudah penanganan form banyak kolom?

---

Lanjut ke: **[02e-form-tambah-produk.md](02e-form-tambah-produk.md)** *(Slice 2)*
