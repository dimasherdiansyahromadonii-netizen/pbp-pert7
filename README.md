# LKP 4B — Integrasi API Express dengan MongoDB Atlas

Mata Kuliah: Pemrograman Berbasis Platform
Program Studi S1 Teknik Informatika — Universitas Muhammadiyah Cirebon

REST API CRUD untuk resource `items` yang datanya disimpan **permanen** di
MongoDB Atlas menggunakan Mongoose. Lanjutan dari LKP 4A (data in-memory).

## Cara Menjalankan

1. Buat cluster gratis (M0) di MongoDB Atlas, buat database user, lalu
   whitelist IP (`0.0.0.0/0` untuk development) dan salin connection string.
2. Salin `.env.example` menjadi `.env`, lalu isi `MONGODB_URI` dengan connection
   string milik Anda (`.env` tidak ikut di-commit).
3. Jalankan:

```bash
npm install
npm run dev
```

Jika berhasil, terminal menampilkan:

```
✅ MongoDB terhubung
🚀 Server: http://localhost:3000
```

## Struktur Project

```
lpk-4b/
├── .env            (tidak di-commit)
├── .env.example
├── .gitignore
├── package.json
├── server.js       (koneksi MongoDB + app Express)
├── models/
│   └── Item.js     (schema & model Mongoose)
└── routes/
    └── items.js    (endpoint CRUD)
```

## Model Item

| Field     | Tipe   | Aturan                                  |
|-----------|--------|------------------------------------------|
| nama      | String | wajib ("Nama wajib diisi")               |
| harga     | Number | wajib, minimal 0 ("Harga tidak boleh negatif") |
| kategori  | String | default `"umum"`                         |
| _id       | ObjectId | dibuat otomatis oleh MongoDB           |
| createdAt / updatedAt | Date | otomatis (`timestamps: true`) |

## Dokumentasi Endpoint

| Method | Endpoint         | Fungsi        | Status sukses | Status gagal |
|--------|------------------|---------------|---------------|--------------|
| GET    | /api/items       | Ambil semua (terbaru dulu) | 200 | 500 |
| GET    | /api/items/:id   | Ambil satu    | 200 | 404 (tidak ada), 400 (ID tidak valid) |
| POST   | /api/items       | Tambah data   | 201 | 400 (validasi gagal) |
| PUT    | /api/items/:id   | Ubah data     | 200 | 404, 400 |
| DELETE | /api/items/:id   | Hapus data    | 200 | 404, 400 |

### Contoh POST /api/items
Header `Content-Type: application/json`, body:
```json
{ "nama": "Keyboard", "harga": 300000, "kategori": "aksesoris" }
```
Response `201 Created`:
```json
{
  "sukses": true,
  "data": {
    "_id": "…",
    "nama": "Keyboard",
    "harga": 300000,
    "kategori": "aksesoris",
    "createdAt": "…",
    "updatedAt": "…",
    "__v": 0
  }
}
```

### Contoh error validasi (harga negatif) → 400
```json
{ "sukses": false, "pesan": "Item validation failed: harga: Harga tidak boleh negatif" }
```

## Screenshot

Letakkan di folder `screenshots/`: koneksi server, 5 request Postman, dan
collection `items` di MongoDB Atlas. **Sembunyikan password** pada screenshot apa pun
yang memuat connection string.
