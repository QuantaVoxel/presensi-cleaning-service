# Diagram Urutan (Sequence Diagram) — Sistem Informasi Absensi & Monitoring
# PT Malaka Mitra Global

**Versi Dokumen:** 1.0  
**Tanggal:** 12 Desember 2026  
**Status:** Final dan Selaras dengan PRD, Desain UI, Arsitektur & Skema Basis Data  
**Produk:** Sistem Informasi — Absensi & Monitoring (`absensi-cleaning-service`)  
**Perusahaan:** PT Malaka Mitra Global  
**Dokumen Acuan:** [PRD.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/PRD.md), [ARCHITECTURE.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/ARCHITECTURE.md), [DATABASE-SCHEME.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/DATABASE-SCHEME.md), [DATABASE-DIAGRAM.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/DATABASE-DIAGRAM.md), [USE-CASE-DIAGRAM.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/USE-CASE-DIAGRAM.md), [DESIGN.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/DESIGN.md)

---

## Daftar Isi

1. [Ringkasan & Konvensi Diagram Urutan](#1-ringkasan--konvensi-diagram-urutan)
2. [Skenario 1 — Membuka Halaman Absensi Foto](#2-skenario-1--membuka-halaman-absensi-foto)
3. [Skenario 2 — Aktivasi Kamera, GPS, Ambil Foto & Kirim Absensi (Masuk / Pulang)](#3-skenario-2--aktivasi-kamera-gps-ambil-foto--kirim-absensi-masuk--pulang)
4. [Skenario 3 — Penanganan Kegagalan](#4-skenario-3--penanganan-kegagalan)
5. [Skenario 4 — Pengelolaan Lokasi Klien & Jadwal Kerja oleh Pengawas/Admin](#5-skenario-4--pengelolaan-lokasi-klien--jadwal-kerja-oleh-pengawasadmin)
6. [Skenario 5 (Pelengkap Arsitektur) — Akses Foto Dokumentasi Terotorisasi dari Disk Privat](#6-skenario-5-pelengkap-arsitektur--akses-foto-dokumentasi-terotorisasi-dari-disk-privat)
7. [Matriks Ketertelusuran Skenario Antar-Dokumen](#7-matriks-ketertelusuran-skenario-antar-dokumen)

---

## 1. Ringkasan & Konvensi Diagram Urutan

Dokumen ini memodelkan interaksi kronologis antar-komponen pada **Sistem Informasi — Absensi & Monitoring PT Malaka Mitra Global** dengan stack **Laravel 13**, **Livewire 4**, **Blade**, **Tailwind CSS (Vite)**, **Web API Kamera & GPS** (`getUserMedia`, `<canvas>`, `Geolocation API`), penyimpanan **Disk Privat `local`** (`storage/app/private`), dan basis data **PostgreSQL** (`db_absensi_cleaning_service`) pada zona waktu otoritatif **`Asia/Jakarta` (WIB)**.

### 1.1 Partisipan Utama pada Diagram

| Alias / Partisipan | Lapisan / Komponen Nyata | Tanggung Jawab Utama |
|---|---|---|
| **Petugas** | Aktor pengguna (`users.role = 'petugas'`) | Mengakses halaman **Absensi foto**, memberi izin kamera & GPS, mengambil foto, meninjau hasil tangkapan, dan mengirim Absen Masuk / Absen Pulang. |
| **PengawasAdmin** | Aktor pengguna (`users.role IN ('pengawas', 'admin')`) | Mengelola master **Lokasi Klien** (*geofence*) dan penugasan **Jadwal Kerja**, serta memverifikasi foto & log GPS petugas. |
| **Browser** | Peramban Klien (Blade, Alpine/JS `attendance-capture.js`, Web API) | Mengelola 3 state UI (`camera-permission`, `camera-live`, `photo-review`), menjalankan `getUserMedia`, `Geolocation API`, konversi `<canvas>` ke JPEG (`0.85`), melepas track kamera (`track.stop()`), serta mengirim `FormData` + `X-CSRF-TOKEN`. |
| **Middleware** | Middleware Laravel (`auth`, `EnsureUserIsActive`, `csrf`, `role`, `throttle`) | Memverifikasi sesi login di PostgreSQL (`sessions`), memastikan `users.is_active = TRUE`, memvalidasi token CSRF, dan membatasi peran. |
| **Livewire** | Komponen Livewire 4 (`AttendanceCapturePage`, `ClientLocationManager`, `WorkScheduleManager`) | Merender data autentik awal, menerima event `attendance-recorded` untuk menyegarkan `STATUS HARI INI`, dan menangani interaksi CRUD Pengawas/Admin. |
| **Backend** | `AttendanceSubmissionController`, `StoreAttendanceRequest`, `AttendancePhotoController` | Memvalidasi payload multipart (`photo` JPEG ≤ 2 MB, koordinat, `work_schedule_id`), mendelegasikan logika ke layer service, dan menyajikan stream foto privat terotorisasi. |
| **Services** | `AttendanceService`, `GeofenceService`, `ScheduleService` | Menetapkan jam server WIB, menentukan mode (`check_in` / `check_out`), menghitung jarak **Haversine**, mengecek anti-bentrok jadwal, dan menjaga konsistensi atomik file-DB. |
| **DiskPrivat** | Filesystem Laravel disk `local` (`storage/app/private/attendances/...`) | Menyimpan foto absensi JPEG secara privat (non-publik) serta menghapus file kompensasi bila transaksi database gagal. |
| **PostgreSQL** | Basis data `db_absensi_cleaning_service` | Menyimpan dan mengunci (`FOR UPDATE`) tabel `users`, `client_locations`, `shifts`, `work_schedules`, `attendances`, dan `sessions`. |

### 1.2 Konvensi Notasi
- Panah solid (`->>`) menandakan pemanggilan sinkron/asinkron ke komponen tujuan; panah putus-putus (`-->>`) menandakan respons atau nilai kembali.
- Blok `alt` / `else` merepresentasikan percabangan kondisi bisnis atau penanganan kegagalan.
- Blok `par` / `and` merepresentasikan eksekusi paralel di peramban (permintaan stream kamera dan pembacaan GPS).
- Blok `opt` merepresentasikan alur opsional yang dipicu oleh pilihan pengguna (misalnya `Ambil ulang` atau pembatalan jadwal).

---

## 2. Skenario 1 — Membuka Halaman Absensi Foto

Skenario ini menggambarkan alur saat **Petugas** membuka menu **Absensi foto** (`GET /absensi-foto`) hingga server menentukan mode absensi yang sah (`ABSEN MASUK`, `ABSEN PULANG`, atau terkunci) berdasarkan jadwal aktif hari ini (termasuk jadwal kemarin yang bersifat *overnight*), data lokasi klien, dan catatan absensi yang sudah tersimpan di PostgreSQL.

Sesuai `DESIGN.md` §7 & §9 dan `PRD.md` FR-03.1–03.2:
1. Seluruh data pada kartu **Informasi petugas** (`NAMA PETUGAS`, `TANGGAL & JAM` dalam format WIB, `JADWAL KERJA`, `STATUS HARI INI`) berasal dari data autentik server tanpa elemen pratinjau mockup.
2. Pada saat halaman baru dibuka (`camera-permission`), peramban **tidak** memanggil kamera maupun GPS secara otomatis sebelum Petugas menekan tombol **Aktifkan kamera**.

```mermaid
sequenceDiagram
    autonumber
    actor P as Petugas
    participant BR as Browser (Blade + Livewire UI)
    participant MW as Middleware (auth, active)
    participant LW as Livewire AttendanceCapturePage
    participant AS as AttendanceService
    participant PG as PostgreSQL (db_absensi_cleaning_service)

    P->>BR: Buka menu Absensi foto (GET /absensi-foto)
    BR->>MW: Kirim HTTP GET /absensi-foto + Cookie Sesi
    MW->>PG: Cek sesi aktif (sessions) dan status akun (users.is_active = TRUE, deleted_at IS NULL)
    PG-->>MW: Data user terautentikasi dan aktif (role = petugas)
    MW-->>LW: Teruskan request ke mount() AttendanceCapturePage

    LW->>AS: resolveTodayContext(user, now Asia/Jakarta)
    Note right of AS: Jam server otoritatif WIB (bukan jam perangkat)
    AS->>PG: Query work_schedules JOIN client_locations JOIN shifts LEFT JOIN attendances (hari ini & kemarin jika is_overnight = TRUE)
    PG-->>AS: Daftar jadwal aktif, detail lokasi klien (radius_meters), & record check_in / check_out

    alt Ada 1 jadwal aktif & belum check_in & dalam jendela Absen Masuk
        AS-->>LW: Mode = ABSEN MASUK, Status = Belum absen masuk, Tombol Aktifkan kamera = Aktif
    else Ada 1 jadwal aktif & sudah check_in, belum check_out, & dalam jendela Pulang
        AS-->>LW: Mode = ABSEN PULANG, Status = Sudah absen masuk • HH.MM WIB, Tombol Aktifkan kamera = Aktif
    else Lebih dari 1 jadwal aktif tidak tumpang tindih pada hari yang sama
        AS-->>LW: Kembalikan daftar jadwal aktif untuk pilihan Langkah 01 Pilih absensi
        LW-->>BR: Render Langkah 01 Pilih absensi + state awal camera-permission
        P->>BR: Pilih jadwal shift dan lokasi klien target pada Langkah 01
        BR->>LW: Wire update selectedScheduleId
        LW->>AS: Hitung ulang mode sah untuk jadwal terpilih
        AS-->>LW: Mode & status hari ini untuk jadwal terpilih
    else Tidak ada jadwal aktif, di luar jendela shift, atau sudah check_in & check_out
        AS-->>LW: Mode = Terkunci, Status informatif (Tidak ada jadwal / Di luar jendela / Sudah absen pulang)
    end

    LW-->>BR: Render Halaman Absensi foto (Stepper h-14, Informasi petugas WIB, state camera-permission)
    Note over BR: Kamera (getUserMedia) dan GPS belum dipanggil hingga Petugas klik Aktifkan kamera
    BR-->>P: Tampilkan state Izin kamera diperlukan, mode badge, dan STATUS HARI INI
```

### Penentuan Mode dan State Tombol pada Skenario 1

| Kondisi di PostgreSQL (`Asia/Jakarta`) | Mode Server | Teks `STATUS HARI INI` | Status Tombol `Aktifkan kamera` |
|---|---|---|---|
| Jadwal `'scheduled'`, belum ada `check_in`, waktu server dalam `[start_at - early_check_in, start_at + check_in_close]` | `ABSEN MASUK` | `Belum absen masuk` | **Aktif** (stepper menyorot `02 Aktifkan kamera`) |
| Sudah ada `check_in`, belum ada `check_out`, waktu server dalam `[end_at - check_out_open_before, end_at + check_out_close]` | `ABSEN PULANG` | `Sudah absen masuk • HH.MM WIB` | **Aktif** (stepper menyorot `02 Aktifkan kamera`) |
| Sudah ada `check_in`, belum masuk jendela `check_out` | Terkunci | `Sudah absen masuk • HH.MM WIB` (info menunggu jendela pulang) | **Nonaktif** |
| Sudah ada `check_in` dan `check_out` | Terkunci | `Sudah absen pulang • HH.MM WIB` | **Nonaktif** |
| Tidak ada jadwal aktif hari ini / di luar jendela absen | Terkunci | Pesan status informatif sesuai kondisi | **Nonaktif** |

---

## 3. Skenario 2 — Aktivasi Kamera, GPS, Ambil Foto & Kirim Absensi (Masuk / Pulang)

Skenario ini memodelkan alur sukses ujung-ke-ujung (*end-to-end*) mulai dari Petugas mengklik **Aktifkan kamera**, memperoleh izin kamera (`getUserMedia`) dan koordinat GPS (`Geolocation API`), mengambil foto JPEG melalui `<canvas>` (diikuti penghentian segera stream kamera), hingga verifikasi backend (`StoreAttendanceRequest`, `GeofenceService` Haversine terhadap `client_locations.radius_meters`, `AttendanceService`), penyimpanan file ke **disk privat `local`**, transaksi PostgreSQL, dan pembaruan **STATUS HARI INI**.

```mermaid
sequenceDiagram
    autonumber
    actor P as Petugas
    participant BR as Browser (JS Camera, GPS & Canvas)
    participant MW as Middleware (auth, active, csrf, throttle)
    participant REQ as StoreAttendanceRequest & Controller
    participant AS as AttendanceService
    participant GS as GeofenceService
    participant DISK as Disk Privat (local)
    participant PG as PostgreSQL
    participant LW as Livewire AttendanceCapturePage

    P->>BR: Klik tombol Aktifkan kamera
    BR->>BR: Cek window.isSecureContext (HTTPS / localhost)

    par Permintaan Izin & Stream Kamera
        BR->>BR: navigator.mediaDevices.getUserMedia(facingMode user, 1280x720)
        BR-->>BR: Stream kamera aktif, pasang ke elemen video cermin
    and Permintaan Koordinat GPS
        BR->>BR: navigator.geolocation.getCurrentPosition(enableHighAccuracy true, timeout 15000, maximumAge 0)
        BR-->>BR: Peroleh latitude, longitude, accuracy_meters
    end

    BR-->>P: Pindah ke state camera-live (Stepper 03 aktif, pill Kamera aktif, status GPS vs radius)

    P->>BR: Posisikan wajah dan klik Ambil foto
    BR->>BR: Salin frame video ke elemen canvas lalu toBlob image/jpeg kualitas 0.85
    BR->>BR: Hentikan seluruh media track (stream.getTracks().forEach track.stop())
    BR-->>P: Pindah ke state photo-review (tampilkan pratinjau img, Stepper 03 tetap aktif)

    opt Petugas ingin mengganti atau membatalkan foto
        P->>BR: Klik Ambil ulang
        BR->>BR: Buang blob sementara dan nyalakan ulang getUserMedia ke camera-live
    end

    P->>BR: Klik tombol Gunakan foto
    BR->>BR: Kunci tombol (disabled + loading) untuk cegah klik ganda
    BR->>MW: POST /absensi-foto (FormData photo, work_schedule_id, latitude, longitude, accuracy_meters + X-CSRF-TOKEN)

    MW->>PG: Validasi sesi, users.is_active, token CSRF, dan rate limiter
    PG-->>MW: Request terautentikasi dan valid
    MW->>REQ: Teruskan ke AttendanceSubmissionController@store

    REQ->>REQ: Validasi photo (required, image, mimes jpeg/jpg, max 2048 KB), latitude, longitude, work_schedule_id
    REQ->>AS: recordAttendance(user, work_schedule_id, photo, lat, lon, accuracy)

    AS->>AS: Ambil waktu server otoritatif now = CarbonImmutable::now('Asia/Jakarta')
    AS->>PG: Ambil work_schedule milik user beserta client_location (is_active = TRUE) & shift
    PG-->>AS: Data jadwal, lokasi klien (lat, lon, radius_meters), & riwayat mode
    AS->>AS: Tentukan mode otoritatif server (check_in atau check_out) & cek jendela shift

    AS->>GS: evaluateLocation(userLat, userLon, clientLocation, accuracyMeters)
    GS->>GS: Hitung jarak Haversine (R = 6371000 m) & bandingkan jarak <= client_locations.radius_meters
    GS-->>AS: GeofenceEvaluation (valid = true, distance_meters)

    AS->>AS: Hitung status ketepatan waktu (on_time / late + late_minutes atau early_leave + early_leave_minutes)
    AS->>DISK: Simpan file JPEG unik ke attendances/YYYY/MM/DD/schedule-id-mode-uuid.jpg
    DISK-->>AS: Kembalikan photo_path relatif (photo_disk = local)

    AS->>PG: BEGIN TRANSACTION
    AS->>PG: SELECT ... FROM work_schedules WHERE id = ? AND deleted_at IS NULL FOR UPDATE
    PG-->>AS: Baris work_schedules terkunci
    AS->>PG: Cek belum ada baris attendances untuk (work_schedule_id, mode)
    AS->>PG: INSERT INTO attendances (mode, recorded_at WIB, status, lat, lon, distance_meters, geofence_status = valid, photo_disk = local, photo_path)
    opt Jika mode = check_out (Absen Pulang)
        AS->>PG: UPDATE work_schedules SET status = 'completed', updated_at = now()
    end
    AS->>PG: COMMIT TRANSACTION
    PG-->>AS: Record attendance tersimpan permanen

    AS-->>REQ: Kembalikan hasil sukses (mode, recorded_at WIB, status, distance_meters)
    REQ-->>BR: HTTP 201 JSON Sukses (status absensi & waktu server WIB)

    BR->>BR: Bersihkan ObjectURL & blob foto sementara
    BR->>LW: Dispatch event Livewire attendance-recorded
    LW->>PG: Muat ulang status terbaru jadwal hari ini
    PG-->>LW: Status terbaru (check_in / check_out tercatat)
    LW-->>BR: Perbarui STATUS HARI INI & kunci form sesuai mode berikutnya
    BR-->>P: Tampilkan notifikasi sukses & STATUS HARI INI (Sudah absen masuk / pulang • HH.MM WIB)
```

---

## 4. Skenario 3 — Penanganan Kegagalan

Seluruh skenario kegagalan di bawah ini selaras dengan `PRD.md` (§5.2 `EC-01` s.d. `EC-10`), `ARCHITECTURE.md` (§6.4), dan `DESIGN.md` (§3 & §10) yang mewajibkan penggunaan banner varian **`danger`** (`#B42318` di atas `#FDECEA`) serta pelepasan *resource* kamera yang aman.

Agar alur mudah dibaca, skenario kegagalan dibagi menjadi **3A (Kegagalan Sisi Klien: Kamera, GPS & Konteks Aman)** dan **3B (Kegagalan Validasi Server, Luar Radius, Luar Jendela Shift, Duplikasi, Gagal Unggah & Rollback)**.

### 4.1 Diagram 3A — Kegagalan di Sisi Klien (Konteks Aman, Kamera & GPS)

```mermaid
sequenceDiagram
    autonumber
    actor P as Petugas
    participant BR as Browser (JS Camera & GPS)

    P->>BR: Klik Aktifkan kamera pada state camera-permission

    alt Konteks tidak aman (!window.isSecureContext - bukan HTTPS atau localhost)
        BR-->>P: Blokir API kamera/GPS & tampilkan banner danger (Wajib akses melalui HTTPS)
    else Izin kamera ditolak oleh pengguna atau peramban (NotAllowedError / PermissionDeniedError)
        BR->>BR: Tangkap exception getUserMedia tanpa error JS tak tertangani
        BR-->>P: Tetap di state camera-permission, tampilkan banner danger & panduan aktifkan izin kamera
    else Kamera tidak ditemukan atau sedang dipakai aplikasi lain (NotFoundError / NotReadableError)
        BR->>BR: Hentikan sisa media track jika ada (track.stop())
        BR-->>P: Tetap di state camera-permission, tampilkan banner danger spesifik & tombol coba lagi
    else Izin kamera berhasil, namun GPS ditolak, nonaktif, atau timeout (PERMISSION_DENIED / POSITION_UNAVAILABLE / TIMEOUT)
        BR->>BR: Hentikan stream kamera jika izin GPS wajib gagal diperoleh
        Note over BR: Validasi GPS bersifat wajib - pengajuan absensi diblokir
        BR-->>P: Tampilkan banner danger wajib aktifkan GPS + tombol Perbarui lokasi tanpa reload halaman
    end

    opt Petugas memilih Kembali saat sedang berada di state camera-live atau photo-review
        P->>BR: Klik tombol Kembali
        BR->>BR: Pastikan seluruh track kamera berhenti (stream.getTracks().forEach track.stop())
        BR-->>P: Kembali ke state camera-permission atau halaman sebelumnya dengan bersih
    end
```

### 4.2 Diagram 3B — Kegagalan Validasi Server, Luar Radius, Luar Jendela Shift, Gagal Unggah & Rollback

```mermaid
sequenceDiagram
    autonumber
    actor P as Petugas
    participant BR as Browser (state photo-review)
    participant REQ as StoreAttendanceRequest & Controller
    participant AS as AttendanceService
    participant GS as GeofenceService
    participant DISK as Disk Privat (local)
    participant PG as PostgreSQL
    participant LW as Livewire AttendanceCapturePage

    P->>BR: Klik Gunakan foto pada state photo-review
    BR->>BR: Nonaktifkan tombol sementara (status loading)
    BR->>REQ: POST /absensi-foto (FormData photo, work_schedule_id, lat, lon, accuracy + X-CSRF-TOKEN)

    alt File bukan JPEG/JPG atau ukuran > 2048 KB (EC-10)
        REQ-->>BR: HTTP 422 JSON (Validasi photo gagal)
        BR->>BR: Hentikan loading & aktifkan tombol
        BR-->>P: Tampilkan banner danger & arahkan pilih Ambil ulang
    else Jaringan terputus, timeout, atau server error 5xx (EC-08)
        REQ--xBR: Network Error / HTTP 500-504
        BR->>BR: Hentikan loading & aktifkan kembali tombol Gunakan foto
        Note over BR: Foto pratinjau di photo-review tetap dipertahankan di memori browser
        BR-->>P: Tampilkan banner danger gagal unggah (cukup klik Gunakan foto ulang saat sinyal stabil)
    else Sesi atau token CSRF kedaluwarsa (HTTP 419 / 401)
        REQ-->>BR: HTTP 419 / 401 JSON
        BR->>BR: Hentikan loading
        BR-->>P: Tampilkan banner danger sesi habis dengan tautan muat ulang / login ulang
    else Di luar jendela waktu shift, tidak ada jadwal aktif, atau duplikasi/manipulasi mode (EC-06, EC-07, EC-09)
        REQ->>AS: Teruskan request
        AS->>AS: Evaluasi jam server WIB (Asia/Jakarta) & cek jadwal di PostgreSQL
        AS->>PG: Cek work_schedule & catatan attendances eksisting
        PG-->>AS: Di luar jendela shift atau mode check_in/check_out sudah tercatat
        AS-->>REQ: Tolak proses (catat Log::warning jika indikasi manipulasi mode)
        REQ-->>BR: HTTP 422 / 409 JSON dengan pesan status aktual server
        BR->>LW: Sinkronisasi status terbaru dari server
        LW-->>BR: Perbarui STATUS HARI INI & kunci tombol jika sudah absen
        BR-->>P: Tampilkan banner danger alasan penolakan (di luar jendela shift / sudah absen)
    else Koordinat di luar radius client_locations.radius_meters atau akurasi GPS terlalu buruk (EC-04, EC-05)
        REQ->>AS: Teruskan request
        AS->>PG: Ambil client_locations (latitude, longitude, radius_meters, is_active)
        PG-->>AS: Data lokasi klien
        AS->>GS: evaluateLocation(userLat, userLon, clientLocation, accuracyMeters)
        GS-->>AS: Validasi gagal (jarak_meter > radius_meters atau invalid_accuracy)
        Note over AS,PG: Foto tidak ditulis ke Disk Privat & tidak ada INSERT ke PostgreSQL
        AS-->>REQ: Lempar ValidationException (jarak terukur vs batas radius_meters)
        REQ-->>BR: HTTP 422 JSON (Lokasi di luar radius klien [jarak] m dari batas [radius] m)
        BR->>BR: Hentikan loading & pertahankan pratinjau foto
        BR-->>P: Tampilkan banner danger selisih jarak + tombol Perbarui lokasi setelah pindah ke area klien
    else Kegagalan transaksi PostgreSQL setelah file sempat ditulis ke Disk Privat
        REQ->>AS: Teruskan request (validasi & geofence lolos)
        AS->>DISK: Simpan file foto JPEG ke storage/app/private/...
        DISK-->>AS: Berhasil tulis ($storedPath)
        AS->>PG: BEGIN TRANSACTION + FOR UPDATE + INSERT attendances
        PG--xAS: Exception DB (mis. pelanggaran uq_attendances_schedule_mode / deadlock)
        AS->>PG: ROLLBACK TRANSACTION
        AS->>DISK: Kompensasi hapus file yatim (Storage::disk('local')->delete($storedPath))
        DISK-->>AS: File sementara terhapus bersih
        AS-->>REQ: Kembalikan error HTTP 409 / 500 aman tanpa bocorkan detail internal
        REQ-->>BR: HTTP 409 / 500 JSON
        BR-->>P: Hentikan loading, pertahankan pratinjau foto, tampilkan banner danger coba lagi
    end
```

---

## 5. Skenario 4 — Pengelolaan Lokasi Klien & Jadwal Kerja oleh Pengawas/Admin

Skenario ini menggambarkan pengelolaan data master **Multi-Lokasi Klien** (termasuk koordinat & radius *geofence*) dan penugasan **Jadwal Kerja** (`work_schedules`) oleh **Pengawas/Admin**, lengkap dengan proteksi otorisasi peran, validasi rentang koordinat/radius, pencegahan bentrok jadwal lintas hari (*overnight*), dan kebijakan nonaktif tanpa menghapus riwayat historis.

### 5.1 Diagram 4A — Pengelolaan Master Multi-Lokasi Klien & Geofence

```mermaid
sequenceDiagram
    autonumber
    actor PA as Pengawas / Admin
    participant BR as Browser (UI Pengawas/Admin)
    participant MW as Middleware (auth, active, EnsureUserHasRole)
    participant LW as Livewire ClientLocationManager
    participant POL as ClientLocationPolicy & FormRequest
    participant PG as PostgreSQL (client_locations)

    PA->>BR: Buka halaman pengelolaan Lokasi Klien
    BR->>MW: Request halaman ClientLocationManager

    alt Pengguna berperan petugas (bukan pengawas atau admin)
        MW-->>BR: Tolak akses (HTTP 403 Forbidden)
        BR-->>PA: Tampilkan halaman akses ditolak
    else Pengguna berperan pengawas atau admin & akun aktif
        MW->>LW: Mount ClientLocationManager
        LW->>POL: authorize('viewAny', ClientLocation::class)
        LW->>PG: SELECT client_locations WHERE deleted_at IS NULL ORDER BY is_active DESC, name ASC
        PG-->>LW: Daftar multi-lokasi klien
        LW-->>BR: Render daftar lokasi klien & formulir geofence

        alt Buat atau Ubah Lokasi Klien (Geofence)
            PA->>BR: Isi/ubah code, name, address, latitude, longitude, radius_meters, is_active lalu Simpan
            BR->>LW: Panggil aksi save() Livewire
            LW->>POL: authorize('create'/'update') & validasi StoreClientLocationRequest
            Note right of POL: Cek code unik, lat -90..90, lon -180..180, radius 10..5000 m
            alt Validasi gagal
                POL-->>LW: Error validasi (HTTP 422)
                LW-->>BR: Tampilkan pesan kesalahan pada field terkait
            else Validasi lolos
                LW->>PG: INSERT / UPDATE client_locations (latitude NUMERIC 10,7, longitude NUMERIC 10,7, radius_meters)
                PG-->>LW: Data lokasi klien tersimpan
                LW-->>BR: Perbarui tabel lokasi klien & tampilkan notifikasi sukses
            end
        else Nonaktifkan Lokasi Klien (yang pernah dipakai jadwal/absensi)
            PA->>BR: Pilih Nonaktifkan pada lokasi klien tertentu
            BR->>LW: Panggil aksi deactivate(locationId)
            LW->>POL: authorize('update', clientLocation)
            Note over LW,PG: Sesuai FR-01.2 & ON DELETE RESTRICT, riwayat jadwal/absensi tidak dihapus permanen
            LW->>PG: UPDATE client_locations SET is_active = FALSE, updated_at = now() WHERE id = ?
            PG-->>LW: Status lokasi diperbarui menjadi Nonaktif
            LW-->>BR: Perbarui daftar (lokasi nonaktif tidak muncul di pilihan jadwal baru)
        end
    end
```

### 5.2 Diagram 4B — Penugasan & Pengelolaan Jadwal Kerja (`work_schedules`)

```mermaid
sequenceDiagram
    autonumber
    actor PA as Pengawas / Admin
    participant BR as Browser (UI Jadwal Kerja)
    participant MW as Middleware (auth, active, EnsureUserHasRole)
    participant LW as Livewire WorkScheduleManager
    participant POL as WorkSchedulePolicy & StoreWorkScheduleRequest
    participant SS as ScheduleService
    participant PG as PostgreSQL (users, client_locations, shifts, work_schedules)

    PA->>BR: Buka modul penugasan Jadwal Kerja
    BR->>MW: Request WorkScheduleManager
    MW->>LW: Verifikasi role pengawas/admin & mount()
    LW->>PG: Ambil daftar petugas aktif, lokasi klien aktif, master shift aktif, & jadwal terfilter
    PG-->>LW: Data master & jadwal kerja
    LW-->>BR: Tampilkan form penugasan & daftar jadwal kerja

    alt Buat atau Ubah Penugasan Jadwal Kerja
        PA->>BR: Pilih user_id, client_location_id, shift_id, work_date, notes lalu Simpan
        BR->>LW: Panggil aksi saveSchedule()
        LW->>POL: authorize('create'/'update') & validasi StoreWorkScheduleRequest
        LW->>SS: assignSchedule(userId, locationId, shiftId, workDate, notes, createdBy)

        SS->>PG: Verifikasi user, client_location, dan shift berstatus is_active = TRUE & deleted_at IS NULL
        PG-->>SS: Master valid dan aktif
        SS->>PG: Ambil jadwal aktif user_id pada work_date - 1 hari, work_date, dan work_date + 1 hari
        PG-->>SS: Daftar jadwal eksisting user terkait

        SS->>SS: Hitung interval waktu [start_at, end_at] (termasuk shift is_overnight = TRUE) & cek overlap

        alt Terdapat bentrok waktu shift pada petugas yang sama (FR-02.3)
            SS-->>LW: Tolak dengan pesan bentrok jadwal (HTTP 422)
            LW-->>BR: Tampilkan peringatan banner danger bentrok jadwal
        else Tidak bentrok
            SS->>PG: INSERT / UPDATE work_schedules (status = 'scheduled', created_by = auth()->id())
            Note right of PG: Dilindungi partial unique index uq_work_schedules_user_date_shift_active
            PG-->>SS: Jadwal kerja tersimpan
            SS-->>LW: Kembalikan jadwal baru
            LW-->>BR: Perbarui daftar jadwal kerja & tampilkan konfirmasi sukses
        end
    else Batalkan Jadwal Kerja (status = cancelled)
        PA->>BR: Pilih Batalkan jadwal pada entri tertentu
        BR->>LW: Panggil cancelSchedule(scheduleId)
        LW->>POL: authorize('delete'/'cancel', workSchedule)
        LW->>SS: cancelSchedule(workSchedule)
        SS->>PG: Cek apakah work_schedule_id sudah memiliki baris di tabel attendances
        alt Sudah memiliki catatan attendances
            PG-->>SS: Terdapat catatan absensi (ON DELETE RESTRICT)
            SS-->>LW: Tolak pembatalan karena jadwal sudah berabsensi
            LW-->>BR: Tampilkan pesan bahwa jadwal dengan catatan absensi terkunci
        else Belum ada catatan attendances
            SS->>PG: UPDATE work_schedules SET status = 'cancelled', updated_at = now()
            PG-->>SS: Jadwal berstatus cancelled
            LW-->>BR: Perbarui tampilan daftar jadwal
        end
    end
```

---

## 6. Skenario 5 (Pelengkap Arsitektur) — Akses Foto Dokumentasi Terotorisasi dari Disk Privat

Melengkapi keputusan arsitektur pada [ARCHITECTURE.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/ARCHITECTURE.md) (§5.4 & §8.2), foto absensi tidak pernah diekspos melalui URL publik `/storage/...`, melainkan melalui rute terotorisasi `GET /absensi/foto/{attendance}` agar **Pengawas/Admin** maupun **Petugas pemilik** dapat memeriksa foto secara aman sementara pengguna lain diblokir.

```mermaid
sequenceDiagram
    autonumber
    actor U as Petugas / PengawasAdmin
    participant BR as Browser (Halaman Riwayat Absensi)
    participant MW as Middleware (auth, active)
    participant CTRL as AttendancePhotoController
    participant POL as AttendancePolicy
    participant PG as PostgreSQL (attendances)
    participant DISK as Disk Privat (local)

    U->>BR: Buka Riwayat absensi & klik lihat foto dokumentasi
    BR->>MW: GET /absensi/foto/{attendance}
    MW->>PG: Verifikasi sesi aktif (sessions) & users.is_active = TRUE
    PG-->>MW: User terautentikasi
    MW->>CTRL: Panggil show(Attendance $attendance)

    CTRL->>POL: authorize('viewPhoto', $attendance)
    alt Bukan pemilik ($attendance->user_id != $user->id) dan bukan Pengawas/Admin
        POL-->>CTRL: Tolak otorisasi (AuthorizationException)
        CTRL-->>BR: HTTP 403 Forbidden
        BR-->>U: Akses foto ditolak
    else Pemilik catatan absensi atau Pengawas/Admin
        POL-->>CTRL: Otorisasi diizinkan
        CTRL->>DISK: Cek Storage::disk('local')->exists($attendance->photo_path)
        alt Berkas foto ditemukan di disk privat
            DISK-->>CTRL: Stream biner image/jpeg
            CTRL-->>BR: HTTP 200 (Content-Type image/jpeg, Cache-Control private no-store, X-Content-Type-Options nosniff)
            BR-->>U: Tampilkan foto dokumentasi absensi dengan aman
        else Berkas tidak ditemukan atau telah masuk fase arsip dingin
            DISK-->>CTRL: Berkas tidak ada di disk aktif
            CTRL-->>BR: HTTP 404 dengan pesan aman tanpa membocorkan path server
            BR-->>U: Tampilkan keterangan foto tidak tersedia / telah diarsipkan
        end
    end
```

---

## 7. Matriks Ketertelusuran Skenario Antar-Dokumen

| Skenario pada Dokumen Ini | Use Case Terkait (`USE-CASE-DIAGRAM.md`) | Kebutuhan & Aturan (`PRD.md`) | Komponen & Layanan (`ARCHITECTURE.md`) | Tabel PostgreSQL (`DATABASE-SCHEME.md`) |
|---|---|---|---|---|
| **Skenario 1 — Membuka Halaman Absensi Foto** | `UC-02`, `UC-03`, `UC-04`, `UC-05` | `FR-03.1`, `FR-04.1`, `AB-01`, `AB-02`, `AC-04`, `AC-05` | `AttendanceCapturePage`, `AttendanceService`, `EnsureUserIsActive` | `users`, `sessions`, `work_schedules`, `client_locations`, `shifts`, `attendances` |
| **Skenario 2 — Aktivasi Kamera, GPS, Ambil Foto & Kirim Absensi** | `UC-03`, `UC-04` | `FR-03.2`–`FR-03.4`, `AB-01`–`AB-07`, `AC-06`–`AC-10` | `attendance-capture.js`, `StoreAttendanceRequest`, `AttendanceSubmissionController`, `AttendanceService`, `GeofenceService`, Disk `local` | `work_schedules` (`FOR UPDATE`), `client_locations`, `shifts`, `attendances` |
| **Skenario 3 — Penanganan Kegagalan (3A & 3B)** | `UC-03`, `UC-04` (`«extend»`) | `EC-01`–`EC-10`, `AC-11`–`AC-16`, `DESIGN.md` §3 (`danger`) | `attendance-capture.js`, `StoreAttendanceRequest`, `AttendanceService`, `GeofenceService`, kompensasi `Storage::disk('local')->delete()` | `work_schedules`, `client_locations`, `attendances` (`uq_attendances_schedule_mode`) |
| **Skenario 4 — Pengelolaan Lokasi Klien & Jadwal Kerja (4A & 4B)** | `UC-06`, `UC-07` | `FR-01.1`–`FR-01.3`, `FR-02.1`–`FR-02.4`, `AC-01`, `AC-02` | `EnsureUserHasRole`, `ClientLocationManager`, `WorkScheduleManager`, `ScheduleService`, `ClientLocationPolicy`, `WorkSchedulePolicy` | `client_locations`, `shifts`, `users`, `work_schedules` (`uq_work_schedules_user_date_shift_active`) |
| **Skenario 5 — Akses Foto Terotorisasi Disk Privat** | `UC-05`, `UC-08` | `FR-04.2`, `FR-04.3`, `AB-06`, `AC-17`, `AC-18` | `AttendanceHistoryIndex`, `AttendancePhotoController`, `AttendancePolicy`, Disk `local` | `attendances`, `users`, `sessions` |
