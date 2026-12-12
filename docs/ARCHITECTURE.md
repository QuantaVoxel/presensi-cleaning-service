# Arsitektur Sistem — Sistem Informasi Absensi & Monitoring
# PT Malaka Mitra Global

**Versi Dokumen:** 1.0  
**Tanggal:** 12 Desember 2026  
**Status:** Final untuk Perancangan Basis Data & Diagram Sistem  
**Produk:** Sistem Informasi — Absensi & Monitoring (`absensi-cleaning-service`)  
**Perusahaan:** PT Malaka Mitra Global  
**Dokumen Acuan:** [PRD.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/PRD.md), [DESIGN.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/DESIGN.md), [composer.json](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/composer.json), [.env](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/.env)

---

## Daftar Isi

1. [Ringkasan & Prinsip Arsitektur](#1-ringkasan--prinsip-arsitektur)
2. [Stack Teknologi & Konfigurasi Lingkungan](#2-stack-teknologi--konfigurasi-lingkungan)
3. [Diagram Arsitektur Sistem](#3-diagram-arsitektur-sistem)
4. [Struktur Direktori & Tanggung Jawab Layer](#4-struktur-direktori--tanggung-jawab-layer)
5. [Alur Teknis Utama](#5-alur-teknis-utama)
6. [Keamanan, Reliabilitas & Penanganan Error](#6-keamanan-reliabilitas--penanganan-error)
7. [Strategi Pengujian & Kualitas Kode](#7-strategi-pengujian--kualitas-kode)
8. [Ketertelusuran & Keputusan Arsitektur untuk Dokumen Lanjutan](#8-ketertelusuran--keputusan-arsitektur-untuk-dokumen-lanjutan)

---

## 1. Ringkasan & Prinsip Arsitektur

**Sistem Informasi — Absensi & Monitoring** PT Malaka Mitra Global adalah aplikasi web responsif berbasis arsitektur **monolitik modular Laravel 13** dengan antarmuka **Livewire 4 + Blade + Tailwind CSS (Vite)** dan basis data relasional **PostgreSQL** (`db_absensi_cleaning_service`). Aplikasi ini mengelola penugasan **Jadwal Kerja** petugas *cleaning service* di berbagai **lokasi klien** (*multi-lokasi klien*), pencatatan **Absensi Foto** (**Absen Masuk** dan **Absen Pulang**) menggunakan kamera perangkat secara langsung dengan **validasi GPS wajib** (*geofencing*), serta pemantauan **Status Hari Ini** dan **Riwayat Absensi**.

Arsitektur sistem dibangun di atas enam prinsip utama:

1. **Otoritas Tunggal pada Server (*Server-Authoritative Time & Mode*):** Jam perangkat klien tidak pernah dipercaya. Seluruh perhitungan jendela shift, status keterlambatan, penentuan mode `ABSEN MASUK` vs `ABSEN PULANG`, dan pencatatan waktu menggunakan jam server pada zona waktu `Asia/Jakarta` (WIB).
2. **Validasi Lokasi Tanpa Kepercayaan Buta (*Zero-Trust Client Location*):** Browser hanya mengambil koordinat mentah melalui `Geolocation API` dan menampilkan indikasi awal untuk kenyamanan pengguna. Perhitungan jarak permukaan bumi (*Haversine*) dan verifikasi batas radius *geofence* lokasi klien selalu dijalankan ulang di sisi server.
3. **Media Privat secara Bawaan (*Private-by-Default Media*):** Foto absensi tidak pernah disimpan di disk publik maupun disajikan lewat symlink `public/storage`. Seluruh foto disimpan pada disk privat (`local` -> `storage/app/private`) dan hanya dapat diakses melalui endpoint HTTP terautentikasi yang dilindungi oleh `Policy`.
4. **Konsistensi Atomik Foto & Basis Data:** Tidak boleh ada baris absensi di PostgreSQL yang menunjuk pada berkas foto yang gagal ditulis, dan tidak boleh ada berkas foto yatim di disk privat bila transaksi penyimpanan PostgreSQL gagal.
5. **Pemisahan Jalur Biner Kamera & State UI Reaktif:** Livewire 4 mengelola state halaman administratif, filter riwayat, dan pembaruan status server, sementara tangkapan kamera (`getUserMedia` -> `<canvas>` -> `image/jpeg` 0.85) dan pembacaan GPS dikendalikan di browser lalu dikirim sebagai `multipart/form-data` (`FormData` + `X-CSRF-TOKEN`) ke endpoint controller khusus agar unggahan ringan, cepat, dan mudah dipulihkan saat jaringan gagal.
6. **Kesiapan Konteks Aman (*Secure Context Ready*):** Karena API kamera (`getUserMedia`) dan GPS (`Geolocation API`) hanya berjalan pada *secure context*, seluruh lingkungan staging dan produksi mewajibkan protokol **HTTPS**.

---

## 2. Stack Teknologi & Konfigurasi Lingkungan

### 2.1 Komponen Stack Terpasang

Berdasarkan [composer.json](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/composer.json), [package.json](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/package.json), dan [.env](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/.env), fondasi teknologi yang digunakan adalah sebagai berikut:

| Lapisan | Teknologi & Versi | Peran dalam Arsitektur |
|---|---|---|
| **Runtime Bahasa** | PHP `^8.3` (lingkungan eksekusi PHP 8.5) | Bahasa pemrograman backend dengan *typed properties*, *constructor property promotion*, dan *Backed Enums* |
| **Framework Backend** | Laravel `^13.17` (`laravel/framework`) | Routing, autentikasi sesi, middleware, otorisasi Policy, validasi Form Request, abstraksi Filesystem, dan transaksi DB |
| **UI Reaktif Server** | Livewire `^4.4.12` + `livewire/blaze` `^1.0` | Komponen interaktif server-rendered untuk dashboard, jadwal kerja, master lokasi/shift, riwayat absensi, dan sinkronisasi status absensi |
| **Template & Styling** | Blade + Tailwind CSS `^4.0.7` (`@tailwindcss/vite` `^4.1.11`) | Tata letak, komponen UI sesuai [DESIGN.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/DESIGN.md), dan utilitas styling responsif berbasis `@theme` |
| **Asset Bundler** | `vite-plus` `1.8.0` + `laravel-vite-plugin` `^3.1` | Kompilasi aset CSS/JS (`resources/css/app.css`, `resources/js/app.js`) via `vp dev` / `vp build` |
| **Client Media & Lokasi** | Web API (`getUserMedia`, `<canvas>`, `Geolocation API`, `fetch`) + Alpine.js (bawaan Livewire 4) | Pengambilan foto selfie JPEG 0.85, pembacaan GPS akurasi tinggi, kontrol state frame kamera, dan pengiriman `FormData` |
| **Basis Data** | PostgreSQL (`DB_CONNECTION=pgsql`, `db_absensi_cleaning_service`) | Penyimpanan relasional transaksional untuk pengguna, lokasi klien, shift, jadwal kerja, catatan absensi, sesi, cache, dan antrean |
| **Penyimpanan Berkas** | Disk `local` (`storage/app/private`) | Penyimpanan berkas foto absensi secara privat tanpa akses HTTP langsung |
| **Kualitas & Pengujian** | Pest `^5.4`, Larastan `^3.9`, Laravel Pint `^1.27` | Pengujian otomatis (Feature/Unit), analisis statis tipe PHP, dan standar pemformatan kode |

### 2.2 Penyelarasan Konfigurasi Proyek

Berdasarkan pemeriksaan [config/app.php](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/config/app.php), [config/database.php](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/config/database.php), [config/filesystems.php](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/config/filesystems.php), [config/session.php](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/config/session.php), dan [.env](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/.env), penyelarasan konfigurasi berikut wajib diterapkan pada fase implementasi:

| Berkas Konfigurasi | Kondisi Awal Repositori | Target Arsitektur Produksi | Alasan Teknis |
|---|---|---|---|
| `config/app.php` | `'timezone' => 'UTC'`, `'locale' => env('APP_LOCALE', 'en')` | `'timezone' => 'Asia/Jakarta'`, `'locale' => 'id'`, `'fallback_locale' => 'id'` | Memastikan `now()`, validasi jendela shift, dan format tanggal `translatedFormat('l, d F Y')` konsisten dalam WIB dan Bahasa Indonesia |
| `.env` (Database) | `DB_CONNECTION=pgsql`, `DB_DATABASE=db_absensi_cleaning_service` | Dipertahankan pada koneksi `pgsql` dengan kredensial aman di lingkungan target | Menjadikan PostgreSQL satu-satunya basis data operasional (bukan SQLite) |
| `config/filesystems.php` | `'default' => env('FILESYSTEM_DISK', 'local')`, root `local` di `storage/app/private` | Mempertahankan `FILESYSTEM_DISK=local` untuk foto absensi; tidak pernah memakai disk `public` | Menjamin berkas foto berada di luar direktori publik web server |
| `config/session.php` | `'driver' => 'database'`, `'http_only' => true`, `'same_site' => 'lax'` | Tetap `database`; aktifkan `SESSION_SECURE_COOKIE=true` di staging/produksi HTTPS | Melindungi cookie sesi dari intersepsi jaringan non-HTTPS dan akses skrip klien |
| `resources/css/app.css` | Font default `Instrument Sans` | Menambahkan token warna & radius `@theme` sesuai [DESIGN.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/DESIGN.md) §11.1 (`Inter`, `page`, `brand`, `primary`, `danger`, dll.) | Konsistensi visual antara desain dan implementasi Blade/Tailwind v4 |

---

## 3. Diagram Arsitektur Sistem

Diagram di bawah ini memetakan alur komunikasi menyeluruh antara **Browser Klien**, **Backend Laravel 13 & Livewire 4**, **Private Disk Storage**, dan **PostgreSQL** (`db_absensi_cleaning_service`), mencakup alur UI reaktif, pengiriman foto + GPS, dan akses foto terotorisasi.

```mermaid
flowchart TB
    subgraph Browser["Browser Klien (HTTPS Secure Context)"]
        UI["Antarmuka Blade + Livewire 4 + Tailwind v4"]
        CAM["Modul Kamera JS (getUserMedia + Canvas JPEG 0.85)"]
        GPS["Modul Lokasi JS (Geolocation API enableHighAccuracy)"]
        UPLOAD["Pengirim Multipart (FormData + X-CSRF-TOKEN)"]
    end

    subgraph Middleware["Lapisan HTTP & Keamanan Laravel 13"]
        ROUTER["Routes web.php"]
        MW["Middleware (auth, session, csrf, active, role)"]
    end

    subgraph AppLayer["Lapisan Aplikasi & Domain"]
        LW["Livewire 4 Components (AttendanceCapturePage, WorkScheduleManager, ClientLocationManager, AttendanceHistoryIndex)"]
        CTRL_SUB["AttendanceSubmissionController"]
        REQ["StoreAttendanceRequest (Validasi MIME, Ukuran, Koordinat)"]
        CTRL_IMG["AttendancePhotoController"]
        POL["Policies (AttendancePolicy, WorkSchedulePolicy, ClientLocationPolicy)"]
        SVC_ATT["AttendanceService (Mode WIB, Window Shift, Transaksi Atomik)"]
        SVC_GEO["GeofenceService (Haversine & Cek Radius Lokasi Klien)"]
        SVC_SCH["ScheduleService (Validasi Anti-Bentrok Jadwal)"]
        MODELS["Eloquent Models & Enums (User, ClientLocation, Shift, WorkSchedule, Attendance)"]
    end

    subgraph StorageInfra["Lapisan Persistensi & Berkas"]
        DISK["Private Disk Storage (local: storage/app/private/attendances)"]
        PG[("PostgreSQL: db_absensi_cleaning_service")]
    end

    UI -->|"Aksi UI dan Filter"| ROUTER
    UI -->|"Klik Aktifkan kamera"| CAM
    UI -->|"Klik Aktifkan kamera atau Perbarui lokasi"| GPS
    CAM -->|"Blob image/jpeg 0.85"| UPLOAD
    GPS -->|"latitude, longitude, accuracy_meters"| UPLOAD
    UPLOAD -->|"POST /absensi-foto FormData + CSRF"| ROUTER
    UI -->|"GET /absensi/foto/id"| ROUTER

    ROUTER --> MW
    MW -->|"Halaman dan State Reaktif"| LW
    MW -->|"Submit Absensi Foto"| CTRL_SUB
    MW -->|"Permintaan Foto Privat"| CTRL_IMG

    CTRL_SUB --> REQ
    REQ --> SVC_ATT
    SVC_ATT --> SVC_GEO
    SVC_ATT --> MODELS

    LW --> POL
    LW --> SVC_ATT
    LW --> SVC_SCH
    LW --> MODELS

    CTRL_IMG --> POL
    CTRL_IMG --> MODELS
    CTRL_IMG -->|"Stream Terotorisasi no-store"| UI

    SVC_ATT -->|"1. Simpan File JPEG Unik dan Rollback jika DB gagal"| DISK
    SVC_ATT -->|"2. DB transaction + Lock Baris Jadwal"| PG
    MODELS <-->|"Query Eloquent Terindeks"| PG
    MW <-->|"Verifikasi Sesi"| PG
```

### Karakteristik Jalur Komunikasi

1. **Jalur Render & Interaksi Administratif (Livewire 4):** Navigasi halaman, pemuatan `STATUS HARI INI` dan jadwal kerja aktif, pengelolaan master Lokasi Klien/Shift/Jadwal Kerja, serta filter Riwayat Absensi berjalan melalui komponen Livewire 4 yang berkomunikasi dengan PostgreSQL via Eloquent dan mengembalikan pembaruan DOM secara reaktif.
2. **Jalur Pengajuan Absensi Foto (HTTP `POST` Multipart):** Pengiriman hasil tangkapan `<canvas>` (`image/jpeg` 0.85) beserta koordinat GPS menggunakan `FormData` dan header `X-CSRF-TOKEN` menuju `AttendanceSubmissionController`. Pendekatan ini menghindari pengkodean ulang base64 yang membengkakkan ukuran payload sebesar ~33% serta memisahkan siklus file sementara Livewire dari penyimpanan permanen disk privat. Setelah respons HTTP 200/201 diterima, event Livewire (`$dispatch('attendance-recorded')`) menyegarkan panel **STATUS HARI INI** tanpa perlu memuat ulang seluruh halaman.
3. **Jalur Penyajian Foto Privat (HTTP `GET` Terotorisasi):** Gambar pada halaman **Riwayat absensi** dimuat melalui endpoint kontroler khusus (`AttendancePhotoController`), bukan URL statis `/storage/...`. Setiap permintaan melewati middleware autentikasi dan evaluasi `AttendancePolicy` sebelum file dibaca dari `storage/app/private`.

---

## 4. Struktur Direktori & Tanggung Jawab Layer

### 4.1 Pohon Direktori Aplikasi Target

Struktur berikut mematuhi konvensi standar Laravel 13 pada repositori saat ini tanpa menambah folder akar baru di luar standar framework:

```text
app/
├── Enums/
│   ├── AttendanceMode.php           # CheckIn ('check_in'), CheckOut ('check_out')
│   ├── AttendanceStatus.php         # OnTime ('on_time'), Late ('late'), EarlyLeave ('early_leave')
│   ├── GeofenceStatus.php           # Valid ('valid'), OutOfRadius ('out_of_radius'), InvalidAccuracy ('invalid_accuracy')
│   ├── UserRole.php                 # Petugas ('petugas'), Pengawas ('pengawas'), Admin ('admin')
│   └── WorkScheduleStatus.php       # Scheduled ('scheduled'), Completed ('completed'), Cancelled ('cancelled')
├── Http/
│   ├── Controllers/
│   │   ├── AttendancePhotoController.php       # Penyajian foto dari disk privat terotorisasi
│   │   └── AttendanceSubmissionController.php  # Penerima POST FormData absensi foto + GPS
│   ├── Middleware/
│   │   ├── EnsureUserHasRole.php               # Pembatasan akses rute berdasarkan UserRole
│   │   └── EnsureUserIsActive.php              # Pemblokiran akun nonaktif pada setiap request
│   └── Requests/
│       ├── StoreAttendanceRequest.php          # Validasi foto JPEG <= 2MB & koordinat GPS
│       ├── StoreClientLocationRequest.php      # Validasi lokasi klien & rentang koordinat/radius
│       ├── StoreShiftRequest.php               # Validasi jam shift, overnight & jendela absensi
│       └── StoreWorkScheduleRequest.php        # Validasi penugasan jadwal petugas
├── Livewire/
│   ├── Attendance/
│   │   └── AttendanceCapturePage.php           # Konteks halaman Absensi foto, mode & status hari ini
│   ├── AttendanceHistory/
│   │   └── AttendanceHistoryIndex.php          # Riwayat absensi (pribadi & monitoring lintas lokasi)
│   ├── ClientLocations/
│   │   └── ClientLocationManager.php           # CRUD & aktif/nonaktif multi-lokasi klien
│   ├── Dashboard/
│   │   └── HomeDashboard.php                   # Ringkasan Beranda sesuai peran pengguna
│   ├── Schedules/
│   │   └── WorkScheduleManager.php             # Daftar & penugasan jadwal kerja multi-lokasi
│   └── Shifts/
│       └── ShiftManager.php                    # Pengelolaan master shift kerja
├── Models/
│   ├── Attendance.php                          # Catatan Absen Masuk / Pulang + jarak & path foto
│   ├── ClientLocation.php                      # Master lokasi klien, koordinat pusat & radius geofence
│   ├── Shift.php                               # Master shift, jendela absen & flag overnight
│   ├── User.php                                # Pengguna (Petugas & Pengawas/Admin) + status aktif
│   └── WorkSchedule.php                        # Penugasan petugas + lokasi klien + shift + tanggal
├── Policies/
│   ├── AttendancePolicy.php                    # Otorisasi kirim absensi, lihat riwayat & akses foto
│   ├── ClientLocationPolicy.php                # Otorisasi CRUD lokasi klien (Pengawas/Admin)
│   ├── ShiftPolicy.php                         # Otorisasi CRUD shift (Pengawas/Admin)
│   └── WorkSchedulePolicy.php                  # Otorisasi lihat jadwal pribadi vs kelola jadwal
└── Services/
    ├── AttendanceService.php                   # Penentuan mode WIB, validasi jendela & transaksi atomik
    ├── GeofenceService.php                     # Kalkulasi Haversine & evaluasi radius geofence
    └── ScheduleService.php                     # Deteksi bentrok jadwal & penugasan aman
lang/
└── id/
    └── absensi.php                             # Kamus teks UI Bahasa Indonesia (DESIGN.md §8)
resources/
├── css/
│   └── app.css                                 # Token Tailwind CSS v4 (@theme DESIGN.md §11.1)
├── js/
│   ├── app.js                                  # Registrasi modul klien & Alpine components
│   └── attendance-capture.js                   # Orkestrasi kamera getUserMedia, canvas & Geolocation API
└── views/
    ├── components/                             # layouts/app, sidebar, stepper, card, alert, button, field, attendance/camera-frame
    └── livewire/                               # View untuk komponen Livewire di atas
routes/
└── web.php                                     # Definisi seluruh rute web terautentikasi & terotorisasi
```

### 4.2 Tanggung Jawab Setiap Layer

#### 1. Layer Routing (`routes/web.php` & `bootstrap/app.php`)
- Mendefinisikan rute autentikasi (login/logout) dan grup rute terproteksi middleware `['auth', 'active']`.
- Memisahkan akses modul manajemen (*Lokasi Klien*, *Master Shift*, *Penugasan Jadwal*, *Kelola Petugas*) di bawah middleware peran `role:pengawas,admin`.
- Mengekspos rute operasional inti:
  - `GET /beranda` -> `HomeDashboard`
  - `GET /jadwal-kerja` -> `WorkScheduleManager`
  - `GET /absensi-foto` -> `AttendanceCapturePage`
  - `POST /absensi-foto` -> `AttendanceSubmissionController@store` (dilindungi CSRF & throttle)
  - `GET /riwayat-absensi` -> `AttendanceHistoryIndex`
  - `GET /absensi/foto/{attendance}` -> `AttendancePhotoController@show`
- Mengonfigurasi `bootstrap/app.php` agar `shouldRenderJsonWhen` mengembalikan respons JSON terstruktur untuk request AJAX `FormData` (`Accept: application/json`), sehingga error 401/403/419/422 ditangani mulus di client tanpa pengalihan HTML mentah.

#### 2. Layer Livewire Components (`app/Livewire/`)
- Menjadi pengendali state UI sisi server yang ringan dan reaktif tanpa menaruh logika perhitungan geofence atau transaksi langsung di template Blade.
- Pada halaman **Absensi foto** (`AttendanceCapturePage`):
  - Mengambil daftar jadwal kerja aktif milik pengguna pada hari/jendela waktu saat ini dari `AttendanceService`.
  - Menghitung konteks otoritatif: jadwal terpilih (`selectedScheduleId`), mode yang diizinkan server (`ABSEN MASUK`, `ABSEN PULANG`, atau terkunci), data kartu **Informasi petugas** (`NAMA PETUGAS`, `TANGGAL & JAM` dalam WIB, `JADWAL KERJA`, `STATUS HARI INI`), serta titik pusat & radius lokasi klien untuk indikasi jarak di antarmuka.
  - Merespons event `attendance-recorded` setelah upload berhasil untuk memperbarui panel `STATUS HARI INI` dan menonaktifkan aksi duplikat.
- Pada modul **Pengawas/Admin** (`ClientLocationManager`, `ShiftManager`, `WorkScheduleManager`, `AttendanceHistoryIndex`):
  - Memverifikasi otorisasi di awal `mount()` dan pada setiap aksi mutasi (`$this->authorize(...)`).
  - Memastikan kueri menggunakan *eager loading* (`with(['user', 'clientLocation', 'shift', 'attendances'])`) dan paginasi terindeks agar bebas masalah *N+1 query*.

#### 3. Layer Controllers & Form Requests (`app/Http/Controllers/`, `app/Http/Requests/`)
- **`StoreAttendanceRequest`**:
  - Mengizinkan request dari pengguna aktif yang terautentikasi (otorisasi detail jadwal dilakukan di `AttendanceService` / `AttendancePolicy`).
  - Aturan validasi wajib:
    - `photo`: `['required', 'image', 'mimes:jpeg,jpg', 'max:2048']`
    - `latitude`: `['required', 'numeric', 'between:-90,90']`
    - `longitude`: `['required', 'numeric', 'between:-180,180']`
    - `accuracy_meters`: `['nullable', 'numeric', 'min:0', 'max:100000']`
    - `work_schedule_id`: `['required', 'integer', 'exists:work_schedules,id']`
  - Pesan kesalahan ditulis dalam Bahasa Indonesia yang jelas dan tidak membocorkan detail internal sistem.
- **`AttendanceSubmissionController`**:
  - Bertugas sangat tipis (*thin controller*): menerima `StoreAttendanceRequest`, memanggil `AttendanceService::recordAttendance(...)`, dan mengembalikan respons JSON berisi status kehadiran terbaru, waktu server WIB terformat, jarak GPS terukur, serta pesan sukses.
- **`AttendancePhotoController`**:
  - Memanggil `$this->authorize('viewPhoto', $attendance)`.
  - Memastikan keberadaan berkas pada disk privat (`Storage::disk('local')->exists($attendance->photo_path)`), lalu mengembalikan berkas secara *streaming* dengan header keamanan ketat.

#### 4. Layer Services (`app/Services/`)
- **`GeofenceService`**:
  - Fungsi murni geospasial dan aturan radius tanpa ketergantungan HTTP.
  - Menyediakan `calculateDistanceMeters(float $lat1, float $lon1, float $lat2, float $lon2): float` menggunakan formula **Haversine**.
  - Menyediakan `evaluateLocation(float $userLat, float $userLon, ClientLocation $location, ?float $accuracyMeters = null): GeofenceEvaluation` yang mengembalikan jarak dalam meter, selisih terhadap radius, dan keputusan valid/tidak valid.
- **`AttendanceService`**:
  - Orkestrator tunggal aturan bisnis absensi:
    - Menentukan waktu server otoritatif `CarbonImmutable::now('Asia/Jakarta')`.
    - Menemukan jadwal kerja aktif dan menentukan mode sah (`AttendanceMode::CheckIn` atau `AttendanceMode::CheckOut`).
    - Memvalidasi apakah waktu saat ini berada di dalam jendela absensi shift terkait (termasuk shift *overnight*).
    - Memanggil `GeofenceService` untuk memastikan koordinat berada dalam radius `client_locations`.
    - Menghitung status ketepatan waktu (`OnTime` vs `Late`) serta durasi keterlambatan dalam menit.
    - Menjalankan penulisan berkas ke disk privat + transaksi PostgreSQL (`DB::transaction` dengan `lockForUpdate()`) beserta kompensasi penghapusan file jika DB gagal.
- **`ScheduleService`**:
  - Mengelola pembuatan dan pembaruan jadwal kerja oleh Pengawas/Admin.
  - Mendeteksi tumpang tindih rentang waktu (*overlap*) antar-jadwal milik petugas yang sama (termasuk jadwal lintas tanggal pada shift *overnight*) sebelum disimpan ke PostgreSQL.
  - Mencegah penghapusan atau perubahan jadwal yang sudah memiliki catatan absensi.

#### 5. Layer Models, Enums & Policies (`app/Models/`, `app/Enums/`, `app/Policies/`)
- **Models**:
  - `User`: Memiliki `role` (cast ke `UserRole`), `is_active` (boolean), relasi `workSchedules()`, dan `attendances()`.
  - `ClientLocation`: Menyimpan nama lokasi, kode lokasi, alamat, `latitude`, `longitude`, `radius_meters`, dan `is_active`. Tidak pernah *hard delete* bila sudah dipakai di jadwal/absensi.
  - `Shift`: Menyimpan nama shift, `start_time`, `end_time`, `is_overnight`, batas menit `early_check_in_minutes`, `late_tolerance_minutes`, `check_in_close_after_minutes`, serta jendela absen pulang (`check_out_open_before_minutes`, `early_leave_tolerance_minutes`, `check_out_close_after_minutes`).
  - `WorkSchedule`: Menghubungkan `user_id`, `client_location_id`, `shift_id`, `work_date`, serta status penjadwalan (`WorkScheduleStatus`: `scheduled`, `completed`, `cancelled`).
  - `Attendance`: Menyimpan `work_schedule_id`, `user_id`, `client_location_id`, `mode` (`AttendanceMode`), `recorded_at` (WIB / timestamptz), `status` (`AttendanceStatus`: `OnTime` tampil sebagai *Hadir*, `Late` tampil sebagai *Terlambat*, `EarlyLeave` tampil sebagai *Pulang Cepat*; sedangkan status *Belum Pulang* diturunkan secara dinamis bila baru terdapat `CheckIn` tanpa `CheckOut`), `late_minutes`, `early_leave_minutes`, `latitude`, `longitude`, `accuracy_meters`, `distance_meters`, `geofence_status` (`GeofenceStatus`), `photo_disk` (`'local'`), dan `photo_path` (path relatif pada disk `local`).
- **Policies**:
  - `AttendancePolicy`: `create` mensyaratkan akun aktif dan kepemilikan jadwal valid; `view` dan `viewPhoto` hanya mengizinkan pemilik (`$attendance->user_id === $user->id`) atau `$user->isSupervisorAdmin()` (`pengawas` / `admin`).
  - `ClientLocationPolicy`, `ShiftPolicy`, `WorkSchedulePolicy`: Membatasi seluruh aksi tulis (`create`, `update`, `deactivate`, `delete`) hanya kepada peran `pengawas` dan `admin` (**Pengawas/Admin**), sedangkan `petugas` hanya berhak membaca jadwal miliknya sendiri.

---

## 5. Alur Teknis Utama

### 5.1 Pengambilan Foto Kamera (`getUserMedia` -> `<canvas>` -> `image/jpeg` 0.85 -> `FormData`)

Seluruh siklus pengambilan foto dijalankan di browser melalui modul `resources/js/attendance-capture.js` yang disinkronkan dengan state komponen frame pada `DESIGN.md` §2 & §7:

1. **State Awal (`camera-permission`) — Tanpa Izin Otomatis:**
   - Saat halaman `/absensi-foto` dibuka, browser **tidak** langsung meminta izin kamera ataupun GPS.
   - Stepper menyorot `02 Aktifkan kamera` (bila jadwal aktif sudah terpilih pada langkah `01`). Jika petugas memiliki lebih dari satu jadwal aktif hari ini yang tidak tumpang tindih, petugas memilih jadwal terlebih dahulu di langkah `01 Pilih absensi`.
2. **Aktivasi Kamera (`Aktifkan kamera`):**
   - Browser memeriksa dukungan `navigator.mediaDevices?.getUserMedia` dan konteks aman (`window.isSecureContext`).
   - Memanggil `navigator.mediaDevices.getUserMedia({ video: { facingMode: "user", width: { ideal: 1280 }, height: { ideal: 720 } }, audio: false })`.
   - Secara paralel memicu pengambilan koordinat awal melalui `Geolocation API`.
   - Jika izin kamera dan koordinat GPS diperoleh, `MediaStream` dipasang ke elemen `<video autoplay playsinline muted>` dengan tampilan cermin (`scale-x-[-1]`), pill status **`Kamera aktif`** ditampilkan, stepper beralih menyorot `03 Ambil & tinjau foto`, dan pembaca layar diberitahu via region `aria-live="polite"`.
3. **Pengambilan & Konversi Foto (`Ambil foto` -> `photo-review`):**
   - Dimensi frame `<video>` disalin ke elemen `<canvas>` tersembunyi (dengan membalik sumbu horizontal saat menggambar jika diperlukan agar hasil foto tidak terbalik cermin secara permanen, atau mempertahankan orientasi natural kamera).
   - `<canvas>` mengekspor biner melalui `canvas.toBlob(callback, 'image/jpeg', 0.85)`.
   - Blob hasil tangkapan diubah menjadi *Object URL* sementara (`URL.createObjectURL(blob)`) untuk ditampilkan pada `<img>` di frame pratinjau, sementara Blob asli disimpan di memori JS komponen.
   - **Pelepasan resource kamera wajib:** Segera setelah `toBlob` selesai, seluruh track video dihentikan dengan `stream.getTracks().forEach(track => track.stop())` agar lampu indikator kamera perangkat mati dan baterai tidak terkuras. Pelepasan yang sama juga dipanggil saat tombol **Kembali**, **Ambil ulang** (sebelum restart), event `pagehide`/`beforeunload`, dan hook navigasi Livewire.
   - Pada state `photo-review`, stepper `03 Ambil & tinjau foto` tetap disorot aktif pada bar stepper bertinggi tetap (`h-14` / `56px`).
4. **Pengiriman ke Server (`Gunakan foto`):**
   - Tombol **Gunakan foto** dinonaktifkan sementara (`disabled` + spinner/label proses) untuk mencegah klik ganda.
   - Menyusun objek `FormData`:
     - `photo`: Blob JPEG dengan nama `absensi.jpg`
     - `work_schedule_id`: ID jadwal kerja aktif terpilih
     - `latitude`: angka desimal lintang dari pembacaan GPS terkini
     - `longitude`: angka desimal bujur dari pembacaan GPS terkini
     - `accuracy_meters`: angka akurasi GPS dalam meter (opsional/informasional)
   - Mengirim request `fetch('/absensi-foto', { method: 'POST', headers: { 'X-CSRF-TOKEN': csrfToken, 'Accept': 'application/json' }, body: formData, credentials: 'same-origin' })`.
   - Tidak ada input `<input type="file">` pada antarmuka sehingga foto dari galeri tidak dapat dipilih oleh pengguna.

### 5.2 Pengambilan & Validasi Koordinat GPS (`Geolocation API` -> Haversine Server-Side)

1. **Akuisisi GPS di Browser:**
   - Saat petugas menekan **Aktifkan kamera** (atau tombol **Perbarui lokasi**), JS memanggil:
     `navigator.geolocation.getCurrentPosition(onSuccess, onError, { enableHighAccuracy: true, timeout: 15000, maximumAge: 0 })`
   - Nilai `maximumAge: 0` memastikan koordinat berasal dari pembacaan terbaru, bukan cache posisi lama dari lokasi sebelumnya.
   - Sebelum tombol **Gunakan foto** aktif penuh, antarmuka menampilkan status kesiapan GPS: apakah koordinat berada di dalam atau di luar radius *geofence* lokasi klien beserta estimasi jarak dan akurasi GPS (`± [akurasi] m`).
2. **Validasi Otoritatif & Formula Haversine di Server (`GeofenceService`):**
   - Saat payload tiba di `AttendanceSubmissionController`, server membaca `clientLocation` langsung dari `workSchedule` di database PostgreSQL (mengabaikan koordinat target apa pun bila disisipkan klien).
   - `GeofenceService` menghitung jarak $d$ (meter) antara titik perangkat $(\phi_1, \lambda_1)$ dan titik pusat lokasi klien $(\phi_2, \lambda_2)$ dengan rumus **Haversine**:

     $$\Delta\phi = \text{rad}(\phi_2 - \phi_1), \quad \Delta\lambda = \text{rad}(\lambda_2 - \lambda_1)$$
     $$a = \sin^2\left(\frac{\Delta\phi}{2}\right) + \cos(\text{rad}(\phi_1)) \cdot \cos(\text{rad}(\phi_2)) \cdot \sin^2\left(\frac{\Delta\lambda}{2}\right)$$
     $$d = 2 \cdot R \cdot \text{atan2}\left(\sqrt{a}, \sqrt{1 - a}\right), \quad R = 6.371.000\text{ m}$$

   - **Keputusan Geofence:**
     - Pastikan `clientLocation->is_active === true`.
     - Pastikan `round($distanceMeters, 2) <= $clientLocation->radius_meters`.
     - Jika jarak melebihi radius, server menolak dengan **HTTP 422** dan pesan informatif: *"Lokasi Anda berada di luar radius lokasi klien ([jarak] m dari batas [radius] m)."* tanpa menyimpan foto maupun record absensi.
     - Nilai `accuracy_meters` dari browser ikut disimpan pada tabel `attendances` sebagai jejak audit Pengawas/Admin. Apabila `accuracy_meters` melebihi ambang konfigurasi keandalan (mis. `> 200` meter pada konfigurasi `config/attendance.php`), server dapat menandai atau menolak pengajuan agar petugas mengambil ulang pembacaan GPS di area dengan sinyal lebih stabil (sesuai `PRD.md` EC-05).

### 5.3 Penentuan Mode Absen Masuk vs Absen Pulang (Jam Server WIB `Asia/Jakarta`)

Server menjadi satu-satunya penentu apakah petugas berhak melakukan **Absen Masuk**, **Absen Pulang**, atau tidak dapat melakukan absensi saat itu:

```mermaid
flowchart TD
    START(["Request Halaman / Submit Absensi"]) --> TIME["Ambil Waktu Server: now('Asia/Jakarta')"]
    TIME --> FIND_SCH{"Ada WorkSchedule aktif milik user yang mencakup waktu saat ini?"}
    FIND_SCH -->|Tidak| LOCK_NOSCH["Status: Tidak ada jadwal aktif (Blokir kirim)"]
    FIND_SCH -->|Ya| CHECK_IN{"Sudah ada record Absen Masuk untuk WorkSchedule ini?"}

    CHECK_IN -->|Belum ada| WIN_IN{"Waktu server dalam jendela Absen Masuk?"}
    WIN_IN -->|Belum buka atau Sudah lewat| LOCK_WIN_IN["Status: Di luar jendela Absen Masuk (Blokir kirim)"]
    WIN_IN -->|Di dalam jendela| MODE_IN["Mode Server = ABSEN MASUK (Hitung OnTime vs Late)"]

    CHECK_IN -->|Sudah ada| CHECK_OUT{"Sudah ada record Absen Pulang untuk WorkSchedule ini?"}
    CHECK_OUT -->|Sudah ada| LOCK_DONE["Status: Sudah absen pulang (Terkunci atau Tolak duplikasi)"]
    CHECK_OUT -->|Belum ada| WIN_OUT{"Waktu server dalam jendela Absen Pulang?"}
    WIN_OUT -->|Belum buka atau Sudah lewat| LOCK_WAIT_OUT["Status: Sudah absen masuk, tunggu jendela pulang"]
    WIN_OUT -->|Di dalam jendela| MODE_OUT["Mode Server = ABSEN PULANG"]
```

Aturan detil jendela waktu di `AttendanceService`:
1. **Basis Zona Waktu:** Seluruh penghitungan menggunakan `CarbonImmutable::now('Asia/Jakarta')`. Batas waktu shift (`start_time`, `end_time`) pada tanggal kerja `work_date` dikonversi menjadi objek timestamp eksplisit di `Asia/Jakarta`.
2. **Penanganan Shift *Overnight*:** Jika `shift.is_overnight = true` (misalnya `22:00 – 06:00`), jam selesai shift jatuh pada `work_date + 1 hari`. Oleh karena itu, ketika petugas membuka aplikasi pada pukul `05:50 WIB` tanggal 15 Desember, kueri jadwal aktif mencari jadwal dengan `work_date = hari ini` **atau** jadwal `work_date = kemarin` yang berstatus `is_overnight = true`.
3. **Jendela Absen Masuk:**
   - Dibuka sejak `shift_start - early_check_in_minutes` (mis. default 60 menit sebelum shift dimulai).
   - Batas ketepatan waktu adalah `shift_start + late_tolerance_minutes`. Bila masuk setelah batas tersebut namun masih sebelum jendela Absen Masuk ditutup (`shift_end` atau batas konfigurasi shift), absensi tetap diterima dengan status `Late` (`Terlambat`) dan menyimpan `late_minutes`.
4. **Jendela Absen Pulang:**
   - Hanya terbuka jika sudah ada `Absen Masuk` pada `work_schedule_id` yang sama.
   - Dibuka sejak `shift_end - check_out_open_before_minutes` (mis. 15–30 menit sebelum jam selesai shift, atau dapat dikonfigurasi per shift) hingga `shift_end + check_out_close_after_minutes` (mis. toleransi pulang 120 menit setelah jam selesai shift). Bila pulang sebelum `shift_end - early_leave_tolerance_minutes`, status tercatat sebagai `EarlyLeave` (`early_leave`) beserta `early_leave_minutes`.
5. **Pencegahan Manipulasi & Duplikasi Paralel:**
   - Saat request `POST /absensi-foto` diproses, `AttendanceService` membungkus pengecekan mode dan insert ke dalam `DB::transaction()` dan mengunci baris `WorkSchedule::whereKey($scheduleId)->lockForUpdate()->firstOrFail()`.
   - Basis data PostgreSQL juga menegakkan *unique index* pada `(work_schedule_id, mode)` di tabel `attendances`. Kombinasi *row-level lock* + *unique constraint* menjamin klik ganda atau pengiriman multi-tab tidak pernah menghasilkan dua catatan Masuk atau dua catatan Pulang.

### 5.4 Penyimpanan Foto pada Disk Privat & Penyajian Terotorisasi

1. **Konfigurasi Disk Privat:**
   - Sesuai [config/filesystems.php](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/config/filesystems.php), disk `local` mengarah ke `storage_path('app/private')` (`'serve' => true` pada Laravel 13, namun tidak dipetakan ke URL publik mana pun tanpa rute eksplisit).
   - Berkas foto disimpan menggunakan `Storage::disk('local')->putFileAs(...)` atau `put(...)` ke direktori terstruktur per tanggal WIB dan ID jadwal:
     `attendances/{YYYY}/{MM}/{DD}/schedule-{work_schedule_id}-{mode}-{uuid}.jpg`
   - Nama berkas acak (`Str::uuid()`) mencegah enumerasi path dan mengabaikan nama berkas asli dari perangkat klien.
2. **Urutan Penulisan Aman & Mekanisme Rollback File:**
   - Langkah 1: Validasi lengkap (`StoreAttendanceRequest`, jadwal aktif, mode sah, jendela waktu, dan `GeofenceService`) selesai **sebelum** menulis berkas ke disk.
   - Langkah 2: Simpan biner JPEG ke disk `local` dan catat `$storedPath`.
   - Langkah 3: Jalankan `DB::transaction(...)` untuk mengunci jadwal, memastikan belum ada duplikasi mode, lalu membuat baris `Attendance` di PostgreSQL.
   - Langkah 4: Jika transaksi PostgreSQL gagal (misalnya exception database atau pelanggaran *unique constraint*), blok `catch` segera menghapus berkas `$storedPath` (`Storage::disk('local')->delete($storedPath)`) sebelum melempar/mengembalikan respons error. Dengan demikian konsistensi file-DB tetap terjaga.
3. **Penyajian melalui Route Terotorisasi (`AttendancePhotoController`):**
   - Route `GET /absensi/foto/{attendance}` dilindungi middleware `['auth', 'active']`.
   - Kontroler memanggil `$this->authorize('viewPhoto', $attendance)`:
     - Mengembalikan `true` hanya jika `$user->id === $attendance->user_id` **atau** `$user->isSupervisorAdmin()` (`UserRole::Pengawas` / `UserRole::Admin`).
     - Pengguna lain (termasuk sesama Petugas) menerima **HTTP 403 Forbidden**; pengguna belum login menerima **HTTP 401/302 ke login**.
   - Respons stream file menyertakan header:
     - `Content-Type: image/jpeg`
     - `Content-Disposition: inline; filename="absensi-{id}.jpg"`
     - `Cache-Control: private, no-store, max-age=0`
     - `X-Content-Type-Options: nosniff`

---

## 6. Keamanan, Reliabilitas & Penanganan Error

### 6.1 Autentikasi & Otorisasi Peran

Sistem menerapkan kontrol akses berbasis peran (*Role-Based Access Control*) sederhana namun ketat untuk dua peran: **Petugas** dan **Pengawas/Admin**.

| Lapisan | Mekanisme Keamanan | Perilaku Penegakan |
|---|---|---|
| **Autentikasi Sesi** | Guard `web` + `SESSION_DRIVER=database` di PostgreSQL | Password di-hash dengan `bcrypt` (`BCRYPT_ROUNDS=12`). Cookie sesi bersifat `HttpOnly`, `SameSite=Lax`, dan `Secure` di produksi HTTPS. |
| **Status Akun Aktif** | Kolom `users.is_active` + middleware `EnsureUserIsActive` | Saat login, akun dengan `is_active = false` ditolak. Jika akun dinonaktifkan oleh Pengawas/Admin saat sesi masih berjalan, middleware otomatis memutus sesi (`Auth::logout()`) dan mengarahkan ke halaman login. |
| **Otorisasi Rute & Livewire** | Middleware `role:pengawas,admin` + `Policy` pada setiap komponen & kontroler | Rute manajemen lokasi klien, shift, jadwal kerja, akun pengguna, dan monitoring lintas lokasi hanya terbuka untuk peran `pengawas` dan `admin` (**Pengawas/Admin**). Petugas hanya bisa melihat jadwal dan riwayat miliknya (`where('user_id', auth()->id())`). |
| **Proteksi CSRF** | Token CSRF pada form Livewire & header `X-CSRF-TOKEN` pada `fetch FormData` | Mencegah pengajuan absensi lintas situs (*Cross-Site Request Forgery*). |
| **Rate Limiting** | `RateLimiter` pada rute login dan `POST /absensi-foto` | Mencegah *brute force* login dan membatasi *flooding* unggahan biner ke server. |

### 6.2 Validasi Upload Server-Side & Keamanan Berkas

1. **Validasi Deklaratif Laravel:** `required|image|mimes:jpeg,jpg|max:2048` memastikan berkas wajib ada, merupakan gambar valid (dicek melalui *magic bytes* / `getimagesize`), berformat JPEG/JPG, dan berukuran paling besar `2048 KB` (2 MB).
2. **Penolakan Tipe Berbahaya:** Ekstensi tidak pernah diambil dari nama berkas input; file selalu ditulis dengan ekstensi `.jpg` pada disk privat non-eksekusi (`storage/app/private`).
3. **Kerahasiaan Data:** Konfigurasi sensitif (`APP_KEY`, kredensial PostgreSQL) tidak pernah dicatat di log aplikasi maupun dikirim ke respons JSON atau tampilan Blade.

### 6.3 Pencegahan Spoofing Waktu, Lokasi & Mode

| Vektor Ancaman / Manipulasi | Kontrol Pencegahan di Arsitektur |
|---|---|
| **Mengubah jam/zona waktu di ponsel petugas** | Server tidak menerima parameter waktu dari klien; timestamp dan pengecekan jendela shift selalu memanggil `now('Asia/Jakarta')` di server. |
| **Memodifikasi payload JS agar mengirim mode `ABSEN PULANG` padahal belum `ABSEN MASUK`** | Klien tidak berwenang menentukan mode. `AttendanceService` menghitung mode dari state jadwal & tabel `attendances` di PostgreSQL; ketidaksesuaian ditolak HTTP 422 dan dicatat di log keamanan aplikasi (`Log::warning`). |
| **Memodifikasi nilai jarak / radius di JS atau mengirim `work_schedule_id` petugas lain** | `AttendanceService` memverifikasi kepemilikan `work_schedule_id === auth()->id()`, membaca koordinat & radius `ClientLocation` langsung dari PostgreSQL, lalu menghitung ulang jarak Haversine di server. |
| **Mengunggah foto lama dari galeri** | UI hanya menyediakan alur `getUserMedia` + `<canvas>` (tanpa `<input type="file">`). Selain itu, ukuran dan format `image/jpeg` kualitas `0.85` serta pembatasan jendela waktu memperkecil celah pengiriman ulang aset lama. |
| **Menggunakan aplikasi *Mock Location* / akurasi GPS palsu atau buruk** | Server mencatat `accuracy_meters` dan `distance_meters` pada setiap record absensi untuk audit Pengawas/Admin, mewajibkan `maximumAge: 0` di browser, dan menegakkan ambang batas kewajaran `accuracy_meters` di server. |
| **Pengajuan ganda (klik cepat atau 2 tab paralel)** | Tombol UI dikunci saat loading; di server, transaksi PostgreSQL memakai `lockForUpdate()` pada baris `work_schedules` dan ditegakkan oleh *unique constraint* `(work_schedule_id, mode)`. |

### 6.4 Matriks Penanganan Error & Skenario Kegagalan (Kamera, GPS, Jaringan)

Seluruh skenario kegagalan berikut mengacu pada `EC-01` s.d. `EC-10` di [PRD.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/PRD.md) dan menggunakan varian banner **`danger`** (`#B42318` di atas `#FDECEA`) sesuai [DESIGN.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/DESIGN.md) §3 & §10:

| Skenario Kegagalan | Kode / Kondisi | Respons Sistem & Perilaku UI | Pemulihan Pengguna |
|---|---|---|---|
| **Izin kamera ditolak** (`EC-01`) | `NotAllowedError` / `PermissionDeniedError` | Tetap di state `camera-permission`; tampilkan banner `danger` berisi panduan membuka izin kamera di peramban; tidak ada error JS tak tertangani. | Petugas mengaktifkan izin kamera pada ikon alamat peramban lalu klik **Aktifkan kamera** lagi. |
| **Kamera tidak ada / sibuk / tidak cocok** (`EC-02`) | `NotFoundError`, `NotReadableError`, `OverconstrainedError` | Tetap di state `camera-permission`; hentikan track sisa bila ada; tampilkan banner `danger` spesifik sesuai jenis error. | Petugas menutup aplikasi lain yang memakai kamera atau mengganti perangkat, lalu klik **Aktifkan kamera**. |
| **Akses bukan HTTPS (*Insecure Context*)** | `!window.isSecureContext` | Blokir aktivasi kamera/GPS; tampilkan banner `danger` bahwa fitur kamera dan lokasi memerlukan koneksi HTTPS yang aman. | Administrator memastikan aplikasi diakses melalui HTTPS (atau `localhost` saat pengembangan). |
| **Izin GPS ditolak / nonaktif / timeout** (`EC-03`) | `PERMISSION_DENIED`, `POSITION_UNAVAILABLE`, `TIMEOUT` | Validasi GPS bersifat wajib: pengiriman absensi diblokir, tampilkan banner `danger` dengan instruksi menyalakan GPS/izin lokasi. | Petugas mengaktifkan layanan lokasi perangkat dan menekan tombol **Perbarui lokasi** tanpa memuat ulang halaman. |
| **Di luar radius *geofence* lokasi klien** (`EC-04`) | `jarak > radius_meters` (HTTP 422) | Di pratinjau tampil peringatan di luar radius; saat submit, server menolak HTTP 422 dengan selisih jarak (`[jarak] m dari batas [radius] m`); foto & record **tidak disimpan**. | Petugas berpindah ke dalam area kerja lokasi klien, klik **Perbarui lokasi**, lalu mengirim ulang foto yang sudah diambil. |
| **Akurasi GPS terlalu rendah / koordinat tidak valid** (`EC-05`) | Koordinat invalid atau `accuracy_meters` melampaui ambang batas | Tolak pengajuan dengan HTTP 422 dan pesan panduan mencari area dengan sinyal GPS lebih stabil (mis. dekat jendela/pintu gedung). | Petugas menunggu penguncian GPS yang lebih akurat, tekan **Perbarui lokasi**, lalu kirim ulang. |
| **Di luar jendela shift / tidak ada jadwal aktif** (`EC-06`) | Pergantian menit atau tidak ada jadwal aktif (HTTP 422) | Pada Langkah 01 tombol `Aktifkan kamera` dinonaktifkan; jika jendela habis saat di Langkah 03, server menolak HTTP 422 dan Livewire menyinkronkan status terbaru. | Petugas menghubungi Pengawas/Admin bila penjadwalan belum dibuat atau sudah lewat jendela. |
| **Duplikasi Absen Masuk / Pulang** (`EC-07`) | Sudah tercatat pada mode terkait (HTTP 409/422) | Batasan unik PostgreSQL + `lockForUpdate()` menolak baris ganda; Livewire menyinkronkan `STATUS HARI INI` dengan waktu yang sudah tercatat. | Tidak perlu aksi ulang; status sudah tersimpan sah di sistem. |
| **Kegagalan jaringan, timeout, atau server 5xx** (`EC-08`) | `fetch` network error / HTTP 500–504 | Spinner tombol **Gunakan foto** dihentikan dan tombol diaktifkan lagi; **foto hasil tangkapan pada state `photo-review` tetap dipertahankan di memori browser**; tampilkan banner `danger`. | Petugas tidak perlu memfoto ulang; cukup tekan **Gunakan foto** kembali saat sinyal stabil. |
| **Sesi atau token CSRF kedaluwarsa** (`EC-08`) | HTTP 419 / 401 | Hentikan loading; tampilkan banner `danger` yang menjelaskan sesi telah habis dan sediakan tombol muat ulang halaman / login ulang. | Petugas memperbarui sesi dan melakukan absensi kembali. |
| **Format/ukuran file tidak valid** (`EC-10`) | Gagal `mimes:jpeg,jpg` atau `max:2048` (HTTP 422) | `StoreAttendanceRequest` menolak sebelum penulisan file ke disk privat dan mengembalikan pesan error Bahasa Indonesia. | Petugas memilih **Ambil ulang** jika blob korup atau melebihi batas ukuran. |

---

## 7. Strategi Pengujian & Kualitas Kode

Mengacu pada `composer.json` dan aturan proyek (`AGENTS.md`), verifikasi implementasi kelak mencakup tiga pilar otomatis:

1. **Pengujian Otomatis dengan Pest 5 (`tests/Feature`, `tests/Unit`):**
   - **Unit Test `GeofenceService`:** Menguji akurasi perhitungan Haversine terhadap koordinat uji yang diketahui, titik batas tepat pada radius, dan titik di luar radius.
   - **Feature Test `AttendanceService` & `AttendanceSubmissionController`:**
     - Penentuan mode otomatis (`ABSEN MASUK` vs `ABSEN PULANG`) menggunakan `Carbon::setTestNow(...)` pada zona `Asia/Jakarta`, termasuk kasus shift *overnight*.
     - Penolakan di luar radius GPS (HTTP 422), di luar jendela shift, duplikasi mode yang sama (konsistensi *unique constraint*), serta validasi `required|image|mimes:jpeg,jpg|max:2048` menggunakan `UploadedFile::fake()->image(...)`.
     - Verifikasi bahwa foto tersimpan pada disk `local` (`Storage::fake('local')`), tidak ada pada disk `public`, dan file otomatis terhapus jika transaksi database disimulasikan gagal.
   - **Feature Test Otorisasi (`AttendancePhotoController` & Policies):**
     - Pengunjung anonim mendapat 401/redirect login; Petugas lain mendapat 403; Petugas pemilik dan Pengawas/Admin mendapat 200 dengan `Content-Type: image/jpeg`.
     - Petugas ditolak (403) saat mengakses CRUD Lokasi Klien, Master Shift, maupun Penugasan Jadwal.
   - **Feature Test Anti-Bentrok Jadwal:** Penolakan pembuatan dua jadwal yang tumpang tindih untuk petugas yang sama pada tanggal/shift terkait.
2. **Analisis Statis & Standar Gaya Kode:**
   - `composer types:check` (`phpstan analyse` / Larastan level proyek) untuk memastikan kontrak tipe parameter, kembalian metode, dan Eloquent properties aman.
   - `vendor/bin/pint --dirty --format agent` untuk memastikan konsistensi gaya PHP sesuai standar Laravel Pint.

---

## 8. Ketertelusuran & Keputusan Arsitektur untuk Dokumen Lanjutan

Dokumen arsitektur ini menetapkan keputusan desain yang wajib dirujuk secara konsisten oleh dokumen perancangan berikutnya:

1. **Acuan ke `docs/DATABASE-SCHEME.md` & `docs/DATABASE-DIAGRAM.md`:**
   - Lima tabel domain utama pada PostgreSQL (`db_absensi_cleaning_service`): `users`, `client_locations`, `shifts`, `work_schedules`, dan `attendances` (ditambah 7 tabel infrastruktur Laravel: `password_reset_tokens`, `sessions`, `cache`, `cache_locks`, `jobs`, `job_batches`, `failed_jobs`).
   - Kolom wajib kunci pada `attendances` untuk mendukung arsitektur ini: `work_schedule_id`, `user_id`, `client_location_id`, `mode`, `recorded_at`, `status`, `late_minutes`, `early_leave_minutes`, `latitude`, `longitude`, `accuracy_meters`, `distance_meters`, `geofence_status`, `photo_disk`, dan `photo_path`, beserta *unique constraint* `(work_schedule_id, mode)`.
2. **Acuan ke `docs/USE-CASE-DIAGRAM.md`, `docs/SQUENCE-DIAGRAM.md`, dan `docs/DIAGRAM-ACTIVITY.md`:**
   - Penamaan aktor tetap konsisten: **Petugas** dan **Pengawas/Admin**.
   - Alur sequence dan activity wajib mencerminkan interaksi **Browser (`getUserMedia` + `Geolocation API` + `FormData`) -> `AttendanceSubmissionController` -> `AttendanceService` & `GeofenceService` -> Private Disk `local` -> PostgreSQL**, serta rute terotorisasi **Pengawas/Admin / Petugas -> `AttendancePhotoController` -> `AttendancePolicy` -> Private Disk `local`**.
3. **Catatan Implementasi Konfigurasi Awal:**
   - Saat implementasi dimulai, perbarui `config/app.php` (`timezone` menjadi `'Asia/Jakarta'`, `locale` menjadi `'id'`), terapkan token Tailwind v4 di [resources/css/app.css](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/resources/css/app.css), dan sediakan berkas terjemahan `lang/id/absensi.php` sesuai [DESIGN.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/DESIGN.md).
