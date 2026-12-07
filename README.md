# API Documentation Learning & Portfolio

Repositori ini mendokumentasikan proses belajar **API Documentation** secara *hands-on* (praktik langsung) menggunakan alur kerja berbasis browser (*Hoppscotch*, *StackEdit*, dan *GitHub*) sebagai bagian dari roadmap belajar *Technical Writer*.

## Tujuan Dokumentasi
- Melatih pemahaman dasar REST API (*endpoint*, HTTP method, *parameters*, *status code*, dan *JSON response*).
- Menyusun dokumentasi API yang jelas, terstruktur, dan mudah dipahami oleh developer.
- Membangun rekam jejak portofolio teknis secara bertahap.

## Progress & Artefak Belajar

### Minggu 1: Dasar API & Endpoint `GET` (JSONPlaceholder)
- [x] Hari 1–2: Setup workspace & eksperimen request (`200 OK` vs `404 Not Found`)
- [x] Hari 3: Latihan sintaks dasar Markdown
- [x] Hari 4–7: Penyusunan dokumentasi awal -> [Users API Documentation](./users-api.md)

### Minggu 2: Lanjutan Hands-on Endpoint & Parameter (JSONPlaceholder)
- [x] Eksperimen & dokumentasi *nested route* vs *query parameter* -> [Posts & Comments API Documentation](./comments-api.md)
- [ ] Dokumentasi operasi tulis/ubah data (`POST`, `PUT`/`PATCH`, `DELETE`) & *error handling* lanjutan
## Catatan Proses Belajar (Learning Log)
- **Hal yang dipelajari Minggu 1:** Cara membaca struktur JSON bersarang (*nested object*) dan membedakan respons sukses (`200 OK`) serta error (`404 Not Found`), serta merapikan format Markdown.
- **Hal yang dipelajari Minggu 2:** Cara membaca struktur JSON bersarang (*nested object*), merapikan format Markdown, dan membandingkan *nested route* (`/posts/{postId}/comments`) dengan *query parameter* (`/comments?postId=...`) termasuk kasus kosong (`[]` pada `200 OK`).
- **Tantangan & solusi:** Menjaga performa laptop Intel Celeron agar tetap ringan dengan memakai alur berbasis browser (*Hoppscotch*, *StackEdit*, dan *GitHub*), serta merapikan format link URL agar tidak mengganda, serta menguji langsung hasil *response* agar tidak menebak-nebak kesamaan atau perbedaan data.
