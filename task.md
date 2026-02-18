# UJIAN AKHIR SEMESTER (UAS)
## Mata Kuliah: TypeScript RESTful API
### Program Studi: Teknik Informatika

---

| | |
|---|---|
| **Mata Kuliah** | TypeScript RESTful API |
| **Kode Mata Kuliah** | IF-REST-TS |
| **Semester** | Genap |
| **Durasi Ujian** | 180 Menit (3 Jam) |
| **Sifat Ujian** | Open Book, Open Internet |
| **Dosen Pengampu** | — |

---

## 📋 ATURAN PENGERJAAN

1. Ujian bersifat **open book dan open internet**. Anda diperbolehkan membuka dokumentasi, referensi, dan kode yang Anda buat sendiri.
2. **Dilarang keras** berbagi jawaban, berdiskusi, atau menggunakan kode milik peserta lain. Setiap kecurangan akan mengakibatkan nilai 0.
3. Semua jawaban ditulis dalam file **TypeScript** (`.ts`) dengan **strict mode aktif** (`"strict": true` dalam `tsconfig.json`).
4. Kode harus dapat **dikompilasi tanpa error** menggunakan `tsc`. Kode yang tidak bisa dikompilasi tidak akan dinilai.
5. Gunakan **Node.js + Express** sebagai framework utama kecuali soal secara eksplisit menyebutkan lain.
6. Setiap soal merupakan modul/fitur **independen** kecuali ada keterangan yang menyatakan soal bersifat lanjutan dari soal sebelumnya.
7. Sertakan `package.json` dan `tsconfig.json` yang valid pada setiap jawaban.
8. Tulis **komentar singkat** pada bagian logika inti kode Anda untuk mempermudah penilaian.

---

## 📊 KRITERIA PENILAIAN

| Komponen | Bobot |
|---|---|
| **Kebenaran Fungsional** — Kode berjalan sesuai requirement dan menghasilkan output yang diharapkan | 40% |
| **Kualitas Kode** — Clean code, naming convention, struktur file, readability | 20% |
| **Arsitektur & Design** — Pemisahan concern, layered architecture, prinsip SOLID | 20% |
| **Error Handling & Validation** — Penanganan edge case, validasi input, response format konsisten | 15% |
| **Type Safety** — Pemanfaatan TypeScript secara optimal, hindari penggunaan `any` | 5% |

> **Catatan:** Soal Bagian A bernilai **2 poin/soal**, Bagian B bernilai **3 poin/soal**, Bagian C bernilai **5 poin/soal**.  
> **Total: 20 + 30 + 50 = 100 poin.**

---

---

# 📘 BAGIAN A — EASY TO MEDIUM
### Konsep Fundamental & Implementasi Dasar TypeScript RESTful API
**( 10 Soal × 2 Poin = 20 Poin )**

---

### Soal A-1: Setup Project & Hello World Endpoint

**Studi Kasus:**  
Anda baru bergabung sebagai junior backend developer di startup **QuickMart**, sebuah platform e-commerce skala kecil. Tim meminta Anda untuk menyiapkan boilerplate project RESTful API dari awal.

**Requirement Teknis:**
- Inisialisasi project Node.js dengan TypeScript strict mode.
- Konfigurasi `tsconfig.json` dengan `target: ES2020`, `module: commonjs`, `outDir: ./dist`.
- Install dan setup Express beserta type definitions-nya.
- Buat satu endpoint `GET /api/health` yang merespons dengan status server.

**Constraint:**
- Tidak boleh menggunakan `any` type di seluruh kode.
- Server harus berjalan di port yang bisa dikonfigurasi via environment variable `PORT`, dengan default `3000`.
- Kode aplikasi Express harus dieksport dari file terpisah (`app.ts`) dan tidak di-start langsung di file tersebut, agar dapat di-test dengan mudah. Server di-start di `main.ts`.

**Output yang Diharapkan:**
```json
GET /api/health → HTTP 200
{
  "status": "UP",
  "timestamp": "2024-01-15T10:00:00.000Z",
  "uptime": 12.345
}
```

---

### Soal A-2: Tipe Data & Interface TypeScript

**Studi Kasus:**  
Di **QuickMart**, Anda diminta mendefinisikan kontrak data (data contract) untuk entitas `Product` sebelum implementasi database.

**Requirement Teknis:**
- Definisikan `interface Product` dengan field: `id` (string), `name` (string), `price` (number), `stock` (number), `category` (string), `createdAt` (Date), `updatedAt` (Date).
- Buat `type CreateProductDTO` yang merupakan `Omit<Product, 'id' | 'createdAt' | 'updatedAt'>`.
- Buat `type UpdateProductDTO` yang merupakan `Partial<CreateProductDTO>`.
- Buat `type ProductResponse` yang merupakan `Readonly<Product>`.
- Buat sebuah **generic interface** `ApiResponse<T>` dengan field: `success` (boolean), `data` (T), `message` (string).

**Constraint:**
- Semua tipe harus didefinisikan dalam satu file `types/product.types.ts`.
- Tidak ada satu pun penggunaan `any`.
- Demonstrasikan penggunaan semua tipe di atas dalam sebuah fungsi `formatProductResponse(product: Product): ApiResponse<ProductResponse>`.

**Output yang Diharapkan:**
- File `types/product.types.ts` yang dapat diimport dan digunakan tanpa error TypeScript.
- Fungsi `formatProductResponse` mengembalikan objek dengan struktur `ApiResponse<ProductResponse>`.

---

### Soal A-3: Basic CRUD In-Memory

**Studi Kasus:**  
Untuk demo cepat ke stakeholder, tim **QuickMart** meminta Anda membuat CRUD `Category` menggunakan in-memory array (tanpa database) agar bisa langsung berjalan.

**Requirement Teknis:**
- Implementasikan 5 endpoint CRUD untuk resource `Category`:
  - `POST /api/categories` — Buat kategori baru.
  - `GET /api/categories` — Ambil semua kategori.
  - `GET /api/categories/:id` — Ambil satu kategori by ID.
  - `PUT /api/categories/:id` — Update kategori by ID.
  - `DELETE /api/categories/:id` — Hapus kategori by ID.
- `Category` memiliki field: `id` (auto-generated UUID v4), `name` (string), `description` (string).

**Constraint:**
- Data disimpan di in-memory array yang diinisialisasi di module level.
- Jika resource tidak ditemukan, kembalikan HTTP `404` dengan pesan yang jelas.
- Jika request body tidak lengkap pada `POST`, kembalikan HTTP `400`.
- Gunakan `uuid` package untuk generate ID.

**Output yang Diharapkan:**
```json
POST /api/categories → HTTP 201
{
  "success": true,
  "data": { "id": "uuid-v4", "name": "Electronics", "description": "..." },
  "message": "Category created successfully"
}

GET /api/categories/:id (not found) → HTTP 404
{
  "success": false,
  "data": null,
  "message": "Category with id 'xyz' not found"
}
```

