# Diagram Use Case (Use Case Diagram) — Sistem Informasi Absensi & Monitoring
# PT Malaka Mitra Global

**Versi Dokumen:** 1.0  
**Tanggal:** 12 Desember 2026  
**Status:** Final dan Selaras dengan PRD, Desain UI, Arsitektur & Skema Basis Data  
**Produk:** Sistem Informasi — Absensi & Monitoring (`absensi-cleaning-service`)  
**Perusahaan:** PT Malaka Mitra Global  
**Dokumen Acuan:** [PRD.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/PRD.md), [DESIGN.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/DESIGN.md), [ARCHITECTURE.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/ARCHITECTURE.md), [DATABASE-SCHEME.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/DATABASE-SCHEME.md), [DATABASE-DIAGRAM.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/DATABASE-DIAGRAM.md)

---

## Daftar Isi

1. [Ringkasan Aktor & Batasan Sistem](#1-ringkasan-aktor--batasan-sistem)
2. [Diagram Use Case Sistem](#2-diagram-use-case-sistem)
3. [Matriks Ketertelusuran Use Case](#3-matriks-ketertelusuran-use-case)
4. [Spesifikasi Rinci Use Case](#4-spesifikasi-rinci-use-case)
5. [Matriks Hak Akses Aktor terhadap Use Case](#5-matriks-hak-akses-aktor-terhadap-use-case)
6. [Verifikasi Konsistensi Antar-Dokumen](#6-verifikasi-konsistensi-antar-dokumen)

---

## 1. Ringkasan Aktor & Batasan Sistem

### 1.1 Batasan Sistem (*System Boundary*)
Batasan sistem pada diagram ini adalah **Sistem Absensi & Monitoring PT Malaka Mitra Global**, yaitu aplikasi web responsif berbasis **Laravel 13**, **Livewire 4**, **Blade**, dan **Tailwind CSS (Vite)** dengan basis data relasional **PostgreSQL** (`db_absensi_cleaning_service`) serta penyimpanan berkas foto pada disk privat (`local` di `storage/app/private`). Seluruh perhitungan waktu operasional memakai zona waktu server **`Asia/Jakarta` (WIB)** dan antarmuka berbahasa Indonesia (`id`).

### 1.2 Daftar Aktor

| Aktor | Jenis Aktor | Pemetaan Peran / Komponen | Tanggung Jawab & Peran dalam Sistem |
|---|---|---|---|
| **Petugas** | Aktor Primer (Pengguna) | `users.role = 'petugas'` | Staf lapangan *cleaning service* yang bertugas di lokasi klien sesuai jadwal shift. Melihat jadwal kerja penempatan, melakukan **Absen Masuk** dan **Absen Pulang** dengan foto kamera langsung serta validasi GPS, dan memantau status hari ini serta riwayat kehadirannya sendiri. |
| **Pengawas/Admin** | Aktor Primer (Pengguna) | `users.role IN ('pengawas', 'admin')` | Koordinator operasional dan administrator sistem yang mengelola master **Lokasi Klien** beserta koordinat dan radius *geofence*, menyusun master **Shift** dan **Jadwal Kerja** petugas lintas lokasi, serta memantau dan memverifikasi foto dokumentasi maupun koordinat GPS absensi seluruh petugas. *(Opsional: dapat melakukan absensi pribadi apabila memiliki jadwal tugas aktif).* |
| **Layanan Kamera & GPS Perangkat** | Aktor Sekunder (Sistem Eksternal Perangkat) | Browser Web API (`getUserMedia`, `<canvas>`, `Geolocation API` pada *HTTPS Secure Context*) | Subsistem perangkat keras dan peramban pengguna yang menyediakan akses stream kamera depan (`facingMode: "user"`) untuk pengambilan foto JPEG (`0.85`) serta pembacaan koordinat GPS akurasi tinggi (`latitude`, `longitude`, `accuracy_meters`) hanya setelah pengguna menekan **Aktifkan kamera** dan memberikan izin. |

---

## 2. Diagram Use Case Sistem

### 2.1 Diagram Use Case Utama

Diagram berikut menggambarkan seluruh *use case* inti di dalam batas sistem **Sistem Absensi & Monitoring PT Malaka Mitra Global** serta interaksi antara aktor **Petugas**, **Pengawas/Admin**, dan **Layanan Kamera & GPS Perangkat**.

```mermaid
flowchart LR
    ACT_PETUGAS["Petugas (Staf Lapangan / Shift)"]
    ACT_ADMIN["Pengawas/Admin (Koordinator & Administrator)"]

    subgraph SYS["Sistem Absensi & Monitoring PT Malaka Mitra Global"]
        UC01(["UC-01: Login / Autentikasi"])
        UC02(["UC-02: Melihat Jadwal Kerja & Lokasi Penempatan Klien"])
        UC03(["UC-03: Melakukan Absen Masuk dengan Foto & Validasi GPS"])
        UC04(["UC-04: Melakukan Absen Pulang dengan Foto & Validasi GPS"])
        UC05(["UC-05: Melihat Status & Riwayat Absensi Hari Ini"])
        UC06(["UC-06: Mengelola Data Lokasi Klien & Radius Geofence GPS"])
        UC07(["UC-07: Mengelola Shift & Jadwal Kerja Petugas"])
        UC08(["UC-08: Memantau & Memverifikasi Absensi Foto Lapangan"])
    end

    ACT_DEVICE["Layanan Kamera & GPS Perangkat"]

    ACT_PETUGAS --> UC01
    ACT_PETUGAS --> UC02
    ACT_PETUGAS --> UC03
    ACT_PETUGAS --> UC04
    ACT_PETUGAS --> UC05

    ACT_ADMIN --> UC01
    ACT_ADMIN --> UC05
    ACT_ADMIN --> UC06
    ACT_ADMIN --> UC07
    ACT_ADMIN --> UC08

    UC03 -->|"Akses Kamera & Koordinat GPS"| ACT_DEVICE
    UC04 -->|"Akses Kamera & Koordinat GPS"| ACT_DEVICE
```

> **Catatan Konteks:** Pada diagram utama di atas, koneksi antara **Pengawas/Admin** dan **UC-05** mencakup pemantauan status/riwayat pribadi (bila memiliki jadwal) sekaligus ringkasan kehadiran pada halaman **Beranda**, sedangkan pemantauan dan verifikasi foto seluruh petugas lintas lokasi klien dilakukan melalui **UC-08**.

### 2.2 Diagram Relasi Ketergantungan (`«include»` & `«extend»`) pada Alur Absensi & Verifikasi Foto

Diagram pendukung berikut memperjelas sub-proses bersama yang wajib dijalankan (`«include»`) dan penanganan kondisi pengecualian (`«extend»`) saat **Absen Masuk** (`UC-03`), **Absen Pulang** (`UC-04`), dan **Verifikasi Foto Lapangan** (`UC-08`), selaras dengan alur teknis di [ARCHITECTURE.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/ARCHITECTURE.md).

```mermaid
flowchart LR
    ACT_PETUGAS["Petugas"]
    ACT_ADMIN["Pengawas/Admin"]

    subgraph SYS_DETAIL["Sistem Absensi & Monitoring PT Malaka Mitra Global"]
        UC03(["UC-03: Melakukan Absen Masuk dengan Foto & Validasi GPS"])
        UC04(["UC-04: Melakukan Absen Pulang dengan Foto & Validasi GPS"])
        UC08(["UC-08: Memantau & Memverifikasi Absensi Foto Lapangan"])

        SUB_MODE(["Penentuan Mode & Jendela Shift Server (WIB)"])
        SUB_MEDIA(["Aktivasi Kamera & Akuisisi GPS (3 Langkah UI)"])
        SUB_GEO(["Validasi Geofence Haversine & Simpan Disk Privat"])
        SUB_PHOTO(["Akses Foto Privat Terotorisasi (AttendancePolicy)"])
        EXT_ERR(["Penanganan Error Izin / Luar Radius / Duplikasi (Banner Danger)"])
    end

    ACT_DEVICE["Layanan Kamera & GPS Perangkat"]

    ACT_PETUGAS --> UC03
    ACT_PETUGAS --> UC04
    ACT_ADMIN --> UC08

    UC03 -.->|"«include»"| SUB_MODE
    UC03 -.->|"«include»"| SUB_MEDIA
    UC03 -.->|"«include»"| SUB_GEO

    UC04 -.->|"«include»"| SUB_MODE
    UC04 -.->|"«include»"| SUB_MEDIA
    UC04 -.->|"«include»"| SUB_GEO

    UC08 -.->|"«include»"| SUB_PHOTO

    EXT_ERR -.->|"«extend» Gagal Kamera / GPS"| SUB_MEDIA
    EXT_ERR -.->|"«extend» Di Luar Radius / Jendela / Duplikat"| SUB_GEO

    SUB_MEDIA -->|"getUserMedia & Geolocation API"| ACT_DEVICE
```

---

## 3. Matriks Ketertelusuran Use Case

Tabel berikut memetakan seluruh 8 *use case* terhadap kebutuhan fungsional di [PRD.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/PRD.md), standar antarmuka di [DESIGN.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/DESIGN.md), serta komponen implementasi di [ARCHITECTURE.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/ARCHITECTURE.md).

| ID | Nama Use Case | Aktor Utama | Aktor Sekunder | Acuan PRD / Design | Komponen & Tabel Terkait |
|---|---|---|---|---|---|
| **UC-01** | Login / Autentikasi | Petugas, Pengawas/Admin | — | `PRD.md` §2.2, §6.1; `DESIGN.md` §6.1 | Middleware `auth`, `EnsureUserIsActive`, `users`, `sessions` |
| **UC-02** | Melihat Jadwal Kerja & Lokasi Penempatan Klien | Petugas *(Pengawas/Admin opsional)* | — | `PRD.md` FR-01.4, FR-02.4, AC-03 | `WorkScheduleManager`, `WorkSchedulePolicy`, `work_schedules`, `client_locations`, `shifts` |
| **UC-03** | Melakukan Absen Masuk dengan Foto & Validasi GPS | Petugas | Layanan Kamera & GPS Perangkat | `PRD.md` FR-03.1–03.4, AB-01–07, EC-01–10; `DESIGN.md` §2, §7, §8 | `AttendanceCapturePage`, `AttendanceSubmissionController`, `AttendanceService`, `GeofenceService`, `attendances`, disk `local` |
| **UC-04** | Melakukan Absen Pulang dengan Foto & Validasi GPS | Petugas | Layanan Kamera & GPS Perangkat | `PRD.md` FR-03.1–03.4, AB-01–07, EC-01–10; `DESIGN.md` §2, §7, §8 | `AttendanceCapturePage`, `AttendanceSubmissionController`, `AttendanceService`, `GeofenceService`, `attendances`, `work_schedules`, disk `local` |
| **UC-05** | Melihat Status & Riwayat Absensi Hari Ini | Petugas, Pengawas/Admin | — | `PRD.md` FR-04.1, FR-04.2, AB-06, AC-17 | `HomeDashboard`, `AttendanceCapturePage`, `AttendanceHistoryIndex`, `AttendancePhotoController`, `attendances` |
| **UC-06** | Mengelola Data Lokasi Klien & Radius Geofence GPS | Pengawas/Admin | — | `PRD.md` FR-01.1–01.3, AC-01 | `ClientLocationManager`, `ClientLocationPolicy`, `StoreClientLocationRequest`, `client_locations` |
| **UC-07** | Mengelola Shift & Jadwal Kerja Petugas | Pengawas/Admin | — | `PRD.md` FR-02.1–02.4, AC-02 | `ShiftManager`, `WorkScheduleManager`, `ScheduleService`, `ShiftPolicy`, `WorkSchedulePolicy`, `shifts`, `work_schedules` |
| **UC-08** | Memantau & Memverifikasi Absensi Foto Lapangan | Pengawas/Admin | — | `PRD.md` FR-04.3, AB-06, AC-17, AC-18 | `HomeDashboard`, `AttendanceHistoryIndex`, `AttendancePhotoController`, `AttendancePolicy`, `attendances`, disk `local` |

---

## 4. Spesifikasi Rinci Use Case

### 4.1 UC-01: Login / Autentikasi

| Atribut | Spesifikasi |
|---|---|
| **ID & Nama** | **UC-01: Login / Autentikasi** |
| **Ringkasan** | Pengguna melakukan autentikasi ke sistem menggunakan kredensial akun terdaftar untuk memperoleh sesi kerja terotorisasi sesuai perannya (`petugas`, `pengawas`, atau `admin`), serta mengakhiri sesi melalui mekanisme logout. |
| **Aktor** | **Utama:** Petugas, Pengawas/Admin. **Sekunder:** Tidak ada. |
| **Pra-Kondisi** | 1. Pengguna memiliki akun terdaftar pada tabel `users` dengan `is_active = TRUE` dan `deleted_at IS NULL`.<br>2. Pengguna mengakses aplikasi melalui koneksi HTTPS (atau `localhost` pada lingkungan pengembangan lokal) dan belum memiliki sesi login aktif. |
| **Alur Utama** | 1. Pengguna membuka URL aplikasi dan diarahkan ke halaman login.<br>2. Pengguna memasukkan **Email** dan **Kata Sandi** (*password*) yang valid lalu menekan tombol masuk.<br>3. Sistem memeriksa pembatas laju permintaan (*RateLimiter*) pada rute login untuk mencegah percobaan *brute force*.<br>4. Sistem memverifikasi kecocokan email dan hash kata sandi (`bcrypt`), serta memastikan status akun `is_active = TRUE` dan belum diarsipkan (`deleted_at IS NULL`).<br>5. Sistem meregenerasi ID sesi (`session()->regenerate()`), menyimpan data sesi ke tabel PostgreSQL `sessions` (cookie `HttpOnly`, `SameSite=Lax`, `Secure` pada HTTPS), dan menetapkan token CSRF.<br>6. Sistem mengarahkan pengguna ke halaman **Beranda** (`/beranda` melalui komponen `HomeDashboard`) dengan menu sidebar sesuai peran dan atribut `aria-current="page"` pada tautan aktif.<br>7. *(Opsional akhir sesi)* Ketika pengguna memilih keluar (*logout*), sistem memutus autentikasi, menginvalidasi sesi pada tabel `sessions`, meregenerasi token CSRF, dan mengarahkan kembali ke halaman login. |
| **Alur Alternatif & Penanganan Error** | - **A1 — Kredensial tidak cocok:** Sistem menolak login dan menampilkan pesan validasi Bahasa Indonesia tanpa membocorkan apakah email terdaftar atau tidak.<br>- **A2 — Akun nonaktif (`is_active = FALSE`) atau diarsipkan:** Sistem menolak masuk dan menampilkan pesan bahwa akun dinonaktifkan sehingga pengguna diminta menghubungi Pengawas/Admin. Jika akun dinonaktifkan saat sesi masih berjalan, middleware `EnsureUserIsActive` otomatis memanggil `Auth::logout()` pada request berikutnya.<br>- **A3 — Melebihi batas percobaan login (*Rate Limit*):** Sistem menahan sementara upaya login dan menampilkan waktu tunggu dalam detik. |
| **Pasca-Kondisi** | Sesi pengguna terautentikasi dan tercatat di PostgreSQL (`sessions`), pengguna berada pada halaman **Beranda** dengan hak akses peran yang sesuai, serta seluruh rute terproteksi siap diakses. |

---

### 4.2 UC-02: Melihat Jadwal Kerja & Lokasi Penempatan Klien

| Atribut | Spesifikasi |
|---|---|
| **ID & Nama** | **UC-02: Melihat Jadwal Kerja & Lokasi Penempatan Klien** |
| **Ringkasan** | Petugas melihat daftar jadwal shift kerja hari ini dan mendatang beserta detail gedung/area lokasi klien tempat ia ditugaskan. |
| **Aktor** | **Utama:** Petugas *(Pengawas/Admin opsional jika memiliki penugasan jadwal pribadi)*. **Sekunder:** Tidak ada. |
| **Pra-Kondisi** | 1. Pengguna telah berhasil login (**UC-01**) dan status akun aktif (`is_active = TRUE`).<br>2. Sesi pengguna valid dan melewati middleware `auth` serta `active`. |
| **Alur Utama** | 1. Pengguna mengklik item navigasi **Jadwal kerja** pada sidebar (`GET /jadwal-kerja`).<br>2. Sistem (`WorkScheduleManager`) memverifikasi otorisasi melalui `WorkSchedulePolicy` dan mengambil waktu server terkini dalam zona **`Asia/Jakarta` (WIB)**.<br>3. Sistem mengeksekusi kueri terindeks ke `work_schedules` yang hanya memfilter `user_id = auth()->id()`, `status <> 'cancelled'`, dan `deleted_at IS NULL`, disertai *eager loading* relasi `clientLocation`, `shift`, dan `attendances` (termasuk jadwal `work_date` kemarin apabila shift bersifat *overnight* dan masih aktif).<br>4. Sistem menampilkan daftar jadwal kerja hari ini dan hari-hari berikutnya, masing-masing memuat: tanggal kerja terformat lokal Indonesia (`translatedFormat`), nama dan rentang jam shift dengan pemisah peluru (mis. `Shift pagi • 08.00 – 16.00`), nama dan alamat lengkap **Lokasi Klien** penempatan, serta status kehadiran pada jadwal tersebut (`Belum absen masuk`, `Sudah absen masuk`, `Sudah absen pulang`, atau status terjadwal untuk hari mendatang).<br>5. Untuk jadwal hari ini yang berada dalam jendela absensi aktif, sistem menyediakan akses cepat menuju halaman **Absensi foto** (`/absensi-foto`). |
| **Alur Alternatif & Penanganan Error** | - **A1 — Tidak ada jadwal kerja:** Sistem menampilkan pesan informasi yang tenang dan jelas bahwa belum ada jadwal penempatan untuk hari ini maupun periode mendatang.<br>- **A2 — Upaya melihat jadwal petugas lain:** `WorkSchedulePolicy` dan *query scoping* memblokir akses data milik pengguna lain dan mengembalikan **HTTP 403 Forbidden** bila diakses paksa melalui parameter. |
| **Pasca-Kondisi** | Petugas memperoleh informasi jadwal shift, jam kerja (WIB), dan alamat lokasi klien penempatan secara akurat tanpa melakukan perubahan data apa pun di basis data. |

---

### 4.3 UC-03: Melakukan Absen Masuk dengan Foto & Validasi GPS

| Atribut | Spesifikasi |
|---|---|
| **ID & Nama** | **UC-03: Melakukan Absen Masuk dengan Foto & Validasi GPS** |
| **Ringkasan** | Petugas mencatat kehadiran awal shift (**Absen Masuk**) menggunakan foto wajah langsung dari kamera perangkat dan koordinat GPS yang divalidasi terhadap radius *geofence* lokasi klien penempatan. |
| **Aktor** | **Utama:** Petugas. **Sekunder:** Layanan Kamera & GPS Perangkat. |
| **Pra-Kondisi** | 1. Petugas telah login (**UC-01**) dan akun aktif.<br>2. Petugas memiliki jadwal kerja berstatus `'scheduled'` di `work_schedules` yang berada dalam jendela waktu **Absen Masuk** menurut jam server `Asia/Jakarta` (`shift_start - early_check_in_minutes` s.d. `shift_start + check_in_close_after_minutes`).<br>3. Belum terdapat catatan `attendances` dengan `mode = 'check_in'` untuk `work_schedule_id` tersebut.<br>4. Perangkat diakses melalui *HTTPS Secure Context* (`window.isSecureContext = true`) serta memiliki kamera dan layanan GPS. |
| **Alur Utama** | 1. Petugas membuka halaman **Absensi foto** (`GET /absensi-foto` -> `AttendanceCapturePage`).<br>2. Server (`AttendanceService`) membaca waktu otoritatif `now('Asia/Jakarta')`, mengevaluasi jadwal aktif petugas, dan menentukan mode sah **`ABSEN MASUK`** (`AttendanceMode::CheckIn`). Antarmuka menampilkan kartu **Informasi petugas** (`NAMA PETUGAS`, `TANGGAL & JAM` dalam WIB, `LOKASI KLIEN`, `JADWAL KERJA`, `STATUS HARI INI: Belum absen masuk`) serta badge mode `ABSEN MASUK`. *(Jika terdapat lebih dari satu jadwal aktif tidak tumpang tindih pada hari tersebut, petugas memilih jadwal target pada langkah `01 Pilih absensi`).*<br>3. Pada state `camera-permission` (stepper `02 Aktifkan kamera`), aplikasi **tidak** meminta izin kamera/GPS secara otomatis. Petugas menekan tombol primer **Aktifkan kamera**.<br>4. Aplikasi memicu **Layanan Kamera & GPS Perangkat**: memanggil `navigator.mediaDevices.getUserMedia({ video: { facingMode: "user" } })` dan `navigator.geolocation.getCurrentPosition(..., { enableHighAccuracy: true, maximumAge: 0 })`.<br>5. Setelah izin kamera dan koordinat GPS diperoleh, tampilan berpindah ke state `camera-live` (stepper menyorot `03 Ambil & tinjau foto`): frame video cermin aktif dengan pill hijau `Kamera aktif`, estimasi status jarak GPS terhadap radius lokasi klien ditampilkan, banner info *"Siap mengambil foto"* muncul, dan perubahan diumumkan melalui `aria-live="polite"`.<br>6. Petugas memposisikan wajah dan menekan tombol primer **Ambil foto**. Browser menyalin frame `<video>` ke `<canvas>`, mengekspor Blob JPEG (`image/jpeg`, kualitas `0.85`), **segera menghentikan seluruh media track kamera (`track.stop()`)**, lalu berpindah ke state `photo-review` dengan stepper `03 Ambil & tinjau foto` tetap aktif dan banner *"Pastikan foto terlihat jelas"*.<br>7. Petugas meninjau hasil foto lalu menekan tombol primer **Gunakan foto**. Tombol berubah menjadi status proses (*loading*) dan dikunci dari klik ganda.<br>8. Browser mengirimkan permintaan `POST /absensi-foto` (`FormData` + header `X-CSRF-TOKEN`) berisi berkas `photo` (JPEG), `work_schedule_id`, `latitude`, `longitude`, dan `accuracy_meters`.<br>9. Server (`AttendanceSubmissionController` -> `StoreAttendanceRequest` -> `AttendanceService` & `GeofenceService`) menjalankan validasi berurutan: autentikasi & kepemilikan jadwal, jam server `now('Asia/Jakarta')`, penguncian baris jadwal (`lockForUpdate()`) dan kepastian belum ada duplikasi `check_in`, validasi file gambar (`required\|image\|mimes:jpeg,jpg\|max:2048`), keaktifan `client_location`, perhitungan jarak **Haversine** (`jarak <= radius_meters`), serta penentuan status ketepatan waktu (`on_time` jika `<= shift_start + late_tolerance_minutes`, atau `late` beserta `late_minutes`).<br>10. Server menulis berkas foto unik ke disk privat `local` (`storage/app/private/attendances/{YYYY}/{MM}/{DD}/schedule-{id}-check_in-{uuid}.jpg`) dan menyisipkan baris `attendances` di dalam transaksi PostgreSQL (apabila transaksi DB gagal, file yang baru ditulis langsung dihapus).<br>11. Server mengembalikan respons sukses JSON; komponen Livewire menyegarkan `STATUS HARI INI` menjadi `Sudah absen masuk • HH.MM WIB` dan mengunci form pengajuan Absen Masuk. |
| **Alur Alternatif & Penanganan Error** | - **A1 — Ambil ulang (`Ambil ulang`):** Di state `photo-review`, petugas membuang foto sementara, menyalakan ulang stream kamera, dan kembali ke `camera-live`.<br>- **A2 — Kembali (`Kembali`):** Sistem menghentikan seluruh track kamera (`track.stop()`) dan kembali ke state `camera-permission` atau halaman sebelumnya.<br>- **A3 — Izin kamera ditolak / kamera tidak tersedia (`EC-01`, `EC-02`):** Tetap di `camera-permission`, hentikan sisa track bila ada, dan tampilkan banner varian **`danger`** berisi panduan aktivasi izin kamera.<br>- **A4 — Izin GPS ditolak / layanan lokasi nonaktif / timeout (`EC-03`):** Pengiriman diblokir karena validasi GPS wajib; tampilkan banner **`danger`** dengan tombol **Perbarui lokasi** agar petugas dapat mencoba ulang tanpa muat ulang halaman.<br>- **A5 — Di luar radius geofence atau akurasi GPS tidak memadai (`EC-04`, `EC-05`):** Server menolak dengan **HTTP 422** dan pesan selisih jarak terhadap batas radius lokasi klien; foto dan baris `attendances` tidak disimpan.<br>- **A6 — Di luar jendela shift, duplikasi klik, atau manipulasi mode (`EC-06`, `EC-07`, `EC-09`):** Server menolak dengan **HTTP 422/409**, mencatat kejadian mencurigakan di log, dan menyinkronkan status terbaru di UI.<br>- **A7 — Gagal jaringan, HTTP 5xx, atau sesi 419 (`EC-08`):** Status loading dihentikan, tombol **Gunakan foto** aktif kembali, dan **foto pratinjau di `photo-review` tetap dipertahankan** sehingga petugas dapat mengirim ulang tanpa memfoto ulang (kecuali HTTP 419 yang meminta penyegaran sesi). |
| **Pasca-Kondisi** | 1. Satu baris baru `attendances` (`mode = 'check_in'`, `geofence_status = 'valid'`, `status` = `'on_time'` atau `'late'`, koordinat, jarak Haversine, dan `photo_path`) tersimpan permanen di PostgreSQL.<br>2. Berkas foto JPEG tersimpan aman di disk privat `local` (bukan disk `public`).<br>3. Stream kamera perangkat berhenti sepenuhnya (`track.stop()`).<br>4. Panel `STATUS HARI INI` menampilkan `Sudah absen masuk • HH.MM WIB`. |

---

### 4.4 UC-04: Melakukan Absen Pulang dengan Foto & Validasi GPS

| Atribut | Spesifikasi |
|---|---|
| **ID & Nama** | **UC-04: Melakukan Absen Pulang dengan Foto & Validasi GPS** |
| **Ringkasan** | Petugas mencatat penyelesaian tugas shift (**Absen Pulang**) menggunakan foto wajah langsung dari kamera perangkat dan koordinat GPS yang divalidasi terhadap radius *geofence* lokasi klien yang sama. |
| **Aktor** | **Utama:** Petugas. **Sekunder:** Layanan Kamera & GPS Perangkat. |
| **Pra-Kondisi** | 1. Petugas telah login (**UC-01**) dan akun aktif.<br>2. Jadwal kerja aktif petugas pada hari/shift terkait **sudah memiliki** catatan `attendances` dengan `mode = 'check_in'` (**UC-03**) dan **belum memiliki** catatan `mode = 'check_out'`.<br>3. Waktu server `Asia/Jakarta` (WIB) berada di dalam jendela waktu **Absen Pulang** (`shift_end - check_out_open_before_minutes` s.d. `shift_end + check_out_close_after_minutes`, termasuk perhitungan lintas tanggal untuk shift `is_overnight = TRUE`).<br>4. Perangkat berada pada *HTTPS Secure Context* dengan akses kamera dan GPS. |
| **Alur Utama** | 1. Petugas membuka halaman **Absensi foto** (`GET /absensi-foto` -> `AttendanceCapturePage`).<br>2. Server (`AttendanceService`) membaca waktu `now('Asia/Jakarta')`, memverifikasi keberadaan `check_in` dan jendela waktu pulang, lalu menetapkan mode otoritatif **`ABSEN PULANG`** (`AttendanceMode::CheckOut`). Kartu **Informasi petugas** menampilkan `STATUS HARI INI: Sudah absen masuk • HH.MM WIB`, dan kartu kiri menampilkan badge mode `ABSEN PULANG`.<br>3. Pada state `camera-permission`, petugas menekan **Aktifkan kamera**.<br>4. Browser memanggil **Layanan Kamera & GPS Perangkat** (`getUserMedia` + `Geolocation API` `enableHighAccuracy: true, maximumAge: 0`) dan menampilkan state `camera-live` beserta badge `Kamera aktif` dan status jarak GPS terhadap lokasi klien.<br>5. Petugas menekan **Ambil foto** -> `<canvas>` menghasilkan JPEG (`0.85`), seluruh track kamera langsung dihentikan (`track.stop()`), dan pratinjau tampil di `photo-review` dengan stepper `03 Ambil & tinjau foto` tetap aktif.<br>6. Petugas menekan **Gunakan foto**; browser mengirim `POST /absensi-foto` (`FormData` + `X-CSRF-TOKEN`) berisi `photo`, `work_schedule_id`, `latitude`, `longitude`, dan `accuracy_meters`.<br>7. Server memvalidasi kepemilikan jadwal, memastikan `check_in` sudah ada dan `check_out` belum ada (dengan `lockForUpdate()`), memvalidasi format & ukuran file (`jpeg/jpg <= 2048 KB`), memvalidasi jarak **Haversine** (`jarak <= radius_meters` pada `client_location`), dan mengevaluasi status kepulangan (`on_time` atau `early_leave` beserta `early_leave_minutes` apabila berada di dalam toleransi pulang cepat).<br>8. Server menyimpan foto pulang ke disk privat `local`, menyisipkan baris baru `attendances` (`mode = 'check_out'`), memperbarui `work_schedules.status = 'completed'` dalam satu transaksi PostgreSQL (rollback file jika gagal), serta memperbarui `STATUS HARI INI` menjadi `Sudah absen pulang • HH.MM WIB`. |
| **Alur Alternatif & Penanganan Error** | - **A1 — Belum Absen Masuk atau masih di luar jendela Pulang (`EC-06`, `EC-09`):** Pada Langkah 01, server mengunci tombol aksi dan menampilkan pesan informatif (mis. menunggu jendela waktu Absen Pulang). Jika payload `check_out` dipaksakan saat belum `check_in`, server menolak dengan **HTTP 422** dan mencatat peringatan di log keamanan.<br>- **A2 — Sudah Absen Pulang (`EC-07`):** Tombol kirim terkunci; *unique constraint* `(work_schedule_id, mode)` mencegah pencatatan pulang ganda dan mengembalikan HTTP 409/422.<br>- **A3 — Error kamera, GPS, di luar radius, atau gagal jaringan (`EC-01` s.d. `EC-10`):** Ditangani identik dengan **UC-03** (banner `danger`, pratinjau foto tetap dipertahankan saat gagal kirim jaringan). |
| **Pasca-Kondisi** | 1. Satu baris baru `attendances` (`mode = 'check_out'`, `geofence_status = 'valid'`, timestamp WIB, koordinat, jarak, dan `photo_path`) tersimpan permanen di PostgreSQL.<br>2. Status jadwal kerja terkait (`work_schedules.status`) menjadi `'completed'`.<br>3. Berkas foto pulang tersimpan di disk privat `local` dan seluruh stream kamera telah berhenti.<br>4. `STATUS HARI INI` menampilkan `Sudah absen pulang • HH.MM WIB`. |

---

### 4.5 UC-05: Melihat Status & Riwayat Absensi Hari Ini

| Atribut | Spesifikasi |
|---|---|
| **ID & Nama** | **UC-05: Melihat Status & Riwayat Absensi Hari Ini** |
| **Ringkasan** | Pengguna memeriksa status kehadiran aktual hari ini secara *real-time* (sesuai jam server WIB) dan menelusuri daftar riwayat absensi pribadinya beserta foto dokumentasi. |
| **Aktor** | **Utama:** Petugas, Pengawas/Admin. **Sekunder:** Tidak ada. |
| **Pra-Kondisi** | 1. Pengguna telah berhasil login (**UC-01**) dan berstatus aktif (`is_active = TRUE`). |
| **Alur Utama** | 1. **Melihat Status Hari Ini:** Pengguna membuka **Beranda** (`/beranda` -> `HomeDashboard`) atau **Absensi foto** (`/absensi-foto` -> `AttendanceCapturePage`). Server menghitung status hari ini dari tabel `work_schedules` dan `attendances` pada zona `Asia/Jakarta`, lalu menampilkan salah satu status akurat: `Belum absen masuk`, `Sudah absen masuk • HH.MM WIB`, `Sudah absen pulang • HH.MM WIB`, atau keterangan tidak ada jadwal hari ini.<br>2. **Melihat Riwayat Absensi Pribadi:** Pengguna membuka menu **Riwayat absensi** (`GET /riwayat-absensi` -> `AttendanceHistoryIndex`).<br>3. Sistem melakukan kueri terindeks pada `attendances` dan `work_schedules` yang dibatasi pada `user_id = auth()->id()`, terurut dari yang terbaru (`recorded_at DESC`).<br>4. Daftar riwayat menampilkan tanggal kerja, nama lokasi klien, nama dan jam shift, jam Absen Masuk (WIB), jam Absen Pulang (WIB), status kehadiran (*Hadir* / *Terlambat* / *Pulang Cepat* / *Belum Pulang*), jarak GPS tervalidasi (meter), serta tombol lihat foto dokumentasi.<br>5. Apabila pengguna mengklik tombol lihat foto pada salah satu baris riwayat miliknya, browser meminta `GET /absensi/foto/{attendance}` -> `AttendancePhotoController` memverifikasi `AttendancePolicy::viewPhoto` dan mengalirkan gambar JPEG dari disk privat `local` dengan header `Cache-Control: private, no-store`. |
| **Alur Alternatif & Penanganan Error** | - **A1 — Belum ada catatan absensi:** Sistem menampilkan state kosong informatif (*"Belum ada riwayat absensi tercatat."*).<br>- **A2 — Upaya mengakses foto absensi petugas lain:** `AttendancePolicy::viewPhoto` menolak permintaan petugas biasa terhadap record milik `user_id` lain dengan **HTTP 403 Forbidden**.<br>- **A3 — Berkas foto tidak tersedia di disk:** Controller mengembalikan respons aman (HTTP 404 dengan pesan bahwa berkas tidak ditemukan atau telah diarsipkan) tanpa membocorkan path server. |
| **Pasca-Kondisi** | Pengguna memperoleh kepastian status kehadiran hari ini serta rincian riwayat absensi pribadinya dengan tetap menjaga privasi data dan foto antar-petugas. |

---

### 4.6 UC-06: Mengelola Data Lokasi Klien & Radius Geofence GPS (Pengawas/Admin)

| Atribut | Spesifikasi |
|---|---|
| **ID & Nama** | **UC-06: Mengelola Data Lokasi Klien & Radius Geofence GPS (Pengawas/Admin)** |
| **Ringkasan** | Pengawas/Admin mendaftarkan, melihat, memperbarui, dan menonaktifkan master data gedung/area kerja klien beserta titik koordinat GPS pusat dan radius *geofence* yang diizinkan untuk absensi. |
| **Aktor** | **Utama:** Pengawas/Admin. **Sekunder:** Tidak ada. |
| **Pra-Kondisi** | 1. Pengguna telah login (**UC-01**) dengan peran `pengawas` atau `admin` dan berstatus aktif (`is_active = TRUE`). |
| **Alur Utama** | 1. Pengawas/Admin membuka modul pengelolaan **Lokasi Klien** (`ClientLocationManager`).<br>2. Sistem memverifikasi peran melalui middleware dan `ClientLocationPolicy`, lalu menampilkan daftar seluruh lokasi klien (`client_locations`) beserta kode lokasi, nama lokasi/gedung, alamat lengkap, koordinat (`latitude`, `longitude`), `radius_meters`, dan status (`Aktif` / `Nonaktif`).<br>3. **Tambah atau Ubah Lokasi Klien:** Pengawas/Admin mengisi atau mengedit `code` (kode lokasi unik), `name`, `address`, `latitude` (`-90` s.d. `90`), `longitude` (`-180` s.d. `180`), `radius_meters` (`10` s.d. `5000` meter, default `100` m), serta `notes` opsional.<br>4. Sistem (`StoreClientLocationRequest`) memvalidasi tipe data, keunikan kode lokasi, dan rentang koordinat/radius sah, lalu menyimpan perubahan ke tabel `client_locations` di PostgreSQL.<br>5. **Penonaktifan Lokasi Klien:** Apabila suatu lokasi klien tidak lagi beroperasi, Pengawas/Admin mengubah status `is_active` menjadi `FALSE` (atau melakukan arsip *soft delete* bila diperlukan) tanpa menghapus permanen baris yang sudah pernah dipakai oleh jadwal kerja atau absensi. |
| **Alur Alternatif & Penanganan Error** | - **A1 — Akses oleh peran Petugas:** Middleware peran dan `ClientLocationPolicy` memblokir akses dan mengembalikan **HTTP 403 Forbidden**.<br>- **A2 — Koordinat, radius, atau kode tidak valid:** Validasi gagal (**HTTP 422**) dan menampilkan pesan kesalahan spesifik (mis. koordinat di luar rentang `-90..90` / `-180..180`, radius di luar `10..5000` meter, atau kode lokasi sudah digunakan).<br>- **A3 — Upaya penghapusan permanen lokasi yang memiliki riwayat:** Kebijakan `RESTRICT` dan aturan `FR-01.2` menolak penghapusan permanen dan mengarahkan penggunaan status `Nonaktif` (`is_active = FALSE`). |
| **Pasca-Kondisi** | Data master `client_locations` di PostgreSQL terbarui dan langsung digunakan sebagai opsi penempatan pada penjadwalan (**UC-07**) serta acuan titik pusat dan radius *geofence* Haversine pada **UC-03** dan **UC-04**. |

---

### 4.7 UC-07: Mengelola Shift & Jadwal Kerja Petugas (Pengawas/Admin)

| Atribut | Spesifikasi |
|---|---|
| **ID & Nama** | **UC-07: Mengelola Shift & Jadwal Kerja Petugas (Pengawas/Admin)** |
| **Ringkasan** | Pengawas/Admin mengelola template master shift kerja (termasuk toleransi jendela absensi dan shift lintas malam) serta menyusun, memfilter, mengubah, atau membatalkan penugasan jadwal kerja petugas di berbagai lokasi klien. |
| **Aktor** | **Utama:** Pengawas/Admin. **Sekunder:** Tidak ada. |
| **Pra-Kondisi** | 1. Pengguna telah login (**UC-01**) dengan peran `pengawas` atau `admin` dan berstatus aktif.<br>2. Untuk menugaskan jadwal kerja, tersedia data petugas aktif (`users`), lokasi klien aktif (`client_locations`), dan shift aktif (`shifts`). |
| **Alur Utama** | 1. **Pengelolaan Master Shift:** Pengawas/Admin membuka modul **Master Shift** (`ShiftManager`), lalu membuat atau mengubah data shift: `code`, `name` (mis. `Shift pagi`, `Shift malam`), `start_time`, `end_time`, penanda `is_overnight` (bila melewati tengah malam), jendela & toleransi menit (`early_check_in_minutes`, `late_tolerance_minutes`, `check_in_close_after_minutes`, `check_out_open_before_minutes`, `early_leave_tolerance_minutes`, `check_out_close_after_minutes`), serta status `is_active`. `StoreShiftRequest` dan `ShiftPolicy` memvalidasi dan menyimpan ke tabel `shifts`.<br>2. **Penugasan Jadwal Kerja:** Pengawas/Admin membuka modul **Jadwal kerja** (`WorkScheduleManager`), memilih **Petugas** aktif (`user_id`), **Tanggal Kerja** (`work_date`), **Lokasi Klien** aktif (`client_location_id`), dan **Shift** aktif (`shift_id`), serta `notes` opsional.<br>3. `ScheduleService` memeriksa agar tidak ada jadwal aktif lain milik petugas yang sama pada tanggal dan rentang jam shift yang saling tumpang tindih (*overlap*, termasuk pemeriksaan lintas tanggal pada shift `is_overnight = TRUE`).<br>4. Sistem menyimpan jadwal ke tabel `work_schedules` dengan `status = 'scheduled'` dan `created_by = auth()->id()`, dilindungi oleh *partial unique index* `uq_work_schedules_user_date_shift_active`.<br>5. **Pemantauan & Perubahan Jadwal:** Pengawas/Admin memfilter daftar jadwal berdasarkan tanggal/rentang tanggal, lokasi klien, shift, dan nama petugas, serta dapat mengubah atau membatalkan (`status = 'cancelled'` / *soft delete*) jadwal yang **belum** memiliki catatan absensi. |
| **Alur Alternatif & Penanganan Error** | - **A1 — Akses oleh peran Petugas:** Ditolak oleh middleware peran, `ShiftPolicy`, dan `WorkSchedulePolicy` (**HTTP 403 Forbidden**).<br>- **A2 — Bentrok jadwal kerja:** `ScheduleService` mendeteksi irisan rentang waktu kerja pada petugas yang sama dan menolak penyimpanan dengan pesan bahwa petugas telah memiliki jadwal bentrok pada rentang waktu tersebut (`FR-02.3`).<br>- **A3 — Mengubah/membatalkan jadwal yang sudah memiliki catatan absensi:** Sistem menolak perubahan destruktif karena relasi `attendances` bersifat *audit trail* permanen (`ON DELETE RESTRICT`).<br>- **A4 — Shift atau Lokasi Klien nonaktif dipilih:** Sistem menolak penugasan dan meminta pemilihan master yang masih berstatus `Aktif`. |
| **Pasca-Kondisi** | Master `shifts` dan/atau daftar penugasan `work_schedules` tersimpan konsisten di PostgreSQL tanpa bentrok waktu, dan langsung muncul pada halaman **Jadwal kerja** serta menentukan hak absensi petugas pada **UC-02**, **UC-03**, dan **UC-04**. |

---

### 4.8 UC-08: Memantau & Memverifikasi Absensi Foto Lapangan (Pengawas/Admin)

| Atribut | Spesifikasi |
|---|---|
| **ID & Nama** | **UC-08: Memantau & Memverifikasi Absensi Foto Lapangan (Pengawas/Admin)** |
| **Ringkasan** | Pengawas/Admin memantau status kehadiran harian seluruh petugas lintas lokasi klien serta mengaudit dan memverifikasi foto dokumentasi, koordinat GPS, jarak *geofence*, dan ketepatan waktu absensi. |
| **Aktor** | **Utama:** Pengawas/Admin. **Sekunder:** Tidak ada. |
| **Pra-Kondisi** | 1. Pengguna telah login (**UC-01**) dengan peran `pengawas` atau `admin` dan berstatus aktif (`is_active = TRUE`). |
| **Alur Utama** | 1. Pengawas/Admin membuka halaman **Beranda** (`/beranda` -> `HomeDashboard`) untuk melihat ringkasan operasional kehadiran hari ini (jumlah hadir tepat waktu, terlambat, belum absen masuk, dan belum absen pulang), atau langsung membuka menu **Riwayat absensi** (`/riwayat-absensi` -> `AttendanceHistoryIndex`).<br>2. Pengawas/Admin menyaring daftar absensi berdasarkan kriteria: rentang tanggal kerja, **Lokasi Klien** (`client_location_id`), **Shift**, nama **Petugas** (`user_id`), mode (`check_in` / `check_out`), dan status kehadiran (*Hadir / Tepat Waktu*, *Terlambat*, *Pulang Cepat*, *Belum Pulang*).<br>3. Sistem memuat daftar kehadiran terindeks dari PostgreSQL (*eager loading* `user`, `clientLocation`, `workSchedule.shift`) sehingga bebas masalah *N+1 query*.<br>4. Pengawas/Admin memilih salah satu entri absensi untuk memeriksa panel detail verifikasi: jam Absen Masuk/Pulang (WIB), selisih keterlambatan (`late_minutes`) atau pulang cepat (`early_leave_minutes`), titik koordinat perangkat (`latitude`, `longitude`), estimasi akurasi GPS (`accuracy_meters`), jarak terhitung Haversine terhadap lokasi klien (`distance_meters`), dan `geofence_status`.<br>5. Untuk memverifikasi foto dokumentasi Masuk maupun Pulang, antarmuka memuat gambar via rute terotorisasi `GET /absensi/foto/{attendance}` (`AttendancePhotoController`), yang memverifikasi `AttendancePolicy::viewPhoto` dan mengalirkan berkas JPEG dari disk privat `local` (`Cache-Control: private, no-store`, `X-Content-Type-Options: nosniff`). |
| **Alur Alternatif & Penanganan Error** | - **A1 — Akses oleh Petugas biasa ke monitoring lintas petugas:** Sistem membatasi query `AttendanceHistoryIndex` khusus ke `user_id` sendiri untuk peran `petugas` (dialihkan ke perilaku **UC-05**) dan menolak akses foto petugas lain dengan **HTTP 403 Forbidden**.<br>- **A2 — Filter tidak menemukan data:** Sistem menampilkan tabel kosong dengan pesan informatif dan opsi mengatur ulang filter.<br>- **A3 — Foto tidak ditemukan atau sudah masuk fase arsip dingin:** `AttendancePhotoController` mengembalikan status aman bahwa berkas foto tidak tersedia atau telah diarsipkan sesuai kebijakan retensi tanpa error aplikasi. |
| **Pasca-Kondisi** | Pengawas/Admin memperoleh hasil pemantauan operasional lintas lokasi serta verifikasi visual foto dan bukti GPS setiap petugas, sementara catatan audit `attendances` tetap utuh dan tidak dapat dimodifikasi atau dihapus secara diam-diam. |

---

## 5. Matriks Hak Akses Aktor terhadap Use Case

Matriks berikut merangkum otorisasi eksekusi untuk setiap aktor selaras dengan `PRD.md` §2.2 dan `DATABASE-SCHEME.md` §4.1:

| Use Case | Petugas | Pengawas/Admin | Layanan Kamera & GPS Perangkat | Catatan Kebijakan Otorisasi |
|---|---|---|---|---|
| **UC-01: Login / Autentikasi** | Ya | Ya | — | Akun dengan `is_active = FALSE` atau `deleted_at IS NOT NULL` ditolak masuk. |
| **UC-02: Melihat Jadwal Kerja & Lokasi Penempatan Klien** | Ya (milik sendiri) | Opsional (jika punya jadwal pribadi) | — | Dibatasi pada `work_schedules.user_id = auth()->id()`. |
| **UC-03: Melakukan Absen Masuk dengan Foto & Validasi GPS** | Ya | Opsional (hanya jika punya jadwal tugas) | Berpartisipasi (Menyediakan stream kamera & GPS) | Wajib memiliki jadwal aktif di jendela Masuk dan lolos geofence server. |
| **UC-04: Melakukan Absen Pulang dengan Foto & Validasi GPS** | Ya | Opsional (hanya jika punya jadwal tugas) | Berpartisipasi (Menyediakan stream kamera & GPS) | Wajib sudah `check_in` pada jadwal terkait dan di dalam jendela Pulang. |
| **UC-05: Melihat Status & Riwayat Absensi Hari Ini** | Ya (milik sendiri) | Ya (milik sendiri & ringkasan Beranda) | — | Akses foto via `GET /absensi/foto/{attendance}` dicek oleh `AttendancePolicy`. |
| **UC-06: Mengelola Data Lokasi Klien & Radius Geofence GPS** | Tidak | Ya | — | Petugas menerima HTTP 403 Forbidden; nonaktifkan lokasi memakai `is_active = FALSE`. |
| **UC-07: Mengelola Shift & Jadwal Kerja Petugas** | Tidak | Ya | — | `ScheduleService` menolak jadwal tumpang tindih; jadwal berabsensi terkunci. |
| **UC-08: Memantau & Memverifikasi Absensi Foto Lapangan** | Tidak | Ya | — | Menampilkan riwayat & foto privat seluruh petugas lintas lokasi klien. |

---

## 6. Verifikasi Konsistensi Antar-Dokumen

Dokumen ini telah diverifikasi konsisten terhadap seluruh dokumen perancangan sistem sebelumnya:
1. **Penamaan Aktor & Batas Sistem:** Menggunakan aktor **Petugas**, **Pengawas/Admin** (mencakup peran `pengawas` dan `admin` di `DATABASE-SCHEME.md`), serta **Layanan Kamera & GPS Perangkat** di dalam konteks **Sistem Absensi & Monitoring PT Malaka Mitra Global**.
2. **Penyelarasan Alur UI (`DESIGN.md`):** Alur 3 langkah stepper (`01 Pilih absensi` -> `02 Aktifkan kamera` -> `03 Ambil & tinjau foto`), state frame (`camera-permission`, `camera-live`, `photo-review`), penghilangan elemen *preview-only* mockup, serta varian banner `danger` konsisten dengan spesifikasi `UC-03` dan `UC-04`.
3. **Penyelarasan Keamanan & Arsitektur (`PRD.md` & `ARCHITECTURE.md`):** Menegakkan otoritas jam server `Asia/Jakarta` (WIB), penentuan mode tunggal oleh server, validasi GPS wajib dengan formula Haversine terhadap `client_locations.radius_meters`, pelepasan resource kamera `track.stop()`, dan penyimpanan foto di disk privat `local` melalui rute terotorisasi `AttendancePhotoController`.
4. **Penyelarasan Basis Data (`DATABASE-SCHEME.md` & `DATABASE-DIAGRAM.md`):** Mereferensikan tepat 5 tabel domain (`users`, `client_locations`, `shifts`, `work_schedules`, `attendances`) beserta tabel infrastruktur `sessions`, aturan *unique constraint* `(work_schedule_id, mode)`, dan sifat *immutable audit trail* pada `attendances`.
