# Dokumentasi API SIGAP (Sistem Informasi Garda Akademik Prediktif)

Dokumentasi ini mencakup endpoint autentikasi, manajemen data akademik mahasiswa (SIAKAD), prediksi dini risiko putus studi (*Drop Out*) berbasis Machine Learning dengan penjelasan faktor penyebab utama (**SHAP**), serta rekomendasi intervensi bagi dosen wali guna mendukung **SDGs Tujuan 4 (Target 4.3 dan 4.5)**.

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

Mendaftarkan akun dosen wali atau admin akademik baru dan mengembalikan personal access token.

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
  "name": "Dr. Ahmad Fauzi, M.Kom.",
  "email": "ahmad.fauzi@kampus.ac.id",
  "password": "password123"
}
```

#### Respons sukses

Status: `201 Created`

```json
{
  "data": {
    "id": 1,
    "name": "Dr. Ahmad Fauzi, M.Kom.",
    "email": "ahmad.fauzi@kampus.ac.id",
    "created_at": "2026-12-14T12:00:00.000000Z",
    "updated_at": "2026-12-14T12:00:00.000000Z"
  },
  "access_token": "1|sigapSanctumTokenExample",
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

Memvalidasi kredensial dosen wali/admin dan mengeluarkan personal access token baru.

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
  "email": "ahmad.fauzi@kampus.ac.id",
  "password": "password123"
}
```

#### Respons sukses

Status: `200 OK`

```json
{
  "message": "Login berhasil.",
  "access_token": "2|sigapSanctumTokenExample",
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

Mengembalikan profil dosen wali atau admin yang sedang login.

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
  "name": "Dr. Ahmad Fauzi, M.Kom.",
  "email": "ahmad.fauzi@kampus.ac.id",
  "email_verified_at": null,
  "created_at": "2026-12-14T12:00:00.000000Z",
  "updated_at": "2026-12-14T12:00:00.000000Z"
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

## 5. Data Mahasiswa (SIAKAD)

### 5.1 Daftar Mahasiswa

#### `GET /api/students`

Mengambil seluruh data mahasiswa beserta atribut demografi dan latar belakang akademik dari SIAKAD.

##### Akses

- **Autentikasi:** Wajib

##### Contoh permintaan

```http
GET [http://127.0.0.1:8000/api/students](http://127.0.0.1:8000/api/students)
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
      "nim": "21240004",
      "name": "Rizky Pratama",
      "marital_status": 1,
      "application_mode": 17,
      "application_order": 1,
      "course": 9147,
      "daytime_evening_attendance": 1,
      "previous_qualification": 1,
      "nacionality": 1,
      "mothers_qualification": 19,
      "fathers_qualification": 12,
      "mothers_occupation": 5,
      "created_at": "2026-12-14T12:05:00.000000Z",
      "updated_at": "2026-12-14T12:05:00.000000Z"
    }
  ],
  "message": "Daftar Data Mahasiswa",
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

### 5.2 Detail Mahasiswa

#### `GET /api/students/{student}`

Mengambil detail profil dan fitur dataset milik satu mahasiswa berdasarkan ID.

##### Akses

- **Autentikasi:** Wajib
- **Path parameter:** `student` (integer, ID mahasiswa)

##### Contoh permintaan

```http
GET [http://127.0.0.1:8000/api/students/1](http://127.0.0.1:8000/api/students/1)
Accept: application/json
Authorization: Bearer <access_token>
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": {
    "id": 1,
    "nim": "21240004",
    "name": "Rizky Pratama",
    "marital_status": 1,
    "application_mode": 17,
    "application_order": 1,
    "course": 9147,
    "daytime_evening_attendance": 1,
    "previous_qualification": 1,
    "nacionality": 1,
    "mothers_qualification": 19,
    "fathers_qualification": 12,
    "mothers_occupation": 5,
    "created_at": "2026-12-14T12:05:00.000000Z",
    "updated_at": "2026-12-14T12:05:00.000000Z"
  },
  "message": "Detail Data Mahasiswa",
  "status": true
}
```

##### Respons gagal

- `404 Not Found` apabila ID mahasiswa tidak ditemukan.

```json
{
  "message": "No query results for model [App\\Models\\Student] 999"
}
```

### 5.3 Tambah Data Mahasiswa

#### `POST /api/students`

Menambahkan data mahasiswa baru dari SIAKAD sesuai struktur fitur model prediksi *Drop Out*.

##### Akses

- **Autentikasi:** Wajib
- **Body:**

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `nim` | string | Ya | Nomor Induk Mahasiswa unik, maksimal 20 karakter |
| `name` | string | Ya | Nama lengkap mahasiswa, maksimal 150 karakter |
| `marital_status` | integer | Ya | Kode status pernikahan (`1` = Lajang, `2` = Menikah, dll.) |
| `application_mode` | integer | Ya | Kode jalur pendaftaran masuk perguruan tinggi |
| `application_order` | integer | Ya | Urutan pilihan program studi (`0` sampai `9`) |
| `course` | integer | Ya | Kode program studi |
| `daytime_evening_attendance` | integer | Ya | Kelas perkuliahan (`1` = Pagi/Reguler, `0` = Malam) |
| `previous_qualification` | integer | Ya | Kode pendidikan terakhir sebelum masuk kuliah |
| `nacionality` | integer | Ya | Kode kewarganegaraan mahasiswa |
| `mothers_qualification` | integer | Ya | Kode pendidikan terakhir ibu |
| `fathers_qualification` | integer | Ya | Kode pendidikan terakhir ayah |
| `mothers_occupation` | integer | Ya | Kode pekerjaan ibu |

##### Contoh permintaan

```http
POST [http://127.0.0.1:8000/api/students](http://127.0.0.1:8000/api/students)
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "nim": "21240018",
  "name": "Nadia Putri",
  "marital_status": 1,
  "application_mode": 1,
  "application_order": 2,
  "course": 9500,
  "daytime_evening_attendance": 0,
  "previous_qualification": 1,
  "nacionality": 1,
  "mothers_qualification": 37,
  "fathers_qualification": 37,
  "mothers_occupation": 9
}
```

##### Respons sukses

Status: `201 Created`

```json
{
  "data": {
    "id": 2,
    "nim": "21240018",
    "name": "Nadia Putri",
    "marital_status": 1,
    "application_mode": 1,
    "application_order": 2,
    "course": 9500,
    "daytime_evening_attendance": 0,
    "previous_qualification": 1,
    "nacionality": 1,
    "mothers_qualification": 37,
    "fathers_qualification": 37,
    "mothers_occupation": 9,
    "created_at": "2026-12-14T12:10:00.000000Z",
    "updated_at": "2026-12-14T12:10:00.000000Z"
  },
  "message": "Berhasil Menambahkan Data Mahasiswa",
  "status": true
}
```

##### Respons gagal

- `422 Unprocessable Content` apabila NIM sudah terdaftar atau tipe data fitur tidak sesuai.

```json
{
  "message": "The nim has already been taken.",
  "errors": {
    "nim": [
      "The nim has already been taken."
    ]
  }
}
```

### 5.4 Ubah Data Mahasiswa

#### `PUT / PATCH /api/students/{student}`

Memperbarui data akademik atau demografi mahasiswa berdasarkan ID.

##### Akses

- **Autentikasi:** Wajib
- **Path parameter:** `student` (integer, ID mahasiswa)
- **Body:** Menggunakan struktur field yang sama dengan endpoint tambah mahasiswa.

##### Contoh permintaan

```http
PATCH [http://127.0.0.1:8000/api/students/2](http://127.0.0.1:8000/api/students/2)
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "nim": "21240018",
  "name": "Nadia Putri Maharani",
  "marital_status": 2,
  "application_mode": 1,
  "application_order": 2,
  "course": 9500,
  "daytime_evening_attendance": 0,
  "previous_qualification": 1,
  "nacionality": 1,
  "mothers_qualification": 37,
  "fathers_qualification": 37,
  "mothers_occupation": 9
}
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": {
    "id": 2,
    "nim": "21240018",
    "name": "Nadia Putri Maharani",
    "marital_status": 2,
    "application_mode": 1,
    "application_order": 2,
    "course": 9500,
    "daytime_evening_attendance": 0,
    "previous_qualification": 1,
    "nacionality": 1,
    "mothers_qualification": 37,
    "fathers_qualification": 37,
    "mothers_occupation": 9,
    "created_at": "2026-12-14T12:10:00.000000Z",
    "updated_at": "2026-12-14T12:15:00.000000Z"
  },
  "message": "Berhasil Mengubah Data Mahasiswa",
  "status": true
}
```

##### Respons gagal

- `404 Not Found` apabila ID mahasiswa tidak ditemukan.
- `422 Unprocessable Content` apabila validasi input gagal.

### 5.5 Hapus Data Mahasiswa

#### `DELETE /api/students/{student}`

Menghapus data mahasiswa berdasarkan ID.

##### Akses

- **Autentikasi:** Wajib
- **Path parameter:** `student` (integer, ID mahasiswa)

##### Contoh permintaan

```http
DELETE [http://127.0.0.1:8000/api/students/2](http://127.0.0.1:8000/api/students/2)
Accept: application/json
Authorization: Bearer <access_token>
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": [],
  "message": "Berhasil Menghapus Data Mahasiswa",
  "status": true
}
```

##### Respons gagal

- `404 Not Found` apabila ID mahasiswa tidak ditemukan.

## 6. Prediksi Risiko DO & Analisis SHAP

### 6.1 Jalankan Prediksi Risiko DO

#### `POST /api/predictions`

Mengirimkan 10 fitur utama mahasiswa ke layanan Machine Learning untuk menghitung probabilitas target **`Chance_DO`**, mengidentifikasi faktor penyebab utama menggunakan **SHAP (*SHapley Additive exPlanations*)**, serta menghasilkan rekomendasi intervensi bagi dosen wali.

##### Akses

- **Autentikasi:** Wajib
- **Body:**

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `student_id` | integer | Ya | Harus terdaftar pada tabel `students` |
| `marital_status` | integer | Ya | Status pernikahan mahasiswa |
| `application_mode` | integer | Ya | Jalur pendaftaran |
| `application_order` | integer | Ya | Urutan pilihan prodi |
| `course` | integer | Ya | Kode program studi |
| `daytime_evening_attendance` | integer | Ya | Kehadiran kelas siang (`1`) atau malam (`0`) |
| `previous_qualification` | integer | Ya | Kualifikasi pendidikan sebelumnya |
| `nacionality` | integer | Ya | Kewarganegaraan |
| `mothers_qualification` | integer | Ya | Kualifikasi pendidikan ibu |
| `fathers_qualification` | integer | Ya | Kualifikasi pendidikan ayah |
| `mothers_occupation` | integer | Ya | Pekerjaan ibu |

##### Contoh permintaan

```http
POST [http://127.0.0.1:8000/api/predictions](http://127.0.0.1:8000/api/predictions)
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "student_id": 2,
  "marital_status": 2,
  "application_mode": 1,
  "application_order": 2,
  "course": 9500,
  "daytime_evening_attendance": 0,
  "previous_qualification": 1,
  "nacionality": 1,
  "mothers_qualification": 37,
  "fathers_qualification": 37,
  "mothers_occupation": 9
}
```

##### Respons sukses

Status: `201 Created`

```json
{
  "data": {
    "id": 10,
    "student_id": 2,
    "target": {
      "Chance_DO": 0.784,
      "risk_percentage": "78.4%",
      "risk_category": "Tinggi"
    },
    "shap_explanation": [
      {
        "feature": "Daytime/evening attendance",
        "value": 0,
        "shap_value": 0.241,
        "impact": "Meningkatkan risiko DO (Kelas malam)"
      },
      {
        "feature": "Marital status",
        "value": 2,
        "shap_value": 0.165,
        "impact": "Meningkatkan risiko DO (Sudah menikah)"
      },
      {
        "feature": "Mother's qualification",
        "value": 37,
        "shap_value": 0.112,
        "impact": "Meningkatkan risiko DO"
      }
    ],
    "intervention_recommendations": [
      "Jadwalkan sesi konseling akademik individu bersama dosen wali dalam 7 hari ke depan.",
      "Tawarkan fleksibilitas bimbingan daring dan evaluasi beban SKS semester berjalan bagi mahasiswa kelas malam.",
      "Informasikan program bantuan biaya pendidikan / beasiswa afirmasi sesuai indikator SDGs Target 4.3 dan 4.5."
    ],
    "created_at": "2026-12-14T12:20:00.000000Z"
  },
  "message": "Prediksi Risiko Putus Studi Berhasil Dihitung",
  "status": true
}
```

##### Respons gagal

- `422 Unprocessable Content` apabila fitur input tidak lengkap atau bernilai non-numerik.

```json
{
  "message": "The daytime evening attendance field is required.",
  "errors": {
    "daytime_evening_attendance": [
      "The daytime evening attendance field is required."
    ]
  }
}
```

### 6.2 Daftar Riwayat Prediksi

#### `GET /api/predictions`

Mengambil seluruh riwayat hasil prediksi risiko DO mahasiswa untuk pemantauan dosen wali.

##### Akses

- **Autentikasi:** Wajib

##### Contoh permintaan

```http
GET [http://127.0.0.1:8000/api/predictions](http://127.0.0.1:8000/api/predictions)
Accept: application/json
Authorization: Bearer <access_token>
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": [
    {
      "id": 10,
      "student_id": 2,
      "student_name": "Nadia Putri Maharani",
      "nim": "21240018",
      "chance_do": 0.784,
      "risk_category": "Tinggi",
      "top_shap_feature": "Daytime/evening attendance",
      "created_at": "2026-12-14T12:20:00.000000Z"
    }
  ],
  "message": "Daftar Riwayat Prediksi DO",
  "status": true
}
```

##### Respons gagal

- `401 Unauthorized` apabila token tidak valid.

### 6.3 Detail Hasil Prediksi & SHAP

#### `GET /api/predictions/{prediction}`

Mengambil rincian skor `Chance_DO`, seluruh kontribusi fitur SHAP, dan daftar rekomendasi intervensi berdasarkan ID prediksi.

##### Akses

- **Autentikasi:** Wajib
- **Path parameter:** `prediction` (integer, ID prediksi)

##### Contoh permintaan

```http
GET [http://127.0.0.1:8000/api/predictions/10](http://127.0.0.1:8000/api/predictions/10)
Accept: application/json
Authorization: Bearer <access_token>
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": {
    "id": 10,
    "student_id": 2,
    "target": {
      "Chance_DO": 0.784,
      "risk_percentage": "78.4%",
      "risk_category": "Tinggi"
    },
    "shap_explanation": [
      {
        "feature": "Daytime/evening attendance",
        "value": 0,
        "shap_value": 0.241,
        "impact": "Meningkatkan risiko DO (Kelas malam)"
      },
      {
        "feature": "Marital status",
        "value": 2,
        "shap_value": 0.165,
        "impact": "Meningkatkan risiko DO (Sudah menikah)"
      }
    ],
    "intervention_recommendations": [
      "Jadwalkan sesi konseling akademik individu bersama dosen wali dalam 7 hari ke depan.",
      "Tawarkan fleksibilitas bimbingan daring dan evaluasi beban SKS semester berjalan bagi mahasiswa kelas malam."
    ],
    "created_at": "2026-12-14T12:20:00.000000Z"
  },
  "message": "Detail Hasil Prediksi dan Analisis SHAP",
  "status": true
}
```

##### Respons gagal

- `404 Not Found` apabila ID prediksi tidak ditemukan.

## 7. Intervensi Dosen Wali

### 7.1 Daftar Intervensi

#### `GET /api/interventions`

Mengambil seluruh catatan tindak lanjut intervensi yang dilakukan oleh dosen wali terhadap mahasiswa berisiko DO.

##### Akses

- **Autentikasi:** Wajib

##### Contoh permintaan

```http
GET [http://127.0.0.1:8000/api/interventions](http://127.0.0.1:8000/api/interventions)
Accept: application/json
Authorization: Bearer <access_token>
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": [
    {
      "id": 5,
      "prediction_id": 10,
      "student_id": 2,
      "advisor_id": 1,
      "action_taken": "Konseling akademik tatap muka dan penyesuaian rencana studi",
      "status": "berjalan",
      "scheduled_date": "2026-12-18",
      "created_at": "2026-12-14T12:30:00.000000Z",
      "updated_at": "2026-12-14T12:30:00.000000Z"
    }
  ],
  "message": "Daftar Intervensi Dosen Wali",
  "status": true
}
```

##### Respons gagal

- `401 Unauthorized` apabila token tidak valid.

### 7.2 Catat Tindak Lanjut Intervensi

#### `POST /api/interventions`

Mencatat rencana atau pelaksanaan intervensi dosen wali berdasarkan hasil prediksi risiko DO.

##### Akses

- **Autentikasi:** Wajib
- **Body:**

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `prediction_id` | integer | Ya | Harus terdaftar pada tabel `predictions` |
| `student_id` | integer | Ya | Harus terdaftar pada tabel `students` |
| `action_taken` | string | Ya | Deskripsi tindakan pendampingan dosen wali |
| `status` | string | Ya | Hanya `dijadwalkan`, `berjalan`, atau `selesai` |
| `scheduled_date` | string | Ya | Format tanggal `YYYY-MM-DD` |

##### Contoh permintaan

```http
POST [http://127.0.0.1:8000/api/interventions](http://127.0.0.1:8000/api/interventions)
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "prediction_id": 10,
  "student_id": 2,
  "action_taken": "Pendampingan akademik dan pengajuan beasiswa UKT",
  "status": "dijadwalkan",
  "scheduled_date": "2026-12-20"
}
```

##### Respons sukses

Status: `201 Created`

```json
{
  "data": {
    "id": 6,
    "prediction_id": 10,
    "student_id": 2,
    "advisor_id": 1,
    "action_taken": "Pendampingan akademik dan pengajuan beasiswa UKT",
    "status": "dijadwalkan",
    "scheduled_date": "2026-12-20",
    "created_at": "2026-12-14T12:35:00.000000Z",
    "updated_at": "2026-12-14T12:35:00.000000Z"
  },
  "message": "Berhasil Mencatat Intervensi Dosen Wali",
  "status": true
}
```

##### Respons gagal

- `422 Unprocessable Content` apabila input tidak valid atau `status` tidak sesuai pilihan.

### 7.3 Perbarui Status Intervensi

#### `PUT / PATCH /api/interventions/{intervention}`

Memperbarui progres status dan catatan hasil intervensi dosen wali.

##### Akses

- **Autentikasi:** Wajib
- **Path parameter:** `intervention` (integer, ID intervensi)
- **Body:**

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `action_taken` | string | Ya | Catatan pembaruan tindakan intervensi |
| `status` | string | Ya | Hanya `dijadwalkan`, `berjalan`, atau `selesai` |

##### Contoh permintaan

```http
PATCH [http://127.0.0.1:8000/api/interventions/6](http://127.0.0.1:8000/api/interventions/6)
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "action_taken": "Mahasiswa telah mengikuti konseling dan berkas bantuan pendidikan disetujui",
  "status": "selesai"
}
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": {
    "id": 6,
    "prediction_id": 10,
    "student_id": 2,
    "advisor_id": 1,
    "action_taken": "Mahasiswa telah mengikuti konseling dan berkas bantuan pendidikan disetujui",
    "status": "selesai",
    "scheduled_date": "2026-12-20",
    "created_at": "2026-12-14T12:35:00.000000Z",
    "updated_at": "2026-12-20T15:00:00.000000Z"
  },
  "message": "Status Intervensi Berhasil Diperbarui",
  "status": true
}
```

##### Respons gagal

- `404 Not Found` apabila ID intervensi tidak ditemukan.
- `422 Unprocessable Content` apabila validasi input gagal.

### 7.4 Hapus Intervensi

#### `DELETE /api/interventions/{intervention}`

Menghapus catatan intervensi berdasarkan ID.

##### Akses

- **Autentikasi:** Wajib
- **Path parameter:** `intervention` (integer, ID intervensi)

##### Contoh permintaan

```http
DELETE [http://127.0.0.1:8000/api/interventions/6](http://127.0.0.1:8000/api/interventions/6)
Accept: application/json
Authorization: Bearer <access_token>
```

##### Respons sukses

Status: `200 OK`

```json
{
  "data": [],
  "message": "Berhasil Menghapus Catatan Intervensi",
  "status": true
}
```

##### Respons gagal

- `404 Not Found` apabila ID intervensi tidak ditemukan.

## Ringkasan Titik Akhir

| Method | Path | Fungsi | Autentikasi |
|---|---|---|---|
| `POST` | `/api/register` | Registrasi akun dosen wali/admin | Tidak |
| `POST` | `/api/login` | Login dan mendapatkan access token | Tidak |
| `GET` | `/api/user` | Menampilkan profil pengguna aktif | Ya |
| `POST` | `/api/logout` | Mencabut token autentikasi | Ya |
| `GET` | `/api/students` | Menampilkan daftar data mahasiswa SIAKAD | Ya |
| `GET` | `/api/students/{student}` | Menampilkan detail profil & fitur mahasiswa | Ya |
| `POST` | `/api/students` | Menambahkan data mahasiswa baru | Ya |
| `PUT / PATCH` | `/api/students/{student}` | Memperbarui data mahasiswa | Ya |
| `DELETE` | `/api/students/{student}` | Menghapus data mahasiswa | Ya |
| `POST` | `/api/predictions` | Menghitung skor `Chance_DO`, analisis SHAP & rekomendasi | Ya |
| `GET` | `/api/predictions` | Menampilkan riwayat hasil prediksi risiko DO | Ya |
| `GET` | `/api/predictions/{prediction}` | Menampilkan detail prediksi & faktor SHAP | Ya |
| `GET` | `/api/interventions` | Menampilkan daftar intervensi dosen wali | Ya |
| `POST` | `/api/interventions` | Mencatat tindak lanjut intervensi baru | Ya |
| `PUT / PATCH` | `/api/interventions/{intervention}` | Memperbarui progres status intervensi | Ya |
| `DELETE` | `/api/interventions/{intervention}` | Menghapus catatan intervensi | Ya |