---

### Soal A-4: Request Validation dengan Zod

**Studi Kasus:**  
Backend **LoanApp**, sebuah aplikasi fintech sederhana, menerima banyak request tidak valid dari klien mobile yang masih dalam pengembangan. Anda diminta mengamankan endpoint pendaftaran pengguna dengan validasi ketat.

**Requirement Teknis:**
- Buat endpoint `POST /api/users/register`.
- Definisikan Zod schema `RegisterUserSchema` untuk mem-validasi request body:
  - `username`: string, minimal 3 karakter, maksimal 20 karakter, hanya boleh alphanumeric dan underscore.
  - `email`: string, format email valid.
  - `password`: string, minimal 8 karakter, harus mengandung minimal 1 huruf besar, 1 huruf kecil, dan 1 angka.
  - `fullName`: string, minimal 2 karakter, tidak boleh berisi angka.
  - `age`: number, integer, minimal 18, maksimal 65.

**Constraint:**
- Validasi harus dilakukan **sebelum** logika bisnis apapun dijalankan.
- Jika validasi gagal, kembalikan HTTP `422` (Unprocessable Entity) dengan detail error per field.
- Gunakan `.safeParse()` bukan `.parse()` untuk menghindari exception yang tidak tertangani.

**Output yang Diharapkan:**
```json
POST /api/users/register (dengan password lemah) → HTTP 422
{
  "success": false,
  "errors": [
    { "field": "password", "message": "Password must contain at least 1 uppercase letter" }
  ]
}
```

---

### Soal A-5: Middleware Logging

**Studi Kasus:**  
Tim DevOps di **ShipNow** (platform logistik) membutuhkan visibility terhadap semua HTTP request yang masuk ke API untuk keperluan debugging dan monitoring.

**Requirement Teknis:**
- Buat custom Express middleware `requestLogger` yang mencatat setiap request.
- Informasi yang harus di-log: `method`, `url`, `status code` (setelah response dikirim), `response time` (dalam ms), `IP address`, `User-Agent`.
- Setup Winston logger dengan dua transport: `Console` (untuk development) dan `File` (menulis ke `logs/app.log`).
- Log harus menggunakan format JSON.
- Middleware harus di-apply secara global di semua route.

**Constraint:**
- Response time harus diukur dari awal request masuk hingga response selesai dikirim (gunakan `res.on('finish', ...)` pattern).
- Logger dikonfigurasi dari environment: jika `NODE_ENV=production`, Console transport tidak aktif.
- Tidak boleh menggunakan `console.log` di manapun dalam kode.

**Output Log yang Diharapkan (JSON):**
```json
{
  "level": "info",
  "method": "GET",
  "url": "/api/health",
  "statusCode": 200,
  "responseTime": "5ms",
  "ip": "127.0.0.1",
  "userAgent": "PostmanRuntime/7.32.0",
  "timestamp": "2024-01-15T10:00:00.000Z"
}
```

---

### Soal A-6: Basic Authentication Middleware

**Studi Kasus:**  
**NoteKeeper API** (aplikasi catatan) menggunakan token statis berbasis API Key untuk autentikasi sederhana antar service internal.

**Requirement Teknis:**
- Buat middleware `apiKeyAuth` yang membaca API key dari header `X-API-Key`.
- Daftar valid API key disimpan di environment variable `VALID_API_KEYS` (comma-separated string).
- Middleware harus melindungi semua route di bawah `/api/v1/*`.
- Route `GET /api/health` **tidak** perlu autentikasi.

**Constraint:**
- Jika header `X-API-Key` tidak ada, kembalikan HTTP `401`.
- Jika API key tidak valid, kembalikan HTTP `403`.
- Lakukan string comparison yang aman (constant-time comparison untuk mencegah timing attack) — Anda boleh menggunakan `crypto.timingSafeEqual`.
- Middleware harus bertipe `RequestHandler` dari Express.

**Output yang Diharapkan:**
```json
GET /api/v1/notes (tanpa X-API-Key) → HTTP 401
{ "success": false, "message": "API key is required" }

GET /api/v1/notes (X-API-Key salah) → HTTP 403
{ "success": false, "message": "Invalid API key" }
```

---

### Soal A-7: Prisma Schema & Basic Query

**Studi Kasus:**  
**LibraryMS** (sistem manajemen perpustakaan) membutuhkan lapisan data menggunakan Prisma ORM dengan MySQL.

**Requirement Teknis:**
- Definisikan Prisma schema untuk model `Book` dengan field: `id` (Int, autoincrement, primary key), `title` (String), `author` (String), `isbn` (String, unique), `publishedYear` (Int), `createdAt` (DateTime, default now), `updatedAt` (DateTime, updatedAt).
- Implementasikan `BookRepository` class dengan method:
  - `findAll(): Promise<Book[]>`
  - `findById(id: number): Promise<Book | null>`
  - `create(data: Prisma.BookCreateInput): Promise<Book>`
  - `update(id: number, data: Prisma.BookUpdateInput): Promise<Book>`
  - `delete(id: number): Promise<void>`

**Constraint:**
- Repository harus menerima `PrismaClient` melalui constructor injection (bukan import langsung).
- Semua method bersifat `async`.
- `findById` mengembalikan `null` jika tidak ditemukan, bukan melempar exception.
- Gunakan Prisma generated types, bukan definisikan tipe sendiri.

**Output yang Diharapkan:**
- Prisma schema yang valid dan dapat di-migrate.
- `BookRepository` class yang dapat diinstansiasi dan semua method-nya berfungsi.

---

### Soal A-8: Environment Variable & Configuration

**Studi Kasus:**  
Sebelum deploy ke production, **PayrollAPI** (sistem penggajian) memerlukan sistem konfigurasi yang aman dan terpusat agar tidak ada konfigurasi yang hardcoded.

**Requirement Teknis:**
- Buat modul `config/index.ts` yang membaca dan memvalidasi semua environment variable.
- Variable yang harus ada: `PORT` (number, default 3000), `NODE_ENV` (enum: 'development' | 'production' | 'test', default 'development'), `DATABASE_URL` (string, wajib ada), `JWT_SECRET` (string, wajib ada, minimal 32 karakter), `JWT_EXPIRES_IN` (string, default '7d').
- Jika variable wajib tidak ada, aplikasi **harus gagal start** dengan pesan error yang jelas (tidak silent fail).

**Constraint:**
- Gunakan Zod untuk memvalidasi environment variable.
- Hasil parsing harus bertipe kuat (tidak `string` untuk `PORT`, harus `number`).
- Export sebuah objek `config` yang immutable (`Object.freeze`).
- Sertakan contoh file `.env.example`.

