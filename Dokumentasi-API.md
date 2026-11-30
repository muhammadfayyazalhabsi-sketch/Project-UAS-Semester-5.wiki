# Dokumentasi API Sistem Laundry

Dokumentasi ini mencakup endpoint autentikasi, manajemen layanan paket laundry, data pelanggan, dan transaksi pesanan pada project Laravel Sanctum.

## URL Dasar

- Base URL: `http://127.0.0.1:8000/api`
- Format request dan response: JSON
- Header umum:

```http
Accept: application/json
Content-Type: application/json
```

## Otentikasi

Gunakan header `Authorization: Bearer <access_token>` pada seluruh endpoint yang membutuhkan autentikasi. Token didapatkan dari endpoint register atau login dan dicabut oleh endpoint logout.

## 1. Registrasi

### `POST /api/register`

Mendaftarkan akun kasir/admin baru dan mengembalikan personal access token.

#### Akses

- **Autentikasi:** Tidak diperlukan
- **Header:** `Accept: application/json`, `Content-Type: application/json`
- **Body:**

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `name` | string | Ya | Maksimal 255 karakter |
| `email` | string | Ya | Format email valid dan belum terdaftar |
| `password` | string | Ya | Minimal 8 karakter |

#### Contoh permintaan

```http
POST [http://127.0.0.1:8000/api/register](http://127.0.0.1:8000/api/register)
Content-Type: application/json
Accept: application/json

{
  "name": "Kasir Utama",
  "email": "kasir@laundry.com",
  "password": "password123"
}
```

#### Respons sukses

Status: `201 Created`

```json
{
  "data": {
    "id": 1,
    "name": "Kasir Utama",
    "email": "kasir@laundry.com",
    "created_at": "2026-11-30T12:00:00.000000Z",
    "updated_at": "2026-11-30T12:00:00.000000Z"
  },
  "access_token": "1|laundrySanctumTokenExample",
  "token_type": "Bearer"
}
```

#### Respons gagal

- `422 Unprocessable Content` apabila input tidak valid atau email sudah digunakan.

```json
{
  "message": "The email has already been taken.",
  "errors": {
    "email": [
      "The email has already been taken."
    ]
  }
}
```

## 2. Login

### `POST /api/login`

Memvalidasi kredensial kasir/admin dan mengeluarkan personal access token baru.

#### Akses

- **Autentikasi:** Tidak diperlukan
- **Header:** `Accept: application/json`, `Content-Type: application/json`
- **Body:**

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `email` | string | Ya | Format email valid |
| `password` | string | Ya | Password akun |

#### Contoh permintaan

```http
POST [http://127.0.0.1:8000/api/login](http://127.0.0.1:8000/api/login)
Content-Type: application/json
Accept: application/json

{
  "email": "kasir@laundry.com",
  "password": "password123"
}
```

#### Respons sukses

Status: `200 OK`

```json
{
  "message": "Login berhasil.",
  "access_token": "2|laundrySanctumTokenExample",
  "token_type": "Bearer"
}
```

#### Respons gagal

- `401 Unauthorized` apabila email atau password salah.

```json
{
  "message": "Kredensial salah."
}
```

## 3. Pengguna Saat Ini

### `GET /api/user`

Mengembalikan profil pengguna (kasir/admin) yang sedang login.

#### Akses

- **Autentikasi:** Wajib
- **Header:**

```http
Accept: application/json
Authorization: Bearer <access_token>
```

#### Contoh permintaan

```http
GET [http://127.0.0.1:8000/api/user](http://127.0.0.1:8000/api/user)
Accept: application/json
Authorization: Bearer <access_token>
```

#### Respons sukses

Status: `200 OK`

```json
{
  "id": 1,
  "name": "Kasir Utama",
  "email": "kasir@laundry.com",
  "email_verified_at": null,
  "created_at": "2026-11-30T12:00:00.000000Z",
  "updated_at": "2026-11-30T12:00:00.000000Z"
}
```

#### Respons gagal

