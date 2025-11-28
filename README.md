# WeatherApp – AJAX & Web Service  
Tugas Akhir Praktikum Pemrograman Web – Judul 6  

## 📌 Deskripsi Proyek  
WeatherApp adalah aplikasi web yang menampilkan data cuaca secara real-time menggunakan **AJAX** dan **Web Service API**. Aplikasi ini memanfaatkan Tomorrow.io Weather API untuk mendapatkan data cuaca dan Open-Meteo Geocoding API untuk mendapatkan koordinat lokasi.

Fitur utama:
- Menampilkan cuaca saat ini
- Informasi suhu, kelembapan, angin, visibilitas, tekanan udara, dan cloud cover
- Pencarian kota
- Riwayat kota favorit
- Mode terang & gelap (Light/Dark Mode)
- Konversi satuan suhu °C / °F
- Update otomatis setiap 5 menit
- Tampilan UI modern dengan TailwindCSS

---

## 📂 Struktur Folder

```
WEATHER-APP/
├── tampilan/
│   ├── Screenshot 2025-11-28 170305.png
│   └── Screenshot 2025-11-28 170329.png
└── weatherapp.html
```

- **weatherapp.html** → file utama aplikasi
- **tampilan/** → screenshot tampilan aplikasi

---

## 🚀 Cara Menjalankan Aplikasi

1. Cukup buka file berikut di browser:
```
weatherapp.html
```

2. Tidak membutuhkan server tambahan (pure HTML + JS).

---

## 🔑 API Key  
Aplikasi ini menggunakan Tomorrow.io API.

API key dapat diubah pada bagian:

```javascript
const API_KEY = "zY0uwgqn5Wz0seI96FfLQvdMDSOvj3hH";
```

Untuk mengganti API Key:
1. Daftar gratis di https://www.tomorrow.io
2. Salin API Key
3. Tempelkan ke variabel tersebut

---

## 🧪 Teknologi yang Digunakan

| Teknologi | Fungsi |
|----------|--------|
| **HTML5** | Struktur utama halaman |
| **TailwindCSS CDN** | UI / styling modern |
| **JavaScript ES6** | Logika utama aplikasi |
| **AJAX (Fetch API)** | Mengambil data tanpa reload |
| **Tomorrow.io API** | Data cuaca |

---

## 🌤 Alur Kerja Aplikasi

1. User memasukkan nama kota  
2. AJAX mengirim request ke Open-Meteo Geocoding API  
3. API mengembalikan latitude & longitude  
4. AJAX mengirim request cuaca ke Tomorrow.io API  
5. Data JSON diolah dan ditampilkan ke UI tanpa reload

---

## 📷 Screenshot Tampilan

Letakkan screenshot Anda pada folder:

```
/tampilan/Screenshot 2025-11-28 170305.png
/tampilan/Screenshot 2025-11-28 170329.png
```

Tambahkan pada laporan sebagai:

- **Gambar 1. Tampilan Aplikasi**
- **Gambar 2. Hasil Pencarian Cuaca**

---

## 📚 Konteks Praktikum  
Dokumentasi ini merupakan bagian dari:

**Tugas Akhir Praktikum Pemrograman Web – Judul 6 (AJAX dan Web Service)**  

Materi mencakup:
- Penggunaan AJAX (Fetch API)  
- Konsumsi REST API  
- Manipulasi JSON  
- DOM Manipulation  
- Styling TailwindCSS  

---

## 👤 Pembuat  
Nama: *[Naomi Theresia. S]*  