**Output yang Diharapkan:**
- Aplikasi crash dengan pesan yang jelas saat `DATABASE_URL` tidak diset.
- `config.port` bertipe `number`, bukan `string`.

---

### Soal A-9: Error Handler Middleware

**Studi Kasus:**  
**SchedulerAPI** (sistem penjadwalan) sering mengembalikan error response yang tidak konsisten — kadang HTML, kadang JSON tanpa struktur yang jelas. Anda diminta menyeragamkan semua error response.

**Requirement Teknis:**
- Buat custom error class `AppError extends Error` dengan field tambahan: `statusCode` (number) dan `isOperational` (boolean).
- Buat subclass: `NotFoundError` (404), `ValidationError` (422), `UnauthorizedError` (401), `ForbiddenError` (403).
- Implementasikan global error handler middleware Express (4 parameter: `err, req, res, next`).
- Error handler harus menangani: `AppError` (operational), error Zod (`ZodError`), Prisma error (`PrismaClientKnownRequestError` — khususnya kode `P2025` untuk not found dan `P2002` untuk unique constraint), dan error tak terduga lainnya.

**Constraint:**
- Error operasional menampilkan pesan asli ke klien.
- Error non-operasional (programming error) hanya menampilkan `"Internal Server Error"` ke klien, detail di-log ke server.
- Di environment `test`, stack trace disertakan dalam response.

**Output yang Diharapkan:**
```json
// Prisma P2002 (unique constraint)
HTTP 409
{ "success": false, "message": "Resource already exists", "code": "CONFLICT" }

// AppError tidak terduga
HTTP 500
{ "success": false, "message": "Internal Server Error" }
```

---

### Soal A-10: Route Grouping & Versioning

**Studi Kasus:**  
**CatalogAPI** (katalog produk) akan segera merilis versi kedua API (`v2`) dengan perubahan breaking, sementara `v1` harus tetap berjalan untuk klien lama.

**Requirement Teknis:**
- Strukturkan routing dengan versioning: semua endpoint ada di prefix `/api/v1/` dan `/api/v2/`.
- `v1` memiliki endpoint: `GET /api/v1/products` (mengembalikan array of products).
- `v2` memiliki endpoint yang sama tetapi dengan response shape berbeda (menambahkan field `metadata` yang berisi `{ total, page, limit }`).
- Gunakan Express `Router` dan organisasikan file routing ke dalam folder `routes/v1/` dan `routes/v2/`.
- Buat sebuah `index.ts` di folder `routes/` yang me-register semua versioned router ke Express app.

**Constraint:**
- `app.ts` tidak boleh berisi definisi route secara langsung, semua route di-import.
- Setiap router file hanya boleh handle satu resource.
- Dokumentasikan perbedaan v1 dan v2 dalam komentar kode.

**Output yang Diharapkan:**
```json
GET /api/v1/products → Array biasa
[{ "id": "1", "name": "Laptop" }]

GET /api/v2/products → Dengan metadata
{
  "data": [{ "id": "1", "name": "Laptop" }],
  "metadata": { "total": 1, "page": 1, "limit": 10 }
}
```

---

---

# 📗 BAGIAN B — MEDIUM TO HARD
### Arsitektur, Validation, Error Handling, Middleware & Best Practices
**( 10 Soal × 3 Poin = 30 Poin )**

---

### Soal B-1: Layered Architecture — User Registration Flow

**Studi Kasus:**  
**TalentHub** (platform rekrutmen) membutuhkan sistem registrasi user yang terstruktur dengan pemisahan concern yang jelas antara layer Controller, Service, dan Repository.

**Requirement Teknis:**
Implementasikan full registration flow dengan arsitektur berlapis:
- **Controller** (`UserController`): Handle HTTP request/response, tidak ada logika bisnis.
- **Service** (`UserService`): Logika bisnis (validasi duplikasi email, hash password, dll).
- **Repository** (`UserRepository`): Akses database via Prisma, tidak ada logika bisnis.

Endpoint: `POST /api/v1/auth/register`

Request body yang harus divalidasi (Zod):
- `email` (valid email, unique)
- `password` (min 8 char, kompleksitas)
- `fullName` (string)
- `role` (enum: `'candidate'` | `'recruiter'`)

**Constraint:**
- Password harus di-hash dengan `bcrypt` (salt rounds: 12) **di Service layer**, bukan Controller.
- Controller tidak boleh mengimport Prisma secara langsung.
- Service tidak boleh mengimport Express `Request`/`Response`.
- Setiap layer berkomunikasi menggunakan DTO (Data Transfer Object) yang terdefinisi dengan baik.
- Response tidak boleh menyertakan field `password` (hash maupun plain).

**Output yang Diharapkan:**
```json
POST /api/v1/auth/register → HTTP 201
{
  "success": true,
  "data": {
    "id": "uuid",
    "email": "user@example.com",
    "fullName": "John Doe",
    "role": "candidate",
    "createdAt": "2024-01-15T10:00:00.000Z"
  }
}
```

---

### Soal B-2: JWT Authentication & Protected Routes

**Studi Kasus:**  
Lanjutan dari **TalentHub**. Setelah registrasi, user perlu dapat login dan mengakses resource yang dilindungi.

**Requirement Teknis:**
1. `POST /api/v1/auth/login` — Terima `email` & `password`, validasi, kembalikan access token dan refresh token.
2. `GET /api/v1/auth/me` — Endpoint protected, kembalikan data user yang sedang login.
3. `POST /api/v1/auth/refresh` — Terima refresh token, kembalikan access token baru.
4. `POST /api/v1/auth/logout` — Invalidasi refresh token.

**Constraint:**
- **Access token**: JWT, expires 15 menit, payload berisi `{ sub: userId, email, role }`.
- **Refresh token**: UUID v4 yang disimpan di database (model `RefreshToken`), expires 7 hari.
- Buat middleware `authenticate` yang mem-verify JWT dan attach `req.user` dengan tipe yang benar (extend Express `Request` interface via Declaration Merging).
- Middleware harus menangani token expired (`TokenExpiredError`) dan token invalid (`JsonWebTokenError`) dengan HTTP response yang berbeda.
- Refresh token harus di-rotate setiap kali digunakan (single-use refresh token).

**Output yang Diharapkan:**
```json
POST /api/v1/auth/login → HTTP 200
{
  "accessToken": "eyJ...",
  "refreshToken": "uuid-v4",
  "expiresIn": 900
}

GET /api/v1/auth/me (token expired) → HTTP 401
{ "success": false, "message": "Token has expired", "code": "TOKEN_EXPIRED" }
```

---

### Soal B-3: Pagination, Filtering & Sorting

**Studi Kasus:**  
**MarketplaceAPI** memiliki lebih dari 1 juta record produk. Endpoint `GET /api/v1/products` mulai sangat lambat karena mengembalikan semua data sekaligus.

