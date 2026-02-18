# UAS — TypeScript RESTful API

**File:** `UAS-Typescript-RESTful-API.md`
**Dosen Pengampu:** (Anda sebagai pengampu mata kuliah)
**Referensi wajib:** TypeScript RESTful API. Materi kursus (PDF) tersedia untuk rujukan selama ujian. 

---

## Header ujian

* **Nama Mahasiswa:** Jordan "Jowjo" Theovandy
* **Mata kuliah:** TypeScript RESTful API
* **Durasi:** 180 menit (3 jam)
* **Format:** Open-book, open-internet; pengerjaan mandiri individual. Semua jawaban berupa *code submission* (repository Git).
* **Ketentuan pengumpulan:**

  * Buat repositori publik/private (link dikumpulkan) berisi kode TypeScript yang berjalan.
  * Wajib sertakan: `README.md` (petunjuk install & run), `Dockerfile` (atau `docker-compose.yml` untuk dependensi), skrip migrasi database, skrip seed (jika perlu), file `.env.example`, dan koleksi Postman / OpenAPI 3.0 spec.
  * Semua endpoint harus dapat diuji otomatis melalui test suite (Jest + Supertest). Sertakan perintah untuk menjalankan test.
  * Minimal Node.js LTS (>=18), TypeScript (>=4.9). Boleh menggunakan framework Express, Fastify, atau NestJS, dan ORM pilihan (Prisma, TypeORM, Sequelize), namun semua keputusan harus dijelaskan di `README.md`.
* **Aturan teknis pengerjaan:**

  * Kode harus ditulis dalam TypeScript; no plain JS solutions.
  * Kode harus termasuk unit test dan integration test; coverage minimum 80% untuk bagian backend logic (bukan untuk vendor libs).
  * Semua migrasi harus dapat dijalankan lewat CLI (mis. `npm run migrate`).
  * Sistem harus menangani error dengan standar HTTP yang benar, validasi input menggunakan library (mis. `zod` / `joi` / `class-validator`).
  * Semua endpoint harus terdokumentasi (OpenAPI/Swagger atau Postman).
* **Deliverables per soal (jika tidak dinyatakan lain):** source code, test suite yang lulus, README dengan langkah reproduksi, contoh request/response (Postman/OpenAPI), dan catatan keputusan arsitektural singkat.

---

## Kriteria Penilaian (total 100 poin)

* **Fungsionalitas & Kebenaran output:** 40 pts
* **Test coverage & kualitas test (unit + integration):** 20 pts
* **Keamanan & Validasi input:** 10 pts
* **Arsitektur, modularitas, dan best practices (error handling, env, logging):** 10 pts
* **Dokumentasi & deliverables (README, OpenAPI/Postman, migrasi):** 10 pts
* **Perf & non-func req (performance, idempotency, concurrency controls sesuai soal):** 10 pts

---

# Instruksi format soal

* Soal berbasis *coding* — implementasi nyata yang bisa dijalankan dan diuji. **Tidak ada jawaban tertulis.**
* Untuk setiap soal: baca studi kasus, implementasikan sesuai requirement teknis, patuhi constraint, dan pastikan output sesuai spesifikasi.
* Jika soal meminta performa (RPS, latensi), sertakan skrip benchmark sederhana (mis. `k6` atau `autocannon`) dan file penjelasan hasil.
* Nama branch pengumpulan: `uas/typescript-rest-api`. Commit akhir harus berisi tag `uas-final`.

---

# Bagian A — Easy → Medium (10 soal)

> Fokus: CRUD solid, validasi, autentikasi dasar, pagination, file upload sederhana, logging.

### A1 — Auth basic & user profile (Easy)

**Studi kasus:** Layanan `auth-service` untuk aplikasi kontak.

**Requirement teknis:**