- `401 Unauthorized` apabila token tidak ada atau tidak valid.

```json
{
  "message": "Unauthenticated."
}
```

## 4. Keluar

### `POST /api/logout`

Mencabut seluruh personal access token milik akun yang sedang login.

#### Akses

- **Autentikasi:** Wajib
- **Header:**

```http
Accept: application/json
Authorization: Bearer <access_token>
```

#### Contoh permintaan

```http
POST [http://127.0.0.1:8000/api/logout](http://127.0.0.1:8000/api/logout)
Accept: application/json
Authorization: Bearer <access_token>
```

#### Respons sukses

Status: `200 OK`

```json
{
  "message": "Semua token akun dicabut."
}
```

#### Respons gagal

- `401 Unauthorized` apabila token tidak ada atau sudah dicabut.

```json
{
  "message": "Unauthenticated."
}
```

## 5. Layanan Laundry

### 5.1 Daftar Layanan

#### `GET /api/services`

Mengambil semua daftar paket/jenis layanan laundry yang tersedia.

##### Akses

- **Autentikasi:** Wajib
- **Header:**

```http
Accept: application/json
Authorization: Bearer <access_token>
```

##### Contoh permintaan

```http
GET [http://127.0.0.1:8000/api/services](http://127.0.0.1:8000/api/services)
Accept: application/json
Authorization: Bearer <access_token>
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": [
    {
      "id": 1,
      "name": "Cuci Komplit (Cuci + Setrika)",
      "unit": "kg",
      "price": 7000,
      "estimated_days": 2,
      "created_at": "2026-11-30T12:05:00.000000Z",
      "updated_at": "2026-11-30T12:05:00.000000Z"
    },
    {
      "id": 2,
      "name": "Cuci Bed Cover Besar",
      "unit": "pcs",
      "price": 25000,
      "estimated_days": 3,
      "created_at": "2026-11-30T12:06:00.000000Z",
      "updated_at": "2026-11-30T12:06:00.000000Z"
    }
  ],
  "message": "Daftar Layanan Laundry",
  "status": true
}
```

##### Respons gagal

- `401 Unauthorized` apabila token tidak valid.

```json
{
  "message": "Unauthenticated."
}
```

### 5.2 Detail Layanan

#### `GET /api/services/{service}`

Mengambil detail satu layanan laundry berdasarkan ID.

##### Akses

- **Autentikasi:** Wajib
- **Path parameter:** `service` (integer, ID layanan)

##### Contoh permintaan

```http
GET [http://127.0.0.1:8000/api/services/1](http://127.0.0.1:8000/api/services/1)
Accept: application/json
Authorization: Bearer <access_token>
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": {
    "id": 1,
    "name": "Cuci Komplit (Cuci + Setrika)",
    "unit": "kg",
    "price": 7000,
    "estimated_days": 2,
    "created_at": "2026-11-30T12:05:00.000000Z",
    "updated_at": "2026-11-30T12:05:00.000000Z"
  },
  "message": "Detail Layanan Laundry",
  "status": true
}
```

##### Respons gagal

- `404 Not Found` apabila ID layanan tidak ditemukan.

```json
{
  "message": "No query results for model [App\\Models\\Service] 999"
}
```

### 5.3 Tambah Layanan

#### `POST /api/services`

Menambahkan jenis layanan laundry baru.

##### Akses

- **Autentikasi:** Wajib
- **Body:**

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `name` | string | Ya | Nama layanan, maksimal 100 karakter |
| `unit` | string | Ya | Satuan hitung (`kg` atau `pcs`) |
| `price` | integer | Ya | Harga per satuan (minimal `0`) |
| `estimated_days` | integer | Ya | Estimasi pengerjaan dalam hari (minimal `1`) |

##### Contoh permintaan

```http
POST [http://127.0.0.1:8000/api/services](http://127.0.0.1:8000/api/services)
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "name": "Cuci Express 6 Jam",
  "unit": "kg",
  "price": 15000,
  "estimated_days": 1
}
```

