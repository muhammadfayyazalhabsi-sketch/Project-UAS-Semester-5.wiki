# API Documentation

Dokumentasi ini mencakup endpoint autentikasi dan CRUD postingan pada project Laravel Sanctum ini.

## Informasi Umum

- Base URL: `http://127.0.0.1:8000/api`
- Format request dan response: JSON
- Header umum:

```http
Accept: application/json
Content-Type: application/json
```

Gunakan header `Authorization: Bearer <access_token>` pada endpoint yang membutuhkan autentikasi.

Token didapatkan dari endpoint register atau login dan dicabut oleh endpoint logout.

## 1. Registrasi Akun

**Method dan path**

```http
POST /api/register
```

Membuat akun baru dan mengembalikan personal access token.

**Akses dan input**

- Autentikasi: Tidak diperlukan
- Header: `Accept: application/json`, `Content-Type: application/json`
- Body:

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `name` | string | Ya | Maksimal 255 karakter |
| `email` | string | Ya | Format email valid dan belum digunakan |
| `password` | string | Ya | Minimal 8 karakter |

**Contoh request**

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

**Respons sukses**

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

**Respons gagal**

- `422 Unprocessable Content` apabila nama kosong, email tidak valid/sudah dipakai, atau password kurang dari 8 karakter.
- Perbaiki field yang tercantum dalam `errors`.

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

**Method dan path**

```http
POST /api/login
```

Memvalidasi kredensial dan mengeluarkan personal access token baru.

**Akses dan input**

- Autentikasi: Tidak diperlukan
- Header: `Accept: application/json`, `Content-Type: application/json`
- Body:

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `email` | string | Ya | Format email valid |
| `password` | string | Ya | Password akun |

**Contoh request**

```http
POST [http://127.0.0.1:8000/api/login](http://127.0.0.1:8000/api/login)
Content-Type: application/json
Accept: application/json

{
  "email": "api-doc@example.com",
  "password": "password123"
}
```

**Respons sukses**

Status: `200 OK`

```json
{
  "message": "Login berhasil.",
  "access_token": "5|examplePlainTextToken",
  "token_type": "Bearer"
}
```

**Respons gagal**

- `401 Unauthorized` apabila email atau password salah.

```json
{
  "message": "Kredensial salah."
}
```

- Perbaiki email dan password, lalu ulangi login.
- `422 Unprocessable Content` apabila email atau password tidak dikirim atau format email tidak valid.

## 3. Profil Pengguna Saat Ini

**Method dan path**

```http
GET /api/user
```

Mengembalikan data akun pemilik access token.

**Akses dan input**

- Autentikasi: Wajib
- Header:

```http
Accept: application/json
Authorization: Bearer <access_token>
```

- Parameter path/query/body: Tidak ada

**Contoh request**

```http
GET [http://127.0.0.1:8000/api/user](http://127.0.0.1:8000/api/user)
Accept: application/json
Authorization: Bearer <access_token>
```

**Respons sukses**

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

**Respons gagal**

- `401 Unauthorized` apabila token tidak ada, tidak valid, atau sudah dicabut.

```json
{
  "message": "Unauthenticated."
}
```

Login ulang untuk memperoleh token baru, lalu kirim dengan format `Bearer <token>`.

## 4. Logout

**Method dan path**

```http
POST /api/logout
```

Mencabut seluruh personal access token milik akun yang sedang login.

**Akses dan input**

- Autentikasi: Wajib
- Header:

```http
Accept: application/json
Authorization: Bearer <access_token>
```

- Parameter path/query/body: Tidak ada

**Contoh request**

```http
POST [http://127.0.0.1:8000/api/logout](http://127.0.0.1:8000/api/logout)
Accept: application/json
Authorization: Bearer <access_token>
```

**Respons sukses**

Status: `200 OK`

```json
{
  "message": "Semua token akun dicabut."
}
```

**Respons gagal**

- `401 Unauthorized` apabila token tidak ada atau sudah tidak valid.

```json
{
  "message": "Unauthenticated."
}
```

Login ulang untuk memperoleh token baru.

## 5. Daftar Postingan

**Method dan path**

```http
GET /api/posts
```

Mengambil semua postingan, diurutkan berdasarkan data terbaru.