* Endpoint: `POST /api/v1/auth/register`, `POST /api/v1/auth/login`, `GET /api/v1/auth/me`.
* Simpan user: `username`, `password` (hash bcrypt), `name`.
* JWT Access Token dengan expiry 15 menit (HS256) dan signing secret dari env.
* `GET /me` harus memverifikasi token.

**Constraint:**

* No plain text passwords. Hash rounds >=10.
* Validasi input ketat (username email-like, password min 8).

**Expected output:** contoh JSON responses untuk register/login/me; test harus menyertakan flow register→login→akses `/me`.

---

### A2 — Contacts CRUD with pagination (Easy)

**Studi kasus:** Contact management untuk pengguna ter-autentikasi.

**Requirement teknis:**

* Endpoints `POST /api/v1/contacts`, `GET /api/v1/contacts`, `GET /api/v1/contacts/:id`, `PUT /api/v1/contacts/:id`, `DELETE /api/v1/contacts/:id`.
* `GET /contacts` mendukung pagination `?page=&limit=` dan sorting `?sort=createdAt:desc`. Default `limit=20`, max `limit=100`.

**Constraint:**

* Setiap contact terkait `userId` pemilik; tidak boleh mengakses contact milik user lain.

**Expected output:** sample paginated response `{ data: [...], meta: { page, limit, total } }`. Sertakan integration tests untuk akses ter-authorize dan unauthorized.

---

### A3 — Search contacts by email/phone (Easy)

**Studi kasus:** Implementasikan endpoint pencarian.

**Requirement teknis:**

* `GET /api/v1/contacts/search?q=`; harus mencari pada `firstName`, `lastName`, `email`, `phone` (case-insensitive).
* Hasil ter-rank berdasarkan relevansi sederhana (exact match > prefix > contains).

**Constraint:** harus mengembalikan maksimum 50 hasil.

**Expected output:** contoh request/response yang menunjukkan ranking.

---

### A4 — Address sub-resource (Easy)

**Studi kasus:** Setiap contact dapat memiliki beberapa address.

**Requirement teknis:**

* Endpoints: `POST /api/v1/contacts/:contactId/addresses`, `GET /.../addresses`, `PUT`, `DELETE`.
* Data address: `street, city, province, country, postalCode`. Postal code harus numerik 5 digit.

**Constraint:** Validasi postal code dan ownership checks.

**Expected output:** tests yang menambah, membaca, mengubah, menghapus address.

---

### A5 — Input validation & error standardization (Easy)

**Studi kasus:** Konsistenkan error response di seluruh API.

**Requirement teknis:**

* Error body format wajib: `{ status: 'error'|'fail', code: string, message: string, details?: any }`.
* Semua validasi input harus menghasilkan `400` dengan `code: 'VALIDATION_ERROR'`.

**Constraint:** Implementasi harus memakai middleware/pattern terpusat; tests memeriksa bentuk error.

**Expected output:** integration tests memicu validasi dan memeriksa struktur error.

---

### A6 — Simple file upload for contact avatar (Medium)

**Studi kasus:** Upload avatar image untuk contact.

**Requirement teknis:**

* Endpoint `POST /api/v1/contacts/:id/avatar` menerima multipart/form-data.
* Validasi tipe file (`image/jpeg`, `image/png`) dan ukuran max 2 MB.
* File harus disimpan ke disk lokal pada direktori `uploads/` dengan nama aman (UUID). Simulasikan S3 optional.

**Constraint:** implementasi harus stream-safe (tanpa menyimpan file penuh di memori).

**Expected output:** sample curl request + test yang mengunggah file valid & menolak file besar/tipe lain.

---

### A7 — Request logging & structured logs (Medium)

**Studi kasus:** Layanan harus punya logging terstruktur.

**Requirement teknis:**

* Implementasikan middleware logging (winston/pino) yang mencatat `requestId`, method, url, status, duration ms. `requestId` harus di-propagate via header `X-Request-ID`.

**Constraint:** Log harus berformat JSON (structured). Sertakan tests/unit yang memverifikasi middleware menambahkan `X-Request-ID` bila tidak ada.