##### Respons sukses

Status: `201 Created`

```json
{
  "data": {
    "id": 3,
    "name": "Cuci Express 6 Jam",
    "unit": "kg",
    "price": 15000,
    "estimated_days": 1,
    "created_at": "2026-11-30T12:10:00.000000Z",
    "updated_at": "2026-11-30T12:10:00.000000Z"
  },
  "message": "Berhasil Menambahkan Layanan",
  "status": true
}
```

##### Respons gagal

- `422 Unprocessable Content` apabila field wajib kosong atau format salah.

```json
{
  "message": "The price field must be an integer.",
  "errors": {
    "price": [
      "The price field must be an integer."
    ]
  }
}
```

### 5.4 Ubah Layanan

#### `PUT / PATCH /api/services/{service}`

Memperbarui data layanan laundry berdasarkan ID.

##### Akses

- **Autentikasi:** Wajib
- **Path parameter:** `service` (integer, ID layanan)
- **Body:**

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `name` | string | Ya | Maksimal 100 karakter |
| `unit` | string | Ya | `kg` atau `pcs` |
| `price` | integer | Ya | Minimal `0` |
| `estimated_days` | integer | Ya | Minimal `1` |

##### Contoh permintaan

```http
PATCH [http://127.0.0.1:8000/api/services/3](http://127.0.0.1:8000/api/services/3)
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "name": "Cuci Express Kilat",
  "unit": "kg",
  "price": 18000,
  "estimated_days": 1
}
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": {
    "id": 3,
    "name": "Cuci Express Kilat",
    "unit": "kg",
    "price": 18000,
    "estimated_days": 1,
    "created_at": "2026-11-30T12:10:00.000000Z",
    "updated_at": "2026-11-30T12:15:00.000000Z"
  },
  "message": "Berhasil Mengubah Layanan",
  "status": true
}
```

##### Respons gagal

- `404 Not Found` apabila ID layanan tidak ditemukan.
- `422 Unprocessable Content` apabila validasi input gagal.

### 5.5 Hapus Layanan

#### `DELETE /api/services/{service}`

Menghapus layanan laundry berdasarkan ID.

##### Akses

- **Autentikasi:** Wajib
- **Path parameter:** `service` (integer, ID layanan)

##### Contoh permintaan

```http
DELETE [http://127.0.0.1:8000/api/services/3](http://127.0.0.1:8000/api/services/3)
Accept: application/json
Authorization: Bearer <access_token>
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": [],
  "message": "Berhasil Menghapus Layanan",
  "status": true
}
```

##### Respons gagal

- `404 Not Found` apabila ID layanan tidak ditemukan.

## 6. Pelanggan

### 6.1 Daftar Pelanggan

#### `GET /api/customers`

Mengambil seluruh data pelanggan laundry.

##### Akses

- **Autentikasi:** Wajib

##### Contoh permintaan

```http
GET [http://127.0.0.1:8000/api/customers](http://127.0.0.1:8000/api/customers)
Accept: application/json
Authorization: Bearer <access_token>
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": [
    {
      "id": 1,
      "name": "Budi Santoso",
      "phone": "081234567890",
      "address": "Jl. Merdeka No. 12, Palembang",
      "created_at": "2026-11-30T12:20:00.000000Z",
      "updated_at": "2026-11-30T12:20:00.000000Z"
    }
  ],
  "message": "Daftar Pelanggan",
  "status": true
}
```

##### Respons gagal

- `401 Unauthorized` apabila token tidak valid.

### 6.2 Detail Pelanggan

#### `GET /api/customers/{customer}`

Mengambil detail data satu pelanggan berdasarkan ID.

##### Akses

- **Autentikasi:** Wajib
- **Path parameter:** `customer` (integer, ID pelanggan)

##### Contoh permintaan

