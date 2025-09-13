# 📘 Panduan Project **Audio Mobil Specialist**

> 🚀 Ikuti panduan ini untuk menyetel project website **Audio Mobil Specialist** hanya dalam beberapa menit.

---

## 🗂️ 1. Persiapan Awal
Sebelum mulai, siapkan:
- ✅ Nomor WhatsApp aktif (`628xxxxxx`)  
- ✅ Logo perusahaan (PNG/JPG)  
- ✅ Foto-foto proyek (untuk galeri)  
- ✅ Daftar layanan & paket harga  
- ✅ Testimoni pelanggan  

---

## 🏢 2. Ubah Data Perusahaan
Konfigurasi utama ada di file `index.html`:

```js
window.AUDIO_MOBIL = {
  WHATSAPP_NUMBER: '6281234567890',
  COMPANY_NAME: 'Audio Mobil Specialist',
  EMAIL: 'hello@audiomobil.example.com',
  ADDRESS: 'Jl. Contoh Alamat No.123, Jakarta Selatan',
  LOGO_URL: 'assets/logo.png'
};
```

Ubah sesuai data perusahaan Anda.  

---

## 🛠️ 3. Edit Layanan
Cari bagian `<section id="services">`.  
Contoh format layanan:

```html
<div class="service">
  <h3>Pemasangan Audio Standard</h3>
  <p>Pemasangan speaker depan & belakang, head unit, dan kabel rapi.</p>
</div>
```

✏️ Tambah atau hapus `<div class="service">` sesuai kebutuhan.  

---

## 💰 4. Edit Paket Harga
Semua paket harga didefinisikan dalam daftar `PACKAGES` di `index.html`.  

```js
{
  id: 'paket-premium',
  title: 'Paket Premium',
  price: 'Rp 3.500.000',
  features: ['4 Speaker High Quality', 'Subwoofer 10"', 'Amplifier 4 Channel'],
  note: 'Garansi 1 Tahun',
}
```

- `title` → Nama paket  
- `price` → Harga  
- `features` → List fasilitas  
- `note` → Catatan (opsional)  

✨ Untuk menambah paket baru → copy-paste blok di atas.  

---

## 🗣️ 5. Ubah Testimoni
Cari `<section id="testimoni">`.  

```html
<blockquote>
  "Suaranya mantap banget! Serasa di konser setiap hari."
  <footer>⭐⭐⭐⭐⭐ - Andi (Toyota Avanza)</footer>
</blockquote>
```

Tambahkan blok `<blockquote>` sesuai jumlah testimoni pelanggan Anda.  

---

## 📸 6. Atur Galeri Foto
Lokasi: `<section id="gallery">`  

Format gambar:

```html
<figure data-img="foto-besar.jpg" data-caption="Toyota Avanza - Custom System">
  <img src="foto-kecil.jpg" alt="Avanza Custom" class="thumb">
</figure>
```

- `data-img` → Link foto resolusi besar  
- `src` → Thumbnail kecil  
- `data-caption` → Judul/keterangan foto  

---

## 📲 7. Booking via WhatsApp
Form booking otomatis mengirim pesan ke WhatsApp Anda.  
Pastikan `WHATSAPP_NUMBER` sudah benar di konfigurasi awal.  

---

## 🔍 8. Cek Website di Komputer
- Klik kanan `index.html` → Open with Browser  
- Atau drag file `index.html` ke Chrome/Firefox/Edge  

✨ Website tampil langsung tanpa server tambahan.  

---

## 🌐 9. Publish Online
Pilihan hosting:
- **Gratis**: GitHub Pages, Netlify, Vercel  
- **Berbayar**: cPanel (Niagahoster, Rumahweb, Hostinger, dll)  

📤 Upload file `index.html`, `assets/`, dan data lainnya.  

---

## 🗒️ 10. Ringkasan Cepat
- [ ] Ubah data perusahaan → `window.AUDIO_MOBIL`  
- [ ] Edit layanan → `<section id="services">`  
- [ ] Tambah/Edit paket harga → `PACKAGES`  
- [ ] Ubah testimoni → `<section id="testimoni">`  
- [ ] Tambah foto → `<section id="gallery">`  
- [ ] Cek di browser lokal  
- [ ] Upload ke hosting  

---

## ✨ Penutup
🎉 Website **Audio Mobil Specialist** siap digunakan!  
Klien bisa lihat layanan, harga, galeri, testimoni, dan booking langsung via WhatsApp.  