**Expected output:** contoh log entry JSON di stdout ketika endpoint dipanggil.

---

### A8 — Rate limiting (per-user) (Medium)

**Studi kasus:** Lindungi API dari abuse sederhana.

**Requirement teknis:**

* Implementasikan rate limit middleware: default 100 req per 10 menit per user (identified by JWT `sub`) dan per-IP fallback jika tidak ada JWT.
* Response `429` dengan header `Retry-After`.

**Constraint:** Redis dapat dipakai; jika tidak tersedia untuk penilaian, boleh gunakan in-memory store namun jelaskan limitasinya di README.

**Expected output:** tests yang memicu limit dan memverifikasi `Retry-After`.

---

### A9 — Soft delete & restore (Medium)

**Studi kasus:** Data contact harus dapat di-restore setelah soft delete.

**Requirement teknis:**

* `DELETE /contacts/:id` melakukan soft delete (set `deletedAt`). `GET /contacts` default menampilkan hanya non-deleted; support `?withDeleted=true`.
* `POST /contacts/:id/restore` mengembalikan record.

**Constraint:** Soft-deleted contacts tidak boleh dianggap untuk uniqueness constraints (mis. same email boleh diregister ulang jika deleted). Implementasikan constraints pada DB level atau logic.

**Expected output:** tests untuk delete → cannot access → restore → access.

---

### A10 — Unit tests coverage requirement (Easy → Medium)

**Studi kasus:** Pastikan kualitas code dengan test.

**Requirement teknis:**

* Setiap service/handler harus memiliki unit tests yang menutupi edge cases. Coverage minimal 80% untuk business logic.

**Constraint:** Sertakan badge coverage di README menggunakan tool coverage.

**Expected output:** perintah `npm test` menghasilkan coverage report, sertakan screenshot/log di repo.

---

# Bagian B — Medium → Hard (10 soal)

> Fokus: autentikasi lanjutan, token management, concurrency, transaksi, search indexing, background jobs, versioning.

### B1 — JWT Refresh Token Rotation & Revocation (Medium→Hard)

**Studi kasus:** Implementasikan refresh token yang aman untuk sesi panjang.

**Requirement teknis:**

* Endpoints: `POST /auth/refresh`, `POST /auth/logout`.
* Implementasi refresh token rotation (single-use refresh tokens). Saat `refresh` dipakai, issue refresh baru dan revoke refresh lama. Jika refresh reuse detected → revoke all refresh tokens for user (detect replay).
* Persist refresh tokens securely (DB table hashed token or store token identifiers).

**Constraint:** Tests must simulate reuse/replay and expected revocation behavior.

**Expected output:** tests for rotation, revocation, and replay detection.

---

### B2 — Role-Based Access Control (RBAC) (Medium)

**Studi kasus:** Multi-role: `user`, `admin`. Admin dapat manage all contacts.

**Requirement teknis:**

* Implement middleware for role checks; `DELETE /contacts/:id` only admin or owner.
* Provide seed data with one admin and one user.

**Constraint:** RBAC decisions must be testable (unit tests for policy).

**Expected output:** tests verifying permissions.

---

### B3 — Optimistic concurrency control (Medium→Hard)

**Studi kasus:** Prevent lost-update on `PUT /contacts/:id`.

**Requirement teknis:**

* Implement optimistic locking via version column (`version` integer) or `updatedAt` ETag. If client sends stale version, return `409 Conflict` with current resource snapshot.

**Constraint:** DB-level enforcement preferred (e.g. conditional update). Provide test demonstrating concurrent update conflict.

**Expected output:** test that simulates two concurrent updates; one should fail with `409`.

---

### B4 — Transactional multi-entity operation (Medium→Hard)

**Studi kasus:** Create contact with multiple addresses in one atomic operation.

**Requirement teknis:**

* Implement `POST /contacts/batch` that creates a contact and N addresses in one DB transaction; on any failure rollback.
* Support input validation for addresses array size max 10.