```http
GET [http://127.0.0.1:8000/api/customers/1](http://127.0.0.1:8000/api/customers/1)
Accept: application/json
Authorization: Bearer <access_token>
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": {
    "id": 1,
    "name": "Budi Santoso",
    "phone": "081234567890",
    "address": "Jl. Merdeka No. 12, Palembang",
    "created_at": "2026-11-30T12:20:00.000000Z",
    "updated_at": "2026-11-30T12:20:00.000000Z"
  },
  "message": "Detail Pelanggan",
  "status": true
}
```

##### Respons gagal

- `404 Not Found` apabila pelanggan tidak ditemukan.

### 6.3 Tambah Pelanggan

#### `POST /api/customers`

Mendaftarkan data pelanggan baru.

##### Akses

- **Autentikasi:** Wajib
- **Body:**

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `name` | string | Ya | Maksimal 150 karakter |
| `phone` | string | Ya | Nomor WhatsApp/HP valid, maksimal 20 karakter |
| `address` | string | Tidak | Alamat lengkap pelanggan |

##### Contoh permintaan

```http
POST [http://127.0.0.1:8000/api/customers](http://127.0.0.1:8000/api/customers)
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "name": "Siti Aminah",
  "phone": "089876543210",
  "address": "Jl. Sudirman No. 45, Palembang"
}
```

##### Respons sukses

Status: `201 Created`

```json
{
  "data": {
    "id": 2,
    "name": "Siti Aminah",
    "phone": "089876543210",
    "address": "Jl. Sudirman No. 45, Palembang",
    "created_at": "2026-11-30T12:25:00.000000Z",
    "updated_at": "2026-11-30T12:25:00.000000Z"
  },
  "message": "Berhasil Menambahkan Pelanggan",
  "status": true
}
```

##### Respons gagal

- `422 Unprocessable Content` apabila `name` atau `phone` kosong.

### 6.4 Ubah Pelanggan

#### `PUT / PATCH /api/customers/{customer}`

Memperbarui data pelanggan berdasarkan ID.

##### Akses

- **Autentikasi:** Wajib
- **Path parameter:** `customer` (integer, ID pelanggan)
- **Body:**

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `name` | string | Ya | Maksimal 150 karakter |
| `phone` | string | Ya | Maksimal 20 karakter |
| `address` | string | Tidak | Alamat lengkap pelanggan |

##### Contoh permintaan

```http
PATCH [http://127.0.0.1:8000/api/customers/2](http://127.0.0.1:8000/api/customers/2)
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "name": "Siti Aminah",
  "phone": "089876543211",
  "address": "Jl. Veteran No. 10, Palembang"
}
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": {
    "id": 2,
    "name": "Siti Aminah",
    "phone": "089876543211",
    "address": "Jl. Veteran No. 10, Palembang",
    "created_at": "2026-11-30T12:25:00.000000Z",
    "updated_at": "2026-11-30T12:28:00.000000Z"
  },
  "message": "Berhasil Mengubah Pelanggan",
  "status": true
}
```

##### Respons gagal

- `404 Not Found` apabila pelanggan tidak ditemukan.

### 6.5 Hapus Pelanggan

#### `DELETE /api/customers/{customer}`

Menghapus data pelanggan berdasarkan ID.

##### Akses

- **Autentikasi:** Wajib
- **Path parameter:** `customer` (integer, ID pelanggan)

##### Contoh permintaan

```http
DELETE [http://127.0.0.1:8000/api/customers/2](http://127.0.0.1:8000/api/customers/2)
Accept: application/json
Authorization: Bearer <access_token>
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": [],
  "message": "Berhasil Menghapus Pelanggan",
  "status": true
}
```

##### Respons gagal

- `404 Not Found` apabila pelanggan tidak ditemukan.

## 7. Transaksi Laundry

### 7.1 Daftar Transaksi

#### `GET /api/orders`

Mengambil seluruh riwayat transaksi laundry diurutkan dari yang terbaru.

##### Akses

- **Autentikasi:** Wajib

##### Contoh permintaan