**Akses dan input**

- Autentikasi: Wajib
- Header:

```http
Accept: application/json
Authorization: Bearer <access_token>
```

- Parameter path/query/body: Tidak ada

**Contoh request**

```http
GET [http://127.0.0.1:8000/api/posts](http://127.0.0.1:8000/api/posts)
Accept: application/json
Authorization: Bearer <access_token>
```

**Respons sukses**

Status: `200 OK`

```json
{
  "data": [
    {
      "id": 3,
      "title": "Post Dokumentasi API",
      "content": "Konten hasil pengujian endpoint.",
      "slug": "post-dokumentasi-api",
      "status": 1,
      "created_at": "2026-11-30T12:19:27.000000Z",
      "updated_at": "2026-11-30T12:19:27.000000Z"
    },
    {
      "id": 1,
      "title": "Praktik API Sanctum Laravel",
      "content": "Artikel praktik laravel",
      "slug": "praktik-api-sanctum-laravel",
      "status": 0,
      "created_at": "2026-11-23T12:50:32.000000Z",
      "updated_at": "2026-11-23T12:50:32.000000Z"
    }
  ],
  "message": "Daftar Postingan",
  "status": true
}
```

**Respons gagal**

- `401 Unauthorized` apabila token tidak ada atau tidak valid.
- Kirim token Sanctum yang aktif pada header `Authorization`.

## 6. Membuat Postingan

**Method dan path**

```http
POST /api/posts
```

Membuat postingan baru. Nilai `slug` dibuat otomatis dari `title`.

**Akses dan input**

- Autentikasi: Wajib
- Header:

```http
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>
```

- Body:

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `title` | string | Ya | Maksimal 155 karakter |
| `content` | string | Ya | String, dapat berupa konten panjang |
| `status` | integer | Ya | Hanya `0` atau `1` |

Makna `status`: `0` biasanya berarti tidak aktif/draft dan `1` berarti aktif/publish.

**Contoh request**

```http
POST [http://127.0.0.1:8000/api/posts](http://127.0.0.1:8000/api/posts)
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "title": "Post Dokumentasi API",
  "content": "Konten hasil pengujian endpoint.",
  "status": 1
}
```

**Respons sukses**

Status: `200 OK`

```json
{
  "data": {
    "id": 3,
    "title": "Post Dokumentasi API",
    "content": "Konten hasil pengujian endpoint.",
    "slug": "post-dokumentasi-api",
    "status": 1,
    "created_at": "2026-11-30T12:19:27.000000Z",
    "updated_at": "2026-11-30T12:19:27.000000Z"
  },
  "message": "Berhasil Menambahkan Postingan",
  "status": true
}
```

**Respons gagal**

- `401 Unauthorized` apabila token tidak ada atau tidak valid.
- `422 Unprocessable Content` apabila field wajib kosong atau `status` bukan `0` atau `1`.

```json
{
  "message": "The title field is required. (and 2 more errors)",
  "errors": {
    "title": [
      "The title field is required."
    ],
    "content": [
      "The content field is required."
    ],
    "status": [
      "The selected status is invalid."
    ]
  }
}
```

Perbaiki field berdasarkan `errors`. Pastikan `status` bertipe angka integer `0` atau `1`, bukan string.

## 7. Detail Postingan

**Method dan path**

```http
GET /api/posts/{post}
```

Mengambil satu postingan berdasarkan ID.

**Akses dan input**

- Autentikasi: Wajib
- Header:

```http
Accept: application/json
Authorization: Bearer <access_token>
```

- Path parameter:

| Parameter | Tipe | Keterangan |
|---|---|---|
| `post` | integer | ID postingan |

- Query/body: Tidak ada

**Contoh request**

```http
GET [http://127.0.0.1:8000/api/posts/3](http://127.0.0.1:8000/api/posts/3)
Accept: application/json
Authorization: Bearer <access_token>
```

**Respons sukses**

Status: `200 OK`

```json
{
  "data": {
    "id": 3,
    "title": "Post Dokumentasi API",
    "content": "Konten hasil pengujian endpoint.",
    "slug": "post-dokumentasi-api",
    "status": 1,
    "created_at": "2026-11-30T12:19:27.000000Z",
    "updated_at": "2026-11-30T12:19:27.000000Z"
  },
  "message": "Detail Postingan",
  "status": true
}
```