**Constraint:** Use DB transaction primitives. Include integration test verifying rollback (e.g., invalid address triggers rollback — no partial creates).

**Expected output:** test asserting atomicity.

---

### B5 — Full-text search with relevance & indexing (Hard)

**Studi kasus:** Implement performant full-text search across `contacts` (name, email, phone) for large data (100k+).

**Requirement teknis:**

* Use DB-native full-text (Postgres `tsvector`) or external search (Elasticsearch/Meilisearch). If external used, provide docker-compose for test.
* Endpoint: `GET /search?query=&page=` returns ranked results with highlights.

**Constraint:** Must demonstrate index creation and search latency measurement (report sample).

**Expected output:** scripts to build index + integration test querying multiple documents with expected ranking.

---

### B6 — Batch import CSV (Medium→Hard)

**Studi kasus:** Import contacts from CSV asynchronously.

**Requirement teknis:**

* Endpoint `POST /contacts/import` accepts CSV upload; returns job id. Processing occurs in background worker; implement job queue (BullMQ/bee-queue) or in-process worker if queue unavailability explained.
* Endpoint `GET /imports/:jobId/status` returns progress, errors per-row.

**Constraint:** Must handle atomic row-level errors (skip bad rows, report). Include idempotency (re-upload same file → detect duplicates via checksum).

**Expected output:** sample CSV + tests that upload and poll job status until complete.

---

### B7 — API versioning & backward compatibility (Medium)

**Studi kasus:** Introduce v2 for contacts adding `customFields`. Keep v1 stable.

**Requirement teknis:**

* Support `Accept` header versioning or path versioning; document migration impact.
* Implement v2 endpoint `GET /api/v2/contacts` with `customFields` field; ensure v1 clients unaffected.

**Constraint:** Provide migration strategy notes and tests verifying both versions.

**Expected output:** Postman collection showing v1 and v2 calls.

---

### B8 — Caching & ETag (Hard)

**Studi kasus:** Cache contact `GET /contacts/:id` with ETag support.

**Requirement teknis:**

* Implement `ETag` header generation (strong ETag) and `If-None-Match` handling returning `304`.
* Integrate cache layer (in-memory or Redis) for frequently accessed resources. Invalidate cache on update/delete.

**Constraint:** Tests must cover cache hit/miss and correct `304` responses.

**Expected output:** test demonstrating reduced DB calls on repeated GET.

---

### B9 — Idempotent write endpoints (Hard)

**Studi kasus:** Ensure `POST /contacts` is idempotent for client retries.

**Requirement teknis:**

* Support idempotency via header `Idempotency-Key`. Server must return same resource for repeated requests with same key and identical payload; different payload with same key → `409` error. Persist idempotency records with TTL (e.g., 24h).

**Constraint:** Tests must simulate network retries and assert single creation.

**Expected output:** test that multiple requests with same key create only one record.

---

### B10 — Soft real-time notifications (Medium→Hard)

**Studi kasus:** Notify user via in-app events when contact updated elsewhere.

**Requirement teknis:**

* Implement server-sent events (SSE) or WebSocket endpoint `GET /events` for authenticated user. Broadcast `contact.updated` events to connected client(s).
* Provide fallback polling endpoint `GET /events/poll?since=`.

**Constraint:** Document scalability trade-offs. Include simple e2e test (start server, connect SSE client, perform update, assert event received).

---

# Bagian C — Hard → Advanced (10 soal)

> Fokus: kemampuan membangun RESTful API production-ready: idempotency, distributed concerns, security, observability, CI/CD, data privacy, event-driven architecture, resilience.

### C1 — Payment reservation & eventual consistency (Hard → Advanced)

**Studi kasus:** E-commerce microservice to reserve stock and create order + payment flow.

**Requirement teknis:**