**Requirement Teknis:**
- Implementasikan endpoint `GET /api/v1/products` dengan dukungan:
  - **Pagination**: query param `page` (default 1) dan `limit` (default 10, max 100).
  - **Filtering**: `category` (string, optional), `minPrice` (number, optional), `maxPrice` (number, optional), `inStock` (boolean, optional).
  - **Sorting**: `sortBy` (field name: `name` | `price` | `createdAt`, default `createdAt`) dan `sortOrder` (`asc` | `desc`, default `desc`).
  - **Search**: `search` (string, optional — full-text search di field `name` dan `description`).

**Constraint:**
- Semua query parameter harus divalidasi dengan Zod. Parameter yang tidak valid kembalikan HTTP 400.
- Query ke database harus dibangun secara dinamis berdasarkan filter yang diberikan (jangan buat kondisi untuk setiap kombinasi filter secara manual).
- Response harus menyertakan metadata paginasi: `total`, `page`, `limit`, `totalPages`, `hasNextPage`, `hasPrevPage`.
- Implementasikan di Prisma dengan menggunakan `where`, `orderBy`, `skip`, `take`.

**Output yang Diharapkan:**
```json
GET /api/v1/products?page=2&limit=5&category=electronics&minPrice=100&sortBy=price&sortOrder=asc

HTTP 200
{
  "success": true,
  "data": [...],
  "metadata": {
    "total": 47,
    "page": 2,
    "limit": 5,
    "totalPages": 10,
    "hasNextPage": true,
    "hasPrevPage": true
  }
}
```

---

### Soal B-4: File Upload & Validation

**Studi Kasus:**  
**ProfileService** (bagian dari platform HR) memungkinkan user mengupload foto profil dan dokumen CV.

**Requirement Teknis:**
- `POST /api/v1/users/:userId/avatar` — Upload foto profil (single file).
- `POST /api/v1/users/:userId/documents` — Upload dokumen (multiple files, max 5).
- Gunakan `multer` untuk handling multipart/form-data.

**Constraint:**
- **Foto profil**: hanya menerima `image/jpeg` dan `image/png`, ukuran maksimal **2MB**.
- **Dokumen**: hanya menerima `application/pdf`, ukuran per file maksimal **5MB**, total tidak boleh melebihi **20MB**.
- File harus disimpan dengan nama yang di-sanitize (replace nama asli dengan `{userId}-{timestamp}-{random}.{ext}`).
- Buat custom multer `fileFilter` dan `storage` yang bertipe kuat (tidak `any`).
- Jika user tidak ditemukan (validasi via middleware sebelum multer), kembalikan `404` sebelum proses upload.
- Sertakan field `url` pada response yang merupakan URL publik file yang dapat diakses.

**Output yang Diharapkan:**
```json
POST /api/v1/users/123/avatar (file > 2MB) → HTTP 413
{ "success": false, "message": "File size exceeds the 2MB limit" }

POST /api/v1/users/123/avatar (sukses) → HTTP 200
{
  "success": true,
  "data": {
    "url": "/uploads/avatars/123-1705312800000-abc123.jpg",
    "size": 245678,
    "mimetype": "image/jpeg"
  }
}
```

---

### Soal B-5: Transaction & Data Integrity

**Studi Kasus:**  
**OrderService** di **QuickMart** memproses pembuatan order. Saat order dibuat, sistem harus mengurangi stok produk secara atomik — jika satu langkah gagal, semua perubahan harus di-rollback.

**Requirement Teknis:**
Implementasikan `POST /api/v1/orders` yang:
1. Validasi semua item order (produk ada, stok cukup).
2. Buat record `Order` dengan status `PENDING`.
3. Buat multiple `OrderItem` terkait.
4. Kurangi `stock` setiap produk yang dipesan.
5. Semua langkah 2-4 harus dalam **satu database transaction**.

Model yang dibutuhkan: `Order` (`id`, `userId`, `totalAmount`, `status`), `OrderItem` (`id`, `orderId`, `productId`, `quantity`, `price`), `Product` (`id`, `name`, `price`, `stock`).

**Constraint:**
- Gunakan `prisma.$transaction()`.
- Jika stok tidak cukup untuk salah satu item, **seluruh order harus gagal** (rollback) dengan pesan yang menyebutkan produk mana yang kehabisan stok.
- Gunakan **optimistic locking** atau **select for update** untuk mencegah race condition pada pengurangan stok.
- Total amount di-kalkulasi di server, bukan dari client.

**Output yang Diharapkan:**
```json
POST /api/v1/orders (stok tidak cukup) → HTTP 409
{
  "success": false,
  "message": "Insufficient stock for product 'Wireless Headphones' (requested: 3, available: 1)"
}
```

---

### Soal B-6: Role-Based Access Control (RBAC)

**Studi Kasus:**  
**AdminPanel** di **TalentHub** membutuhkan sistem kontrol akses berbasis role, di mana berbagai endpoint hanya bisa diakses oleh role tertentu.

**Requirement Teknis:**
- Definisikan enum `Role`: `SUPER_ADMIN`, `ADMIN`, `RECRUITER`, `CANDIDATE`.
- Buat middleware `authorize(...roles: Role[])` yang digunakan setelah middleware `authenticate`.
- Implementasikan permission matrix berikut:
  - `DELETE /api/v1/users/:id` — Hanya `SUPER_ADMIN`.
  - `GET /api/v1/users` (list all) — `SUPER_ADMIN` dan `ADMIN`.
  - `PUT /api/v1/users/:id` — User itu sendiri (`req.user.id === req.params.id`) ATAU `SUPER_ADMIN`.
  - `GET /api/v1/jobs` — Semua role yang terautentikasi.

**Constraint:**
- Middleware `authorize` harus bersifat reusable dan terpisah dari logika bisnis.
- "User bisa edit dirinya sendiri" adalah kasus khusus — implementasikan sebagai middleware terpisah `authorizeOwnerOrAdmin`.
- Hindari pengecekan role secara hardcoded di dalam Controller atau Service.
- Gunakan TypeScript function overloading atau generics bila perlu untuk type safety middleware.

**Output yang Diharapkan:**
```json
DELETE /api/v1/users/123 (role: RECRUITER) → HTTP 403
{ "success": false, "message": "You do not have permission to perform this action" }
```

---

### Soal B-7: Request Rate Limiting

**Studi Kasus:**  
Endpoint login di **BankingAPI** sedang diserang dengan brute-force attack. Tim security meminta rate limiting yang berbeda untuk endpoint sensitif vs endpoint umum.

**Requirement Teknis:**
- Gunakan package `express-rate-limit`.
- Konfigurasi tiga level rate limiter:
  - **Global**: 100 request per 15 menit per IP, berlaku untuk semua route.
  - **Auth Sensitive** (login, forgot password): 5 request per 15 menit per IP.
  - **API** (endpoint terautentikasi): 1000 request per 1 jam per user ID (bukan IP).