```http
GET [http://127.0.0.1:8000/api/orders](http://127.0.0.1:8000/api/orders)
Accept: application/json
Authorization: Bearer <access_token>
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": [
    {
      "id": 101,
      "invoice_code": "INV-20261130-001",
      "customer_id": 1,
      "service_id": 1,
      "weight_or_qty": 3.5,
      "total_price": 24500,
      "status": "proses",
      "payment_status": "lunas",
      "notes": "Pisahkan pakaian putih",
      "created_at": "2026-11-30T12:30:00.000000Z",
      "updated_at": "2026-11-30T12:30:00.000000Z"
    }
  ],
  "message": "Daftar Transaksi Laundry",
  "status": true
}
```

##### Respons gagal

- `401 Unauthorized` apabila token tidak valid.

### 7.2 Detail Transaksi

#### `GET /api/orders/{order}`

Mengambil detail satu transaksi beserta relasi pelanggan dan layanan.

##### Akses

- **Autentikasi:** Wajib
- **Path parameter:** `order` (integer, ID transaksi)

##### Contoh permintaan

```http
GET [http://127.0.0.1:8000/api/orders/101](http://127.0.0.1:8000/api/orders/101)
Accept: application/json
Authorization: Bearer <access_token>
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": {
    "id": 101,
    "invoice_code": "INV-20261130-001",
    "customer": {
      "id": 1,
      "name": "Budi Santoso",
      "phone": "081234567890"
    },
    "service": {
      "id": 1,
      "name": "Cuci Komplit (Cuci + Setrika)",
      "unit": "kg",
      "price": 7000
    },
    "weight_or_qty": 3.5,
    "total_price": 24500,
    "status": "proses",
    "payment_status": "lunas",
    "notes": "Pisahkan pakaian putih",
    "created_at": "2026-11-30T12:30:00.000000Z",
    "updated_at": "2026-11-30T12:30:00.000000Z"
  },
  "message": "Detail Transaksi Laundry",
  "status": true
}
```

##### Respons gagal

- `404 Not Found` apabila ID transaksi tidak ditemukan.

### 7.3 Buat Transaksi Baru

#### `POST /api/orders`

Membuat pesanan laundry baru. Kode invoice (`invoice_code`) dan `total_price` dihitung otomatis oleh server (`weight_or_qty * service.price`).

##### Akses

- **Autentikasi:** Wajib
- **Body:**

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `customer_id` | integer | Ya | Harus terdaftar di tabel `customers` |
| `service_id` | integer | Ya | Harus terdaftar di tabel `services` |
| `weight_or_qty` | number | Ya | Berat (kg) atau jumlah (pcs), minimal `0.1` |
| `payment_status` | string | Ya | Hanya `belum_bayar` atau `lunas` |
| `notes` | string | Tidak | Catatan khusus cucian |

##### Contoh permintaan

```http
POST [http://127.0.0.1:8000/api/orders](http://127.0.0.1:8000/api/orders)
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "customer_id": 1,
  "service_id": 1,
  "weight_or_qty": 3.5,
  "payment_status": "lunas",
  "notes": "Pisahkan pakaian putih"
}
```

##### Respons sukses

Status: `201 Created`

```json
{
  "data": {
    "id": 101,
    "invoice_code": "INV-20261130-001",
    "customer_id": 1,
    "service_id": 1,
    "weight_or_qty": 3.5,
    "total_price": 24500,
    "status": "antrian",
    "payment_status": "lunas",
    "notes": "Pisahkan pakaian putih",
    "created_at": "2026-11-30T12:30:00.000000Z",
    "updated_at": "2026-11-30T12:30:00.000000Z"
  },
  "message": "Berhasil Membuat Transaksi Laundry",
  "status": true
}
```

##### Respons gagal

- `422 Unprocessable Content` apabila `customer_id` atau `service_id` tidak ditemukan atau nilai `payment_status` tidak valid.

```json
{
  "message": "The selected customer id is invalid.",
  "errors": {
    "customer_id": [
      "The selected customer id is invalid."
    ]
  }
}
```