* API flow: `POST /orders` reserves stock (external inventory service), charges via payment provider (simulated), persists `order` with states (`created`, `reserved`, `charged`, `completed`, `cancelled`).
* Implement idempotency for order creation. If charge fails after reserve, proper rollback/cancel reservation.
* Use transactional outbox pattern for publishing `order.*` events to message broker (Kafka/RabbitMQ simulated via in-memory queue allowed but must include explanation).

**Constraint:** Provide reconciliation script to reconcile inconsistent orders (e.g., reserved but not charged). Include integration tests that simulate payment success and failure, and verify eventual consistency and outbox flush.

**Expected output:** test scenarios for success/failure + outbox event list after operations.

---

### C2 — Distributed lock for stock decrement (Hard → Advanced)

**Studi kasus:** Prevent oversell when concurrent orders reduce same SKU stock.

**Requirement teknis:**

* Implement distributed locking (Redis-based Redlock) around stock decrement. If lock acquisition fails within 200ms → return `503` with retry-after.
* Provide fallback optimistic approach explanation and tests comparing both.

**Constraint:** Implement safe lock timeout and release semantics. Include stress test script demonstrating no negative stock under concurrency (simulate 100 concurrent requests).

**Expected output:** stress test logs and assertion that stock >= 0.

---

### C3 — Outbox + Event-driven integration (Hard → Advanced)

**Studi kasus:** Ensure reliability of cross-service events when DB commit & event publish must be atomic.

**Requirement teknis:**

* Implement transactional outbox pattern: write event to `outbox` table within DB transaction; separate worker reads outbox and publishes to message broker, marks as delivered.
* Guarantee at-least-once delivery; implement deduplication key in consumer.

**Constraint:** Provide worker idempotency and tests that simulate worker restarts & duplicate publishing.

**Expected output:** unit/integration tests that show event published once to consumer side, despite worker restarts.

---

### C4 — Secure file upload with virus scan & signed URLs (Hard → Advanced)

**Studi kasus:** User uploads KYC documents; must be scanned and stored securely.

**Requirement teknis:**

* Implement server-side signed-upload URL generation (`POST /files/presign`) that clients use to upload directly to storage (local S3-compatible MinIO or mock).
* After upload, process file by background worker: virus-scan simulation (must implement pluggable scanner interface). If clean → move to `private/` store and generate short-lived signed download URL; if infected → mark as rejected and delete.

**Constraint:** Signed URLs must expire (e.g., 5 minutes); download links expire (e.g., 30 minutes). Tests must simulate upload + worker scanning + access via signed URL.

**Expected output:** docs & tests proving links expire and infected files rejected.

---

### C5 — Webhook consumer with replay protection & verification (Hard → Advanced)

**Studi kasus:** Consume external payment webhooks reliably.

**Requirement teknis:**

* Implement `POST /webhooks/payment` that verifies HMAC signature header, enforces idempotency (via webhook `id`), persists events, and processes them exactly-once (or at-least-once with idempotent handlers).
* Protect against replay using timestamp + nonce window (e.g., 5 minutes).

**Constraint:** Provide failure retry strategy for transient verification failures; tests must simulate replay, bad signature, and successful processing.

**Expected output:** tests showing replay blocked and valid event processed once.

---

### C6 — Data privacy & right-to-be-forgotten (GDPR-like) (Hard → Advanced)

**Studi kasus:** Implement user data deletion that preserves integrity for accounting/audit but removes PII.

**Requirement teknis:**

* Endpoint `DELETE /users/:id/data` should pseudonymize personal data (replace PII with tokenized values), remove associated soft-deleteable entities when required, and append audit entry with deletion justification.
* Implement reversible pseudonymization only via secure key stored outside repo (explain key management).

**Constraint:** Tests must verify PII removed, audit record present, and system still enforces referential integrity. Provide data retention policy doc.

**Expected output:** script verifying that PII fields are no longer present and audit log exists.

---

### C7 — Observability: Tracing, Metrics, Logging (Hard → Advanced)

**Studi kasus:** Make the service observable for production debugging.

