# Praktikum 07: Backend, Frontend, dan GraphQL

Layanan Katalog Buku Perpustakaan Kampus. Satu backend Express melayani **REST** dan **GraphQL** dengan service data yang sama, dilengkapi frontend web dan HTTPS lokal.

| Identitas | Keterangan |
|---|---|
| Nama | Ika Aulia |
| NIM | 240104040152 |
| Kelas | 24 A |
| Mata Kuliah | Web Service Engineering |
| Dosen Pengampu | Muhayat, M.IT |

## Fitur

- Login dan logout dengan Bearer token (berlaku 15 menit)
- Dua role: `reader` (baca) dan `admin` (baca dan ubah data)
- CRUD buku lewat REST dan GraphQL
- Frontend: pilih mode API, cari judul, tambah buku (admin)
- Password di-hash dengan scrypt, validasi input, pembatasan percobaan login
- Dokumentasi OpenAPI 3.1.0 dan schema GraphQL

## Arsitektur

```mermaid
flowchart TD
    A[Browser] -->|HTTPS :3543| B[Express]
    B --> C[Autentikasi dan role]
    C --> D[REST /api/buku]
    C --> E[GraphQL /graphql]
    D --> F[books.cjs]
    E --> F
    F --> G[(Data dalam memori)]
```

## Teknologi

Node.js 24 LTS, Express 5, GraphQL.js 16, HTML, CSS, JavaScript, OpenSSL.

## Struktur Proyek

```
├── src/
│   ├── auth.cjs        # login, token, role
│   ├── books.cjs       # service data buku
│   ├── errors.cjs      # error dan validasi
│   └── graphql.cjs     # schema dan resolver
├── public/             # frontend
├── scripts/            # generator OpenAPI
├── tests/              # pengujian API
├── docs/openapi.json
├── app.cjs             # route Express
└── server.cjs          # server HTTPS
```

## Cara Menjalankan (Windows, Command Prompt)

### 1. Clone dan pasang dependensi

```cmd
git clone https://github.com/ikaaulia530-star/Praktikum07-integrasi-api.git
cd Praktikum07-integrasi-api
npm ci
```

### 2. Buat file `.env`

```cmd
copy .env.example .env
```

Ganti `ADMIN_PASSWORD` dan `READER_PASSWORD` dengan dua nilai berbeda, minimal 12 karakter.

### 3. Buat sertifikat localhost

```cmd
mkdir certs
openssl req -x509 -newkey rsa:2048 -sha256 -days 7 -nodes -keyout certs/localhost.key -out certs/localhost.crt -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

### 4. Jalankan server

```cmd
npm run docs
npm start
```

Buka `https://localhost:3543`. Browser akan memperingatkan sertifikat self-signed sampai sertifikat dipercaya sesuai prosedur lab.

| Username | Role | Password |
|---|---|---|
| `pembaca` | reader | `READER_PASSWORD` di `.env` |
| `admin` | admin | `ADMIN_PASSWORD` di `.env` |

## REST API

| Method | Endpoint | Akses |
|---|---|---|
| GET | `/health` | Publik |
| POST | `/auth/login` | Publik |
| POST | `/auth/logout` | Login |
| GET | `/api/buku?q=` | Reader, admin |
| GET | `/api/buku/{id}` | Reader, admin |
| POST | `/api/buku` | Admin |
| PUT | `/api/buku/{id}` | Admin |
| DELETE | `/api/buku/{id}` | Admin |
| GET | `/openapi.json` | Publik |

Selain login dan endpoint publik, kirim header `Authorization: Bearer <token>`.

## GraphQL

Endpoint: `POST /graphql` (perlu token). Schema: `GET /graphql-schema`.

```graphql
type Buku { id: ID!, judul: String!, tersedia: Boolean! }
input BukuInput { judul: String!, tersedia: Boolean! }
type Query { buku(q: String): [Buku!]!, detailBuku(id: ID!): Buku }
type Mutation {
  tambahBuku(input: BukuInput!): Buku!
  ubahBuku(id: ID!, input: BukuInput!): Buku!
  hapusBuku(id: ID!): Boolean!
}
```

Contoh query:

```json
{
  "query": "query Katalog($q: String) { buku(q: $q) { id judul tersedia } }",
  "variables": { "q": "Kotlin" }
}
```

Contoh mutation (khusus admin):

```json
{
  "query": "mutation Tambah($input: BukuInput!) { tambahBuku(input: $input) { id judul } }",
  "variables": { "input": { "judul": "Integrasi Frontend", "tersedia": true } }
}
```

## Pengujian

Biarkan server aktif, lalu buka terminal kedua di folder proyek:

```cmd
set NODE_TLS_REJECT_UNAUTHORIZED=
set NODE_EXTRA_CA_CERTS=%CD%\certs\localhost.crt
npm run testapi
```

Hasil yang diharapkan: `HASIL: 17/17 PASS`.

## Batasan

Proyek ini hanya untuk latihan lokal. Data dan sesi hilang saat server dimulai ulang, sertifikat bersifat self-signed, rate limit hanya untuk satu proses, dan belum memakai database.

## Keamanan Repository

Jangan unggah `.env`, private key, sertifikat, atau `node_modules/`.