### 7.4 Ubah Status & Pembayaran Transaksi

#### `PUT / PATCH /api/orders/{order}`

Memperbarui status pengerjaan cucian dan status pembayaran transaksi.

##### Akses

- **Autentikasi:** Wajib
- **Path parameter:** `order` (integer, ID transaksi)
- **Body:**

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `status` | string | Ya | Hanya `antrian`, `proses`, `selesai`, atau `diambil` |
| `payment_status` | string | Ya | Hanya `belum_bayar` atau `lunas` |

##### Contoh permintaan

```http
PATCH [http://127.0.0.1:8000/api/orders/101](http://127.0.0.1:8000/api/orders/101)
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "status": "selesai",
  "payment_status": "lunas"
}
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": {
    "id": 101,
    "invoice_code": "INV-20261130-001",
    "customer_id": 1,
    "service_id": 1,
    "weight_or_qty": 3.5,
    "total_price": 24500,
    "status": "selesai",
    "payment_status": "lunas",
    "notes": "Pisahkan pakaian putih",
    "created_at": "2026-11-30T12:30:00.000000Z",
    "updated_at": "2026-11-30T14:00:00.000000Z"
  },
  "message": "Status Transaksi Berhasil Diperbarui",
  "status": true
}
```

##### Respons gagal

- `404 Not Found` apabila ID transaksi tidak ditemukan.
- `422 Unprocessable Content` apabila nilai `status` atau `payment_status` tidak sesuai daftar pilihan.

### 7.5 Hapus Transaksi

#### `DELETE /api/orders/{order}`

Menghapus data transaksi laundry berdasarkan ID.

##### Akses

- **Autentikasi:** Wajib
- **Path parameter:** `order` (integer, ID transaksi)

##### Contoh permintaan

```http
DELETE [http://127.0.0.1:8000/api/orders/101](http://127.0.0.1:8000/api/orders/101)
Accept: application/json
Authorization: Bearer <access_token>
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": [],
  "message": "Berhasil Menghapus Transaksi",
  "status": true
}
```

##### Respons gagal

- `404 Not Found` apabila ID transaksi tidak ditemukan.

## Ringkasan Titik Akhir

| Method | Path | Fungsi | Autentikasi |
|---|---|---|---|
| `POST` | `/api/register` | Registrasi akun kasir/admin | Tidak |
| `POST` | `/api/login` | Login dan mendapatkan token | Tidak |
| `GET` | `/api/user` | Menampilkan profil pengguna aktif | Ya |
| `POST` | `/api/logout` | Mencabut token autentikasi | Ya |
| `GET` | `/api/services` | Menampilkan daftar layanan laundry | Ya |
| `GET` | `/api/services/{service}` | Menampilkan detail layanan laundry | Ya |
| `POST` | `/api/services` | Menambahkan layanan laundry baru | Ya |
| `PUT / PATCH` | `/api/services/{service}` | Mengubah data layanan laundry | Ya |
| `DELETE` | `/api/services/{service}` | Menghapus layanan laundry | Ya |
| `GET` | `/api/customers` | Menampilkan daftar pelanggan | Ya |
| `GET` | `/api/customers/{customer}` | Menampilkan detail pelanggan | Ya |
| `POST` | `/api/customers` | Menambahkan pelanggan baru | Ya |
| `PUT / PATCH` | `/api/customers/{customer}` | Mengubah data pelanggan | Ya |
| `DELETE` | `/api/customers/{customer}` | Menghapus data pelanggan | Ya |
| `GET` | `/api/orders` | Menampilkan daftar transaksi laundry | Ya |
| `GET` | `/api/orders/{order}` | Menampilkan detail transaksi laundry | Ya |
| `POST` | `/api/orders` | Membuat transaksi laundry baru | Ya |
| `PUT / PATCH` | `/api/orders/{order}` | Memperbarui status cucian & pembayaran | Ya |
| `DELETE` | `/api/orders/{order}` | Menghapus transaksi laundry | Ya |