**Constraint:**
- Rate limiter berbasis user ID harus membaca dari `req.user.id` yang di-attach oleh middleware `authenticate`.
- Saat limit terlampaui, kembalikan HTTP `429` dengan header `Retry-After`.
- Response body harus konsisten dengan format error standar API.
- Konfigurasikan `skip` function agar route `GET /api/health` tidak terkena rate limiting.

**Output yang Diharapkan:**
```json
POST /api/v1/auth/login (melebihi 5x per 15 menit) → HTTP 429
{
  "success": false,
  "message": "Too many login attempts. Please try again after 14 minutes."
}
// Header: Retry-After: 840
```

---

### Soal B-8: Data Serialization & Response Transformer

**Studi Kasus:**  
**HealthRecordAPI** memiliki model database dengan nama field menggunakan `snake_case` (sesuai konvensi database), namun klien API mengharapkan `camelCase`. Selain itu, beberapa field sensitif harus disembunyikan.

**Requirement Teknis:**
- Model Prisma `patient_record` memiliki field: `patient_id`, `full_name`, `date_of_birth`, `blood_type`, `internal_notes` (sensitif), `created_at`, `updated_at`.
- Buat sebuah `Transformer` class atau utility function yang:
  - Mengkonversi semua key dari `snake_case` ke `camelCase` secara rekursif (termasuk nested object dan array).
  - Menghapus field `internalNotes` dari response.
  - Memformat `dateOfBirth` menjadi `YYYY-MM-DD` (hanya tanggal, tanpa waktu).

**Constraint:**
- Transformasi harus **generic** — dapat digunakan untuk model apapun, bukan hanya `patient_record`.
- Field yang disembunyikan harus dikonfigurasi per resource, bukan hardcoded dalam transformer generic.
- Buat TypeScript utility type `Transformed<T, Omitted extends keyof T>` untuk merepresentasikan hasil transformasi pada type level.
- Tidak boleh menggunakan `any`.

**Output yang Diharapkan:**
```json
// Input dari Prisma:
{ "patient_id": "1", "full_name": "John", "internal_notes": "...", "created_at": "..." }

// Output Response:
{ "patientId": "1", "fullName": "John", "createdAt": "..." }
```

---

### Soal B-9: Async Error Propagation & Custom Wrapper

**Studi Kasus:**  
Developer junior di **LogisticsAPI** sering lupa menambahkan `try-catch` pada async route handler, menyebabkan unhandled promise rejection yang meng-crash server.

**Requirement Teknis:**
- Buat higher-order function `asyncHandler` yang membungkus async route handler dan otomatis menangkap error, lalu meneruskannya ke `next(error)`.
- Implementasikan versi yang menggunakan tipe generik agar tidak kehilangan type safety pada `req.params`, `req.query`, dan `req.body`.
- Demonstrasikan penggunaannya pada minimal 3 endpoint yang berbeda, termasuk satu endpoint yang sengaja melempar error.

**Constraint:**
- `asyncHandler` harus dapat digunakan dengan Express middleware signature yang lengkap.
- Tipe return `asyncHandler` harus tetap berupa `RequestHandler` yang kompatibel dengan Express.
- Buat juga `asyncMiddleware` untuk wrapping middleware (bukan hanya route handler).

**Output yang Diharapkan:**
```typescript
// Penggunaan tanpa asyncHandler (berbahaya):
router.get('/products', async (req, res, next) => {
  // Jika throw error, tidak tertangani
});

// Dengan asyncHandler (aman):
router.get('/products', asyncHandler(async (req, res) => {
  // Error apapun otomatis diteruskan ke global error handler
}));
```

---

### Soal B-10: API Documentation dengan OpenAPI/Swagger

**Studi Kasus:**  
**CRMApi** (Customer Relationship Management) akan di-integrate oleh tim frontend dan tim mobile secara bersamaan. Kedua tim membutuhkan dokumentasi API yang akurat dan selalu up-to-date.

**Requirement Teknis:**
- Setup `swagger-ui-express` dan `swagger-jsdoc` untuk membuat dokumentasi interaktif.
- Dokumentasikan minimal **3 endpoint** berikut secara lengkap:
  - `POST /api/v1/customers` — Create customer.
  - `GET /api/v1/customers` — List customers dengan pagination.
  - `GET /api/v1/customers/:id` — Get customer by ID.
- Untuk setiap endpoint, dokumentasikan: request body/params/query schema, semua possible response (200/201/400/401/404/422/500), dan security requirement (Bearer token).

**Constraint:**
- Definisikan reusable schema component untuk `Customer`, `PaginationMetadata`, `ErrorResponse`, dan `SuccessResponse<T>` (meskipun generics di OpenAPI memiliki keterbatasan, gunakan `allOf` / `oneOf` untuk mendekatinya).
- Swagger UI harus dapat diakses di `/api/docs`.
- Di environment `production`, endpoint `/api/docs` harus **dinonaktifkan** atau dilindungi dengan basic auth.
- Sertakan informasi versi API, contact, dan license di header OpenAPI spec.

**Output yang Diharapkan:**
- Swagger UI dapat diakses dan semua endpoint terdokumentasi lengkap.
- Semua schema component dapat di-referensi antar endpoint.

---

---

# 📕 BAGIAN C — HARD TO ADVANCED
### Clean Architecture, Scalability, Security, Advanced Typing & Production-Level API Engineering
**( 10 Soal × 5 Poin = 50 Poin )**

---

### Soal C-1: Full Clean Architecture — Payment Service

**Studi Kasus:**  
**PayCore** adalah payment gateway startup yang sedang membangun core payment service. Arsitektur harus sangat fleksibel karena payment provider (Stripe, Midtrans, dll) bisa berganti sewaktu-waktu.

**Requirement Teknis:**
Implementasikan `POST /api/v1/payments/charge` dengan **Clean Architecture** penuh:

- **Domain Layer**: `Payment` entity dengan value objects (`Money`, `PaymentStatus`), domain event (`PaymentCharged`), dan repository interface (`IPaymentRepository`).
- **Application Layer**: `ChargePaymentUseCase` yang mengimplementasikan use case pattern, dengan interface `IPaymentGateway`.
- **Infrastructure Layer**: Implementasi konkret `PrismaPaymentRepository` dan `StripePaymentGateway` (mock boleh menggunakan class stub).
- **Presentation Layer**: Express controller yang tipis, hanya memanggil use case.

