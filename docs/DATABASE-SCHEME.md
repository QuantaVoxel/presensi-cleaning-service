# Spesifikasi Skema Basis Data PostgreSQL
# Sistem Informasi Absensi & Monitoring — PT Malaka Mitra Global

**Versi Dokumen:** 1.0  
**Tanggal:** 12 Desember 2026  
**Status:** Final untuk Pembuatan Diagram Basis Data & Migrasi Laravel 13  
**Produk:** Sistem Informasi — Absensi & Monitoring (`absensi-cleaning-service`)  
**Perusahaan:** PT Malaka Mitra Global  
**Mesin Basis Data:** PostgreSQL (`DB_CONNECTION=pgsql`, nama basis data `db_absensi_cleaning_service`)  
**Dokumen Acuan:** [PRD.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/PRD.md), [ARCHITECTURE.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/ARCHITECTURE.md), [.env](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/.env), [config/database.php](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/config/database.php), dan [database/migrations/](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/database/migrations)

---

## Daftar Isi

1. [Ringkasan & Prinsip Perancangan Skema](#1-ringkasan--prinsip-perancangan-skema)
2. [Konfigurasi PostgreSQL & Konvensi Tipe Data](#2-konfigurasi-postgresql--konvensi-tipe-data)
3. [Inventaris Entitas & Pemetaan Tabel](#3-inventaris-entitas--pemetaan-tabel)
4. [Spesifikasi Rinci Tabel Domain Utama](#4-spesifikasi-rinci-tabel-domain-utama)
5. [Spesifikasi Tabel Infrastruktur Laravel Bawaan](#5-spesifikasi-tabel-infrastruktur-laravel-bawaan)
6. [Skrip DDL PostgreSQL Lengkap](#6-skrip-ddl-postgresql-lengkap)
7. [Strategi Indeks & Kueri Kritis Operasional](#7-strategi-indeks--kueri-kritis-operasional)
8. [Pemetaan ke Migrasi Laravel 13 & Kebijakan SoftDeletes](#8-pemetaan-ke-migrasi-laravel-13--kebijakan-softdeletes)
9. [Kebijakan Retensi, Pengarsipan Foto Privat & Pemeliharaan](#9-kebijakan-retensi-pengarsipan-foto-privat--pemeliharaan)
10. [Matriks Penyelarasan Antar-Dokumen](#10-matriks-penyelarasan-antar-dokumen)

---

## 1. Ringkasan & Prinsip Perancangan Skema

Dokumen ini menetapkan rancangan skema basis data relasional **PostgreSQL** (`db_absensi_cleaning_service`) untuk mendukung seluruh kebutuhan operasional **PT Malaka Mitra Global**, meliputi pengelolaan **multi-lokasi klien**, pengaturan **master shift**, penyusunan **jadwal kerja** petugas, pencatatan **absensi foto** (**Absen Masuk** dan **Absen Pulang**) dengan **validasi GPS wajib** (*geofencing*), serta pemantauan **status hari ini** dan **riwayat absensi**.

Skema ini dibangun di atas enam prinsip desain basis data:

1. **Integritas Data Ditegakkan di Level PostgreSQL:** Aturan bisnis kritis tidak hanya bergantung pada validasi PHP/Laravel, melainkan dikunci langsung melalui `CHECK` constraints, `UNIQUE` constraints (termasuk *partial unique index*), dan `FOREIGN KEY` dengan kebijakan `ON DELETE` yang ketat.
2. **Satu Sumber Kebenaran Waktu (`TIMESTAMPTZ` & Zona `Asia/Jakarta`):** Seluruh kolom stempel waktu menggunakan `TIMESTAMPTZ` (`TIMESTAMP WITH TIME ZONE`). Aplikasi Laravel (`timezone => 'Asia/Jakarta'`) dan sesi koneksi PostgreSQL beroperasi secara konsisten dalam WIB sehingga konversi dan perbandingan jendela shift akurat di seluruh server.
3. **Model Event Absensi Terpisah (`check_in` & `check_out`):** Tabel `attendances` merekam satu baris per kejadian absensi (`mode`: `'check_in'` atau `'check_out'`) yang terhubung ke `work_schedules` dengan batasan unik `(work_schedule_id, mode)`. Pendekatan ini:
   - Selaras langsung dengan [PRD.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/PRD.md) (§7 & EC-07) dan [ARCHITECTURE.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/ARCHITECTURE.md) (§4.5, §5.3, §5.4, §8) termasuk rute foto per baris `GET /absensi/foto/{attendance}`;
   - Menjamin tidak ada kolom foto/GPS bernilai `NULL` hanya karena petugas baru melakukan Absen Masuk dan belum Absen Pulang;
   - Bersifat *append-only* (insert baru per aksi dengan `SELECT ... FOR UPDATE` pada `work_schedules`), sehingga rekaman Absen Masuk tidak pernah termutasi saat Absen Pulang dikirim.
4. **Presisi Deterministik untuk Koordinat GPS & Jarak:** Koordinat geografis (`latitude`, `longitude`) memakai `NUMERIC(10,7)` (presisi hingga ±1,1 sentimeter di ekuator tanpa galat pembulatan biner IEEE-754), sedangkan hasil perhitungan jarak Haversine (`distance_meters`) dan akurasi perangkat (`accuracy_meters`) memakai `NUMERIC(8,2)`.
5. **Penyimpanan Media Privat & Jejak Audit Permanen:** Tabel `attendances` hanya menyimpan path relatif berkas foto pada disk privat `local` (`storage/app/private`), tidak pernah URL publik. Baris `attendances` tidak menggunakan *soft delete* agar jejak audit kehadiran tidak dapat disembunyikan secara diam-diam.
6. **Kesiapan Kueri Berkecepatan Tinggi:** Seluruh jalur kueri utama — penentuan jadwal aktif hari ini (termasuk shift *overnight*), deteksi bentrok jadwal, riwayat absensi pribadi petugas, dan monitoring lintas lokasi Pengawas/Admin — didukung oleh *composite index* dan *partial index* yang terarah.

---

## 2. Konfigurasi PostgreSQL & Konvensi Tipe Data

### 2.1 Konfigurasi Lingkungan & Koneksi

Mengacu pada [.env](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/.env) dan [config/database.php](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/config/database.php):

| Parameter | Nilai Konfigurasi | Keterangan |
|---|---|---|
| `DB_CONNECTION` | `pgsql` | Driver PDO PostgreSQL (`pdo_pgsql`) |
| `DB_HOST` | `127.0.0.1` | Host server PostgreSQL lokal/target |
| `DB_PORT` | `5432` | Port standar PostgreSQL |
| `DB_DATABASE` | `db_absensi_cleaning_service` | Nama basis data operasional |
| `search_path` | `public` | Skema default PostgreSQL |
| `charset` | `utf8` | Encoding karakter `UTF8` |
| `timezone` sesi | `Asia/Jakarta` | Diselaraskan dengan `config/app.php` (`WIB / UTC+7`) |

### 2.2 Standar Tipe Data PostgreSQL

| Kategori Data | Tipe PostgreSQL Pilihan | Alasan Teknis |
|---|---|---|
| **Primary Key** | `BIGINT GENERATED ALWAYS AS IDENTITY` | Standar SQL modern PostgreSQL (lebih ketat dibanding `BIGSERIAL` karena mencegah penyisipan ID manual tidak sengaja; kompatibel penuh dengan `$table->id()` Laravel saat memakai `identity` atau sequence bigint). |
| **Teks Pendek Terbatas** | `VARCHAR(n)` | Membatasi panjang kode, nama, email, path file, dan status enum secara eksplisit. |
| **Teks Bebas** | `TEXT` | Untuk alamat lokasi klien, catatan jadwal/absensi, payload sesi, dan exception job. |
| **Koordinat Geografis** | `NUMERIC(10,7)` | Rentang `-90.0000000` s.d. `90.0000000` (lintang) dan `-180.0000000` s.d. `180.0000000` (bujur); presisi 7 angka desimal (±1,1 cm) dan deterministik saat audit. *(Catatan: pada lapisan kalkulasi Haversine di PHP `GeofenceService`, nilai dikonversi ke `float` `DOUBLE PRECISION` saat menghitung fungsi trigonometri).* |
| **Jarak & Akurasi GPS** | `NUMERIC(8,2)` | Menyimpan jarak dan akurasi hingga `999999.99` meter dengan presisi dua desimal (sentimeter). |
| **Durasi Menit & Radius** | `SMALLINT` / `INTEGER` | Efisien secara ruang (2 byte untuk toleransi menit, 4 byte untuk `radius_meters`). |
| **Tanggal & Jam** | `DATE`, `TIME(0)`, `TIMESTAMPTZ` | `DATE` untuk tanggal kerja lokal WIB, `TIME(0)` untuk jam shift tanpa detik pecahan, dan `TIMESTAMPTZ` untuk seluruh timestamp kejadian agar bebas ambiguitas zona waktu. |
| **Boolean** | `BOOLEAN` | Tipe native PostgreSQL untuk status aktif (`is_active`) dan penanda shift lintas malam (`is_overnight`). |

---

## 3. Inventaris Entitas & Pemetaan Tabel

Basis data `db_absensi_cleaning_service` terdiri atas **5 tabel domain inti** dan **7 tabel infrastruktur Laravel** (dari 3 berkas migrasi awal di `database/migrations/`).

### 3.1 Tabel Domain Inti

| No | Nama Tabel | Peran Domain | Sumber / Status Migrasi | Kebijakan Hapus |
|---|---|---|---|---|
| 1 | `users` | Akun pengguna (`petugas`, `pengawas`, `admin`), kredensial login, dan status aktif | Perluasan dari `0001_01_01_000000_create_users_table.php` | `SoftDeletes` (`deleted_at`), `is_active = FALSE` untuk blokir akses |
| 2 | `client_locations` | Master multi-lokasi gedung/area klien, koordinat GPS pusat, dan radius geofence | Tabel domain baru | `SoftDeletes` (`deleted_at`), `is_active = FALSE` tanpa menghapus riwayat |
| 3 | `shifts` | Master template shift kerja (`start_time`, `end_time`, flag *overnight*, jendela & toleransi absen) | Tabel domain baru | `SoftDeletes` (`deleted_at`), `is_active = FALSE` |
| 4 | `work_schedules` | Penugasan jadwal kerja petugas ke lokasi klien dan shift pada tanggal tertentu | Tabel domain baru | `SoftDeletes` (`deleted_at`) hanya jika belum ada absensi; status `cancelled` untuk pembatalan |
| 5 | `attendances` | Catatan absensi foto (`check_in` / `check_out`), path foto disk privat, GPS, jarak, geofence, waktu server, keterlambatan/pulang cepat | Tabel domain baru | **Tanpa `SoftDeletes`** (log audit permanen *append-only*) |

### 3.2 Tabel Infrastruktur Laravel Bawaan

| No | Nama Tabel | Sumber Migrasi | Peran |
|---|---|---|---|
| 6 | `password_reset_tokens` | `0001_01_01_000000_create_users_table.php` | Token reset kata sandi berbasis email |
| 7 | `sessions` | `0001_01_01_000000_create_users_table.php` | Penyimpanan sesi autentikasi (`SESSION_DRIVER=database`) |
| 8 | `cache` | `0001_01_01_000001_create_cache_table.php` | Penyimpanan cache aplikasi (`CACHE_STORE=database`) |
| 9 | `cache_locks` | `0001_01_01_000001_create_cache_table.php` | Penguncian atomik untuk cache dan rate limiter |
| 10 | `jobs` | `0001_01_01_000002_create_jobs_table.php` | Antrean background job (`QUEUE_CONNECTION=database`) |
| 11 | `job_batches` | `0001_01_01_000002_create_jobs_table.php` | Metadata batch antrean pekerjaan |
| 12 | `failed_jobs` | `0001_01_01_000002_create_jobs_table.php` | Log pekerjaan antrean yang gagal dieksekusi |

### 3.3 Ringkasan Relasi Antar-Tabel Domain

- `users` **1 : N** `work_schedules` (melalui `work_schedules.user_id` sebagai petugas yang ditugaskan, serta `work_schedules.created_by` sebagai pengawas/admin pembuat jadwal)
- `client_locations` **1 : N** `work_schedules` (setiap jadwal menempatkan petugas di satu lokasi klien; mendukung multi-lokasi lintas tanggal/shift)
- `shifts` **1 : N** `work_schedules` (setiap jadwal mengacu pada satu template shift)
- `work_schedules` **1 : N (maks. 2)** `attendances` (satu jadwal kerja maksimal memiliki 1 baris `'check_in'` dan 1 baris `'check_out'`)
- `users` **1 : N** `attendances` (denormalisasi terkontrol untuk otorisasi `AttendancePolicy` dan filter cepat riwayat pribadi)
- `client_locations` **1 : N** `attendances` (denormalisasi terkontrol untuk filter monitoring lintas lokasi oleh Pengawas/Admin)

---

## 4. Spesifikasi Rinci Tabel Domain Utama

### 4.1 Tabel `users`

Menyimpan identitas seluruh pengguna sistem beserta peran operasional dan status keaktifan akun. Tabel ini memperluas tabel `users` bawaan pada [0001_01_01_000000_create_users_table.php](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/database/migrations/0001_01_01_000000_create_users_table.php).

| Kolom | Tipe PostgreSQL | Null | Default | Constraint & Aturan | Keterangan |
|---|---|---|---|---|---|
| `id` | `BIGINT GENERATED ALWAYS AS IDENTITY` | NO | Auto | `PRIMARY KEY` | ID unik pengguna |
| `employee_code` | `VARCHAR(30)` | YES | `NULL` | `UNIQUE` | Kode/NIP karyawan PT Malaka Mitra Global (mis. `MMG-001`) |
| `name` | `VARCHAR(255)` | NO | — | — | Nama lengkap pengguna (ditampilkan pada panel *Informasi petugas*) |
| `email` | `VARCHAR(255)` | NO | — | `UNIQUE` | Alamat email unik untuk autentikasi |
| `email_verified_at` | `TIMESTAMPTZ` | YES | `NULL` | — | Waktu verifikasi email (kolom bawaan Laravel) |
| `password` | `VARCHAR(255)` | NO | — | — | Hash kata sandi (`bcrypt`, `BCRYPT_ROUNDS=12`) |
| `role` | `VARCHAR(20)` | NO | `'petugas'` | `CHECK (role IN ('petugas', 'pengawas', 'admin'))` | Peran pengguna dalam sistem |
| `phone` | `VARCHAR(20)` | YES | `NULL` | — | Nomor telepon kontak operasional lapangan |
| `is_active` | `BOOLEAN` | NO | `TRUE` | — | Status aktif akun; bila `FALSE`, login & sesi aktif langsung ditolak |
| `remember_token` | `VARCHAR(100)` | YES | `NULL` | — | Token "ingat saya" bawaan autentikasi Laravel |
| `created_at` | `TIMESTAMPTZ` | YES | `NULL` | — | Waktu pembuatan baris |
| `updated_at` | `TIMESTAMPTZ` | YES | `NULL` | — | Waktu pembaruan terakhir |
| `deleted_at` | `TIMESTAMPTZ` | YES | `NULL` | — | Penanda *soft delete* (`SoftDeletes`) |

**Aturan Peran (`users.role`):**
- `petugas`: Staf lapangan *cleaning service* yang melihat jadwal kerja pribadinya, melakukan Absen Masuk & Absen Pulang (foto + GPS), dan melihat riwayat absensi miliknya sendiri.
- `pengawas`: Koordinator lapangan yang mengelola lokasi klien, shift, penugasan jadwal kerja, serta memantau riwayat dan foto absensi seluruh petugas lintas lokasi.
- `admin`: Administrator sistem yang memiliki seluruh wewenang `pengawas` ditambah pengelolaan penuh akun pengguna (`users`), aktivasi/penonaktifan akun, dan pengaturan sistem. Dalam klasifikasi persona tingkat PRD & Arsitektur, nilai `pengawas` dan `admin` bersama-sama merepresentasikan kelompok wewenang **Pengawas/Admin**.

**Indeks Khusus `users`:**
- `idx_users_role_active` pada `(role, is_active) WHERE deleted_at IS NULL` — mempercepat pemilihan daftar petugas aktif saat menyusun jadwal kerja dan daftar monitoring.

---

### 4.2 Tabel `client_locations`

Menyimpan master **multi-lokasi klien** (gedung, kantor, pabrik, atau area kerja milik klien PT Malaka Mitra Global) beserta titik pusat koordinat GPS dan batas radius *geofence* dalam meter.

| Kolom | Tipe PostgreSQL | Null | Default | Constraint & Aturan | Keterangan |
|---|---|---|---|---|---|
| `id` | `BIGINT GENERATED ALWAYS AS IDENTITY` | NO | Auto | `PRIMARY KEY` | ID unik lokasi klien |
| `code` | `VARCHAR(30)` | NO | — | `UNIQUE` | Kode identifikasi lokasi klien (mis. `KL-JKT-01`) |
| `name` | `VARCHAR(150)` | NO | — | — | Nama gedung atau area kerja klien (mis. `Menara Sudirman Lt. 1–5`) |
| `address` | `TEXT` | NO | — | — | Alamat lengkap lokasi klien |
| `latitude` | `NUMERIC(10,7)` | NO | — | `CHECK (latitude BETWEEN -90.0000000 AND 90.0000000)` | Koordinat garis lintang titik pusat lokasi klien |
| `longitude` | `NUMERIC(10,7)` | NO | — | `CHECK (longitude BETWEEN -180.0000000 AND 180.0000000)` | Koordinat garis bujur titik pusat lokasi klien |
| `radius_meters` | `INTEGER` | NO | `100` | `CHECK (radius_meters BETWEEN 10 AND 5000)` | Radius *geofence* maksimal yang diizinkan (meter) |
| `is_active` | `BOOLEAN` | NO | `TRUE` | — | Status aktif lokasi; hanya lokasi aktif yang boleh dipilih pada penugasan jadwal baru dan absensi |
| `notes` | `TEXT` | YES | `NULL` | — | Catatan operasional lokasi (mis. instruksi gerbang masuk atau area absen) |
| `created_at` | `TIMESTAMPTZ` | YES | `NULL` | — | Waktu pembuatan baris |
| `updated_at` | `TIMESTAMPTZ` | YES | `NULL` | — | Waktu pembaruan terakhir |
| `deleted_at` | `TIMESTAMPTZ` | YES | `NULL` | — | Penanda *soft delete* (lokasi yang sudah memiliki jadwal/absensi dinonaktifkan lewat `is_active = FALSE`, bukan dihapus permanen) |

**Indeks Khusus `client_locations`:**
- `idx_client_locations_active_name` pada `(is_active, name) WHERE deleted_at IS NULL` — mempercepat pencarian dan dropdown lokasi klien aktif.

---

### 4.3 Tabel `shifts`

Menyimpan master template shift kerja beserta konfigurasi jendela absen masuk/pulang dan toleransi ketepatan waktu.

| Kolom | Tipe PostgreSQL | Null | Default | Constraint & Aturan | Keterangan |
|---|---|---|---|---|---|
| `id` | `BIGINT GENERATED ALWAYS AS IDENTITY` | NO | Auto | `PRIMARY KEY` | ID unik template shift |
| `code` | `VARCHAR(30)` | NO | — | `UNIQUE` | Kode unik shift (mis. `PAGI`, `SIANG`, `MALAM`) |
| `name` | `VARCHAR(100)` | NO | — | — | Nama shift tampil di UI (mis. `Shift pagi`, `Shift malam`) |
| `start_time` | `TIME(0)` | NO | — | — | Jam mulai shift pada waktu lokal WIB (mis. `08:00:00`) |
| `end_time` | `TIME(0)` | NO | — | — | Jam selesai shift pada waktu lokal WIB (mis. `16:00:00`) |
| `is_overnight` | `BOOLEAN` | NO | `FALSE` | `CHECK ((is_overnight = FALSE AND end_time > start_time) OR (is_overnight = TRUE AND end_time <= start_time))` | Menandakan shift melewati tengah malam (mis. `22:00 – 06:00`) |
| `early_check_in_minutes` | `SMALLINT` | NO | `60` | `CHECK (early_check_in_minutes BETWEEN 0 AND 360)` | Batas menit paling awal absen masuk dibuka sebelum `start_time` |
| `late_tolerance_minutes` | `SMALLINT` | NO | `15` | `CHECK (late_tolerance_minutes BETWEEN 0 AND 180)` | Toleransi keterlambatan (menit) setelah `start_time` sebelum berstatus `'late'` |
| `check_in_close_after_minutes` | `SMALLINT` | NO | `240` | `CHECK (check_in_close_after_minutes BETWEEN 0 AND 720)` | Batas akhir absen masuk masih diterima setelah `start_time` |
| `check_out_open_before_minutes` | `SMALLINT` | NO | `30` | `CHECK (check_out_open_before_minutes BETWEEN 0 AND 240)` | Batas menit paling awal absen pulang dibuka sebelum `end_time` |
| `early_leave_tolerance_minutes` | `SMALLINT` | NO | `0` | `CHECK (early_leave_tolerance_minutes BETWEEN 0 AND 120)` | Toleransi pulang lebih awal (menit) sebelum `end_time` sebelum berstatus `'early_leave'` |
| `check_out_close_after_minutes` | `SMALLINT` | NO | `120` | `CHECK (check_out_close_after_minutes BETWEEN 0 AND 480)` | Batas akhir absen pulang masih diterima setelah `end_time` |
| `is_active` | `BOOLEAN` | NO | `TRUE` | — | Status aktif template shift |
| `created_at` | `TIMESTAMPTZ` | YES | `NULL` | — | Waktu pembuatan baris |
| `updated_at` | `TIMESTAMPTZ` | YES | `NULL` | — | Waktu pembaruan terakhir |
| `deleted_at` | `TIMESTAMPTZ` | YES | `NULL` | — | Penanda *soft delete* |

**Aturan Bisnis Jendela Shift:**
- Jendela **Absen Masuk**: `[start_at - early_check_in_minutes, start_at + check_in_close_after_minutes]`.
  - Jika `recorded_at <= start_at + late_tolerance_minutes` → `status = 'on_time'`, `late_minutes = 0`.
  - Jika `recorded_at > start_at + late_tolerance_minutes` → `status = 'late'`, `late_minutes = selisih menit penuh dari start_at` (atau dari batas toleransi sesuai kebijakan operasional, dicatat eksplisit pada logika `AttendanceService`).
- Jendela **Absen Pulang** (hanya terbuka setelah record `'check_in'` tercatat): `[end_at - check_out_open_before_minutes, end_at + check_out_close_after_minutes]`.
  - Jika `recorded_at < end_at - early_leave_tolerance_minutes` → `status = 'early_leave'`, `early_leave_minutes = selisih menit penuh sebelum end_at`.
  - Jika `recorded_at >= end_at - early_leave_tolerance_minutes` → `status = 'on_time'`, `early_leave_minutes = 0`.
- Untuk `is_overnight = TRUE`, `end_at` dihitung pada tanggal `work_date + 1 hari`.

---

### 4.4 Tabel `work_schedules`

Menyimpan penugasan **Jadwal Kerja** petugas pada kombinasi **Tanggal Kerja (`work_date`) + Lokasi Klien (`client_location_id`) + Shift (`shift_id`)**.

| Kolom | Tipe PostgreSQL | Null | Default | Constraint & Aturan | Keterangan |
|---|---|---|---|---|---|
| `id` | `BIGINT GENERATED ALWAYS AS IDENTITY` | NO | Auto | `PRIMARY KEY` | ID unik jadwal kerja |
| `user_id` | `BIGINT` | NO | — | `FOREIGN KEY REFERENCES users(id) ON DELETE RESTRICT` | Petugas yang ditugaskan |
| `client_location_id` | `BIGINT` | NO | — | `FOREIGN KEY REFERENCES client_locations(id) ON DELETE RESTRICT` | Lokasi klien tempat petugas bertugas |
| `shift_id` | `BIGINT` | NO | — | `FOREIGN KEY REFERENCES shifts(id) ON DELETE RESTRICT` | Template shift yang berlaku |
| `work_date` | `DATE` | NO | — | — | Tanggal dimulainya shift kerja (zona WIB) |
| `status` | `VARCHAR(20)` | NO | `'scheduled'` | `CHECK (status IN ('scheduled', 'completed', 'cancelled'))` | Status siklus jadwal (`scheduled`: aktif terjadwal, `completed`: Masuk & Pulang selesai, `cancelled`: dibatalkan sebelum absen) |
| `notes` | `TEXT` | YES | `NULL` | — | Catatan penempatan/instruksi kerja dari Pengawas/Admin |
| `created_by` | `BIGINT` | YES | `NULL` | `FOREIGN KEY REFERENCES users(id) ON DELETE SET NULL` | ID Pengawas/Admin pembuat jadwal |
| `created_at` | `TIMESTAMPTZ` | YES | `NULL` | — | Waktu pembuatan baris |
| `updated_at` | `TIMESTAMPTZ` | YES | `NULL` | — | Waktu pembaruan terakhir |
| `deleted_at` | `TIMESTAMPTZ` | YES | `NULL` | — | Penanda *soft delete* |

**Constraint Unik & Anti-Bentrok:**
1. **Partial Unique Index `uq_work_schedules_user_date_shift_active`**:
   ```sql
   CREATE UNIQUE INDEX uq_work_schedules_user_date_shift_active
       ON work_schedules (user_id, work_date, shift_id)
       WHERE deleted_at IS NULL AND status <> 'cancelled';
   ```
   Menjamin **maksimal 1 jadwal aktif** untuk kombinasi `(user_id, work_date, shift_id)` sekaligus tetap mengizinkan penugasan ulang jika jadwal sebelumnya dibatalkan (`cancelled`) atau di-*soft-delete*.
2. **Validasi Anti-Bentrok Jam (`ScheduleService`)**: Sebelum menyimpan jadwal baru/perubahan jadwal, aplikasi memeriksa seluruh jadwal aktif milik `user_id` pada `work_date - 1 hari`, `work_date`, dan `work_date + 1 hari` untuk memastikan rentang interval waktu `[start_at, end_at]` tidak saling tumpang tindih dengan shift lain (misalnya petugas tidak boleh merangkap `Shift pagi` dan shift lain yang jamnya bertabrakan pada hari yang sama, termasuk shift *overnight*).

**Indeks Khusus `work_schedules`:**
- `idx_work_schedules_user_date_status` pada `(user_id, work_date, status) WHERE deleted_at IS NULL` — indeks utama halaman **Absensi foto** & **Jadwal kerja** petugas untuk mengambil jadwal hari ini (dan kemarin untuk shift *overnight*).
- `idx_work_schedules_date_location` pada `(work_date, client_location_id, shift_id) WHERE deleted_at IS NULL` — indeks utama daftar jadwal & monitoring Pengawas/Admin per tanggal dan lokasi klien.

---

### 4.5 Tabel `attendances`

Menyimpan catatan **Absensi Foto** (`check_in` untuk **Absen Masuk** dan `check_out` untuk **Absen Pulang**), path foto di disk privat, koordinat GPS perangkat, jarak terukur terhadap titik pusat lokasi klien, status validasi *geofence*, waktu server `TIMESTAMPTZ`, status keterlambatan/pulang cepat, dan catatan.

| Kolom | Tipe PostgreSQL | Null | Default | Constraint & Aturan | Keterangan |
|---|---|---|---|---|---|
| `id` | `BIGINT GENERATED ALWAYS AS IDENTITY` | NO | Auto | `PRIMARY KEY` | ID unik catatan absensi |
| `work_schedule_id` | `BIGINT` | NO | — | `FOREIGN KEY REFERENCES work_schedules(id) ON DELETE RESTRICT` | Jadwal kerja yang mendasari absensi |
| `user_id` | `BIGINT` | NO | — | `FOREIGN KEY REFERENCES users(id) ON DELETE RESTRICT` | Petugas pemilik absensi (disinkronkan dari `work_schedules.user_id`) |
| `client_location_id` | `BIGINT` | NO | — | `FOREIGN KEY REFERENCES client_locations(id) ON DELETE RESTRICT` | Lokasi klien penempatan (disinkronkan dari `work_schedules.client_location_id`) |
| `mode` | `VARCHAR(20)` | NO | — | `CHECK (mode IN ('check_in', 'check_out'))` | Mode absensi otoritatif yang ditetapkan server |
| `recorded_at` | `TIMESTAMPTZ` | NO | — | — | Waktu server otoritatif saat absensi tercatat (WIB) |
| `status` | `VARCHAR(20)` | NO | — | `CHECK ((mode = 'check_in' AND status IN ('on_time', 'late')) OR (mode = 'check_out' AND status IN ('on_time', 'early_leave')))` | Status ketepatan waktu: `'on_time'` (Tepat waktu/Hadir), `'late'` (Terlambat saat masuk), `'early_leave'` (Pulang cepat saat pulang) |
| `late_minutes` | `SMALLINT` | NO | `0` | `CHECK (late_minutes >= 0 AND (mode = 'check_in' OR late_minutes = 0))` | Durasi keterlambatan dalam menit (selalu `0` untuk `check_out` dan `check_in` tepat waktu) |
| `early_leave_minutes` | `SMALLINT` | NO | `0` | `CHECK (early_leave_minutes >= 0 AND (mode = 'check_out' OR early_leave_minutes = 0))` | Durasi pulang cepat dalam menit (selalu `0` untuk `check_in` dan `check_out` tepat waktu) |
| `latitude` | `NUMERIC(10,7)` | NO | — | `CHECK (latitude BETWEEN -90.0000000 AND 90.0000000)` | Garis lintang GPS perangkat petugas saat mengirim foto |
| `longitude` | `NUMERIC(10,7)` | NO | — | `CHECK (longitude BETWEEN -180.0000000 AND 180.0000000)` | Garis bujur GPS perangkat petugas saat mengirim foto |
| `accuracy_meters` | `NUMERIC(8,2)` | YES | `NULL` | `CHECK (accuracy_meters IS NULL OR accuracy_meters >= 0)` | Akurasi pembacaan GPS yang dilaporkan `Geolocation API` (meter) |
| `distance_meters` | `NUMERIC(8,2)` | NO | — | `CHECK (distance_meters >= 0)` | Jarak Haversine (meter) antara GPS perangkat dan titik `client_locations` |
| `geofence_status` | `VARCHAR(20)` | NO | `'valid'` | `CHECK (geofence_status IN ('valid', 'out_of_radius', 'invalid_accuracy'))` | Hasil evaluasi geofence server; absensi sah pada produksi bernilai `'valid'` |
| `photo_disk` | `VARCHAR(30)` | NO | `'local'` | `CHECK (photo_disk = 'local')` | Nama disk penyimpanan Laravel; dikunci ke `'local'` (`storage/app/private`) |
| `photo_path` | `VARCHAR(255)` | NO | — | `CHECK (length(trim(photo_path)) > 0)` | Path relatif berkas JPEG di disk privat (mis. `attendances/2026/12/14/schedule-15-check_in-uuid.jpg`) |
| `notes` | `TEXT` | YES | `NULL` | — | Catatan tambahan petugas atau catatan verifikasi pengawas |
| `created_at` | `TIMESTAMPTZ` | YES | `NULL` | — | Waktu pembuatan baris |
| `updated_at` | `TIMESTAMPTZ` | YES | `NULL` | — | Waktu pembaruan terakhir |

**Constraint Unik Wajib:**
- `CONSTRAINT uq_attendances_schedule_mode UNIQUE (work_schedule_id, mode)`  
  Menegakkan aturan bisnis **AB-05** di level mesin basis data: setiap `work_schedule_id` hanya boleh memiliki paling banyak 1 baris `'check_in'` dan 1 baris `'check_out'`. Pengiriman ganda (klik ganda atau dua tab paralel) pasti ditolak PostgreSQL apabila terjadi *race condition*.

**Catatan Penentuan Status Kehadiran Gabungan di UI (*Riwayat absensi*):**
Sesuai [PRD.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/PRD.md) (§4.4) dan [ARCHITECTURE.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/ARCHITECTURE.md) (§4.5), tampilan ringkasan status per jadwal pada halaman **Riwayat absensi** diturunkan dari pasangan baris `attendances` milik `work_schedule_id`:
- Terdapat `'check_in'` dengan `status = 'on_time'` dan sudah ada `'check_out'` → **Hadir**
- Terdapat `'check_in'` dengan `status = 'late'` → **Terlambat** (`+ {late_minutes} menit`)
- Terdapat `'check_in'` tanpa `'check_out'` → **Belum Pulang**
- Terdapat `'check_out'` dengan `status = 'early_leave'` → **Pulang Cepat** (`- {early_leave_minutes} menit`)

**Indeks Khusus `attendances`:**
- `idx_attendances_user_recorded_at` pada `(user_id, recorded_at DESC)` — mendukung halaman **Riwayat absensi** petugas (urutan terbaru) dan filter tanggal.
- `idx_attendances_location_recorded_at` pada `(client_location_id, recorded_at DESC)` — mendukung pemantauan lintas lokasi oleh Pengawas/Admin.
- `idx_attendances_recorded_at_status` pada `(recorded_at DESC, mode, status)` — mendukung filter laporan harian & dashboard ringkasan Pengawas/Admin.

---

## 5. Spesifikasi Tabel Infrastruktur Laravel Bawaan

Tabel-tabel berikut berasal dari 3 migrasi awal Laravel 13 di [database/migrations/](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/database/migrations) dan tetap dipertahankan pada database `db_absensi_cleaning_service`:

| Tabel | Kolom Kunci | Tipe PostgreSQL | Indeks & Constraint | Keterangan |
|---|---|---|---|---|
| `password_reset_tokens` | `email`, `token`, `created_at` | `VARCHAR(255)`, `VARCHAR(255)`, `TIMESTAMPTZ` | `PRIMARY KEY (email)` | Token reset password pengguna |
| `sessions` | `id`, `user_id`, `ip_address`, `user_agent`, `payload`, `last_activity` | `VARCHAR(255)`, `BIGINT`, `VARCHAR(45)`, `TEXT`, `TEXT`, `INTEGER` | `PRIMARY KEY (id)`, `INDEX (user_id)`, `INDEX (last_activity)` | Sesi login web (`SESSION_DRIVER=database`); direkomendasikan menambah FK `user_id` opsional atau pembersihan berkala |
| `cache` | `key`, `value`, `expiration` | `VARCHAR(255)`, `TEXT`, `BIGINT` | `PRIMARY KEY (key)`, `INDEX (expiration)` | Cache store PostgreSQL (`CACHE_STORE=database`) |
| `cache_locks` | `key`, `owner`, `expiration` | `VARCHAR(255)`, `VARCHAR(255)`, `BIGINT` | `PRIMARY KEY (key)`, `INDEX (expiration)` | Distributed atomic locks |
| `jobs` | `id`, `queue`, `payload`, `attempts`, `reserved_at`, `available_at`, `created_at` | `BIGINT GENERATED ALWAYS AS IDENTITY`, `VARCHAR(255)`, `TEXT`, `SMALLINT`, `INTEGER`, `INTEGER`, `INTEGER` | `PRIMARY KEY (id)`, `INDEX (queue)` | Antrean tugas asinkron (`QUEUE_CONNECTION=database`) |
| `job_batches` | `id`, `name`, `total_jobs`, `pending_jobs`, `failed_jobs`, `failed_job_ids`, `options`, `cancelled_at`, `created_at`, `finished_at` | `VARCHAR(255)`, `VARCHAR(255)`, `INTEGER`, `INTEGER`, `INTEGER`, `TEXT`, `TEXT`, `INTEGER`, `INTEGER`, `INTEGER` | `PRIMARY KEY (id)` | Batch job Laravel |
| `failed_jobs` | `id`, `uuid`, `connection`, `queue`, `payload`, `exception`, `failed_at` | `BIGINT GENERATED ALWAYS AS IDENTITY`, `VARCHAR(255)`, `TEXT`, `TEXT`, `TEXT`, `TEXT`, `TIMESTAMPTZ` | `PRIMARY KEY (id)`, `UNIQUE (uuid)`, `INDEX (connection, queue, failed_at)` | Catatan kegagalan antrean |

*(Catatan PostgreSQL: Pada driver PostgreSQL, kolom `mediumText` dan `longText` dari Laravel Schema Builder otomatis dipetakan menjadi tipe `TEXT` yang mampu menampung hingga ~1 GB per nilai.)*

---

## 6. Skrip DDL PostgreSQL Lengkap

Skrip DDL berikut merepresentasikan definisi skema target lengkap untuk basis data **`db_absensi_cleaning_service`** pada PostgreSQL 15/16+:

```sql
-- =============================================================================
-- Basis Data : db_absensi_cleaning_service
-- Sistem     : Sistem Informasi Absensi & Monitoring — PT Malaka Mitra Global
-- Zona Waktu : Asia/Jakarta (WIB)
-- =============================================================================

SET TIME ZONE 'Asia/Jakarta';

-- -----------------------------------------------------------------------------
-- 1. Tabel: users (Memperluas migrasi awal 0001_01_01_000000_create_users_table)
-- -----------------------------------------------------------------------------
CREATE TABLE users (
    id                 BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    employee_code      VARCHAR(30) NULL,
    name               VARCHAR(255) NOT NULL,
    email              VARCHAR(255) NOT NULL,
    email_verified_at  TIMESTAMPTZ NULL,
    password           VARCHAR(255) NOT NULL,
    role               VARCHAR(20) NOT NULL DEFAULT 'petugas',
    phone              VARCHAR(20) NULL,
    is_active          BOOLEAN NOT NULL DEFAULT TRUE,
    remember_token     VARCHAR(100) NULL,
    created_at         TIMESTAMPTZ NULL,
    updated_at         TIMESTAMPTZ NULL,
    deleted_at         TIMESTAMPTZ NULL,

    CONSTRAINT uq_users_employee_code UNIQUE (employee_code),
    CONSTRAINT uq_users_email UNIQUE (email),
    CONSTRAINT chk_users_role CHECK (role IN ('petugas', 'pengawas', 'admin'))
);

CREATE INDEX idx_users_role_active
    ON users (role, is_active)
    WHERE deleted_at IS NULL;

-- -----------------------------------------------------------------------------
-- 2. Tabel: client_locations (Master Multi-Lokasi Klien & Geofence)
-- -----------------------------------------------------------------------------
CREATE TABLE client_locations (
    id             BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    code           VARCHAR(30) NOT NULL,
    name           VARCHAR(150) NOT NULL,
    address        TEXT NOT NULL,
    latitude       NUMERIC(10,7) NOT NULL,
    longitude      NUMERIC(10,7) NOT NULL,
    radius_meters  INTEGER NOT NULL DEFAULT 100,
    is_active      BOOLEAN NOT NULL DEFAULT TRUE,
    notes          TEXT NULL,
    created_at     TIMESTAMPTZ NULL,
    updated_at     TIMESTAMPTZ NULL,
    deleted_at     TIMESTAMPTZ NULL,

    CONSTRAINT uq_client_locations_code UNIQUE (code),
    CONSTRAINT chk_client_locations_latitude CHECK (latitude BETWEEN -90.0000000 AND 90.0000000),
    CONSTRAINT chk_client_locations_longitude CHECK (longitude BETWEEN -180.0000000 AND 180.0000000),
    CONSTRAINT chk_client_locations_radius CHECK (radius_meters BETWEEN 10 AND 5000)
);

CREATE INDEX idx_client_locations_active_name
    ON client_locations (is_active, name)
    WHERE deleted_at IS NULL;

-- -----------------------------------------------------------------------------
-- 3. Tabel: shifts (Master Template Shift & Jendela Absensi)
-- -----------------------------------------------------------------------------
CREATE TABLE shifts (
    id                             BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    code                           VARCHAR(30) NOT NULL,
    name                           VARCHAR(100) NOT NULL,
    start_time                     TIME(0) NOT NULL,
    end_time                       TIME(0) NOT NULL,
    is_overnight                   BOOLEAN NOT NULL DEFAULT FALSE,
    early_check_in_minutes         SMALLINT NOT NULL DEFAULT 60,
    late_tolerance_minutes         SMALLINT NOT NULL DEFAULT 15,
    check_in_close_after_minutes   SMALLINT NOT NULL DEFAULT 240,
    check_out_open_before_minutes  SMALLINT NOT NULL DEFAULT 30,
    early_leave_tolerance_minutes  SMALLINT NOT NULL DEFAULT 0,
    check_out_close_after_minutes  SMALLINT NOT NULL DEFAULT 120,
    is_active                      BOOLEAN NOT NULL DEFAULT TRUE,
    created_at                     TIMESTAMPTZ NULL,
    updated_at                     TIMESTAMPTZ NULL,
    deleted_at                     TIMESTAMPTZ NULL,

    CONSTRAINT uq_shifts_code UNIQUE (code),
    CONSTRAINT chk_shifts_overnight_times CHECK (
        (is_overnight = FALSE AND end_time > start_time)
        OR (is_overnight = TRUE AND end_time <= start_time)
    ),
    CONSTRAINT chk_shifts_early_check_in CHECK (early_check_in_minutes BETWEEN 0 AND 360),
    CONSTRAINT chk_shifts_late_tolerance CHECK (late_tolerance_minutes BETWEEN 0 AND 180),
    CONSTRAINT chk_shifts_check_in_close CHECK (check_in_close_after_minutes BETWEEN 0 AND 720),
    CONSTRAINT chk_shifts_check_out_open CHECK (check_out_open_before_minutes BETWEEN 0 AND 240),
    CONSTRAINT chk_shifts_early_leave_tol CHECK (early_leave_tolerance_minutes BETWEEN 0 AND 120),
    CONSTRAINT chk_shifts_check_out_close CHECK (check_out_close_after_minutes BETWEEN 0 AND 480)
);

CREATE INDEX idx_shifts_active_start_time
    ON shifts (is_active, start_time)
    WHERE deleted_at IS NULL;

-- -----------------------------------------------------------------------------
-- 4. Tabel: work_schedules (Jadwal Kerja Petugas per Lokasi & Tanggal)
-- -----------------------------------------------------------------------------
CREATE TABLE work_schedules (
    id                  BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id             BIGINT NOT NULL,
    client_location_id  BIGINT NOT NULL,
    shift_id            BIGINT NOT NULL,
    work_date           DATE NOT NULL,
    status              VARCHAR(20) NOT NULL DEFAULT 'scheduled',
    notes               TEXT NULL,
    created_by          BIGINT NULL,
    created_at          TIMESTAMPTZ NULL,
    updated_at          TIMESTAMPTZ NULL,
    deleted_at          TIMESTAMPTZ NULL,

    CONSTRAINT fk_work_schedules_user
        FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE RESTRICT,
    CONSTRAINT fk_work_schedules_client_location
        FOREIGN KEY (client_location_id) REFERENCES client_locations (id) ON DELETE RESTRICT,
    CONSTRAINT fk_work_schedules_shift
        FOREIGN KEY (shift_id) REFERENCES shifts (id) ON DELETE RESTRICT,
    CONSTRAINT fk_work_schedules_created_by
        FOREIGN KEY (created_by) REFERENCES users (id) ON DELETE SET NULL,
    CONSTRAINT chk_work_schedules_status
        CHECK (status IN ('scheduled', 'completed', 'cancelled'))
);

-- Maksimal 1 jadwal aktif per petugas per tanggal dan shift
CREATE UNIQUE INDEX uq_work_schedules_user_date_shift_active
    ON work_schedules (user_id, work_date, shift_id)
    WHERE deleted_at IS NULL AND status <> 'cancelled';

-- Indeks untuk kueri jadwal hari ini (termasuk shift overnight kemarin)
CREATE INDEX idx_work_schedules_user_date_status
    ON work_schedules (user_id, work_date, status)
    WHERE deleted_at IS NULL;

-- Indeks untuk pemantauan jadwal lintas lokasi Pengawas/Admin
CREATE INDEX idx_work_schedules_date_location
    ON work_schedules (work_date, client_location_id, shift_id)
    WHERE deleted_at IS NULL;

-- -----------------------------------------------------------------------------
-- 5. Tabel: attendances (Catatan Absensi Foto Masuk & Pulang + Validasi GPS)
-- -----------------------------------------------------------------------------
CREATE TABLE attendances (
    id                   BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    work_schedule_id     BIGINT NOT NULL,
    user_id              BIGINT NOT NULL,
    client_location_id   BIGINT NOT NULL,
    mode                 VARCHAR(20) NOT NULL,
    recorded_at          TIMESTAMPTZ NOT NULL,
    status               VARCHAR(20) NOT NULL,
    late_minutes         SMALLINT NOT NULL DEFAULT 0,
    early_leave_minutes  SMALLINT NOT NULL DEFAULT 0,
    latitude             NUMERIC(10,7) NOT NULL,
    longitude            NUMERIC(10,7) NOT NULL,
    accuracy_meters      NUMERIC(8,2) NULL,
    distance_meters      NUMERIC(8,2) NOT NULL,
    geofence_status      VARCHAR(20) NOT NULL DEFAULT 'valid',
    photo_disk           VARCHAR(30) NOT NULL DEFAULT 'local',
    photo_path           VARCHAR(255) NOT NULL,
    notes                TEXT NULL,
    created_at           TIMESTAMPTZ NULL,
    updated_at           TIMESTAMPTZ NULL,

    CONSTRAINT fk_attendances_work_schedule
        FOREIGN KEY (work_schedule_id) REFERENCES work_schedules (id) ON DELETE RESTRICT,
    CONSTRAINT fk_attendances_user
        FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE RESTRICT,
    CONSTRAINT fk_attendances_client_location
        FOREIGN KEY (client_location_id) REFERENCES client_locations (id) ON DELETE RESTRICT,
    CONSTRAINT uq_attendances_schedule_mode
        UNIQUE (work_schedule_id, mode),
    CONSTRAINT chk_attendances_mode
        CHECK (mode IN ('check_in', 'check_out')),
    CONSTRAINT chk_attendances_status_by_mode CHECK (
        (mode = 'check_in' AND status IN ('on_time', 'late'))
        OR (mode = 'check_out' AND status IN ('on_time', 'early_leave'))
    ),
    CONSTRAINT chk_attendances_late_minutes CHECK (
        late_minutes >= 0 AND (mode = 'check_in' OR late_minutes = 0)
    ),
    CONSTRAINT chk_attendances_early_leave_minutes CHECK (
        early_leave_minutes >= 0 AND (mode = 'check_out' OR early_leave_minutes = 0)
    ),
    CONSTRAINT chk_attendances_latitude CHECK (latitude BETWEEN -90.0000000 AND 90.0000000),
    CONSTRAINT chk_attendances_longitude CHECK (longitude BETWEEN -180.0000000 AND 180.0000000),
    CONSTRAINT chk_attendances_accuracy CHECK (accuracy_meters IS NULL OR accuracy_meters >= 0),
    CONSTRAINT chk_attendances_distance CHECK (distance_meters >= 0),
    CONSTRAINT chk_attendances_geofence_status CHECK (
        geofence_status IN ('valid', 'out_of_radius', 'invalid_accuracy')
    ),
    CONSTRAINT chk_attendances_photo_disk CHECK (photo_disk = 'local'),
    CONSTRAINT chk_attendances_photo_path_nonempty CHECK (length(trim(photo_path)) > 0)
);

-- Indeks untuk riwayat absensi pribadi petugas (urutan terbaru)
CREATE INDEX idx_attendances_user_recorded_at
    ON attendances (user_id, recorded_at DESC);

-- Indeks untuk monitoring riwayat absensi per lokasi klien
CREATE INDEX idx_attendances_location_recorded_at
    ON attendances (client_location_id, recorded_at DESC);

-- Indeks untuk filter laporan status dan tanggal lintas petugas
CREATE INDEX idx_attendances_recorded_at_mode_status
    ON attendances (recorded_at DESC, mode, status);

-- -----------------------------------------------------------------------------
-- 6. Tabel Infrastruktur Laravel Bawaan (database/migrations/0001_01_01_*)
-- -----------------------------------------------------------------------------
CREATE TABLE password_reset_tokens (
    email       VARCHAR(255) PRIMARY KEY,
    token       VARCHAR(255) NOT NULL,
    created_at  TIMESTAMPTZ NULL
);

CREATE TABLE sessions (
    id             VARCHAR(255) PRIMARY KEY,
    user_id        BIGINT NULL,
    ip_address     VARCHAR(45) NULL,
    user_agent     TEXT NULL,
    payload        TEXT NOT NULL,
    last_activity  INTEGER NOT NULL
);

CREATE INDEX idx_sessions_user_id ON sessions (user_id);
CREATE INDEX idx_sessions_last_activity ON sessions (last_activity);

CREATE TABLE cache (
    key         VARCHAR(255) PRIMARY KEY,
    value       TEXT NOT NULL,
    expiration  BIGINT NOT NULL
);

CREATE INDEX idx_cache_expiration ON cache (expiration);

CREATE TABLE cache_locks (
    key         VARCHAR(255) PRIMARY KEY,
    owner       VARCHAR(255) NOT NULL,
    expiration  BIGINT NOT NULL
);

CREATE INDEX idx_cache_locks_expiration ON cache_locks (expiration);

CREATE TABLE jobs (
    id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    queue         VARCHAR(255) NOT NULL,
    payload       TEXT NOT NULL,
    attempts      SMALLINT NOT NULL CHECK (attempts >= 0),
    reserved_at   INTEGER NULL,
    available_at  INTEGER NOT NULL,
    created_at    INTEGER NOT NULL
);

CREATE INDEX idx_jobs_queue ON jobs (queue);

CREATE TABLE job_batches (
    id              VARCHAR(255) PRIMARY KEY,
    name            VARCHAR(255) NOT NULL,
    total_jobs      INTEGER NOT NULL,
    pending_jobs    INTEGER NOT NULL,
    failed_jobs     INTEGER NOT NULL,
    failed_job_ids  TEXT NOT NULL,
    options         TEXT NULL,
    cancelled_at    INTEGER NULL,
    created_at      INTEGER NOT NULL,
    finished_at     INTEGER NULL
);

CREATE TABLE failed_jobs (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    uuid        VARCHAR(255) NOT NULL,
    connection  TEXT NOT NULL,
    queue       TEXT NOT NULL,
    payload     TEXT NOT NULL,
    exception   TEXT NOT NULL,
    failed_at   TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_failed_jobs_uuid UNIQUE (uuid)
);

CREATE INDEX idx_failed_jobs_conn_queue_failed_at
    ON failed_jobs (connection, queue, failed_at);
```

---

## 7. Strategi Indeks & Kueri Kritis Operasional

### 7.1 Kueri Jadwal Hari Ini & Penentuan Mode Absensi (`AttendanceService`)

Ketika petugas membuka halaman `/absensi-foto` atau mengirim `POST /absensi-foto`, server mengambil jadwal aktif pada tanggal hari ini (WIB) serta tanggal kemarin khusus untuk shift *overnight* (`is_overnight = TRUE`) yang masih berjalan:

```sql
SELECT
    ws.id,
    ws.work_date,
    ws.status AS schedule_status,
    cl.id AS client_location_id,
    cl.name AS location_name,
    cl.address AS location_address,
    cl.latitude AS location_latitude,
    cl.longitude AS location_longitude,
    cl.radius_meters,
    s.id AS shift_id,
    s.code AS shift_code,
    s.name AS shift_name,
    s.start_time,
    s.end_time,
    s.is_overnight,
    s.early_check_in_minutes,
    s.late_tolerance_minutes,
    s.check_in_close_after_minutes,
    s.check_out_open_before_minutes,
    s.early_leave_tolerance_minutes,
    s.check_out_close_after_minutes,
    ci.recorded_at AS check_in_at,
    ci.status AS check_in_status,
    co.recorded_at AS check_out_at,
    co.status AS check_out_status
FROM work_schedules ws
JOIN client_locations cl ON cl.id = ws.client_location_id
JOIN shifts s ON s.id = ws.shift_id
LEFT JOIN attendances ci ON ci.work_schedule_id = ws.id AND ci.mode = 'check_in'
LEFT JOIN attendances co ON co.work_schedule_id = ws.id AND co.mode = 'check_out'
WHERE ws.user_id = $1
  AND ws.deleted_at IS NULL
  AND ws.status <> 'cancelled'
  AND cl.deleted_at IS NULL
  AND cl.is_active = TRUE
  AND s.deleted_at IS NULL
  AND (
      ws.work_date = (NOW() AT TIME ZONE 'Asia/Jakarta')::date
      OR (
          ws.work_date = ((NOW() AT TIME ZONE 'Asia/Jakarta')::date - INTERVAL '1 day')::date
          AND s.is_overnight = TRUE
      )
  )
ORDER BY ws.work_date DESC, s.start_time ASC;
```

- **Indeks yang digunakan:** `idx_work_schedules_user_date_status` (`user_id, work_date, status`) dan `uq_attendances_schedule_mode` (`work_schedule_id, mode`).
- **Penguncian Transaksi saat Submit (`POST /absensi-foto`):**
  Server mengunci baris jadwal terlebih dahulu sebelum menyisipkan ke `attendances`:
  ```sql
  SELECT id, user_id, client_location_id, shift_id, work_date, status
  FROM work_schedules
  WHERE id = $1 AND deleted_at IS NULL
  FOR UPDATE;
  ```

### 7.2 Kueri Riwayat Absensi Petugas & Monitoring Lintas Lokasi

Untuk halaman **Riwayat absensi** (baik pribadi untuk `Petugas` maupun lintas petugas & multi-lokasi untuk `Pengawas/Admin`):

```sql
SELECT
    ws.id AS work_schedule_id,
    ws.work_date,
    u.id AS user_id,
    u.employee_code,
    u.name AS officer_name,
    cl.id AS client_location_id,
    cl.name AS location_name,
    s.name AS shift_name,
    s.start_time,
    s.end_time,
    ci.id AS check_in_id,
    ci.recorded_at AS check_in_at,
    ci.status AS check_in_status,
    ci.late_minutes,
    ci.distance_meters AS check_in_distance_meters,
    co.id AS check_out_id,
    co.recorded_at AS check_out_at,
    co.status AS check_out_status,
    co.early_leave_minutes,
    co.distance_meters AS check_out_distance_meters
FROM work_schedules ws
JOIN users u ON u.id = ws.user_id
JOIN client_locations cl ON cl.id = ws.client_location_id
JOIN shifts s ON s.id = ws.shift_id
LEFT JOIN attendances ci ON ci.work_schedule_id = ws.id AND ci.mode = 'check_in'
LEFT JOIN attendances co ON co.work_schedule_id = ws.id AND co.mode = 'check_out'
WHERE ws.deleted_at IS NULL
  AND ws.work_date BETWEEN $1 AND $2
  AND ($3::BIGINT IS NULL OR ws.client_location_id = $3)
  AND ($4::BIGINT IS NULL OR ws.user_id = $4)
ORDER BY ws.work_date DESC, s.start_time DESC, u.name ASC
LIMIT 25 OFFSET 0;
```

- **Indeks yang digunakan:**
  - Saat filter oleh Petugas (`$4` terisi): `idx_work_schedules_user_date_status`.
  - Saat filter lintas petugas oleh Pengawas/Admin (`$1`, `$2`, `$3`): `idx_work_schedules_date_location`.
  - Saat filter langsung pada `attendances` berdasarkan jam server/status (`recorded_at`, `status`): `idx_attendances_recorded_at_mode_status`, `idx_attendances_user_recorded_at`, dan `idx_attendances_location_recorded_at`.

---

## 8. Pemetaan ke Migrasi Laravel 13 & Kebijakan SoftDeletes

### 8.1 Rencana Urutan Berkas Migrasi (`database/migrations/`)

Migrasi awal bawaan Laravel 13 tetap dipertahankan, diikuti oleh migrasi tambahan untuk kolom domain `users` serta empat tabel operasional baru sesuai urutan dependensi *foreign key*:

| Urutan | Nama File Migrasi | Target Tabel | Catatan Implementasi Laravel 13 |
|---|---|---|---|
| 1 | `0001_01_01_000000_create_users_table.php` *(sudah ada)* | `users`, `password_reset_tokens`, `sessions` | Dipertahankan apa adanya; tidak diubah secara destruktif |
| 2 | `0001_01_01_000001_create_cache_table.php` *(sudah ada)* | `cache`, `cache_locks` | Dipertahankan apa adanya |
| 3 | `0001_01_01_000002_create_jobs_table.php` *(sudah ada)* | `jobs`, `job_batches`, `failed_jobs` | Dipertahankan apa adanya |
| 4 | `2026_12_12_000001_add_operational_columns_to_users_table.php` | `users` | Menambah `employee_code`, `role`, `phone`, `is_active`, `softDeletesTz()`; tambah `CHECK (role IN (...))` & partial index via `DB::statement()` |
| 5 | `2026_12_12_000002_create_client_locations_table.php` | `client_locations` | Menggunakan `decimal('latitude', 10, 7)`, `decimal('longitude', 10, 7)`, `integer('radius_meters')->default(100)`, `timestampsTz()`, `softDeletesTz()`, serta `CHECK` constraints PostgreSQL |
| 6 | `2026_12_12_000003_create_shifts_table.php` | `shifts` | Menggunakan `time('start_time', 0)`, `time('end_time', 0)`, `smallInteger(...)`, `timestampsTz()`, `softDeletesTz()`, dan `CHECK` constraint `is_overnight` |
| 7 | `2026_12_12_000004_create_work_schedules_table.php` | `work_schedules` | Menggunakan `foreignId(...)->constrained()->restrictOnDelete()`, `date('work_date')`, `timestampsTz()`, `softDeletesTz()`, dan partial unique index PostgreSQL |
| 8 | `2026_12_12_000005_create_attendances_table.php` | `attendances` | Menggunakan `timestampTz('recorded_at')`, `decimal` untuk koordinat/jarak, `unique(['work_schedule_id', 'mode'])`, `CHECK` constraints PostgreSQL, dan **tanpa** `softDeletes` |

### 8.2 Catatan Teknis Blueprint Laravel 13 untuk PostgreSQL

1. **Tipe `TIMESTAMPTZ`:** Gunakan `$table->timestampTz(...)`, `$table->timestampsTz()`, dan `$table->softDeletesTz()` agar PostgreSQL menciptakan kolom `TIMESTAMP WITH TIME ZONE`, bukan `TIMESTAMP WITHOUT TIME ZONE`.
2. **Primary Key Identity:** Pada PostgreSQL, `$table->id()` bawaan Laravel menghasilkan `BIGSERIAL` (atau dapat memakai `generatedAs()`/`$table->bigIncrements()` maupun `$table->integer('id')->generatedAs()->always()` / `DB::statement` bila ingin memaksakan `GENERATED ALWAYS AS IDENTITY`). Keduanya menghasilkan integer 64-bit `bigint` yang sepenuhnya kompatibel dengan `foreignId(...)`.
3. **CHECK Constraints & Partial Indexes:** Karena `Illuminate\Database\Schema\Blueprint` tidak memiliki DSL native untuk `CHECK (...)` maupun `CREATE UNIQUE INDEX ... WHERE ...`, setiap migrasi di atas wajib menambahkan constraint PostgreSQL tersebut via `DB::statement(...)` di `up()` (dan menghapus indeks/constraint terkait secara bersih di `down()`), hanya dijalankan saat `DB::getDriverName() === 'pgsql'` apabila perlu menjaga kompatibilitas driver lain, atau langsung di PostgreSQL sebagai mesin target tunggal.
4. **Seeder Awal & Enums:**
   - `UserRole` (`petugas`, `pengawas`, `admin`), `AttendanceMode` (`check_in`, `check_out`), `AttendanceStatus` (`on_time`, `late`, `early_leave`), `GeofenceStatus` (`valid`, `out_of_radius`, `invalid_accuracy`), dan `WorkScheduleStatus` (`scheduled`, `completed`, `cancelled`) dimodelkan sebagai PHP 8.3+ *Backed Enum* di `app/Enums/` dan di-cast langsung pada model Eloquent.

### 8.3 Kebijakan `SoftDeletes` & Aturan `ON DELETE`

| Tabel | Pakai `SoftDeletes`? | Aturan `ON DELETE` Referensial | Kebijakan Operasional |
|---|---|---|---|
| `users` | **Ya** (`deleted_at`) | `RESTRICT` pada `work_schedules` & `attendances`; `SET NULL` pada `work_schedules.created_by` | Penonaktifan rutin memakai `is_active = FALSE`. `softDeletes` dipakai untuk pengarsipan akun pegawai yang sudah keluar tanpa merusak nama petugas pada riwayat absensi lama. |
| `client_locations` | **Ya** (`deleted_at`) | `RESTRICT` pada `work_schedules` & `attendances` | Lokasi klien yang pernah dipakai jadwal/absensi tidak boleh dihapus permanen (`PRD.md` FR-01.2); cukup ubah `is_active = FALSE` atau soft delete jika tidak lagi bermitra. |
| `shifts` | **Ya** (`deleted_at`) | `RESTRICT` pada `work_schedules` | Template shift lama tetap terbaca pada riwayat jadwal kerja. |
| `work_schedules` | **Ya** (`deleted_at`) | `RESTRICT` pada `attendances` | Jadwal yang belum memiliki catatan `attendances` dapat dibatalkan (`status = 'cancelled'`) atau di-soft-delete. Jadwal yang sudah memiliki baris di `attendances` **terkunci** dari penghapusan. |
| `attendances` | **Tidak** | Tidak ada tabel anak; merujuk ke `work_schedules`, `users`, `client_locations` via `RESTRICT` | Bersifat *immutable audit trail*. Petugas dan Pengawas/Admin tidak dapat menghapus catatan absensi yang sudah sah tercatat. |

---

## 9. Kebijakan Retensi, Pengarsipan Foto Privat & Pemeliharaan

### 9.1 Kebijakan Retensi Foto Dokumentasi (`storage/app/private`)

Sesuai [ARCHITECTURE.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/ARCHITECTURE.md) (§5.4), seluruh berkas foto absensi disimpan pada disk privat `local` dengan pola struktur direktori berbasis tanggal WIB:

```text
storage/app/private/attendances/{YYYY}/{MM}/{DD}/schedule-{work_schedule_id}-{mode}-{uuid}.jpg
```

Kebijakan siklus hidup foto ditetapkan dalam tiga fase:

| Fase Retensi | Rentang Usia Data | Lokasi & Status Penyimpanan | Akses & Mekanisme Otomatis |
|---|---|---|---|
| **Fase Aktif (Hot)** | `0 – 12 bulan` sejak `recorded_at` | Disk privat `local` (`storage/app/private/attendances/...`), format JPEG kualitas `0.85` (maks. `2048 KB`, rata-rata ~80–250 KB per foto) | Dapat diakses langsung secara *streaming* via rute terotorisasi `GET /absensi/foto/{attendance}` oleh pemilik atau Pengawas/Admin. |
| **Fase Arsip (Cold)** | `> 12 – 24 bulan` (atau sesuai masa kontrak klien) | Dipindahkan/disinkronkan secara periodik (bulanan per folder `{YYYY}/{MM}`) ke penyimpanan arsip privat terenkripsi (*object storage* privat non-publik / volume arsip cadangan) | Metadata baris `attendances` di PostgreSQL tetap aktif untuk audit dan rekap kehadiran; bila berkas foto telah dipindahkan ke arsip dingin, `AttendancePhotoController` menampilkan keterangan status arsip atau mengambilnya dari arsip sesuai kebijakan akses admin. |
| **Fase Pembersihan Akhir (Purge)** | `> 24 bulan` (atau setelah kewajiban audit ketenagakerjaan & kontrak klien berakhir) | Penghapusan permanen berkas fisik `.jpg` pada direktori bulanan yang telah habis masa retensinya | Dijalankan melalui command Artisan terjadwal (`php artisan attendance:prune-photos`) yang disetujui administrator, disertai pencatatan log audit penghapusan. |

### 9.2 Pencegahan & Pembersihan Berkas Yatim (*Orphan File Hygiene*)

1. **Kompensasi Real-Time:** Apabila penulisan file ke `Storage::disk('local')` berhasil tetapi transaksi `DB::transaction(...)` ke PostgreSQL gagal, blok `catch` di `AttendanceService` langsung memanggil `Storage::disk('local')->delete($storedPath)` sebelum mengembalikan error.
2. **Rekonsiliasi Harian:** Command terjadwal harian memindai direktori tanggal `H-1` pada `storage/app/private/attendances/` untuk memverifikasi setiap berkas `.jpg` memiliki pasangan `photo_path` yang valid di tabel `attendances`. Berkas yatim yang berusia > 24 jam (misalnya akibat kegagalan proses mendadak/crash server tepat setelah penulisan disk) dihapus otomatis dan dicatat di log aplikasi.

### 9.3 Retensi Data Relasional PostgreSQL & Pemeliharaan

| Objek Basis Data | Kebijakan Retensi & Pemeliharaan |
|---|---|
| **`attendances` & `work_schedules`** | Disimpan aktif minimal **24 bulan** di tabel utama PostgreSQL untuk kepatuhan audit kehadiran dan sengketa tagihan klien. Apabila pertumbuhan data melampaui **5 juta baris** (estimasi ~4–5 tahun pada ribuan petugas), tabel `attendances` siap ditingkatkan menjadi *PostgreSQL Declarative Range Partitioning* per tahun berdasarkan `recorded_at`. |
| **`sessions`** | Sesi kedaluwarsa (`last_activity` melewati `SESSION_LIFETIME` 120 menit) dibersihkan otomatis oleh mekanisme *session garbage collection* Laravel dan dapat dijadwalkan pembersihannya saat jam sepi (02.00 WIB). |
| **`cache` & `cache_locks`** | Entri cache kadaluarsa dibersihkan periodik via `php artisan cache:prune-stale-tags` / pembersihan baris `expiration < extract(epoch from now())`. |
| **`failed_jobs`** | Dipantau berkala dan dibersihkan via `php artisan queue:prune-failed --hours=720` (retensi 30 hari). |
| **Backup & Pemeliharaan PostgreSQL** | `pg_dump` terkompresi harian otomatis di luar jam operasional puncak (01.00 WIB) + *autovacuum* PostgreSQL aktif untuk menjaga performa indeks `work_schedules` dan `attendances`. |

---

## 10. Matriks Penyelarasan Antar-Dokumen

Bagian ini memastikan konsistensi penamaan tabel, kolom, dan peran antara [PRD.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/PRD.md), [ARCHITECTURE.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/ARCHITECTURE.md), dan skema PostgreSQL ini untuk acuan pembuatan [DATABASE-DIAGRAM.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/DATABASE-DIAGRAM.md) serta tahap implementasi:

| Aspek | Istilah Konseptual / Varian Awal | Penetapan Kanonik di `DATABASE-SCHEME.md` | Catatan Konsistensi |
|---|---|---|---|
| **Peran Pengguna** | `Petugas`, `Pengawas/Admin` (kelompok peran) | `users.role` dengan `CHECK (role IN ('petugas', 'pengawas', 'admin'))` | Memisahkan peran `pengawas` (operasional lapangan & monitoring) dan `admin` (administrator sistem penuh); keduanya mewarisi otorisasi **Pengawas/Admin** pada modul operasional. |
| **Radius Geofence** | Radius *geofence* lokasi klien (meter) | `client_locations.radius_meters` (`INTEGER`) | Nama kolom kanonik PostgreSQL ditetapkan `radius_meters` agar ringkas dan seragam di seluruh dokumen (`PRD.md`, `ARCHITECTURE.md`, `DATABASE-DIAGRAM.md`, `DESIGN.md`); model `ClientLocation` memakai atribut `radius_meters`. |
| **Status Validasi Geofence** | Validasi GPS wajib sebelum simpan | `attendances.geofence_status` (`'valid'`, `'out_of_radius'`, `'invalid_accuracy'`) | Menyimpan bukti hasil validasi *geofence* server secara eksplisit pada setiap baris absensi. |
| **Status Ketepatan Waktu** | `OnTime` (*Hadir*), `Late` (*Terlambat*), *Belum Pulang*, `EarlyLeave` (*Pulang Cepat*) | `attendances.status` (`'on_time'`, `'late'`, `'early_leave'`) + `late_minutes` + `early_leave_minutes` | Status *Belum Pulang* tetap diturunkan secara dinamis bila jadwal memiliki `mode = 'check_in'` tanpa `mode = 'check_out'`. |
| **Catatan Lapangan** | Catatan jadwal / absensi | `work_schedules.notes` dan `attendances.notes` (`TEXT NULL`) | Mendukung catatan penugasan pengawas dan keterangan tambahan pada saat absensi. |