**Requirement teknis:**

* Integrate OpenTelemetry for traces across request lifecycle and background workers; include trace ids in logs.
* Expose Prometheus metrics endpoint `/metrics` with key metrics: request count, latency histogram, error rates, job queue length.
* Implement structured logs and include correlation id.

**Constraint:** Provide sample traces (local) and a dashboard screenshot or exported JSON demonstrating a trace that spans HTTP request → DB → worker. Tests should assert that trace header (`traceparent`) is propagated to worker.

**Expected output:** sample trace + `metrics` endpoint accessible in test.

---

### C8 — CI/CD + zero-downtime migration strategy (Hard → Advanced)

**Studi kasus:** Prepare service for production deployments with DB migration safety.

**Requirement teknis:**

* Provide CI pipeline config (GitHub Actions / GitLab CI) that runs tests, lint, builds Docker image, and pushes to registry (simulation ok).
* Document and implement zero-downtime DB migration strategy for adding a new non-nullable column with default (explain steps: deploy code to handle missing column → backfill → enforce not-null via migration). Provide migration scripts and demonstrate via staging run (local dev).

**Constraint:** Include `healthcheck` endpoint and graceful shutdown handling to allow rolling updates.

**Expected output:** CI config file + migration steps + demonstration logs.

---

### C9 — Adaptive rate-limiting & abuse detection (Hard → Advanced)

**Studi kasus:** Protect critical endpoints (auth, payments) from abusive patterns.

**Requirement teknis:**

* Implement adaptive rate limiting that lowers thresholds for clients exhibiting suspicious behavior (e.g., many 4xx/5xx errors, many unique idempotency keys).
* Provide detection rule engine (configurable) to blacklist or throttle. Persist blacklists and expose admin endpoint to list blocked clients.

**Constraint:** Provide tests that simulate abusive patterns and show adaptive throttling activation.

**Expected output:** test logs demonstrating throttle increased and blocklist entry.

---

### C10 — Multi-tenant architecture & data isolation (Hard → Advanced)

**Studi kasus:** Service must support multiple organizations (tenants) isolating data while reusing same codebase.

**Requirement teknis:**

* Design and implement multi-tenant approach: choose one of (a) separate DB per tenant, (b) shared DB with tenant id column, (c) schema-per-tenant. Implement chosen approach and justify trade-offs in README.
* Implement middleware that determines tenant from `X-Tenant-ID` header (and via JWT claim fallback). Enforce per-tenant authorization.
* Provide migration strategy for tenant onboarding. Include tenant-scoped caching and rate limiting.

**Constraint:** Provide tests that demonstrate two tenants cannot access each other's data under chosen strategy.

**Expected output:** README justification + tests proving isolation.

---

## Penutup & Checklist Pengumpulan

Sebelum mengumpulkan, pastikan repository Anda:

- [ ] Memuat `README.md` dengan langkah instalasi, env, dan cara menjalankan test.
- [ ] Memuat `Dockerfile` atau `docker-compose.yml` untuk reproducibility.
- [ ] Menyediakan migrasi DB dan seed data untuk run awal.
- [ ] Memiliki test suite yang lulus (`npm test`) dan coverage >= 80% untuk logic.
- [ ] Menyertakan koleksi Postman atau spec OpenAPI lengkap.
- [ ] Menyertakan catatan arsitektural singkat tiap keputusan besar (token storage, lock, outbox, etc.).
- [ ] Tag repository dengan `uas-final` pada commit akhir.

---

### Catatan akhir untuk peserta (dosen)

Soal ini dirancang untuk mengevaluasi tidak hanya kemampuan menulis CRUD tetapi juga kemampuan engineering untuk membangun API production-ready: keamanan, konsistensi, observabilitas, resiliency, dan skenario distributed systems. Setiap soal C wajib menampilkan trade-offs, desain, dan bukti eksekusi (tests, scripts, atau logs). Selamat mengerjakan dan jaga integritas akademik.