**Constraint:**
- Dependency mengalir ke dalam (Presentation → Application → Domain), tidak boleh terbalik. Domain layer tidak boleh mengimport apapun dari layer luar.
- Gunakan **Dependency Injection** — use case menerima dependency via constructor, bukan import langsung.
- `IPaymentGateway` harus mudah di-swap (Strategy pattern). Implementasikan juga `MidtransPaymentGateway` stub.
- Semua domain logic (validasi jumlah, cek duplikasi, dll) berada di domain layer.
- Tulis **unit test** untuk `ChargePaymentUseCase` menggunakan mock `IPaymentGateway` (Jest).

**Output yang Diharapkan:**
- Struktur folder yang mencerminkan clean architecture.
- Unit test yang tidak menyentuh database atau HTTP.
- Kemampuan mengganti provider hanya dengan mengubah satu baris konfigurasi DI.

---

### Soal C-2: Generic Repository Pattern dengan Prisma

**Studi Kasus:**  
**DataPlatform** memiliki 20+ model database. Developer terus menduplikasi kode CRUD yang sama untuk setiap model. Anda diminta membuat generic repository yang dapat digunakan kembali.

**Requirement Teknis:**
Implementasikan `GenericRepository<T, CreateInput, UpdateInput>` yang:
- `findById(id: string | number): Promise<T | null>`
- `findAll(options?: FindAllOptions<T>): Promise<{ data: T[]; total: number }>`
- `create(data: CreateInput): Promise<T>`
- `update(id: string | number, data: UpdateInput): Promise<T>`
- `delete(id: string | number): Promise<void>`
- `findOne(where: Partial<T>): Promise<T | null>`

**Constraint:**
- `FindAllOptions<T>` harus mendukung: `where`, `orderBy`, `skip`, `take` yang type-safe sesuai field yang ada di `T`.
- Generic harus sepenuhnya type-safe — tidak ada casting dengan `as`, tidak ada `any`.
- Manfaatkan Prisma's delegate pattern untuk membuat generic ini bekerja dengan model apapun: repository harus menerima Prisma delegate sebagai parameter constructor (misal `prisma.user`, `prisma.product`).
- Extend `GenericRepository` untuk membuat `UserRepository` yang menambahkan method `findByEmail(email: string): Promise<User | null>`.
- Demonstrasikan bahwa `UserRepository` **tidak perlu** mendefinisikan ulang `findAll`, `create`, dll.

**Output yang Diharapkan:**
```typescript
// Penggunaan:
const userRepo = new UserRepository(prisma.user);
const productRepo = new GenericRepository(prisma.product);

// Type-safe, auto-complete bekerja:
await userRepo.findByEmail("user@test.com"); // OK
await productRepo.findByEmail("..."); // TypeScript Error
```

---

### Soal C-3: Event-Driven Architecture dengan Event Emitter

**Studi Kasus:**  
**CommerceCore** memiliki masalah coupling yang tinggi: `OrderService` langsung memanggil `EmailService`, `InventoryService`, dan `AnalyticsService` setelah order dibuat, membuat kode sulit di-test dan di-maintain.

**Requirement Teknis:**
Refaktor arsitektur menggunakan **Domain Events** dan **Event Bus**:
- Buat `EventBus` class (atau interface + implementasi) yang mendukung: `publish(event: DomainEvent)`, `subscribe(eventType: string, handler: EventHandler)`, `unsubscribe(eventType: string, handler: EventHandler)`.
- Buat domain events: `OrderCreatedEvent`, `OrderCancelledEvent`, `PaymentReceivedEvent` — setiap event membawa payload yang relevan.
- `OrderService` hanya publish event, tidak peduli siapa yang mendengarkan.
- Buat event handlers: `SendOrderConfirmationEmailHandler`, `DecrementInventoryHandler`, `TrackOrderAnalyticsHandler`.

**Constraint:**
- `EventBus` harus **type-safe**: `subscribe` harus tahu tipe payload dari event yang di-subscribe menggunakan generics dan conditional types.
- Implementasikan **async event handling** — handler dijalankan secara asinkron (tidak blocking request/response cycle).
- Event handler yang gagal tidak boleh menyebabkan event handler lain gagal (isolated failure).
- Tulis unit test yang memverifikasi bahwa `OrderService.createOrder()` mempublish `OrderCreatedEvent` dengan payload yang benar, tanpa mengeksekusi handler secara nyata.

**Output yang Diharapkan:**
```typescript
// Type-safe subscription:
eventBus.subscribe(OrderCreatedEvent, (event: OrderCreatedEvent) => {
  // TypeScript tahu event.payload berisi { orderId, userId, totalAmount }
});
```

---

### Soal C-4: Advanced TypeScript — Conditional Types & Template Literal Types

**Studi Kasus:**  
**APIBuilder** adalah internal framework **DataPlatform** yang membutuhkan sistem typing yang canggih untuk memastikan seluruh API memiliki kontrak yang konsisten pada compile time.

**Requirement Teknis:**
Implementasikan utilitas typing berikut:
1. `RouteConfig<Method, Path, Params, Query, Body, Response>` — tipe yang merepresentasikan satu route secara lengkap.
2. `ExtractParams<Path extends string>` — conditional type yang mengekstrak parameter dinamis dari path string. Contoh: `ExtractParams<'/users/:userId/posts/:postId'>` harus menghasilkan `{ userId: string; postId: string }`.
3. `ApiContract` — sebuah object type yang memetakan `"METHOD /path"` ke definisi request/response-nya menggunakan template literal types.
4. `TypedRequestHandler<Route extends RouteConfig>` — handler type yang secara otomatis memberikan tipe yang benar untuk `req.params`, `req.query`, `req.body`, dan return type.

**Constraint:**
- Tidak ada `any`, tidak ada type assertion (`as`), kecuali di satu titik "escape hatch" yang terdokumentasi jelas dengan komentar alasannya.
- `ExtractParams` harus bekerja secara rekursif untuk path dengan banyak parameter.
- Sertakan minimal 5 unit test TypeScript (menggunakan `tsd` atau `expect-type`) yang memverifikasi tipe-tipe tersebut pada compile time.

**Output yang Diharapkan:**
```typescript
type Params = ExtractParams<'/users/:userId/orders/:orderId'>;
// Result: { userId: string; orderId: string }

// Compile error jika handler mengakses field yang tidak ada di params:
const handler: TypedRequestHandler<UserRoute> = async (req, res) => {
  req.params.nonExistentField; // TypeScript Error!
};
```

---

### Soal C-5: Security Hardening — OWASP Top 10 Mitigation

**Studi Kasus:**  
**SecureBank API** akan diaudit oleh tim security sebelum go-live. Anda diminta mengimplementasikan mitigasi untuk setidaknya 5 vulnerability dari OWASP Top 10 secara langsung dalam kode.

**Requirement Teknis:**
Implementasikan security hardening berikut dan **jelaskan dalam komentar kode** vulnerability apa yang dimitigasi:

1. **SQL Injection Prevention**: Demonstrasikan perbedaan antara query yang vulnerable dan yang aman menggunakan Prisma (parameterized query vs raw query yang salah).
2. **XSS Prevention**: Implementasikan response header middleware dengan `helmet.js` dan sanitasi input string dengan `xss` atau `DOMPurify` (node version).
3. **CSRF Protection**: Implementasikan double-submit cookie pattern atau synchronizer token pattern untuk endpoint yang mengubah state.
4. **Sensitive Data Exposure**: Buat utility yang memastikan field sensitif (password, token, card number) tidak pernah masuk ke log atau response — gunakan TypeScript `branded types` untuk menandai data sensitif.
5. **Broken Authentication**: Implementasikan account lockout setelah N kali login gagal (simpan attempt counter di database atau Redis mock).
6. **Mass Assignment Protection**: Buat utility `pickAllowedFields<T, K extends keyof T>(obj: unknown, allowedKeys: K[]): Pick<T, K>` yang mencegah user mengirim field yang tidak diizinkan.

**Constraint:**
- Setiap mitigasi harus menyertakan komentar yang menjelaskan: apa vulnerability-nya, bagaimana eksploitasinya, dan bagaimana implementasi ini mencegahnya.
- `BrandedType` untuk data sensitif harus membuat TypeScript error jika data sensitif di-serialize langsung ke JSON response.

**Output yang Diharapkan:**
- Kode yang terstruktur dengan test untuk setiap mitigasi.
- TypeScript error yang informatif ketika aturan dilanggar.

---

### Soal C-6: Caching Layer dengan Strategy Pattern

**Studi Kasus:**  
**ProductCatalogAPI** mengalami bottleneck database karena `GET /api/v1/products/:id` dipanggil jutaan kali per hari, padahal data produk jarang berubah.

**Requirement Teknis:**
Implementasikan caching layer yang transparan menggunakan **Strategy Pattern**:
- `ICacheStrategy` interface dengan method: `get<T>(key: string): Promise<T | null>`, `set<T>(key: string, value: T, ttl?: number): Promise<void>`, `delete(key: string): Promise<void>`, `flush(): Promise<void>`.
- `InMemoryCacheStrategy` — implementasi menggunakan `Map` dengan TTL support.
- `RedisCacheStrategy` — implementasi menggunakan `ioredis` (boleh stub jika Redis tidak tersedia).
- `CacheService` yang menerima strategy via DI dan mengekspos method `getOrSet<T>(key: string, factory: () => Promise<T>, ttl?: number): Promise<T>`.

**Constraint:**
- `getOrSet` harus mengimplementasikan **Cache-Aside** pattern: cek cache → jika miss, panggil factory, simpan hasilnya.
- Cache key harus di-generate secara konsisten — buat `CacheKeyBuilder` utility.
- Saat produk di-update atau di-delete, cache yang relevan harus di-invalidasi (cache invalidation).
- Implementasikan **cache stampede protection** (juga dikenal sebagai dog-piling prevention) menggunakan promise coalescing: jika banyak request datang bersamaan untuk key yang sama saat cache miss, hanya satu factory call yang dieksekusi.
- Tulis unit test untuk cache stampede protection.

**Output yang Diharapkan:**
```typescript
// Penggunaan:
const product = await cacheService.getOrSet(
  CacheKeyBuilder.product(productId),
  () => productRepository.findById(productId),
  3600 // TTL: 1 jam
);
```

---

### Soal C-7: API Versioning Strategy & Backward Compatibility

**Studi Kasus:**  
**PublicAPI** dari **FinanceHub** sudah digunakan oleh 500+ external developer. Tim perlu merilis `v2` dengan breaking changes sambil memastikan `v1` tetap berjalan minimal 12 bulan lagi.

**Requirement Teknis:**
Implementasikan strategi versioning yang komprehensif:
1. Dukung tiga metode versioning secara bersamaan: **URL Path** (`/api/v1/`, `/api/v2/`), **Header** (`Accept-Version: 2`), dan **Query Param** (`?api-version=2`). URL path mengambil prioritas tertinggi.
2. Buat middleware `apiVersionResolver` yang menentukan versi dari salah satu dari tiga sumber di atas.
3. Implementasikan **response transformer** yang dapat mengkonversi response `v2` ke format `v1` untuk backward compatibility (versioned response adapter).
4. Buat **deprecation warning system**: endpoint `v1` harus menyertakan response header `Deprecation: true` dan `Sunset: {date}`.

**Constraint:**
- Versi disimpan di `req.apiVersion` dengan tipe kuat (`1 | 2`, bukan `number` atau `string`).
- Response adapter harus diimplementasikan sebagai middleware yang dapat dikonfigurasi per route.
- Buat `VersionedRoute` decorator atau utility function yang memetakan route handler ke versi tertentu secara deklaratif.
- Sertakan unit test yang memverifikasi bahwa request `v1` menerima response `v1` meskipun handler internal menggunakan `v2` format.

**Output yang Diharapkan:**
```
GET /api/v1/accounts → Response format v1 + Header: Deprecation: true
GET /api/v2/accounts → Response format v2
GET /api/accounts (Header: Accept-Version: 2) → Response format v2
```

---

### Soal C-8: Observability — Distributed Tracing & Metrics

**Studi Kasus:**  
**MicroServicesHub** menjalankan 10+ microservice. Saat terjadi latency spike, tim tidak bisa melacak request antar service karena tidak ada tracing yang konsisten.

**Requirement Teknis:**
Implementasikan observability layer untuk satu service:
1. **Distributed Tracing**: Buat middleware yang membuat atau meneruskan `X-Trace-ID` (UUID v4) dan `X-Span-ID` untuk setiap request. Semua log harus menyertakan `traceId` dan `spanId`.
2. **Metrics Collection**: Implementasikan sederhana metrics collector yang mencatat: `http_requests_total` (counter, di-label oleh method, path, status), `http_request_duration_ms` (histogram dengan buckets), `active_connections` (gauge).
3. **Health Check Endpoint** yang komprehensif: `GET /api/health/detailed` yang memeriksa dan melaporkan status: database connectivity, memory usage, uptime, versi aplikasi.
4. **Metrics Endpoint**: `GET /api/metrics` dalam format Prometheus-compatible plain text.

**Constraint:**
- `traceId` harus dipropagasikan ke semua downstream service calls (tambahkan ke axios/fetch headers jika melakukan HTTP call ke service lain).
- Metrics harus thread-safe (mengingat Node.js event loop, pertimbangkan atomic operations).
- Health check harus memiliki timeout: jika database tidak merespons dalam 3 detik, status harus `DEGRADED` bukan hang.
- Buat TypeScript type untuk format response health check (`HealthStatus`, `ComponentHealth`).

