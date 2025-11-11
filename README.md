
# Bookshelf API — Submission Dicoding

Proyek ini untuk keperluan submission pada kelas "Belajar Back-End Pemula dengan JavaScript" di Dicoding.

API dibuat menggunakan Hapi.js dan menyimpan data buku secara in-memory (array).

## Fitur
- Tambah buku (POST /books)
- Dapatkan semua buku (GET /books) dengan filter (name, reading, finished)
- Dapatkan detail buku berdasarkan id (GET /books/{id})
- Update buku (PUT /books/{id})
- Hapus buku (DELETE /books/{id})

## Prasyarat
- Node.js (v14+ direkomendasikan)
- npm

## Cara menjalankan

1. Install dependensi:

```powershell
npm install
```

2. Menjalankan server (production):

```powershell
npm run start
```

Menjalankan server (development dengan nodemon, jika terpasang):

```powershell
npm run start-dev
```

Server berjalan pada: http://localhost:9000

## Catatan teknis
- Proyek menggunakan `@hapi/hapi` dan `nanoid` (untuk id).
- Data disimpan di memori (`src/books.js`), jadi data akan hilang saat server dimulai ulang — ini sesuai dengan kebutuhan tugas submission.

## Struktur proyek

- `src/server.js` — entry point server Hapi
- `src/routes.js` — definisi route
- `src/handler.js` — handler untuk setiap endpoint
- `src/books.js` — penyimpanan data (array in-memory)

---