**Respons gagal**

- `401 Unauthorized` apabila token tidak valid.
- `404 Not Found` apabila ID postingan tidak ada.

```json
{
  "message": "No query results for model [App\\Models\\Post] 999999999"
}
```

Gunakan ID yang benar dari endpoint daftar atau respons pembuatan postingan.

## 8. Mengubah Postingan

**Method dan path**

```http
PUT /api/posts/{post}
PATCH /api/posts/{post}
```

Mengubah seluruh field postingan yang divalidasi atau sebagian field yang dikirim. Implementasi saat ini mengharuskan ketiga field tetap divalidasi, meskipun metode request adalah `PUT` atau `PATCH`.

**Akses dan input**

- Autentikasi: Wajib
- Header:

```http
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>
```

- Path parameter:

| Parameter | Tipe | Keterangan |
|---|---|---|
| `post` | integer | ID postingan |

- Body:

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `title` | string | Ya | Maksimal 155 karakter |
| `content` | string | Ya | String |
| `status` | integer | Ya | Hanya `0` atau `1` |

**Contoh request**

```http
PATCH [http://127.0.0.1:8000/api/posts/3](http://127.0.0.1:8000/api/posts/3)
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "title": "Post Dokumentasi API Update",
  "content": "Konten diperbarui.",
  "status": 0
}
```

**Respons sukses**

Status: `200 OK`

```json
{
  "data": {
    "id": 3,
    "title": "Post Dokumentasi API Update",
    "content": "Konten diperbarui.",
    "slug": "post-dokumentasi-api-update",
    "status": 0,
    "created_at": "2026-11-30T12:19:27.000000Z",
    "updated_at": "2026-11-30T12:19:27.000000Z"
  },
  "message": "Berhasil Mengubah Postingan",
  "status": true
}
```

**Respons gagal**

- `401 Unauthorized` apabila token tidak valid.
- `404 Not Found` apabila postingan tidak ditemukan.
- `422 Unprocessable Content` apabila `title`, `content`, atau `status` tidak valid.
- Perbaiki data body dan pastikan ID postingan ada.

## 9. Menghapus Postingan

**Method dan path**

```http
DELETE /api/posts/{post}
```

Menghapus satu postingan berdasarkan ID.

**Akses dan input**

- Autentikasi: Wajib
- Header:

```http
Accept: application/json
Authorization: Bearer <access_token>
```

- Path parameter:

| Parameter | Tipe | Keterangan |
|---|---|---|
| `post` | integer | ID postingan |

- Query/body: Tidak ada

**Contoh request**

```http
DELETE [http://127.0.0.1:8000/api/posts/3](http://127.0.0.1:8000/api/posts/3)
Accept: application/json
Authorization: Bearer <access_token>
```

**Respons sukses**

Status: `200 OK`

```json
{
  "data": [],
  "message": "Berhasil Menghapus Postingan",
  "status": true
}
```

**Respons gagal**

- `401 Unauthorized` apabila token tidak valid.
- `404 Not Found` apabila postingan tidak ditemukan.
- Gunakan ID yang valid dan kirim token aktif.

## Ringkasan Endpoint

| Method | Path | Fungsi | Autentikasi |
|---|---|---|---|
| `POST` | `/api/register` | Membuat akun dan access token | Tidak |
| `POST` | `/api/login` | Login dan membuat access token | Tidak |
| `GET` | `/api/user` | Menampilkan akun saat ini | Ya |
| `POST` | `/api/logout` | Mencabut seluruh access token | Ya |
| `GET` | `/api/posts` | Menampilkan daftar postingan | Ya |
| `POST` | `/api/posts` | Membuat postingan | Ya |
| `GET` | `/api/posts/{post}` | Menampilkan detail postingan | Ya |
| `PUT` | `/api/posts/{post}` | Mengubah postingan | Ya |
| `PATCH` | `/api/posts/{post}` | Mengubah postingan sebagian | Ya |
| `DELETE` | `/api/posts/{post}` | Menghapus postingan | Ya |
````[cite: 7]