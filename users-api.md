# JSONPlaceholder User API Documentation

## Overview

JSONPlaceholder User API menyediakan data profil pengguna tiruan (*mock data*) untuk keperluan pengujian, prototipe, dan integrasi aplikasi. Data yang tersedia mencakup informasi dasar seperti nama, *username*, email, alamat (termasuk koordinat geografis), nomor telepon, *website*, dan perusahaan.

## Base URL

```text
https://jsonplaceholder.typicode.com
```

## Authentication

API ini bersifat publik dan terbuka untuk latihan maupun pengujian, sehingga **tidak memerlukan API Key, token akses, atau kredensial login** untuk mengirim *request*.

## Endpoints

### 1. Ambil Semua Pengguna
Mengembalikan daftar seluruh pengguna yang terdaftar.

- Endpoint: `GET https://jsonplaceholder.typicode.com/users`
- Status Sukses: `200 OK`

Response (`200 OK`)
```json
[
  {
    "id": 1,
    "name": "Leanne Graham",
    "username": "Bret",
    "email": "Sincere@april.biz"
  }
]
```
*(Catatan: Response aslinya mengembalikan array berisi 10 objek pengguna dengan struktur field yang sama.)*

### 2. Ambil Detail Pengguna Berdasarkan ID

Mengambil detail informasi satu pengguna berdasarkan `id`.

- Endpoint: `GET https://jsonplaceholder.typicode.com/users/{id}`
- Status Sukses: `200 OK`
- Status Gagal: `404 Not Found` (jika `id` tidak ditemukan)

#### Path Parameters

| Parameter | Tipe Data | Wajib | Deskripsi |
| :--- | :--- | :--- | :--- |
| `id` | `integer` | Ya | ID unik pengguna (contoh: `1`)|

Response (`200 OK`)
```json
{
  "id": 1,
  "name": "Leanne Graham",
  "username": "Bret",
  "email": "Sincere@april.biz",
  "address": {
    "street": "Kulas Light",
    "suite": "Apt. 556",
    "city": "Gwenborough",
    "zipcode": "92998-3874",
    "geo": {
      "lat": "-37.3159",
      "lng": "81.1496"
    }
  },
  "phone": "1-770-736-8031 x56442",
  "website": "hildegard.org",
  "company": {
    "name": "Romaguera-Crona",
    "catchPhrase": "Multi-layered client-server neural-net",
    "bs": "harness real-time e-markets"
  }
}
```

Response (`404 Not Found`)

```json
{}
```
