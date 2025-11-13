# 🍔 FoodMarket — React + Laravel 8 (Jetstream & Sanctum)

FoodMarket adalah aplikasi **pemesanan makanan online** yang dibangun menggunakan **React.js** sebagai frontend dan **Laravel 8** (dengan Jetstream & Sanctum) sebagai backend.  
Aplikasi ini dirancang untuk memberikan pengalaman pemesanan makanan yang cepat, aman, dan responsif baik di desktop maupun perangkat mobile. 🚀

---

## 🧩 Teknologi yang Digunakan

### **Frontend**
- ⚛️ [React.js](https://react.dev) — Library modern untuk antarmuka pengguna  
- 🧭 [React Router](https://reactrouter.com/) — Navigasi antar halaman SPA  
- 🎨 [Tailwind CSS / Bootstrap] — Desain responsif dan elegan  
- 🔗 [Axios](https://axios-http.com/) — Komunikasi REST API  
- 🛍️ Context API / Redux (opsional) — Manajemen state global  

### **Backend**
- 🧱 [Laravel 8](https://laravel.com/docs/8.x) — Framework PHP yang kuat dan ekspresif  
- 🔐 [Laravel Jetstream](https://jetstream.laravel.com/) — Autentikasi dan manajemen pengguna  
- 🪪 [Laravel Sanctum](https://laravel.com/docs/8.x/sanctum) — Token-based API authentication  
- 🗄️ [MySQL / PostgreSQL] — Database manajemen data  
- ☁️ [Laravel Storage] — Upload gambar makanan  

---

## 📂 Struktur Proyek

```
foodmarket/
├── backend/          # Laravel API
│   ├── app/
│   ├── routes/
│   │   └── api.php
│   ├── database/
│   └── ...
└── frontend/         # React App
    ├── src/
    │   ├── components/
    │   ├── pages/
    │   ├── services/
    │   └── App.js
    └── ...
```

---

## ⚙️ Instalasi Backend (Laravel 8)

1. **Masuk ke folder backend**
   ```bash
   cd backend
   ```

2. **Instal dependensi**
   ```bash
   composer install
   ```

3. **Salin file environment**
   ```bash
   cp .env.example .env
   ```

4. **Atur koneksi database**
   Edit file `.env`:
   ```env
   DB_DATABASE=foodmarket_db
   DB_USERNAME=root
   DB_PASSWORD=
   ```

5. **Generate key dan migrasi database**
   ```bash
   php artisan key:generate
   php artisan migrate --seed
   ```

6. **Instal Jetstream & Sanctum (jika belum)**
   ```bash
   composer require laravel/jetstream
   php artisan jetstream:install livewire
   composer require laravel/sanctum
   php artisan migrate
   ```

7. **Jalankan server Laravel**
   ```bash
   php artisan serve
   ```
   Akses API di:
   ```
   http://127.0.0.1:8000
   ```

---

## ⚛️ Instalasi Frontend (React)

1. **Masuk ke folder frontend**
   ```bash
   cd frontend
   ```

2. **Instal dependensi**
   ```bash
   npm install
   ```

3. **Buat file `.env`**
   ```env
   REACT_APP_API_URL=http://127.0.0.1:8000/api
   ```

4. **Jalankan React App**
   ```bash
   npm start
   ```
   Akses aplikasi di:
   ```
   http://localhost:3000
   ```

---

## 🔐 Konfigurasi Sanctum (CORS & Stateful Domain)

Pastikan konfigurasi berikut di file `.env` Laravel agar autentikasi berjalan lancar:

```env
SANCTUM_STATEFUL_DOMAINS=localhost:3000
SESSION_DOMAIN=localhost
```

Dan di file `app/Http/Kernel.php` pastikan middleware Sanctum aktif:

```php
'api' => [
    \Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
    'throttle:api',
    \Illuminate\Routing\Middleware\SubstituteBindings::class,
],
```

---

## 🧠 Fitur Utama

✅ Registrasi & Login (Jetstream + Sanctum)  
✅ Manajemen Produk Makanan  
✅ Upload Gambar Makanan  
✅ Sistem Keranjang (Cart)  
✅ Pemesanan dan Riwayat Pesanan  
✅ REST API terproteksi dengan token  
✅ Desain responsif (mobile-friendly)

---

## 🔧 Contoh Endpoint API

| Method | Endpoint | Deskripsi |
|--------|-----------|-----------|
| GET | `/api/foods` | Menampilkan daftar makanan |
| POST | `/api/foods` | Menambah makanan baru |
| GET | `/api/foods/{id}` | Detail makanan |
| PUT | `/api/foods/{id}` | Update data makanan |
| DELETE | `/api/foods/{id}` | Hapus makanan |
| POST | `/api/orders` | Membuat pesanan |
| GET | `/api/orders` | Menampilkan daftar pesanan |

**Contoh Login Request:**
```http
POST /api/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password"
}
```

**Response:**
```json
{
  "token": "1|Kf3zP0h8lqABCDE123456789",
  "user": {
    "id": 1,
    "name": "Hanis Siddiq",
    "email": "user@example.com"
  }
}
```

---

## 📱 Preview Antarmuka (Opsional)

Tambahkan screenshot di folder:
```
frontend/public/screenshots/
```

Contoh:
- 🏠 Home Page  
- 🍱 Detail Produk  
- 🛒 Keranjang  
- 📦 Riwayat Pesanan  

---

## 🧰 Troubleshooting

- Jika login tidak berhasil:
  ```bash
  php artisan optimize:clear
  ```
- Jika API tidak merespons:
  - Cek konfigurasi `CORS` dan `SANCTUM_STATEFUL_DOMAINS`
  - Pastikan Laravel berjalan di `127.0.0.1:8000` dan React di `localhost:3000`

---

## 👨‍💻 Kontributor

| Nama | Peran | Kontak |
|------|--------|--------|
| Hanis Siddiq | Fullstack Developer | 💌 hanis@example.com |

---

## 📜 Lisensi

Proyek ini dirilis di bawah lisensi **MIT**.  
Silakan gunakan, ubah, dan kembangkan sesuai kebutuhan. ❤️

---

> _Dibangun dengan cinta menggunakan React & Laravel 8 ✨_
