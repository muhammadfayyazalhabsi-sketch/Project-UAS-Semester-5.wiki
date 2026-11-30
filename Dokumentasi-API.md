# Dokumentasi API SanctumLab

Dokumentasi ini mencakup endpoint autentikasi dan CRUD postingan pada project Laravel Sanctum ini.

## URL Dasar

- Base URL: `http://127.0.0.1:8000/api`
- Format request dan response: JSON
- Header umum:

```http
Accept: application/json
Content-Type: application/json
```

## Otentikasi

Gunakan header `Authorization: Bearer <access_token>` pada endpoint yang membutuhkan autentikasi. Token didapatkan dari endpoint register atau login dan dicabut oleh endpoint logout.

## 1. Registrasi

### `POST /api/register`

Membuat akun baru dan mengembalikan personal access token.

#### Akses

- **Autentikasi:** Tidak diperlukan
- **Header:** `Accept: application/json`, `Content-Type: application/json`
- **Body:**

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `name` | string | Ya | Maksimal 255 karakter |
| `email` | string | Ya | Format email valid dan belum digunakan |
| `password` | string | Ya | Minimal 8 karakter |

#### Contoh permintaan

```http
POST [http://127.0.0.1:8000/api/register](http://127.0.0.1:8000/api/register)
Content-Type: application/json
Accept: application/json

{
  "name": "API Documentation User",
  "email": "api-doc@example.com",
  "password": "password123"
}
```

#### Respons sukses

Status: `201 Created`

```json
{
  "data": {
    "name": "API Documentation User",
    "email": "api-doc@example.com",
    "updated_at": "2026-11-30T12:19:27.000000Z",
    "created_at": "2026-11-30T12:19:27.000000Z",
    "id": 3
  },
  "access_token": "4|examplePlainTextToken",
  "token_type": "Bearer"
}
```

#### Respons gagal

- `422 Unprocessable Content` apabila nama kosong, email tidak valid/sudah dipakai, atau password kurang dari 8 karakter.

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

Memvalidasi kredensial dan mengeluarkan personal access token baru.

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
  "email": "api-doc@example.com",
  "password": "password123"
}
```

#### Respons sukses

Status: `200 OK`

```json
{
  "message": "Login berhasil.",
  "access_token": "5|examplePlainTextToken",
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

- `422 Unprocessable Content` apabila email atau password tidak dikirim atau format email tidak valid.

## 3. Pengguna Saat Ini

### `GET /api/user`

Mengembalikan data akun pemilik access token.

#### Akses

- **Autentikasi:** Wajib
- **Header:**

```http
Accept: application/json
Authorization: Bearer <access_token>
```

- **Parameter path/query/body:** Tidak ada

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
  "id": 3,
  "name": "API Documentation User",
  "email": "api-doc@example.com",
  "email_verified_at": null,
  "created_at": "2026-11-30T12:19:27.000000Z",
  "updated_at": "2026-11-30T12:19:27.000000Z"
}
```

#### Respons gagal

- `401 Unauthorized` apabila token tidak ada, tidak valid, atau sudah dicabut.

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

- **Parameter path/query/body:** Tidak ada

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

- `401 Unauthorized` apabila token tidak ada atau sudah tidak valid.

```json
{
  "message": "Unauthenticated."
}
```

## 5. Postingan

### 5.1 Daftar Postingan

#### `GET /api/posts`

Mengambil semua postingan, diurutkan berdasarkan data terbaru.

##### Akses

- **Autentikasi:** Wajib
- **Header:**

```http
Accept: application/json
Authorization: Bearer <access_token>
```

- **Parameter path/query/body:** Tidak ada

##### Contoh permintaan

```http
GET [http://127.0.0.1:8000/api/posts](http://127.0.0.1:8000/api/posts)
Accept: application/json
Authorization: Bearer <access_token>
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": [
    {
      "id": 3,
      "title": "Post Dokumentasi API",
      "content