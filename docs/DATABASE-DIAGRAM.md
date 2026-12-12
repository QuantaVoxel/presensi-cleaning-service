# Diagram Basis Data (ERD) — Sistem Informasi Absensi & Monitoring
# PT Malaka Mitra Global

**Versi Dokumen:** 1.0  
**Tanggal:** 12 Desember 2026  
**Status:** Final dan Selaras dengan Skema PostgreSQL  
**Produk:** Sistem Informasi — Absensi & Monitoring (`absensi-cleaning-service`)  
**Perusahaan:** PT Malaka Mitra Global  
**Mesin Basis Data:** PostgreSQL (`DB_CONNECTION=pgsql`, nama basis data `db_absensi_cleaning_service`)  
**Dokumen Acuan:** [DATABASE-SCHEME.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/DATABASE-SCHEME.md), [ARCHITECTURE.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/ARCHITECTURE.md), [PRD.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/PRD.md)

---

## Daftar Isi

1. [Ringkasan Arsitektur Data & Konvensi Diagram](#1-ringkasan-arsitektur-data--konvensi-diagram)
2. [Diagram Hubungan Entitas Inti (ERD Tabel Domain)](#2-diagram-hubungan-entitas-inti-erd-tabel-domain)
3. [Diagram Hubungan Entitas Lengkap (Tabel Domain & Infrastruktur Laravel)](#3-diagram-hubungan-entitas-lengkap-tabel-domain--infrastruktur-laravel)
4. [Penjelasan Rinci Relasi Antar-Tabel](#4-penjelasan-rinci-relasi-antar-tabel)
5. [Aturan Integritas Referensial PostgreSQL (`ON DELETE` & `SoftDeletes`)](#5-aturan-integritas-referensial-postgresql-on-delete--softdeletes)
6. [Indeks, Unique Constraint & Pengaman Anti-Duplikasi](#6-indeks-unique-constraint--pengaman-anti-duplikasi)
7. [Verifikasi Konsistensi dengan `DATABASE-SCHEME.md`](#7-verifikasi-konsistensi-dengan-database-scheme-md)

---

## 1. Ringkasan Arsitektur Data & Konvensi Diagram

Basis data **`db_absensi_cleaning_service`** di PostgreSQL terdiri atas **12 tabel** yang terbagi menjadi dua kelompok:

1. **5 Tabel Domain Inti:** `users`, `client_locations`, `shifts`, `work_schedules`, dan `attendances` yang memodelkan penempatan multi-lokasi klien, jadwal kerja berbasis shift (termasuk shift *overnight*), serta pencatatan **Absensi Foto** (**Absen Masuk** dan **Absen Pulang**) dengan **validasi GPS wajib** (*geofencing*) pada zona waktu `Asia/Jakarta` (WIB).
2. **7 Tabel Infrastruktur Laravel Bawaan:** `password_reset_tokens`, `sessions`, `cache`, `cache_locks`, `jobs`, `job_batches`, dan `failed_jobs` yang berasal dari 3 berkas migrasi awal Laravel 13 di [database/migrations/](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/database/migrations).

### Konvensi Notasi Mermaid `erDiagram`
- **Penanda Kunci Atribut:**
  - `PK`: *Primary Key* (pada 5 tabel domain memakai `BIGINT GENERATED ALWAYS AS IDENTITY`).
  - `FK`: *Foreign Key* yang mengacu ke tabel induk dengan kebijakan `ON DELETE` PostgreSQL.
  - `UK`: *Unique Key* yang ditegakkan oleh constraint `UNIQUE` pada tingkat mesin basis data.
- **Kardinalitas & Gaya Garis:**
  - `||--o{`: Relasi **1 ke 0..N** dengan *Foreign Key* wajib (`NOT NULL`) dan terikat `CONSTRAINT FOREIGN KEY`.
  - `|o--o{`: Relasi **0..1 ke 0..N** dengan *Foreign Key* opsional (`NULL`) dan terikat `CONSTRAINT FOREIGN KEY` (misalnya `work_schedules.created_by`).
  - `|o..o{` / `|o..o|`: Relasi **logis tanpa `FOREIGN KEY` formal** (garis putus-putus), digunakan pada tabel infrastruktur bawaan Laravel seperti `sessions.user_id` dan `password_reset_tokens.email`.
- **Tipe Data pada Diagram:** Tipe dasar PostgreSQL (`BIGINT`, `VARCHAR`, `TEXT`, `NUMERIC`, `INTEGER`, `SMALLINT`, `BOOLEAN`, `DATE`, `TIME`, `TIMESTAMPTZ`) dicantumkan sebagai tipe atribut utama, sedangkan panjang/presisi tepat (seperti `VARCHAR(30)`, `NUMERIC(10,7)`, `TIME(0)`) serta aturan `NULL` / `DEFAULT` / `CHECK` dicantumkan pada keterangan atribut agar tetap persis dengan [DATABASE-SCHEME.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/DATABASE-SCHEME.md).

---

## 2. Diagram Hubungan Entitas Inti (ERD Tabel Domain)

Diagram berikut menampilkan seluruh kolom, tipe data PostgreSQL, kunci (`PK`, `FK`, `UK`), serta relasi pada **5 tabel domain inti** secara lengkap:

```mermaid
erDiagram
    users {
        BIGINT id PK "GENERATED ALWAYS AS IDENTITY"
        VARCHAR employee_code UK "VARCHAR(30), NULL, NIP karyawan"
        VARCHAR name "VARCHAR(255), NOT NULL"
        VARCHAR email UK "VARCHAR(255), NOT NULL"
        TIMESTAMPTZ email_verified_at "NULL"
        VARCHAR password "VARCHAR(255), NOT NULL, bcrypt"
        VARCHAR role "VARCHAR(20), NOT NULL, DEFAULT 'petugas', CHECK (petugas, pengawas, admin)"
        VARCHAR phone "VARCHAR(20), NULL"
        BOOLEAN is_active "NOT NULL, DEFAULT TRUE"
        VARCHAR remember_token "VARCHAR(100), NULL"
        TIMESTAMPTZ created_at "NULL"
        TIMESTAMPTZ updated_at "NULL"
        TIMESTAMPTZ deleted_at "NULL, SoftDeletes"
    }

    client_locations {
        BIGINT id PK "GENERATED ALWAYS AS IDENTITY"
        VARCHAR code UK "VARCHAR(30), NOT NULL"
        VARCHAR name "VARCHAR(150), NOT NULL"
        TEXT address "NOT NULL"
        NUMERIC latitude "NUMERIC(10,7), NOT NULL, CHECK -90..90"
        NUMERIC longitude "NUMERIC(10,7), NOT NULL, CHECK -180..180"
        INTEGER radius_meters "NOT NULL, DEFAULT 100, CHECK 10..5000"
        BOOLEAN is_active "NOT NULL, DEFAULT TRUE"
        TEXT notes "NULL"
        TIMESTAMPTZ created_at "NULL"
        TIMESTAMPTZ updated_at "NULL"
        TIMESTAMPTZ deleted_at "NULL, SoftDeletes"
    }

    shifts {
        BIGINT id PK "GENERATED ALWAYS AS IDENTITY"
        VARCHAR code UK "VARCHAR(30), NOT NULL"
        VARCHAR name "VARCHAR(100), NOT NULL"
        TIME start_time "TIME(0), NOT NULL, WIB"
        TIME end_time "TIME(0), NOT NULL, WIB"
        BOOLEAN is_overnight "NOT NULL, DEFAULT FALSE, CHECK lintas malam"
        SMALLINT early_check_in_minutes "NOT NULL, DEFAULT 60, CHECK 0..360"
        SMALLINT late_tolerance_minutes "NOT NULL, DEFAULT 15, CHECK 0..180"
        SMALLINT check_in_close_after_minutes "NOT NULL, DEFAULT 240, CHECK 0..720"
        SMALLINT check_out_open_before_minutes "NOT NULL, DEFAULT 30, CHECK 0..240"
        SMALLINT early_leave_tolerance_minutes "NOT NULL, DEFAULT 0, CHECK 0..120"
        SMALLINT check_out_close_after_minutes "NOT NULL, DEFAULT 120, CHECK 0..480"
        BOOLEAN is_active "NOT NULL, DEFAULT TRUE"
        TIMESTAMPTZ created_at "NULL"
        TIMESTAMPTZ updated_at "NULL"
        TIMESTAMPTZ deleted_at "NULL, SoftDeletes"
    }

    work_schedules {
        BIGINT id PK "GENERATED ALWAYS AS IDENTITY"
        BIGINT user_id FK "NOT NULL -> users.id (RESTRICT)"
        BIGINT client_location_id FK "NOT NULL -> client_locations.id (RESTRICT)"
        BIGINT shift_id FK "NOT NULL -> shifts.id (RESTRICT)"
        DATE work_date "NOT NULL, Tanggal mulai shift WIB"
        VARCHAR status "VARCHAR(20), NOT NULL, DEFAULT 'scheduled', CHECK (scheduled, completed, cancelled)"
        TEXT notes "NULL"
        BIGINT created_by FK "NULL -> users.id (SET NULL)"
        TIMESTAMPTZ created_at "NULL"
        TIMESTAMPTZ updated_at "NULL"
        TIMESTAMPTZ deleted_at "NULL, SoftDeletes"
    }

    attendances {
        BIGINT id PK "GENERATED ALWAYS AS IDENTITY"
        BIGINT work_schedule_id FK "NOT NULL -> work_schedules.id (RESTRICT)"
        BIGINT user_id FK "NOT NULL -> users.id (RESTRICT)"
        BIGINT client_location_id FK "NOT NULL -> client_locations.id (RESTRICT)"
        VARCHAR mode "VARCHAR(20), NOT NULL, CHECK (check_in, check_out)"
        TIMESTAMPTZ recorded_at "NOT NULL, Waktu server otoritatif WIB"
        VARCHAR status "VARCHAR(20), NOT NULL, CHECK per mode (on_time, late, early_leave)"
        SMALLINT late_minutes "NOT NULL, DEFAULT 0, CHECK >= 0"
        SMALLINT early_leave_minutes "NOT NULL, DEFAULT 0, CHECK >= 0"
        NUMERIC latitude "NUMERIC(10,7), NOT NULL, CHECK -90..90"
        NUMERIC longitude "NUMERIC(10,7), NOT NULL, CHECK -180..180"
        NUMERIC accuracy_meters "NUMERIC(8,2), NULL, CHECK >= 0"
        NUMERIC distance_meters "NUMERIC(8,2), NOT NULL, CHECK >= 0"
        VARCHAR geofence_status "VARCHAR(20), NOT NULL, DEFAULT 'valid', CHECK (valid, out_of_radius, invalid_accuracy)"
        VARCHAR photo_disk "VARCHAR(30), NOT NULL, DEFAULT 'local', CHECK = 'local'"
        VARCHAR photo_path "VARCHAR(255), NOT NULL, CHECK non-empty"
        TEXT notes "NULL"
        TIMESTAMPTZ created_at "NULL"
        TIMESTAMPTZ updated_at "NULL"
    }

    users ||--o{ work_schedules : "ditugaskan pada (user_id)"
    users |o--o{ work_schedules : "membuat jadwal (created_by)"
    client_locations ||--o{ work_schedules : "menjadi lokasi tugas (client_location_id)"
    shifts ||--o{ work_schedules : "menentukan jam kerja (shift_id)"
    work_schedules ||--o{ attendances : "memiliki maks 2 event (work_schedule_id)"
    users ||--o{ attendances : "mencatat kehadiran (user_id)"
    client_locations ||--o{ attendances : "lokasi verifikasi GPS (client_location_id)"
```

---

## 3. Diagram Hubungan Entitas Lengkap (Tabel Domain & Infrastruktur Laravel)

Diagram berikut memetakan seluruh **12 tabel** pada `db_absensi_cleaning_service` (5 tabel domain inti dan 7 tabel infrastruktur Laravel bawaan) beserta atribut kunci dan relasinya:

```mermaid
erDiagram
    users {
        BIGINT id PK
        VARCHAR employee_code UK "VARCHAR(30), NULL"
        VARCHAR email UK "VARCHAR(255), NOT NULL"
        VARCHAR role "VARCHAR(20), DEFAULT 'petugas'"
        BOOLEAN is_active "DEFAULT TRUE"
        TIMESTAMPTZ deleted_at "NULL"
    }

    client_locations {
        BIGINT id PK
        VARCHAR code UK "VARCHAR(30), NOT NULL"
        VARCHAR name "VARCHAR(150), NOT NULL"
        NUMERIC latitude "NUMERIC(10,7)"
        NUMERIC longitude "NUMERIC(10,7)"
        INTEGER radius_meters "DEFAULT 100"
        BOOLEAN is_active "DEFAULT TRUE"
        TIMESTAMPTZ deleted_at "NULL"
    }

    shifts {
        BIGINT id PK
        VARCHAR code UK "VARCHAR(30), NOT NULL"
        VARCHAR name "VARCHAR(100), NOT NULL"
        TIME start_time "TIME(0)"
        TIME end_time "TIME(0)"
        BOOLEAN is_overnight "DEFAULT FALSE"
        BOOLEAN is_active "DEFAULT TRUE"
        TIMESTAMPTZ deleted_at "NULL"
    }

    work_schedules {
        BIGINT id PK
        BIGINT user_id FK "-> users.id"
        BIGINT client_location_id FK "-> client_locations.id"
        BIGINT shift_id FK "-> shifts.id"
        DATE work_date "NOT NULL"
        VARCHAR status "DEFAULT 'scheduled'"
        BIGINT created_by FK "-> users.id, NULL"
        TIMESTAMPTZ deleted_at "NULL"
    }

    attendances {
        BIGINT id PK
        BIGINT work_schedule_id FK "-> work_schedules.id"
        BIGINT user_id FK "-> users.id"
        BIGINT client_location_id FK "-> client_locations.id"
        VARCHAR mode "check_in | check_out"
        TIMESTAMPTZ recorded_at "WIB"
        VARCHAR status "on_time | late | early_leave"
        NUMERIC distance_meters "NUMERIC(8,2)"
        VARCHAR geofence_status "DEFAULT 'valid'"
        VARCHAR photo_disk "DEFAULT 'local'"
        VARCHAR photo_path "VARCHAR(255)"
    }

    password_reset_tokens {
        VARCHAR email PK "VARCHAR(255)"
        VARCHAR token "VARCHAR(255)"
        TIMESTAMPTZ created_at "NULL"
    }

    sessions {
        VARCHAR id PK "VARCHAR(255)"
        BIGINT user_id "INDEX, NULL, relasi logis ke users"
        VARCHAR ip_address "VARCHAR(45), NULL"
        TEXT user_agent "NULL"
        TEXT payload "NOT NULL"
        INTEGER last_activity "INDEX, NOT NULL"
    }

    cache {
        VARCHAR key PK "VARCHAR(255)"
        TEXT value "NOT NULL"
        BIGINT expiration "INDEX, NOT NULL"
    }

    cache_locks {
        VARCHAR key PK "VARCHAR(255)"
        VARCHAR owner "VARCHAR(255)"
        BIGINT expiration "INDEX, NOT NULL"
    }

    jobs {
        BIGINT id PK "GENERATED ALWAYS AS IDENTITY"
        VARCHAR queue "VARCHAR(255), INDEX"
        TEXT payload "NOT NULL"
        SMALLINT attempts "CHECK >= 0"
        INTEGER reserved_at "NULL"
        INTEGER available_at "NOT NULL"
        INTEGER created_at "NOT NULL"
    }

    job_batches {
        VARCHAR id PK "VARCHAR(255)"
        VARCHAR name "VARCHAR(255)"
        INTEGER total_jobs "NOT NULL"
        INTEGER pending_jobs "NOT NULL"
        INTEGER failed_jobs "NOT NULL"
        TEXT failed_job_ids "NOT NULL"
        TEXT options "NULL"
        INTEGER cancelled_at "NULL"
        INTEGER created_at "NOT NULL"
        INTEGER finished_at "NULL"
    }

    failed_jobs {
        BIGINT id PK "GENERATED ALWAYS AS IDENTITY"
        VARCHAR uuid UK "VARCHAR(255), NOT NULL"
        TEXT connection "NOT NULL"
        TEXT queue "NOT NULL"
        TEXT payload "NOT NULL"
        TEXT exception "NOT NULL"
        TIMESTAMPTZ failed_at "DEFAULT CURRENT_TIMESTAMP"
    }

    users ||--o{ work_schedules : "ditugaskan (user_id)"
    users |o--o{ work_schedules : "pembuat (created_by)"
    client_locations ||--o{ work_schedules : "lokasi klien (client_location_id)"
    shifts ||--o{ work_schedules : "template shift (shift_id)"
    work_schedules ||--o{ attendances : "maks 2 event (work_schedule_id)"
    users ||--o{ attendances : "pemilik (user_id)"
    client_locations ||--o{ attendances : "lokasi (client_location_id)"
    users |o..o{ sessions : "sesi web (user_id, tanpa FK)"
    users |o..o| password_reset_tokens : "reset sandi (email, tanpa FK)"
```

> [!NOTE]
> Tabel `cache`, `cache_locks`, `jobs`, `job_batches`, dan `failed_jobs` tidak memiliki relasi *foreign key* terhadap tabel domain karena berfungsi sebagai penyimpanan infrastruktur internal Laravel (`CACHE_STORE=database` dan `QUEUE_CONNECTION=database`).

---

## 4. Penjelasan Rinci Relasi Antar-Tabel

### 4.1 Matriks Relasi Domain & Infrastruktur

| No | Tabel Induk | Tabel Anak | Kolom Penghubung | Kardinalitas | Jenis Relasi | Tujuan Bisnis & Teknis |
|---|---|---|---|---|---|---|
| 1 | `users` | `work_schedules` | `work_schedules.user_id` → `users.id` | **1 : N** (`\|\|--o{`) | *Foreign Key* wajib (`NOT NULL`) | Menugaskan seorang `petugas` (atau pengguna yang memiliki jadwal) ke jadwal kerja harian tertentu. Satu petugas dapat memiliki banyak jadwal lintas tanggal maupun multi-lokasi. |
| 2 | `users` | `work_schedules` | `work_schedules.created_by` → `users.id` | **0..1 : N** (`\|o--o{`) | *Foreign Key* opsional (`NULL`) | Mencatat jejak audit siapa `pengawas` atau `admin` yang membuat penugasan jadwal kerja. Bersifat opsional (`NULL`) agar riwayat jadwal tetap utuh bila data pembuat dibersihkan. |
| 3 | `client_locations` | `work_schedules` | `work_schedules.client_location_id` → `client_locations.id` | **1 : N** (`\|\|--o{`) | *Foreign Key* wajib (`NOT NULL`) | Menentukan gedung atau area klien tempat petugas ditempatkan pada jadwal terkait. Mendukung **multi-lokasi klien** lintas hari maupun lintas shift non-bentrok. |
| 4 | `shifts` | `work_schedules` | `work_schedules.shift_id` → `shifts.id` | **1 : N** (`\|\|--o{`) | *Foreign Key* wajib (`NOT NULL`) | Mengikat jadwal kerja ke master template shift (`start_time`, `end_time`, `is_overnight`, jendela absen masuk/pulang, dan toleransi keterlambatan/pulang cepat). |
| 5 | `work_schedules` | `attendances` | `attendances.work_schedule_id` → `work_schedules.id` | **1 : N (maks. 2)** (`\|\|--o{`) | *Foreign Key* wajib (`NOT NULL`) + `UNIQUE (work_schedule_id, mode)` | Menghubungkan jadwal kerja dengan event kehadiran. Model event terpisah membatasi setiap jadwal maksimal memiliki **1 baris `check_in`** (**Absen Masuk**) dan **1 baris `check_out`** (**Absen Pulang**). |
| 6 | `users` | `attendances` | `attendances.user_id` → `users.id` | **1 : N** (`\|\|--o{`) | *Foreign Key* wajib (`NOT NULL`, denormalisasi terkontrol) | Menyimpan langsung ID pemilik absensi yang disinkronkan dari `work_schedules.user_id`. Mempercepat kueri **Riwayat absensi** pribadi dan menyederhanakan evaluasi `AttendancePolicy` pada rute foto privat `GET /absensi/foto/{attendance}`. |
| 7 | `client_locations` | `attendances` | `attendances.client_location_id` → `client_locations.id` | **1 : N** (`\|\|--o{`) | *Foreign Key* wajib (`NOT NULL`, denormalisasi terkontrol) | Menyimpan langsung ID lokasi klien yang disinkronkan dari `work_schedules.client_location_id`. Mempercepat filter pemantauan lintas lokasi pada halaman **Riwayat absensi** Pengawas/Admin tanpa selalu melakukan *join* ke `work_schedules`. |
| 8 | `users` | `sessions` | `sessions.user_id` → `users.id` | **0..1 : N** (`\|o..o{`) | Relasi logis (indeks, tanpa FK bawaan) | Menyimpan sesi login database (`SESSION_DRIVER=database`). Tidak memakai FK formal sesuai migrasi bawaan Laravel agar pembersihan sesi dan login tamu (*guest session*) sebelum autentikasi tetap berjalan. |
| 9 | `users` | `password_reset_tokens` | `password_reset_tokens.email` → `users.email` | **0..1 : 0..1** (`\|o..o\|`) | Relasi logis berdasarkan email (tanpa FK bawaan) | Menyimpan token pemulihan kata sandi paling banyak 1 baris aktif per alamat email (`PRIMARY KEY (email)`). |

### 4.2 Alasan Desain Model Event Terpisah (`work_schedules` → `attendances`)

Sesuai `DATABASE-SCHEME.md` (§1 & §4.5), hubungan `work_schedules` ke `attendances` tidak menggunakan relasi **1 : 1** dengan kolom `check_in_*` dan `check_out_*` dalam satu baris, melainkan **1 : N (maks. 2 baris)** dengan kolom pembeda `mode` (`'check_in'` atau `'check_out'`):

1. **Bebas Nilai `NULL` Saat Belum Pulang:** Saat petugas baru melakukan **Absen Masuk**, hanya tercipta baris `mode = 'check_in'`. Tidak ada kolom foto pulang, koordinat pulang, atau jarak pulang yang harus dibiarkan `NULL`.
2. **Bersifat *Append-Only*:** Saat petugas melakukan **Absen Pulang**, sistem menyisipkan baris baru `mode = 'check_out'` tanpa memodifikasi baris `check_in` yang sudah sah tercatat.
3. **Otorisasi Foto Granular:** Endpoint `GET /absensi/foto/{attendance}` merujuk langsung ke primary key `attendances.id` untuk menyajikan foto masuk maupun foto pulang secara terpisah melalui `AttendancePhotoController`.
4. **Penurunan Status Gabungan di UI:** Ringkasan pada halaman **Riwayat absensi** menggabungkan pasangan baris `check_in` dan `check_out` untuk setiap `work_schedule_id`:
   - `check_in` (`on_time`) + `check_out` (`on_time`) → **Hadir**
   - `check_in` (`late`) → **Terlambat** (`+ {late_minutes} menit`)
   - `check_in` ada, `check_out` belum ada → **Belum Pulang**
   - `check_out` (`early_leave`) → **Pulang Cepat** (`- {early_leave_minutes} menit`)

---

## 5. Aturan Integritas Referensial PostgreSQL (`ON DELETE` & `SoftDeletes`)

Skema `db_absensi_cleaning_service` secara sengaja **tidak menggunakan `ON DELETE CASCADE`** pada seluruh tabel domain inti. Setiap referensi antar-tabel menggunakan `ON DELETE RESTRICT` (atau `ON DELETE SET NULL` khusus kolom audit `created_by`) demi menjaga integritas jejak audit kehadiran dan mencegah penghapusan berantai yang tidak disengaja.

### 5.1 Tabel Aturan `FOREIGN KEY` dan Kebijakan Hapus

| Nama Constraint FK | Tabel & Kolom Asal | Tabel & Kolom Tujuan | Kebijakan `ON DELETE` | Dampak Operasional di PostgreSQL |
|---|---|---|---|---|
| `fk_work_schedules_user` | `work_schedules.user_id` | `users.id` | **`RESTRICT`** | Akun pengguna tidak dapat dihapus permanen (`DELETE`) jika masih dirujuk oleh jadwal kerja. Pengarsipan karyawan dilakukan lewat `is_active = FALSE` atau `SoftDeletes` (`deleted_at`). |
| `fk_work_schedules_client_location` | `work_schedules.client_location_id` | `client_locations.id` | **`RESTRICT`** | Lokasi klien yang sudah pernah dipakai dalam jadwal kerja dilarang dihapus permanen; gunakan `is_active = FALSE` atau `SoftDeletes`. |
| `fk_work_schedules_shift` | `work_schedules.shift_id` | `shifts.id` | **`RESTRICT`** | Template shift yang sudah pernah dipakai jadwal tetap terlindungi dari penghapusan permanen agar sejarah jam kerja tetap valid. |
| `fk_work_schedules_created_by` | `work_schedules.created_by` | `users.id` | **`SET NULL`** | Bila baris pembuat jadwal dihapus di tingkat DB, jadwal kerja tetap dipertahankan dan `created_by` berubah menjadi `NULL`. |
| `fk_attendances_work_schedule` | `attendances.work_schedule_id` | `work_schedules.id` | **`RESTRICT`** | Jadwal kerja yang sudah memiliki minimal 1 rekaman absensi (`check_in` / `check_out`) terkunci dan tidak boleh dihapus permanen. |
| `fk_attendances_user` | `attendances.user_id` | `users.id` | **`RESTRICT`** | Menjamin seluruh baris audit absensi selalu memiliki referensi ke identitas petugas pemiliknya. |
| `fk_attendances_client_location` | `attendances.client_location_id` | `client_locations.id` | **`RESTRICT`** | Menjamin lokasi klien tempat validasi GPS dilakukan selalu dapat dilacak pada catatan absensi historis. |

### 5.2 Kebijakan `SoftDeletes` per Tabel

| Tabel | Menggunakan `deleted_at` (`SoftDeletes`)? | Aturan Siklus Hidup Data |
|---|---|---|
| `users` | **Ya** | Penonaktifan akses rutin memakai `is_active = FALSE` (middleware langsung menolak request). `deleted_at` digunakan untuk pengarsipan pegawai yang sudah keluar tanpa merusak relasi `attendances`. |
| `client_locations` | **Ya** | Lokasi yang berhenti bermitra dinonaktifkan dengan `is_active = FALSE` atau di-*soft-delete* sehingga absensi historis tetap menampilkan nama & koordinat lokasi tersebut. |
| `shifts` | **Ya** | Template shift yang tidak lagi ditawarkan dinonaktifkan (`is_active = FALSE`) atau di-*soft-delete* tanpa merusak jadwal lama. |
| `work_schedules` | **Ya** | Jadwal yang dibatalkan sebelum petugas absen diubah menjadi `status = 'cancelled'` atau di-*soft-delete*. Jadwal yang sudah terhubung ke `attendances` dilarang diubah/dihapus. |
| `attendances` | **Tidak** | **Audit trail permanen (*append-only*)**. Catatan kehadiran dan path foto privat (`storage/app/private`) tidak boleh disembunyikan lewat *soft delete*. |

---

## 6. Indeks, Unique Constraint & Pengaman Anti-Duplikasi

### 6.1 Pengaman Duplikasi Jadwal Kerja (`work_schedules`)

Sistem menerapkan dua lapis perlindungan agar petugas tidak pernah memiliki jadwal ganda atau jadwal yang saling bertabrakan jam kerjanya:

1. **Lapis Basis Data — Partial Unique Index `uq_work_schedules_user_date_shift_active`:**
   ```sql
   CREATE UNIQUE INDEX uq_work_schedules_user_date_shift_active
       ON work_schedules (user_id, work_date, shift_id)
       WHERE deleted_at IS NULL AND status <> 'cancelled';
   ```
   - Mencegah dua baris jadwal aktif untuk kombinasi `(user_id, work_date, shift_id)` yang sama, termasuk saat terjadi pengiriman formulir paralel (*race condition*).
   - Klausul `WHERE deleted_at IS NULL AND status <> 'cancelled'` tetap mengizinkan Pengawas/Admin membuat ulang jadwal pada kombinasi tanggal & shift yang sama apabila jadwal sebelumnya telah dibatalkan (`cancelled`) atau di-*soft-delete*.

2. **Lapis Aplikasi — Validasi Anti-Bentrok Jam (`ScheduleService`):**
   - Karena petugas dapat memiliki dua shift berbeda pada hari yang berurutan (atau shift berbeda di hari yang sama), `ScheduleService` memeriksa seluruh jadwal aktif milik `user_id` pada rentang `work_date - 1 hari`, `work_date`, dan `work_date + 1 hari` guna memastikan interval waktu `[start_at, end_at]` (termasuk shift *overnight* dengan `is_overnight = TRUE`) tidak saling tumpang tindih sebelum transaksi `INSERT` / `UPDATE` dijalankan.

### 6.2 Pengaman Absensi Ganda (`attendances`)

Sistem mencegah duplikasi **Absen Masuk** maupun **Absen Pulang** melalui kombinasi kunci transaksi dan constraint unik PostgreSQL:

1. **Lapis Transaksi — Penguncian Baris Pesimistis (`SELECT ... FOR UPDATE`):**
   - Pada `AttendanceService` saat memproses `POST /absensi-foto`, server memulai `DB::transaction(...)` dan mengunci baris `work_schedules` target terlebih dahulu dengan `SELECT ... FROM work_schedules WHERE id = $1 AND deleted_at IS NULL FOR UPDATE`.
   - Permintaan kedua yang datang bersamaan (misalnya akibat klik ganda atau dua tab browser aktif) akan menunggu kunci dilepas, lalu gagal saat verifikasi ulang keberadaan `mode` pada jadwal tersebut.

2. **Lapis Basis Data — Unique Constraint `uq_attendances_schedule_mode`:**
   ```sql
   CONSTRAINT uq_attendances_schedule_mode UNIQUE (work_schedule_id, mode)
   ```
   - Merupakan benteng terakhir di mesin PostgreSQL untuk menegakkan aturan bisnis **AB-05**: setiap `work_schedule_id` hanya dapat menyimpan maksimal 1 baris `'check_in'` dan 1 baris `'check_out'`.

3. **Perlindungan Konsistensi Status & Menit (`CHECK` Constraints):**
   - `chk_attendances_mode`: membatasi `mode IN ('check_in', 'check_out')`.
   - `chk_attendances_status_by_mode`: memaksa `'check_in'` hanya berstatus `'on_time'` atau `'late'`, sedangkan `'check_out'` hanya berstatus `'on_time'` atau `'early_leave'`.
   - `chk_attendances_late_minutes`: memastikan `late_minutes >= 0` dan wajib `0` ketika `mode = 'check_out'`.
   - `chk_attendances_early_leave_minutes`: memastikan `early_leave_minutes >= 0` dan wajib `0` ketika `mode = 'check_in'`.
   - `chk_attendances_photo_disk` & `chk_attendances_photo_path_nonempty`: mengunci `photo_disk = 'local'` (disk privat `storage/app/private`) dan melarang path foto kosong.

### 6.3 Daftar Lengkap Indeks & Constraint Kunci per Tabel

#### Tabel Domain Inti

| Tabel | Nama Objek | Jenis | Definisi Kolom / Ekspresi | Fungsi Utama |
|---|---|---|---|---|
| `users` | `uq_users_employee_code` | `UNIQUE` | `(employee_code)` | Menjamin keunikan NIP/kode karyawan (mengizinkan multiple `NULL` di PostgreSQL) |
| `users` | `uq_users_email` | `UNIQUE` | `(email)` | Menjamin keunikan alamat email login |
| `users` | `chk_users_role` | `CHECK` | `role IN ('petugas', 'pengawas', 'admin')` | Membatasi nilai peran pada level DB |
| `users` | `idx_users_role_active` | Partial `INDEX` | `(role, is_active) WHERE deleted_at IS NULL` | Mempercepat daftar pilihan petugas aktif saat menyusun jadwal |
| `client_locations` | `uq_client_locations_code` | `UNIQUE` | `(code)` | Menjamin keunikan kode lokasi klien (mis. `KL-JKT-01`) |
| `client_locations` | `chk_client_locations_latitude` | `CHECK` | `latitude BETWEEN -90.0000000 AND 90.0000000` | Validasi rentang garis lintang |
| `client_locations` | `chk_client_locations_longitude` | `CHECK` | `longitude BETWEEN -180.0000000 AND 180.0000000` | Validasi rentang garis bujur |
| `client_locations` | `chk_client_locations_radius` | `CHECK` | `radius_meters BETWEEN 10 AND 5000` | Menjaga radius *geofence* dalam batas operasional wajar (10 m – 5 km) |
| `client_locations` | `idx_client_locations_active_name` | Partial `INDEX` | `(is_active, name) WHERE deleted_at IS NULL` | Mempercepat dropdown dan pencarian lokasi aktif |
| `shifts` | `uq_shifts_code` | `UNIQUE` | `(code)` | Menjamin keunikan kode shift (`PAGI`, `SIANG`, `MALAM`) |
| `shifts` | `chk_shifts_overnight_times` | `CHECK` | `(is_overnight = FALSE AND end_time > start_time) OR (is_overnight = TRUE AND end_time <= start_time)` | Memastikan konsistensi jam shift normal vs lintas tengah malam |
| `shifts` | `chk_shifts_early_check_in` | `CHECK` | `early_check_in_minutes BETWEEN 0 AND 360` | Batas buka absen masuk sebelum `start_time` (0–6 jam) |
| `shifts` | `chk_shifts_late_tolerance` | `CHECK` | `late_tolerance_minutes BETWEEN 0 AND 180` | Batas toleransi keterlambatan (0–3 jam) |
| `shifts` | `chk_shifts_check_in_close` | `CHECK` | `check_in_close_after_minutes BETWEEN 0 AND 720` | Batas tutup absen masuk setelah `start_time` (0–12 jam) |
| `shifts` | `chk_shifts_check_out_open` | `CHECK` | `check_out_open_before_minutes BETWEEN 0 AND 240` | Batas buka absen pulang sebelum `end_time` (0–4 jam) |
| `shifts` | `chk_shifts_early_leave_tol` | `CHECK` | `early_leave_tolerance_minutes BETWEEN 0 AND 120` | Batas toleransi pulang cepat (0–2 jam) |
| `shifts` | `chk_shifts_check_out_close` | `CHECK` | `check_out_close_after_minutes BETWEEN 0 AND 480` | Batas tutup absen pulang setelah `end_time` (0–8 jam) |
| `shifts` | `idx_shifts_active_start_time` | Partial `INDEX` | `(is_active, start_time) WHERE deleted_at IS NULL` | Mempercepat pengurutan master shift aktif |
| `work_schedules` | `chk_work_schedules_status` | `CHECK` | `status IN ('scheduled', 'completed', 'cancelled')` | Validasi siklus status jadwal kerja |
| `work_schedules` | `uq_work_schedules_user_date_shift_active` | Partial `UNIQUE INDEX` | `(user_id, work_date, shift_id) WHERE deleted_at IS NULL AND status <> 'cancelled'` | Mencegah duplikasi jadwal aktif untuk petugas, tanggal, dan shift yang sama |
| `work_schedules` | `idx_work_schedules_user_date_status` | Partial `INDEX` | `(user_id, work_date, status) WHERE deleted_at IS NULL` | Kueri jadwal aktif hari ini (serta kemarin untuk *overnight*) pada halaman **Absensi foto** |
| `work_schedules` | `idx_work_schedules_date_location` | Partial `INDEX` | `(work_date, client_location_id, shift_id) WHERE deleted_at IS NULL` | Kueri pemantauan jadwal lintas petugas & multi-lokasi oleh Pengawas/Admin |
| `attendances` | `uq_attendances_schedule_mode` | `UNIQUE` | `(work_schedule_id, mode)` | Mencegah absensi ganda untuk mode yang sama pada satu jadwal |
| `attendances` | `chk_attendances_latitude` / `longitude` | `CHECK` | `-90..90` / `-180..180` | Validasi rentang koordinat GPS perangkat |
| `attendances` | `chk_attendances_accuracy` / `distance` | `CHECK` | `accuracy_meters IS NULL OR >= 0` / `distance_meters >= 0` | Menjamin akurasi dan jarak Haversine non-negatif |
| `attendances` | `chk_attendances_geofence_status` | `CHECK` | `geofence_status IN ('valid', 'out_of_radius', 'invalid_accuracy')` | Validasi status hasil evaluasi *geofence* server |
| `attendances` | `idx_attendances_user_recorded_at` | `INDEX` | `(user_id, recorded_at DESC)` | Mempercepat tampilan **Riwayat absensi** pribadi petugas |
| `attendances` | `idx_attendances_location_recorded_at` | `INDEX` | `(client_location_id, recorded_at DESC)` | Mempercepat filter monitoring absensi per lokasi klien |
| `attendances` | `idx_attendances_recorded_at_mode_status` | `INDEX` | `(recorded_at DESC, mode, status)` | Mempercepat rekap status harian (tepat waktu, terlambat, pulang cepat) |

#### Tabel Infrastruktur Laravel Bawaan

| Tabel | Kunci & Indeks PostgreSQL | Peran |
|---|---|---|
| `password_reset_tokens` | `PRIMARY KEY (email)` | Mencegah duplikasi token reset aktif per email |
| `sessions` | `PRIMARY KEY (id)`, `idx_sessions_user_id (user_id)`, `idx_sessions_last_activity (last_activity)` | Pencarian sesi per pengguna dan pembersihan sesi kedaluwarsa |
| `cache` | `PRIMARY KEY (key)`, `idx_cache_expiration (expiration)` | Lookup kunci cache dan pembersihan entri kedaluwarsa |
| `cache_locks` | `PRIMARY KEY (key)`, `idx_cache_locks_expiration (expiration)` | Penguncian atomik terdistribusi |
| `jobs` | `PRIMARY KEY (id)`, `idx_jobs_queue (queue)`, `CHECK (attempts >= 0)` | Pengambilan antrean tugas asinkron per nama `queue` |
| `job_batches` | `PRIMARY KEY (id)` | Pelacakan progres batch antrean |
| `failed_jobs` | `PRIMARY KEY (id)`, `uq_failed_jobs_uuid UNIQUE (uuid)`, `idx_failed_jobs_conn_queue_failed_at (connection, queue, failed_at)` | Audit dan *retry* tugas antrean yang gagal |

---

## 7. Verifikasi Konsistensi dengan `DATABASE-SCHEME.md`

Seluruh elemen pada dokumen ini telah diselaraskan 100% dengan [DATABASE-SCHEME.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/DATABASE-SCHEME.md):

1. **Penamaan Tabel & Kolom:** Seluruh 5 tabel domain (`users`, `client_locations`, `shifts`, `work_schedules`, `attendances`) beserta 7 tabel infrastruktur (`password_reset_tokens`, `sessions`, `cache`, `cache_locks`, `jobs`, `job_batches`, `failed_jobs`) menggunakan nama tabel, nama kolom, tipe data PostgreSQL, dan nilai default yang identik.
2. **Aturan Kunci & Kardinalitas:** Seluruh relasi (`work_schedules.user_id`, `work_schedules.created_by`, `work_schedules.client_location_id`, `work_schedules.shift_id`, `attendances.work_schedule_id`, `attendances.user_id`, `attendances.client_location_id`) memetakan arah ketergantungan dan kardinalitas yang tepat (`1:N`, `0..1:N`, serta batas maksimal 2 baris per jadwal pada `attendances`).
3. **Kebijakan Penghapusan & Audit:** Penegakan `ON DELETE RESTRICT` (dan `ON DELETE SET NULL` untuk `created_by`), `SoftDeletes` pada 4 tabel master/jadwal, serta model *append-only* tanpa `SoftDeletes` pada `attendances` konsisten penuh dengan prinsip arsitektur [ARCHITECTURE.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/ARCHITECTURE.md) dan kebutuhan bisnis [PRD.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/PRD.md).