**Output yang Diharapkan:**
```
GET /api/metrics
# TYPE http_requests_total counter
http_requests_total{method="GET",path="/api/products",status="200"} 1523
http_requests_total{method="POST",path="/api/orders",status="201"} 87

GET /api/health/detailed → HTTP 200 (atau 503 jika degraded)
{
  "status": "HEALTHY",
  "components": {
    "database": { "status": "UP", "responseTime": "12ms" },
    "memory": { "status": "UP", "used": "256MB", "total": "1GB" }
  }
}
```

---

### Soal C-9: Idempotency & Exactly-Once Processing

**Studi Kasus:**  
**PaymentAPI** di **FinPay** sering menerima duplicate request karena network timeout di sisi klien yang otomatis melakukan retry. Ini menyebabkan user di-charge dua kali untuk satu transaksi.

**Requirement Teknis:**
Implementasikan **Idempotency Key** pattern:
1. Klien mengirim header `Idempotency-Key: <uuid>` pada setiap mutating request (`POST`, `PUT`, `PATCH`).
2. Server menyimpan `(idempotencyKey, userId)` beserta response yang pernah dikirim.
3. Jika request yang sama (key + user yang sama) diterima lagi, server langsung mengembalikan cached response tanpa mengeksekusi ulang logika bisnis.
4. Idempotency record kadaluarsa setelah 24 jam.

**Constraint:**
- Simpan idempotency record di database (model `IdempotencyRecord` dengan field: `key`, `userId`, `requestPath`, `requestHash`, `response`, `statusCode`, `createdAt`).
- `requestHash` adalah hash dari request body menggunakan SHA-256 (untuk mendeteksi jika key sama tapi body berbeda — kembalikan HTTP 422 dalam kasus ini).
- Implementasikan sebagai middleware yang transparan terhadap route handler.
- Handle **concurrent requests** dengan key yang sama menggunakan database locking (Prisma `upsert` dengan unique constraint atau SELECT FOR UPDATE).
- Endpoint yang idempotent secara natural (`GET`, `DELETE`) tidak memerlukan idempotency key.

**Output yang Diharapkan:**
```json
// Request pertama (normal execution):
POST /api/v1/payments/charge
Idempotency-Key: abc-123
→ HTTP 201, body: { "paymentId": "pay_xyz", "status": "SUCCESS" }

// Request duplikat (cached response):
POST /api/v1/payments/charge
Idempotency-Key: abc-123
→ HTTP 201, body: { "paymentId": "pay_xyz", "status": "SUCCESS" }
// Header: Idempotent-Replayed: true
```

---

### Soal C-10: Production-Ready API — End-to-End Integration

**Studi Kasus:**  
Ini adalah soal capstone. Anda diminta membangun **mini-core** dari sebuah **SaaS Multi-Tenant API** — sebuah platform yang melayani banyak "tenant" (organisasi/perusahaan), di mana setiap tenant memiliki data yang terisolasi.

**Requirement Teknis:**
Bangun API minimal dengan fitur-fitur berikut yang terintegrasi:

**Multi-tenancy:**
- Setiap request harus menyertakan `X-Tenant-ID` header.
- Middleware `tenantResolver` memvalidasi tenant ID dan mengattach informasi tenant ke `req.tenant`.
- Semua query database harus secara otomatis di-scope ke `tenantId` aktif — implementasikan dengan Prisma middleware (`prisma.$use(...)`) untuk memastikan **tidak ada data leakage antar tenant**.

**Authentication per Tenant:**
- JWT payload menyertakan `tenantId`. Middleware `authenticate` memverifikasi bahwa `req.tenant.id === token.tenantId`.

**Feature Flag System:**
- Model `FeatureFlag` (`tenantId`, `featureName`, `enabled`, `config`).
- Middleware `requireFeature(featureName: string)` yang mengecek apakah tenant memiliki feature tersebut aktif. Jika tidak, kembalikan HTTP `403` dengan pesan yang informatif.
- Feature flag di-cache per tenant (gunakan cache dari Soal C-6).

**Audit Log:**
- Setiap mutating request (`POST`, `PUT`, `PATCH`, `DELETE`) secara otomatis membuat record `AuditLog` (`tenantId`, `userId`, `action`, `resource`, `resourceId`, `oldValue`, `newValue`, `ip`, `timestamp`) tanpa developer perlu menulisnya secara manual di setiap handler.
- Implementasikan sebagai middleware post-processing.

**Constraint:**
- Prisma middleware untuk tenant scoping harus bekerja secara **transparan** — developer tidak perlu menambahkan `where: { tenantId }` secara manual ke setiap query.
- Kode harus mencakup type augmentation Express `Request` untuk `req.tenant` dan `req.user` dengan tipe yang kuat.
- Sertakan **integration test** (menggunakan Supertest) yang mensimulasikan: request dari Tenant A tidak bisa melihat data Tenant B, meskipun tanpa filter eksplisit di query.
- Dokumentasikan arsitektur dalam bentuk komentar di file `README.md` mini (sebagai bagian dari jawaban).

**Output yang Diharapkan:**
- Multi-tenant isolation yang dibuktikan dengan integration test.
- Zero data leakage antar tenant.
- Audit log yang terisi otomatis.
- Feature flag yang dapat diaktifkan/nonaktifkan per tenant.

---

---

## 📎 LAMPIRAN

### Daftar Package yang Diizinkan

| Package | Versi Minimum | Kegunaan |
|---|---|---|
| `express` | ^4.18 | HTTP Framework |
| `typescript` | ^5.0 | Compiler |
| `zod` | ^3.22 | Validation |
| `prisma` + `@prisma/client` | ^5.0 | ORM |
| `bcrypt` | ^5.1 | Password hashing |
| `jsonwebtoken` | ^9.0 | JWT |
| `uuid` | ^9.0 | UUID generation |
| `winston` | ^3.11 | Logging |
| `multer` | ^1.4 | File upload |
| `helmet` | ^7.0 | Security headers |
| `express-rate-limit` | ^7.0 | Rate limiting |
| `swagger-ui-express` + `swagger-jsdoc` | latest | API Docs |
| `ioredis` | ^5.3 | Redis client |
| `jest` + `supertest` | latest | Testing |

### Struktur Folder yang Direkomendasikan

```
src/
├── config/
├── domain/
│   ├── entities/
│   ├── value-objects/
│   ├── events/
│   └── interfaces/
├── application/
│   ├── use-cases/
│   └── dtos/
├── infrastructure/
│   ├── database/
│   ├── cache/
│   └── external/
├── presentation/
│   ├── controllers/
│   ├── middlewares/
│   └── routes/
├── shared/
│   ├── errors/
│   ├── types/
│   └── utils/
└── main.ts
```

---

*Selamat mengerjakan. Tunjukkan kemampuan terbaik Anda!*

---
*Dokumen ini dibuat untuk keperluan ujian akademik. Dilarang menyebarluaskan tanpa izin dosen pengampu.*