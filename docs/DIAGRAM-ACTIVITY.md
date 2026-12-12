# Diagram Aktivitas (Activity Diagram) — Sistem Informasi Absensi & Monitoring
# PT Malaka Mitra Global

**Versi Dokumen:** 1.0  
**Tanggal:** 12 Desember 2026  
**Status:** Final dan Selaras dengan PRD, Desain UI, Arsitektur, Basis Data, Use Case & Sequence Diagram  
**Produk:** Sistem Informasi — Absensi & Monitoring (`absensi-cleaning-service`)  
**Perusahaan:** PT Malaka Mitra Global  
**Dokumen Acuan:** [PRD.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/PRD.md), [ARCHITECTURE.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/ARCHITECTURE.md), [DATABASE-SCHEME.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/DATABASE-SCHEME.md), [DATABASE-DIAGRAM.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/DATABASE-DIAGRAM.md), [USE-CASE-DIAGRAM.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/USE-CASE-DIAGRAM.md), [SQUENCE-DIAGRAM.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/docs/SQUENCE-DIAGRAM.md), [DESIGN.md](file:///home/venom/Desktop/developement/laravel/absensi-cleaning-service/DESIGN.md)

---

## Daftar Isi

1. [Ringkasan & Konvensi Diagram Aktivitas](#1-ringkasan--konvensi-diagram-aktivitas)
2. [Alur 1 — Absensi Foto Petugas (Absen Masuk & Absen Pulang)](#2-alur-1--absensi-foto-petugas-absen-masuk--absen-pulang)
3. [Alur 2 — Pengelolaan Lokasi Klien, Jadwal Kerja & Pemantauan Absensi (Pengawas/Admin)](#3-alur-2--pengelolaan-lokasi-klien-jadwal-kerja--pemantauan-absensi-pengawasadmin)
4. [Rincian Titik Keputusan & Penanganan Kegagalan](#4-rincian-titik-keputusan--penanganan-kegagalan)
5. [Matriks Ketertelusuran Antar-Dokumen](#5-matriks-ketertelusuran-antar-dokumen)

---

## 1. Ringkasan & Konvensi Diagram Aktivitas

Dokumen ini memodelkan alur aktivitas operasional ujung-ke-ujung (*end-to-end*) pada **Sistem Informasi — Absensi & Monitoring PT Malaka Mitra Global** dengan stack **Laravel 13**, **Livewire 4**, **Blade**, **Tailwind CSS (Vite)**, Web API perangkat (**`getUserMedia`**, **`canvas`**, **`Geolocation API`**), penyimpanan **Disk Privat `local`** (`storage/app/private`), dan basis data **PostgreSQL** (`db_absensi_cleaning_service`) pada zona waktu otoritatif **`Asia/Jakarta` (WIB)**.

### 1.1 Partisi Swimlane

Setiap diagram disusun menggunakan **3 *swimlane*** untuk memisahkan tanggung jawab secara tegas antara pengguna, sisi klien, dan sisi server:

| Swimlane | Alur 1 (Petugas) | Alur 2 (Pengawas/Admin) | Tanggung Jawab Utama |
|---|---|---|---|
| **Aktor Pengguna** | *Petugas* | *Pengawas / Admin* | Memicu interaksi UI, memberikan izin perangkat, meninjau pratinjau foto, mengisi master lokasi/jadwal, dan memverifikasi hasil monitoring. |
| **Sistem Browser** | *Sistem Browser* | *Sistem Browser* | Merender state Blade/Livewire 4, mengecek *secure context*, mengakses kamera & GPS, memotong frame ke JPEG `0.85`, mengirim `FormData` + CSRF, dan menampilkan banner info/`danger`. |
| **Server Laravel & PostgreSQL** | *Server Laravel & PostgreSQL* | *Server Laravel & PostgreSQL* | Menegakkan autentikasi/otorisasi peran, menentukan mode dari jam server WIB, menghitung jarak *Haversine*, mengecek bentrok jadwal, menyimpan foto ke disk privat, dan menjalankan transaksi PostgreSQL. |

### 1.2 Konvensi Notasi Mermaid (`flowchart TD`)

| Notasi | Bentuk Simpul | Arti dalam Diagram Aktivitas |
|---|---|---|
| `(["..."])` | Stadion / Kapsul | Titik awal (*Initial Node*) dan titik akhir (*Final Node*) suatu alur aktivitas. |
| `["..."]` | Persegi Panjang | Langkah aktivitas atau pemrosesan sistem pada *swimlane* terkait. |
| `{"..."}` | Belah Ketupat | Simpul keputusan (*Decision Node*) yang bercabang menuju kondisi sukses maupun gagal/alternatif. |
| `subgraph ... end` | Partisi Swimlane | Pengelompokan aktivitas berdasarkan pelaku (*Petugas* / *Pengawas / Admin*, *Sistem Browser*, dan *Server Laravel & PostgreSQL*). |
| `-->\|"..."\|` | Panah Berlabel | Transisi alur kontrol disertai syarat atau hasil keputusan. |

---

## 2. Alur 1 — Absensi Foto Petugas (Absen Masuk & Absen Pulang)

Diagram aktivitas berikut menggambarkan keseluruhan proses **Absensi foto** bagi **Petugas**, mencakup:
1. Pemeriksaan jadwal shift hari ini (termasuk jadwal kemarin jika shift bersifat *overnight*) dan penentuan mode otomatis oleh server (**`ABSEN MASUK`** atau **`ABSEN PULANG`**), termasuk pemilihan jadwal bila terdapat lebih dari satu jadwal aktif tidak tumpang tindih pada hari yang sama;
2. Pengaktifan kamera dan akuisisi koordinat GPS hanya setelah Petugas mengklik **Aktifkan kamera** (bukan otomatis saat halaman dibuka);
3. Validasi *secure context*, izin serta ketersediaan kamera/GPS, dan pengecekan awal radius *geofence* lokasi klien;
4. Pengambilan foto JPEG (`0.85`), penghentian segera seluruh track kamera (`track.stop()`), serta pratinjau (**Ambil ulang** vs **Gunakan foto** vs **Kembali**);
5. Pengunggahan ke server, validasi ulang jam server WIB, mode, file, dan jarak **Haversine** terhadap `client_locations.radius_meters`, penyimpanan atomik ke **disk privat `local`** dan **PostgreSQL** (`attendances` serta `work_schedules`), hingga pembaruan **STATUS HARI INI** atau penampilan **banner `danger`** saat terjadi kegagalan.

```mermaid
flowchart TD
    subgraph SW1_PETUGAS["Petugas"]
        P1_START(["Mulai"])
        P1_BUKA["Buka halaman Absensi foto"]
        P1_PILIH_SCH["Pilih jadwal shift dan lokasi klien pada Langkah 01"]
        P1_KLIK_AKTIF["Klik tombol Aktifkan kamera"]
        P1_IZIN["Berikan izin kamera dan GPS pada peramban"]
        P1_PINDAH["Pindah ke dalam area lokasi klien lalu klik Perbarui lokasi"]
        P1_AMBIL["Posisikan wajah dan klik Ambil foto"]
        P1_KEMBALI_LIVE["Klik tombol Kembali"]
        P1_PILIH_TINJAU{"Pilih aksi pada tahap pratinjau foto"}
        P1_DONE_OK(["Selesai: Status hari ini terbarui"])
        P1_DONE_LOCK(["Selesai: Absensi terkunci atau selesai"])
    end

    subgraph SW1_BROWSER["Sistem Browser"]
        B1_GET["Kirim HTTP GET /absensi-foto beserta cookie sesi"]
        B1_RENDER["Render Informasi petugas WIB, STATUS HARI INI, dan mode"]
        B1_CEK_ADA{"Ada jadwal aktif dalam jendela absen?"}
        B1_LOCK_UI["Nonaktifkan tombol Aktifkan kamera dan tampilkan status informatif"]
        B1_CEK_MULTI{"Lebih dari 1 jadwal aktif hari ini?"}
        B1_WIRE_SCH["Kirim selectedScheduleId ke Livewire AttendanceCapturePage"]
        B1_STATE_PERM["Tampilkan state camera-permission dengan Stepper 02 aktif"]
        B1_CEK_HTTPS{"Konteks aman HTTPS atau localhost?"}
        B1_ERR_HTTPS["Tampilkan banner danger wajib akses melalui HTTPS"]
        B1_REQ_API["Panggil getUserMedia kamera depan dan Geolocation API akurasi tinggi"]
        B1_CEK_MEDIA{"Izin kamera dan koordinat GPS berhasil diperoleh?"}
        B1_ERR_CAM["Hentikan sisa track dan tampilkan banner danger izin atau perangkat kamera"]
        B1_ERR_GPS["Hentikan stream kamera, blokir lanjut, tampilkan banner danger dan Perbarui lokasi"]
        B1_STATE_LIVE["Pindah ke state camera-live dengan Stepper 03 aktif dan pill Kamera aktif"]
        B1_CEK_GEO_UI{"Estimasi jarak GPS berada dalam radius lokasi klien?"}
        B1_SIAP_UI["Tampilkan indikator dalam radius dan banner Siap mengambil foto"]
        B1_WARN_GEO_UI["Tampilkan peringatan di luar radius dan tombol Perbarui lokasi"]
        B1_REFRESH_GPS["Baca ulang Geolocation API dengan maximumAge 0"]
        B1_STOP_BACK["Hentikan seluruh media track kamera dengan track.stop"]
        B1_CAPTURE["Salin frame video ke elemen canvas menjadi JPEG 0.85 lalu jalankan track.stop"]
        B1_STATE_REVIEW["Pindah ke state photo-review dengan Stepper 03 tetap aktif"]
        B1_RETAKE["Buang blob foto sementara dan nyalakan ulang stream kamera"]
        B1_POST["Kunci tombol loading dan kirim POST /absensi-foto FormData dan X-CSRF-TOKEN"]
        B1_ERR_UPLOAD["Hentikan loading, pertahankan foto pratinjau, tampilkan banner danger"]
        B1_SUKSES_UI["Hapus blob sementara, picu event attendance-recorded, perbarui STATUS HARI INI"]
    end

    subgraph SW1_SERVER["Server Laravel & PostgreSQL"]
        S1_AUTH["Middleware auth dan active cek tabel sessions serta users.is_active"]
        S1_CEK_DB["Ambil waktu server Asia/Jakarta dan query work_schedules aktif serta attendances"]
        S1_MODE{"Tentukan mode sah berdasarkan jadwal dan riwayat"}
        S1_MODE_IN["Tetapkan mode ABSEN MASUK dan status Belum absen masuk"]
        S1_MODE_OUT["Tetapkan mode ABSEN PULANG dan status Sudah absen masuk • HH.MM WIB"]
        S1_MODE_LOCK["Tetapkan mode Terkunci beserta alasan jadwal atau jendela shift"]
        S1_RECALC["Hitung ulang mode sah server untuk jadwal terpilih"]
        S1_VALID_REQ{"Sesi, CSRF, file JPEG maks 2 MB, dan format GPS valid?"}
        S1_RES_422_REQ["Kembalikan HTTP 422 atau 419 error validasi atau sesi"]
        S1_VALID_MODE{"Jadwal valid, dalam jendela WIB, dan belum duplikat mode?"}
        S1_RES_422_MODE["Tolak HTTP 422 atau 409, catat log jika manipulasi, sinkronkan status"]
        S1_HAVERSINE["Hitung jarak Haversine terhadap client_locations aktif dan cek akurasi GPS"]
        S1_CEK_GEO{"Jarak tidak melebihi radius_meters dan akurasi valid?"}
        S1_RES_422_GEO["Tolak HTTP 422 luar radius tanpa menulis file atau baris DB"]
        S1_SAVE_DISK["Simpan berkas JPEG unik ke disk privat local"]
        S1_TX_DB["Mulai transaksi PostgreSQL, lockForUpdate jadwal, INSERT attendances"]
        S1_CEK_OUT{"Mode adalah check_out Absen Pulang?"}
        S1_UPD_SCH["Perbarui work_schedules.status menjadi completed"]
        S1_TX_OK{"Commit transaksi PostgreSQL berhasil?"}
        S1_ROLLBACK["Rollback DB, hapus file foto kompensasi di disk privat, kembalikan HTTP 409 atau 500"]
        S1_RES_201["Kembalikan HTTP 201 JSON berisi mode, waktu server WIB, status, dan jarak"]
    end

    P1_START --> P1_BUKA
    P1_BUKA --> B1_GET
    B1_GET --> S1_AUTH
    S1_AUTH --> S1_CEK_DB
    S1_CEK_DB --> S1_MODE

    S1_MODE -->|"Belum check_in dalam jendela masuk"| S1_MODE_IN
    S1_MODE -->|"Sudah check_in dan dalam jendela pulang"| S1_MODE_OUT
    S1_MODE -->|"Tidak ada jadwal, di luar jendela, atau selesai"| S1_MODE_LOCK

    S1_MODE_IN --> B1_RENDER
    S1_MODE_OUT --> B1_RENDER
    S1_MODE_LOCK --> B1_RENDER

    B1_RENDER --> B1_CEK_ADA
    B1_CEK_ADA -->|"Tidak"| B1_LOCK_UI
    B1_LOCK_UI --> P1_DONE_LOCK
    B1_CEK_ADA -->|"Ya"| B1_CEK_MULTI

    B1_CEK_MULTI -->|"Ya"| P1_PILIH_SCH
    P1_PILIH_SCH --> B1_WIRE_SCH
    B1_WIRE_SCH --> S1_RECALC
    S1_RECALC --> B1_STATE_PERM
    B1_CEK_MULTI -->|"Tidak"| B1_STATE_PERM

    B1_STATE_PERM --> P1_KLIK_AKTIF
    P1_KLIK_AKTIF --> B1_CEK_HTTPS
    B1_CEK_HTTPS -->|"Tidak"| B1_ERR_HTTPS
    B1_ERR_HTTPS --> B1_STATE_PERM
    B1_CEK_HTTPS -->|"Ya"| B1_REQ_API
    B1_REQ_API --> P1_IZIN
    P1_IZIN --> B1_CEK_MEDIA

    B1_CEK_MEDIA -->|"Gagal kamera"| B1_ERR_CAM
    B1_ERR_CAM --> B1_STATE_PERM
    B1_CEK_MEDIA -->|"Gagal GPS"| B1_ERR_GPS
    B1_ERR_GPS --> B1_STATE_PERM
    B1_CEK_MEDIA -->|"Kamera dan GPS aktif"| B1_STATE_LIVE

    B1_STATE_LIVE --> B1_CEK_GEO_UI
    B1_CEK_GEO_UI -->|"Di luar radius"| B1_WARN_GEO_UI
    B1_WARN_GEO_UI --> P1_PINDAH
    P1_PINDAH --> B1_REFRESH_GPS
    B1_REFRESH_GPS --> B1_CEK_GEO_UI
    B1_CEK_GEO_UI -->|"Di dalam radius"| B1_SIAP_UI

    B1_SIAP_UI --> P1_AMBIL
    B1_SIAP_UI --> P1_KEMBALI_LIVE
    B1_WARN_GEO_UI --> P1_KEMBALI_LIVE
    P1_KEMBALI_LIVE --> B1_STOP_BACK
    B1_STOP_BACK --> B1_STATE_PERM

    P1_AMBIL --> B1_CAPTURE
    B1_CAPTURE --> B1_STATE_REVIEW
    B1_STATE_REVIEW --> P1_PILIH_TINJAU

    P1_PILIH_TINJAU -->|"Kembali"| B1_STATE_PERM
    P1_PILIH_TINJAU -->|"Ambil ulang"| B1_RETAKE
    B1_RETAKE --> B1_STATE_LIVE
    P1_PILIH_TINJAU -->|"Gunakan foto"| B1_POST

    B1_POST --> S1_VALID_REQ
    S1_VALID_REQ -->|"Tidak"| S1_RES_422_REQ
    S1_RES_422_REQ --> B1_ERR_UPLOAD
    S1_VALID_REQ -->|"Ya"| S1_VALID_MODE

    S1_VALID_MODE -->|"Tidak"| S1_RES_422_MODE
    S1_RES_422_MODE --> B1_ERR_UPLOAD
    S1_VALID_MODE -->|"Ya"| S1_HAVERSINE

    S1_HAVERSINE --> S1_CEK_GEO
    S1_CEK_GEO -->|"Gagal geofence"| S1_RES_422_GEO
    S1_RES_422_GEO --> B1_ERR_UPLOAD
    S1_CEK_GEO -->|"Lolos geofence"| S1_SAVE_DISK

    S1_SAVE_DISK --> S1_TX_DB
    S1_TX_DB --> S1_CEK_OUT
    S1_CEK_OUT -->|"Ya"| S1_UPD_SCH
    S1_CEK_OUT -->|"Tidak"| S1_TX_OK
    S1_UPD_SCH --> S1_TX_OK

    S1_TX_OK -->|"Gagal"| S1_ROLLBACK
    S1_ROLLBACK --> B1_ERR_UPLOAD
    B1_ERR_UPLOAD --> B1_STATE_REVIEW

    S1_TX_OK -->|"Berhasil"| S1_RES_201
    S1_RES_201 --> B1_SUKSES_UI
    B1_SUKSES_UI --> P1_DONE_OK
```

### Penjelasan Ringkas Alur 1
- **Prinsip Tanpa Izin Otomatis (`DESIGN.md` §7):** Saat halaman dibuka, `Sistem Browser` berhenti pada state `camera-permission` dan tidak memanggil `getUserMedia` maupun `Geolocation API` sebelum Petugas menekan **Aktifkan kamera**.
- **Pelepasan Resource Kamera (`AB-07`):** Setiap transisi keluar dari `camera-live` — baik saat menekan **Ambil foto** maupun **Kembali** — selalu memanggil `track.stop()` agar kamera perangkat langsung nonaktif.
- **Ketahanan Saat Gagal Unggah (`EC-04`, `EC-08`):** Ketika terjadi gangguan jaringan, timeout, atau penolakan di luar radius saat menekan **Gunakan foto**, foto pratinjau di `photo-review` tetap dipertahankan agar Petugas dapat berpindah ke area lokasi klien, menekan **Perbarui lokasi**, atau mengirim ulang tanpa mengulang pengambilan foto (kecuali jika Petugas memilih **Ambil ulang**).
- **Integritas Atomik File & Basis Data:** Berkas foto disimpan ke disk privat `local` hanya setelah seluruh validasi server-side dan geofence **Haversine** lolos, dan langsung dihapus kembali apabila transaksi PostgreSQL gagal (*compensating delete*).

---

## 3. Alur 2 — Pengelolaan Lokasi Klien, Jadwal Kerja & Pemantauan Absensi (Pengawas/Admin)

Diagram aktivitas berikut menggambarkan operasional **Pengawas/Admin** untuk:
1. **Mengelola master multi-lokasi klien** (`ClientLocationManager`): mendaftarkan atau mengubah koordinat (`latitude`, `longitude`) dan radius *geofence* dalam meter (`10`–`5000` m), serta menonaktifkan lokasi tanpa menghapus riwayat (`is_active = FALSE`);
2. **Membuat dan menjadwalkan shift kerja petugas** (`WorkScheduleManager` & `ScheduleService`): menugaskan kombinasi petugas aktif, lokasi klien aktif, shift aktif, dan tanggal kerja dengan **validasi anti-bentrok jadwal** lintas hari (*overnight*) serta pembatalan aman hanya untuk jadwal yang belum berabsensi;
3. **Memantau status absensi petugas** (`HomeDashboard`, `AttendanceHistoryIndex`, dan `AttendancePhotoController`): menyaring daftar kehadiran lintas lokasi klien, memeriksa jarak GPS dan ketepatan waktu, serta mengaudit foto dokumentasi dari disk privat melalui rute terotorisasi.

```mermaid
flowchart TD
    subgraph SW2_ADMIN["Pengawas / Admin"]
        A2_START(["Mulai"])
        A2_PILIH_MODUL{"Pilih aktivitas operasional"}
        A2_AKSI_LOK{"Pilih aksi lokasi klien"}
        A2_ISI_LOK["Isi atau ubah kode, nama, alamat, latitude, longitude, dan radius meter"]
        A2_NONAKTIF_LOK["Pilih Nonaktifkan pada lokasi klien eksisting"]
        A2_AKSI_SCH{"Pilih aksi jadwal kerja"}
        A2_ISI_SCH["Pilih petugas aktif, lokasi klien aktif, shift aktif, dan tanggal kerja"]
        A2_BATAL_SCH["Pilih Batalkan jadwal pada entri jadwal"]
        A2_FILTER_MON["Buka Beranda atau Riwayat absensi dan terapkan filter lokasi, tanggal, petugas"]
        A2_LIHAT_FOTO["Pilih entri absensi untuk periksa detail GPS dan foto dokumentasi"]
        A2_DONE(["Selesai"])
    end

    subgraph SW2_BROWSER["Sistem Browser"]
        B2_REQ["Kirim permintaan akses halaman manajemen atau pemantauan"]
        B2_ERR_403["Tampilkan halaman Akses Ditolak HTTP 403 Forbidden"]
        B2_RENDER_LOK["Tampilkan daftar multi-lokasi klien dan formulir geofence"]
        B2_POST_LOK["Kirim aksi simpan atau nonaktifkan ke Livewire ClientLocationManager"]
        B2_ERR_LOK["Tampilkan pesan validasi koordinat, radius, atau kode duplikat"]
        B2_OK_LOK["Perbarui daftar lokasi klien dan tampilkan notifikasi sukses"]
        B2_RENDER_SCH["Tampilkan daftar jadwal kerja dan formulir penugasan shift"]
        B2_POST_SCH["Kirim aksi penugasan atau pembatalan ke Livewire WorkScheduleManager"]
        B2_ERR_SCH["Tampilkan banner danger bentrok jadwal, master nonaktif, atau jadwal terkunci"]
        B2_OK_SCH["Perbarui daftar jadwal kerja dan tampilkan konfirmasi sukses"]
        B2_RENDER_MON["Tampilkan ringkasan dan daftar status absensi serta jarak Haversine"]
        B2_GET_FOTO["Kirim GET /absensi/foto/id melalui rute privat terotorisasi"]
        B2_SHOW_FOTO["Tampilkan foto dokumentasi dari disk privat beserta detail GPS"]
        B2_NO_FOTO["Tampilkan keterangan akses ditolak atau foto tidak tersedia"]
    end

    subgraph SW2_SERVER["Server Laravel & PostgreSQL"]
        S2_AUTH{"Sesi valid, akun aktif, dan role pengawas atau admin?"}
        S2_ROUTE{"Identifikasi modul tujuan"}
        S2_LOAD_LOK["Query daftar client_locations di PostgreSQL"]
        S2_VAL_LOK{"Validasi StoreClientLocationRequest lolos?"}
        S2_SAVE_LOK["INSERT atau UPDATE tabel client_locations di PostgreSQL"]
        S2_DEACT_LOK["UPDATE client_locations SET is_active = FALSE tanpa hapus riwayat"]
        S2_LOAD_SCH["Query petugas aktif, lokasi aktif, shift aktif, dan work_schedules"]
        S2_VAL_MASTER{"Petugas, lokasi klien, dan shift berstatus aktif?"}
        S2_CEK_BENTROK["ScheduleService cek tumpang tindih interval work_date -1 sampai +1 termasuk overnight"]
        S2_IS_BENTROK{"Ditemukan bentrok waktu atau pelanggaran unique index aktif?"}
        S2_SAVE_SCH["INSERT atau UPDATE work_schedules status scheduled di PostgreSQL"]
        S2_CEK_ATT{"Jadwal sudah memiliki catatan di tabel attendances?"}
        S2_CANCEL_SCH["UPDATE work_schedules SET status = cancelled di PostgreSQL"]
        S2_QUERY_MON["Query terindeks attendances dan work_schedules dengan eager loading"]
        S2_POL_FOTO{"AttendancePolicy viewPhoto lolos dan berkas ada di disk privat?"}
        S2_STREAM_FOTO["Stream biner JPEG dari disk local dengan header private no-store"]
        S2_ERR_FOTO["Kembalikan HTTP 403 Forbidden atau HTTP 404 aman"]
    end

    A2_START --> A2_PILIH_MODUL
    A2_PILIH_MODUL -->|"Kelola lokasi klien"| B2_REQ
    A2_PILIH_MODUL -->|"Jadwalkan shift petugas"| B2_REQ
    A2_PILIH_MODUL -->|"Pantau status absensi"| B2_REQ

    B2_REQ --> S2_AUTH
    S2_AUTH -->|"Tidak"| B2_ERR_403
    B2_ERR_403 --> A2_DONE
    S2_AUTH -->|"Ya"| S2_ROUTE

    S2_ROUTE -->|"Modul Lokasi Klien"| S2_LOAD_LOK
    S2_LOAD_LOK --> B2_RENDER_LOK
    B2_RENDER_LOK --> A2_AKSI_LOK

    A2_AKSI_LOK -->|"Tambah atau ubah"| A2_ISI_LOK
    A2_ISI_LOK --> B2_POST_LOK
    A2_AKSI_LOK -->|"Nonaktifkan"| A2_NONAKTIF_LOK
    A2_NONAKTIF_LOK --> B2_POST_LOK

    B2_POST_LOK -->|"Aksi simpan"| S2_VAL_LOK
    S2_VAL_LOK -->|"Gagal"| B2_ERR_LOK
    B2_ERR_LOK --> A2_ISI_LOK
    S2_VAL_LOK -->|"Lolos"| S2_SAVE_LOK
    S2_SAVE_LOK --> B2_OK_LOK

    B2_POST_LOK -->|"Aksi nonaktifkan"| S2_DEACT_LOK
    S2_DEACT_LOK --> B2_OK_LOK
    B2_OK_LOK --> A2_DONE

    S2_ROUTE -->|"Modul Jadwal Kerja"| S2_LOAD_SCH
    S2_LOAD_SCH --> B2_RENDER_SCH
    B2_RENDER_SCH --> A2_AKSI_SCH

    A2_AKSI_SCH -->|"Buat atau ubah jadwal"| A2_ISI_SCH
    A2_ISI_SCH --> B2_POST_SCH
    A2_AKSI_SCH -->|"Batalkan jadwal"| A2_BATAL_SCH
    A2_BATAL_SCH --> B2_POST_SCH

    B2_POST_SCH -->|"Aksi penugasan"| S2_VAL_MASTER
    S2_VAL_MASTER -->|"Tidak aktif"| B2_ERR_SCH
    S2_VAL_MASTER -->|"Aktif"| S2_CEK_BENTROK
    S2_CEK_BENTROK --> S2_IS_BENTROK
    S2_IS_BENTROK -->|"Bentrok"| B2_ERR_SCH
    B2_ERR_SCH --> A2_ISI_SCH
    S2_IS_BENTROK -->|"Bebas bentrok"| S2_SAVE_SCH
    S2_SAVE_SCH --> B2_OK_SCH

    B2_POST_SCH -->|"Aksi pembatalan"| S2_CEK_ATT
    S2_CEK_ATT -->|"Sudah ada absensi"| B2_ERR_SCH
    S2_CEK_ATT -->|"Belum ada absensi"| S2_CANCEL_SCH
    S2_CANCEL_SCH --> B2_OK_SCH
    B2_OK_SCH --> A2_DONE

    S2_ROUTE -->|"Modul Pemantauan"| S2_QUERY_MON
    S2_QUERY_MON --> B2_RENDER_MON
    B2_RENDER_MON --> A2_FILTER_MON
    A2_FILTER_MON --> S2_QUERY_MON
    B2_RENDER_MON --> A2_LIHAT_FOTO
    A2_LIHAT_FOTO --> B2_GET_FOTO
    B2_GET_FOTO --> S2_POL_FOTO
    S2_POL_FOTO -->|"Ya"| S2_STREAM_FOTO
    S2_STREAM_FOTO --> B2_SHOW_FOTO
    B2_SHOW_FOTO --> A2_DONE
    S2_POL_FOTO -->|"Tidak"| S2_ERR_FOTO
    S2_ERR_FOTO --> B2_NO_FOTO
    B2_NO_FOTO --> A2_DONE
```

### Penjelasan Ringkas Alur 2
- **Proteksi Lokasi Klien Bersejarah (`FR-01.2`):** Lokasi klien yang telah dirujuk oleh `work_schedules` atau `attendances` dilindungi `ON DELETE RESTRICT` di PostgreSQL, sehingga penutupan lokasi dilakukan melalui `is_active = FALSE` agar riwayat absensi lama tetap dapat diaudit.
- **Validasi Anti-Bentrok Lintas Hari (`FR-02.3`):** `ScheduleService` memeriksa jadwal aktif petugas pada rentang `work_date - 1`, `work_date`, dan `work_date + 1` untuk mendeteksi tumpang tindih jam shift (termasuk shift `is_overnight = TRUE`) sebelum menyimpan, serta diperkuat indeks unik parsial `uq_work_schedules_user_date_shift_active`.
- **Status Pemantauan Operasional (`FR-04.3`):** Halaman **Riwayat absensi** menampilkan status kehadiran gabungan (*Hadir*, *Terlambat*, *Belum Pulang*, dan *Pulang Cepat*), jarak GPS terhitung (`distance_meters`), dan foto dokumentasi yang hanya dialirkan melalui `AttendancePhotoController` setelah lolos `AttendancePolicy::viewPhoto`.

---

## 4. Rincian Titik Keputusan & Penanganan Kegagalan

Tabel berikut merangkum seluruh simpul keputusan kritis pada kedua diagram beserta kondisi cabang dan dampaknya terhadap UI maupun PostgreSQL:

| Alur | Simpul Keputusan | Kondisi Sukses | Kondisi Gagal / Alternatif & Perilaku Sistem |
|---|---|---|---|
| **Alur 1** | Penentuan Mode Server (WIB) | Jadwal `'scheduled'` berada pada jendela Masuk (`ABSEN MASUK`) atau sudah `check_in` dan berada pada jendela Pulang (`ABSEN PULANG`) | Tidak ada jadwal, belum masuk jendela, sudah lewat jendela, atau sudah `check_in` & `check_out`: mode dikunci, tombol **Aktifkan kamera** nonaktif, panel status menampilkan alasan (`EC-06`, `EC-07`). |
| **Alur 1** | *Secure Context* & Izin Kamera/GPS | `window.isSecureContext = true`, izin `getUserMedia` dan `Geolocation API` disetujui | Bukan HTTPS (`!isSecureContext`), izin kamera ditolak (`EC-01`), kamera sibuk/tidak ada (`EC-02`), atau GPS ditolak/timeout (`EC-03`): hentikan sisa track kamera, tetap di `camera-permission`, dan tampilkan banner **`danger`**. |
| **Alur 1** | Evaluasi Geofence (Klien & Server) | Koordinat GPS valid dan `jarak <= client_locations.radius_meters` (Haversine `R = 6.371.000 m`) | Di klien: tampil peringatan di luar radius + tombol **Perbarui lokasi**. Di server: tolak **HTTP 422** (`EC-04`, `EC-05`), tidak menyimpan foto maupun record DB, dan pertahankan pratinjau di `photo-review`. |
| **Alur 1** | Pilihan Pratinjau Foto (`photo-review`) | **Gunakan foto** mengirim `FormData` + `X-CSRF-TOKEN` ke `POST /absensi-foto` | **Ambil ulang** membuang blob sementara dan menyalakan ulang kamera ke `camera-live`; **Kembali** menghentikan track kamera dan kembali ke `camera-permission`. |
| **Alur 1** | Validasi Upload & Transaksi Atomik | File JPEG/JPG ≤ `2048 KB`, mode sah, kunci `FOR UPDATE` lolos, file tersimpan ke disk `local`, transaksi DB commit | Gagal format/ukuran (`EC-10`), jaringan/5xx (`EC-08`), atau race condition transaksi PostgreSQL: rollback transaksi, hapus file foto kompensasi di disk privat bila sempat ditulis, pertahankan pratinjau di UI, dan tampilkan banner `danger`. |
| **Alur 2** | Otorisasi Peran Manajemen | Pengguna berstatus `is_active = TRUE` dengan `users.role IN ('pengawas', 'admin')` | Pengguna berperan `petugas` menerima **HTTP 403 Forbidden** dari middleware peran dan Policy. |
| **Alur 2** | Validasi Master Lokasi Klien | `code` unik, `latitude` `-90..90`, `longitude` `-180..180`, `radius_meters` `10..5000` | Validasi gagal mengembalikan error field **HTTP 422**; lokasi yang sudah memiliki jadwal/absensi dinonaktifkan via `is_active = FALSE`. |
| **Alur 2** | Validasi Anti-Bentrok & Pembatalan Jadwal | Master aktif (`is_active = TRUE`), interval waktu tidak bertabrakan pada `work_date -1..+1`, dan pembatalan hanya pada jadwal tanpa `attendances` | Jadwal tumpang tindih atau duplikat ditolak (`FR-02.3`); jadwal yang sudah memiliki catatan absensi ditolak pembatalannya karena relasi `ON DELETE RESTRICT`. |
| **Alur 2** | Akses Foto Dokumentasi Privat | Pemilik absensi atau `Pengawas/Admin` (`AttendancePolicy::viewPhoto`) dan berkas ada di disk `local` | Petugas lain menerima **HTTP 403 Forbidden** (`AC-17`); berkas yang hilang atau sudah diarsipkan mengembalikan **HTTP 404** aman tanpa membocorkan path server. |

---

## 5. Matriks Ketertelusuran Antar-Dokumen

| Alur Diagram Aktivitas | Use Case Terkait (`USE-CASE-DIAGRAM.md`) | Skenario Terkait (`SQUENCE-DIAGRAM.md`) | Kebutuhan & Aturan (`PRD.md` & `DESIGN.md`) | Komponen & Tabel (`ARCHITECTURE.md` & `DATABASE-SCHEME.md`) |
|---|---|---|---|---|
| **Alur 1 — Absensi Foto Petugas (Masuk & Pulang)** | `UC-01`, `UC-02`, `UC-03`, `UC-04`, `UC-05` | Skenario 1, Skenario 2, Skenario 3 (3A & 3B) | `FR-03.1`–`FR-03.4`, `FR-04.1`, `AB-01`–`AB-07`, `EC-01`–`EC-10`, `AC-04`–`AC-17`, `DESIGN.md` §2, §7, §8, §10 | `AttendanceCapturePage`, `attendance-capture.js`, `StoreAttendanceRequest`, `AttendanceSubmissionController`, `AttendanceService`, `GeofenceService`, disk `local`, tabel `users`, `sessions`, `client_locations`, `shifts`, `work_schedules`, `attendances` |
| **Alur 2 — Pengelolaan Lokasi Klien, Jadwal Kerja & Pemantauan Absensi** | `UC-01`, `UC-06`, `UC-07`, `UC-08` | Skenario 4 (4A & 4B), Skenario 5 | `FR-01.1`–`FR-01.4`, `FR-02.1`–`FR-02.4`, `FR-04.3`, `AB-06`, `AC-01`, `AC-02`, `AC-17`, `AC-18` | `EnsureUserHasRole`, `ClientLocationManager`, `ShiftManager`, `WorkScheduleManager`, `ScheduleService`, `HomeDashboard`, `AttendanceHistoryIndex`, `AttendancePhotoController`, `AttendancePolicy`, tabel `client_locations`, `shifts`, `work_schedules`, `attendances` |
