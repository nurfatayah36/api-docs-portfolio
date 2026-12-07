# JSONPlaceholder Comments API (by post)

## Ringkasan
Catatan ini mendokumentasikan cara mengambil data komentar berdasarkan `postId` menggunakan dua pendekatan JSONPlaceholder: **nested route** (`/posts/{postId}/comments`) dan **query parameter** (`/comments?postId=...`).

## Base URL

```text
https://jsonplaceholder.typicode.com
```
## Authentication

Tidak memerlukan autentikasi (API publik terbuka untuk latihan/pengujian).

## Endpoints

### 1. Ambil Komentar via Nested Route

- Endpoint: `GET /posts/{postId}/comments`
- Status: `200 OK`

#### Path Parameters
| Parameter | Tipe Data | Wajib | Deskripsi |
| :--- | :--- | :--- | :---|
| `postId` | `integer` | Ya | ID postingan (contoh: 1) |

Response (`200 OK`)

```json
[
  {
    "postId": 1,
    "id": 1,
    "name": "id labore ex et quam laborum",
    "email": "Eliseo@gardner.biz",
    "body": "laudantium enim quasi est quidem magnam voluptate ipsam eos\ntempora quo necessitatibus\ndolor quam autem quasi\nreiciendis et nam sapiente accusantium"
  }
]
```

#### Catatan Pengujian Saya
- Saat menguji `postId=1`, muncul 5 data komentar dengan `postId: 1`.
- Saat menguji `postId=999`, API mengembalikan `[]` dengan status `200 OK` (bukan `404`).

### 2. Filter Komentar via Query Parameter
- Endpoint: `GET /comments?postId={postId}`
- Status: `200 OK`

#### Query Parameters

| Parameter | Tipe Data | Wajib | Deskripsi |
| :--- | :--- | :--- | :--- |
| `postId` | `integer` | Tidak | Filter komentar berdasarkan ID postingan (contoh: `1`) |

Response (`200 OK`)
```json
[
  {
    "postId": 1,
    "id": 1,
    "name": "id labore ex et quam laborum",
    "email": "Eliseo@gardner.biz",
    "body": "laudantium enim quasi est quidem magnam voluptate ipsam eos\ntempora quo necessitatibus\ndolor quam autem quasi\nreiciendis et nam sapiente accusantium"
  }
]
```

#### Catatan Pengujian Saya
- Untuk `postId=1`, hasil responsnya sama dengan `/posts/1/comments`. 
- Untuk `postId=999`, hasilnya juga `[]` dengan status `200 OK`.

## Catatan Akhir dari Pengujian
Pada `postId=1`, *nested route* (`/posts/1/comments`) dan *query parameter* (`/comments?postId=1`) memberi *response* yang sama persis, hanya berbeda di struktur rute dan cara penyaringannya. Saya menguji keduanya secara langsung termasuk kasus `postId=999` yang mengembalikan `[]` (`200 OK`) untuk memastikan kesamaan data, mengecek kemungkinan perbedaan hasil, dan mendeteksi *error* sejak awal.
 
