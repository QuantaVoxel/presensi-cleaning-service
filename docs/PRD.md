# Product Requirements Document (PRD)
# Sistem Informasi Absensi & Monitoring — PT Malaka Mitra Global

**Versi Dokumen:** 1.0  
**Tanggal:** 12 Desember 2026  
**Status:** Final untuk Perancangan Arsitektur & Basis Data  
**Produk:** Sistem Informasi — Absensi & Monitoring (`absensi-cleaning-service`)  
**Perusahaan:** PT Malaka Mitra Global  
**Stack Teknologi Target:** Laravel 13, Livewire 4, Blade, Tailwind CSS (Vite), PHP 8.3+, PostgreSQL (`db_absensi_cleaning_service`)

---

## Daftar Isi

1. [Ringkasan Produk & Tujuan Bisnis](#1-ringkasan-produk--tujuan-bisnis)
2. [Persona Pengguna & Hak Akses Peran](#2-persona-pengguna--hak-akses-peran)
3. [Penyelarasan Antarmuka & Pengalaman Pengguna](#3-penyelarasan-antarmuka--pengalaman-pengguna)
4. [Kebutuhan Fungsional Rinci](#4-kebutuhan-fungsional-rinci)
5. [Aturan Bisnis & Penanganan Edge Cases](#5-aturan-bisnis--penanganan-edge-cases)
6. [Kebutuhan Non-Fungsional](#6-kebutuhan-non-fungsional)
7. [Metrik Keberhasilan](#7-metrik-keberhasilan)
8. [Daftar Kriteria Penerimaan](#8-daftar-kriteria-penerimaan)

---

## 1. Ringkasan Produk & Tujuan Bisnis

### 1.1 Latar Belakang
**PT Malaka Mitra Global** adalah perusahaan penyedia jasa operasional *cleaning service* yang menempatkan petugas kebersihan di berbagai gedung dan area kerja milik klien (**multi-lokasi klien**) dengan pembagian waktu kerja berbasis shift. Pada operasional lapangan yang tersebar di banyak lokasi, pengelolaan kehadiran petugas membutuhkan mekanisme pencatatan yang dapat membuktikan bahwa:
1. Petugas benar-benar hadir secara fisik di lokasi klien yang ditugaskan sesuai jadwal kerjanya;
2. Bukti kehadiran berupa foto wajah diambil langsung pada saat itu melalui kamera perangkat (bukan unggahan foto lama dari galeri);
3. Waktu kehadiran tercatat secara objektif mengikuti jam server yang seragam, bukan jam perangkat pribadi petugas.

### 1.2 Ringkasan Produk
**Sistem Informasi — Absensi & Monitoring** adalah aplikasi web responsif berbasis **Laravel 13**, **Livewire 4**, **Blade**, dan **Tailwind CSS** dengan basis data **PostgreSQL** (`DB_CONNECTION=pgsql`, nama basis data `db_absensi_cleaning_service`). Aplikasi ini dirancang untuk mengelola **Jadwal Kerja** petugas di berbagai **lokasi klien**, mencatat **Absensi Foto** (**Absen Masuk** dan **Absen Pulang**) dengan **validasi GPS wajib** (*geofencing*), serta menyediakan pemantauan **Status Hari Ini** dan **Riwayat Absensi** secara terpusat.

### 1.3 Tujuan Bisnis
1. **Menjamin keabsahan kehadiran lapangan:** Memastikan setiap Absen Masuk dan Absen Pulang disertai foto kamera langsung dan koordinat GPS valid di dalam radius *geofence* lokasi klien yang ditetapkan.
2. **Menertibkan penempatan & pergantian shift multi-lokasi:** Memberikan struktur jadwal kerja yang jelas antara petugas, lokasi klien, dan shift sehingga mengurangi kesalahan penempatan maupun kekosongan area kerja.
3. **Menyediakan visibilitas operasional real-time:** Memudahkan Pengawas/Admin memantau status kehadiran harian seluruh petugas lintas lokasi klien serta mengaudit foto dokumentasi dan lokasi absensi secara cepat.
4. **Mencegah kecurangan & manipulasi data:** Menghilangkan ketergantungan pada jam perangkat klien, mencegah pengunggahan foto dari galeri, membatasi akses foto hanya kepada pihak berwenang melalui penyimpanan privat, dan menjadikan server sebagai penentu tunggal mode absensi.

### 1.4 Ruang Lingkup Produk

#### Termasuk dalam Cakupan (*In-Scope*)
- Autentikasi pengguna dan otorisasi berbasis peran (**Petugas** dan **Pengawas/Admin**).
- Pengelolaan data **Multi-Lokasi Klien** (nama gedung/area kerja, alamat, koordinat *latitude* & *longitude*, radius *geofence* dalam meter, dan status aktif).
- Pengelolaan master **Shift** dan **Jadwal Kerja** (penugasan petugas ke lokasi klien dan shift per tanggal kerja).
- Alur **Absensi Foto** (**Absen Masuk** dan **Absen Pulang**) dengan kamera perangkat (`getUserMedia`) dan **wajib validasi GPS** (`Geolocation API` + verifikasi jarak server-side).
- Tampilan **Status Hari Ini** pada panel informasi petugas dan **Riwayat Absensi** (pribadi untuk Petugas; lintas petugas & lintas lokasi untuk Pengawas/Admin) beserta akses foto privat terotorisasi.

#### Di Luar Cakupan Fase Ini (*Out-of-Scope*)
- Modul **Penilaian kinerja**, **Laporan** analitik/ekspor lanjutan, dan **Pengaturan** sistem lanjutan (tetap tercantum pada struktur navigasi sidebar sesuai `DESIGN.md` §6.1 sebagai placeholder fase lanjutan atau ditandai belum aktif pada rilis awal).
- Integrasi sistem penggajian (*payroll*), manajemen inventaris peralatan kebersihan, serta aplikasi seluler *native* (Android/iOS).

---

## 2. Persona Pengguna & Hak Akses Peran

### 2.1 Persona Pengguna

#### A. Petugas (Staf Lapangan / Shift)
- **Profil:** Tenaga kerja *cleaning service* PT Malaka Mitra Global yang bertugas di lokasi klien sesuai jadwal shift (misalnya *Shift pagi • 08.00 – 16.00*). Umumnya mengakses sistem menggunakan peramban ponsel pintar di area kerja klien, atau perangkat kerja yang disediakan di lokasi.
- **Kebutuhan Utama:**
  - Melihat jadwal shift dan lokasi klien tempat bertugas hari ini maupun hari-hari berikutnya;
  - Melakukan **Absen Masuk** dan **Absen Pulang** dengan langkah yang sederhana, jelas, dan cepat;
  - Mengetahui status absensinya hari ini (*Belum absen masuk*, *Sudah absen masuk*, *Sudah absen pulang*);
  - Melihat riwayat kehadiran pribadinya.
- **Kendala Lapangan:** Koneksi seluler yang fluktuatif di dalam gedung, izin kamera/GPS peramban yang belum aktif, serta kebutuhan tombol sentuh besar dan instruksi Bahasa Indonesia yang lugas.

#### B. Pengawas/Admin (Koordinator Operasional & Administrator)
- **Profil:** Pengawas lapangan atau admin operasional PT Malaka Mitra Global yang mengelola penempatan petugas di berbagai gedung/klien serta memantau kedisiplinan kehadiran harian. Umumnya mengakses sistem dari desktop maupun tablet.
- **Kebutuhan Utama:**
  - Mendaftarkan dan memperbarui titik koordinat serta radius *geofence* untuk setiap **lokasi klien**;
  - Mengatur **shift** dan menyusun **jadwal kerja** petugas per lokasi klien;
  - Memantau riwayat absensi seluruh petugas berdasarkan tanggal, lokasi klien, dan status kehadiran (tepat waktu, terlambat, belum absen, belum absen pulang);
  - Memeriksa kejelasan foto dokumentasi dan detail lokasi GPS hasil absensi petugas.

### 2.2 Matriks Hak Akses & Otorisasi Peran

| Kapabilitas / Modul | Petugas | Pengawas/Admin | Catatan Otorisasi |
|---|---|---|---|
| Login & Logout akun sendiri | Ya | Ya | Akun nonaktif tidak dapat masuk ke sistem |
| Melihat halaman **Beranda** (ringkasan sesuai peran) | Ya (pribadi) | Ya (operasional) | Konten disesuaikan peran |
| Melihat **Jadwal kerja** pribadi | Ya | Ya (jika punya jadwal) | Petugas hanya melihat jadwal miliknya sendiri |
| Mengelola master **Lokasi Klien** & radius GPS | Tidak | Ya | Hanya Pengawas/Admin (CRUD & aktif/nonaktif) |
| Mengelola master **Shift** & **Jadwal kerja** seluruh petugas | Tidak | Ya | Hanya Pengawas/Admin (penugasan & perubahan jadwal) |
| Melakukan **Absensi foto** (Absen Masuk & Absen Pulang) | Ya | Tidak (opsional hanya jika memiliki jadwal tugas) | Wajib memiliki jadwal kerja aktif pada tanggal/jendela terkait |
| Melihat **Status Hari Ini** pada halaman Absensi foto | Ya (milik sendiri) | N/A | Dihitung oleh server berdasarkan jadwal & catatan absensi |
| Melihat **Riwayat absensi** pribadi | Ya | Ya | Petugas dibatasi pada `user_id` miliknya |
| Memantau **Riwayat absensi** seluruh petugas & multi-lokasi | Tidak | Ya | Pengawas/Admin dapat memfilter lintas petugas & lokasi |
| Mengakses file foto absensi (disk privat) | Hanya milik sendiri | Seluruh petugas yang diawasi | Disajikan via rute terotorisasi (*signed/authorized route*) |
| Mengelola akun pengguna / petugas | Tidak | Ya | Aktivasi, penonaktifan, penetapan peran |

---

## 3. Penyelarasan Antarmuka & Pengalaman Pengguna

Seluruh antarmuka mengacu pada dokumen standar visual `DESIGN.md` dan 3 layar referensi di `docs/ui-reference/` (`Absensi foto – izin kamera – v2.png`, `Absensi foto – kamera aktif – v2.png`, dan `Absensi foto – v2.png`), dengan penyesuaian produksi sebagai berikut:

1. **Nada & Bahasa Antarmuka:** Bahasa Indonesia (`id`), *sentence case*, tenang, administratif, dan instruktif (mis. *"Aktifkan kamera untuk mengambil foto dokumentasi."*, *"Ambil foto"*, *"Gunakan foto"*). Pemisah antar-nilai terkait menggunakan peluru ` • ` (contoh: `Shift pagi • 08.00 – 16.00`, `PT Malaka Mitra Global • Petugas`).
2. **Struktur Navigasi Sidebar (`DESIGN.md` §6.1):**
   - Item navigasi: `Beranda`, `Jadwal kerja`, `Absensi foto`, `Riwayat absensi`, `Penilaian kinerja`, `Laporan`, `Pengaturan`.
   - Item aktif ditandai dengan latar `tint` (`#E6F2F9`), teks `brand` (`#145581`, ketebalan 500), dan atribut `aria-current="page"`.
   - Menu di luar cakupan fase awal (`Penilaian kinerja`, `Laporan`, `Pengaturan`) tidak boleh menampilkan data palsu; bila ditampilkan pada sidebar sesuai desain kerangka, wajib dibatasi atau diberi status belum tersedia agar tidak membingungkan pengguna.
3. **Penghapusan Elemen Pratinjau Mockup (`DESIGN.md` §9):**
   - Dihapus di produksi: teks *"Contoh data untuk pratinjau desain"*, pill *"SIMULASI TAMPILAN KAMERA"*, teks *"SIMULASI PRATINJAU FOTO"* beserta *"Foto asli ditampilkan setelah pengambilan"*, catatan kaki *"Tampilan contoh • ..."*, serta data dummy *"Nama petugas"* dan tanggal/jam statis.
   - Digantikan dengan data autentik pengguna login (`auth()->user()`), jadwal aktif dari basis data, lokasi klien penempatan, status validasi GPS, dan waktu server WIB.
4. **Perbaikan Inkonsistensi Mockup (`DESIGN.md` §10):**
   - **Stepper pada tahap tinjau foto:** Langkah `03 Ambil & tinjau foto` tetap disorot aktif pada state `photo-review` (tidak dibiarkan kosong seperti pada gambar referensi ketiga).
   - **Kestabilan tinggi stepper:** Bar stepper memakai tinggi tetap (`h-14` / `56px`) agar tidak terjadi pergeseran tata letak (*layout shift*) saat ukuran huruf langkah aktif berubah.
   - **Kontras teks di dalam media frame:** Warna teks petunjuk pada latar `media` (`#D7E3EB`) ditingkatkan dari `#536A7A` menjadi `#46606F` atau `ink` (`#182B3B`) agar memenuhi standar kontras WCAG AA.
   - **Varian banner error (`danger`):** Menambahkan banner varian `danger` (`#B42318` di atas `#FDECEA`) untuk membedakan kondisi galat (izin kamera/GPS ditolak, di luar radius GPS, di luar jendela shift, gagal unggah foto) dari banner informasi biasa (`tint` `#E6F2F9`).

---

## 4. Kebutuhan Fungsional Rinci

### 4.1 Modul Multi-Lokasi Klien (FR-01)

| Kode | Kebutuhan Fungsional | Deskripsi Rinci |
|---|---|---|
| **FR-01.1** | Pengelolaan Data Lokasi Klien | Pengawas/Admin dapat membuat, melihat, mengubah, dan menonaktifkan data lokasi klien. Setiap lokasi klien menyimpan: nama lokasi/gedung klien, kode lokasi (opsional/unik), alamat lengkap, titik koordinat pusat (`latitude` dan `longitude` desimal presisi tinggi), radius *geofence* yang diizinkan (dalam meter, mis. default `100` meter, rentang wajar `10`–`5000` meter), serta status aktif (`aktif`/`nonaktif`). |
| **FR-01.2** | Penonaktifan Lokasi Tanpa Menghapus Riwayat | Lokasi klien yang sudah pernah memiliki jadwal kerja atau catatan absensi tidak dihapus permanen (*hard delete*), melainkan dinonaktifkan agar integritas data riwayat absensi tetap terjaga. |
| **FR-01.3** | Validasi Koordinat & Geofence | Saat membuat/mengubah lokasi klien, sistem memvalidasi rentang koordinat geografis yang sah (`latitude` antara `-90` s.d. `90`, `longitude` antara `-180` s.d. `180`, dan radius > `0`). Saat absensi dilakukan, server menghitung jarak permukaan bumi (*Haversine*) antara koordinat GPS perangkat dan koordinat lokasi klien pada jadwal aktif petugas. |
| **FR-01.4** | Konteks Lokasi Klien untuk Petugas | Petugas dapat melihat nama lokasi klien dan alamat penempatannya pada halaman **Jadwal kerja** serta pada kartu **Informasi petugas** di halaman **Absensi foto**. |

### 4.2 Modul Jadwal Kerja (FR-02)

| Kode | Kebutuhan Fungsional | Deskripsi Rinci |
|---|---|---|
| **FR-02.1** | Pengelolaan Master Shift | Pengawas/Admin dapat mengelola definisi shift kerja (mis. `Shift pagi`, `Shift siang`, `Shift malam`), meliputi: nama shift, jam mulai (`HH:MM`), jam selesai (`HH:MM`), indikator apakah shift melewati tengah malam (*overnight*), batas awal boleh absen masuk sebelum jam mulai (menit), batas akhir boleh absen masuk/toleransi keterlambatan (menit), serta jendela waktu absen pulang. |
| **FR-02.2** | Penugasan Jadwal Kerja Petugas | Pengawas/Admin dapat menjadwalkan petugas ke kombinasi **Tanggal Kerja + Lokasi Klien + Shift**. Satu petugas dapat ditugaskan ke lokasi klien berbeda pada tanggal atau shift yang berbeda (*multi-lokasi*). |
| **FR-02.3** | Pencegahan Bentrok Jadwal | Sistem menolak pembuatan/perubahan jadwal kerja apabila petugas yang sama telah memiliki jadwal aktif lain pada tanggal dan rentang waktu shift yang saling tumpang tindih. |
| **FR-02.4** | Tampilan Jadwal Kerja (Petugas & Pengawas) | **Petugas** melihat daftar jadwal kerjanya (hari ini dan mendatang) berisi tanggal, nama shift, rentang jam (format `Shift pagi • 08.00 – 16.00`), nama lokasi klien, dan status kehadiran. **Pengawas/Admin** dapat memfilter daftar jadwal berdasarkan tanggal/rentang tanggal, lokasi klien, shift, dan nama petugas, serta membatalkan/mengubah jadwal yang belum memiliki catatan absensi. |

### 4.3 Modul Absensi Foto — Absen Masuk & Absen Pulang (FR-03)

Alur **Absensi foto** mengikuti 3 langkah pada stepper (`01 Pilih absensi → 02 Aktifkan kamera → 03 Ambil & tinjau foto`) dengan tata letak dua kolom (`Dokumentasi kehadiran` di kiri, `Informasi petugas` dan `Alur absensi` di kanan).

#### Langkah 01: Pilih Absensi & Penentuan Mode oleh Server (`FR-03.1`)
1. Ketika Petugas membuka halaman **Absensi foto**, server memeriksa jadwal kerja aktif petugas pada waktu server saat ini (`Asia/Jakarta`) dan catatan absensi yang sudah tersimpan untuk jadwal tersebut.
2. **Penentuan mode otomatis oleh server:**
   - Jika petugas memiliki jadwal aktif dalam jendela waktu masuk dan belum memiliki catatan **Absen Masuk**, sistem menetapkan mode `ABSEN MASUK` dan menampilkan status `Belum absen masuk`.
   - Jika petugas sudah memiliki catatan **Absen Masuk**, belum memiliki catatan **Absen Pulang**, dan berada dalam jendela waktu pulang, sistem menetapkan mode `ABSEN PULANG` dan menampilkan status `Sudah absen masuk • [jam] WIB`.
   - Apabila petugas memiliki lebih dari satu jadwal aktif yang valid pada hari tersebut (misalnya dua shift berurutan yang tidak tumpang tindih), pada langkah 01 petugas memilih jadwal shift/lokasi yang sesuai, dan server tetap memvalidasi mode yang sah untuk jadwal terpilih.
   - Jika belum masuk jendela absen, sudah melewati jendela absen, tidak ada jadwal hari ini, atau sudah menyelesaikan Masuk dan Pulang, sistem menampilkan status informatif yang sesuai dan tidak mengizinkan pengiriman absensi.

#### Langkah 02: Aktifkan Kamera & Perolehan Izin GPS (`FR-03.2`)
1. Pada keadaan awal (`camera-permission`), aplikasi **tidak** memanggil API kamera atau GPS secara otomatis sebelum petugas berinteraksi.
2. Frame media menampilkan ikon kamera, judul *"Aktifkan kamera perangkat"*, teks *"Kamera dan lokasi GPS akan digunakan untuk memvalidasi absensi."*, petunjuk *"Pilih \"Aktifkan kamera\", lalu izinkan akses kamera dan lokasi di peramban."*, banner info *"Izin kamera dan lokasi diperlukan"*, tombol sekunder *"Kembali"*, dan tombol primer *"Aktifkan kamera"*.
3. Saat petugas mengklik **Aktifkan kamera**, aplikasi:
   - Meminta izin kamera melalui `navigator.mediaDevices.getUserMedia({ video: { facingMode: "user" } })`;
   - Meminta koordinat lokasi perangkat melalui `navigator.geolocation.getCurrentPosition(...)` dengan opsi akurasi tinggi (`enableHighAccuracy: true`, `timeout` dan `maximumAge` terukur) agar posisi GPS siap dan tervalidasi sebelum foto dikirim;
   - Jika izin kamera **dan** koordinat GPS berhasil diperoleh, antarmuka berpindah ke Langkah 03 (`camera-live`), stepper menyorot **`03 Ambil & tinjau foto`**, dan status GPS (jarak terhadap lokasi klien serta akurasi dalam meter) ditampilkan dengan jelas.

#### Langkah 03: Ambil & Tinjau Foto (`FR-03.3`)
1. **Tahap Kamera Aktif (`camera-live`):**
   - Frame menampilkan `<video>` pratinjau langsung (*mirrored selfie view*, `object-fit: cover`) dengan badge pill `Kamera aktif` (titik hijau `success` `#167154` + teks).
   - Menampilkan indikator status GPS terkini (mis. lokasi klien target dan apakah koordinat berada di dalam radius *geofence* atau di luar radius). Jika posisi di luar radius, petugas dapat memperbarui pembacaan GPS atau berpindah ke dalam area lokasi klien sebelum mengambil/mengirim foto.
   - Banner info: *"Siap mengambil foto"* — *"Pastikan wajah terlihat jelas, pencahayaan cukup, dan posisi berada di dalam radius lokasi klien."*
   - Aksi: tombol sekunder **Kembali** (menghentikan seluruh track kamera dan kembali ke `camera-permission`) dan tombol primer **Ambil foto**.
2. **Tahap Tinjau Foto (`photo-review`):**
   - Mengklik **Ambil foto** menangkap frame video ke `<canvas>`, menghasilkan berkas gambar JPEG (`image/jpeg`, kualitas `0.85`), menampilkan hasil tangkapan (`<img>`) di media frame, dan **segera menghentikan seluruh media track kamera** (`stream.getTracks().forEach(t => t.stop())`).
   - Stepper **`03 Ambil & tinjau foto`** tetap disorot aktif.
   - Banner info: *"Pastikan foto terlihat jelas"* — *"Gunakan pencahayaan yang cukup dan pastikan wajah terlihat sebelum mengirim absensi."*
   - Aksi:
     - Tombol sekunder **Ambil ulang**: membuang foto sementara, menyalakan kembali stream kamera, dan kembali ke tahap `camera-live`.
     - Tombol primer **Gunakan foto**: menampilkan status proses (*loading*), menonaktifkan klik ganda, dan mengirimkan data ke server via `FormData` + `X-CSRF-TOKEN` berisi: berkas foto JPEG, `latitude`, `longitude`, `accuracy_meters` (informasional), serta identitas jadwal terkait (jika diperlukan), tanpa mempercayai jam perangkat maupun klaim mode dari klien.

#### Validasi & Penyimpanan Server-Side (`FR-03.4`)
Saat menerima pengajuan absensi pada aksi **Gunakan foto**, server secara berurutan melakukan:
1. Verifikasi sesi terautentikasi dan otorisasi pengguna.
2. Pengambilan waktu server otoritatif `now()` dalam zona waktu `Asia/Jakarta` (WIB).
3. Penentuan jadwal kerja aktif dan mode absensi yang sah oleh server (`ABSEN MASUK` atau `ABSEN PULANG`), serta pengecekan belum adanya duplikasi absensi untuk mode tersebut pada jadwal yang sama.
4. Validasi berkas foto: wajib ada, gambar valid, format `jpeg`/`jpg`, ukuran maksimal `2048 KB` (2 MB).
5. Validasi GPS wajib: koordinat `latitude` & `longitude` wajib ada dan valid; hitung jarak Haversine terhadap titik lokasi klien pada jadwal kerja; pastikan `jarak <= radius_meters` (`client_locations.radius_meters`) serta tetapkan `geofence_status = 'valid'`.
6. Penyimpanan foto ke **disk privat** Laravel (bukan disk `public`) dengan nama file unik, diikuti penyimpanan record absensi (waktu server, mode, koordinat GPS, jarak terhitung, status ketepatan waktu, path file privat) dalam satu transaksi basis data PostgreSQL. Jika penyimpanan DB gagal, file foto yang baru ditulis wajib dibersihkan (*rollback* file).
7. Mengembalikan respons sukses ke antarmuka dan memperbarui panel **STATUS HARI INI** secara langsung.

### 4.4 Modul Status Hari Ini & Riwayat Absensi (FR-04)

| Kode | Kebutuhan Fungsional | Deskripsi Rinci |
|---|---|---|
| **FR-04.1** | Panel Informasi Petugas & Status Hari Ini | Halaman **Absensi foto** menampilkan kartu **Informasi petugas** di kolom kanan berisi: `NAMA PETUGAS`, `TANGGAL & JAM` (waktu server WIB, format `Senin, 14 Desember 2026 • 07.45 WIB`), `LOKASI KLIEN` (nama & alamat/radius geofence lokasi klien), `JADWAL KERJA` (nama shift & rentang jam), dan kotak `STATUS HARI INI` (`Belum absen masuk`, `Sudah absen masuk • HH.MM WIB`, atau `Sudah absen pulang • HH.MM WIB`). |
| **FR-04.2** | Riwayat Absensi Petugas | Halaman **Riwayat absensi** bagi Petugas menampilkan daftar riwayat kehadirannya sendiri (terurut terbaru), memuat: tanggal kerja, lokasi klien, shift, jam Absen Masuk (WIB), jam Absen Pulang (WIB), status kehadiran (Hadir / Terlambat / Pulang Cepat / Belum Pulang), jarak GPS tervalidasi (meter), serta tombol lihat foto dokumentasi masuk/pulang melalui rute privat terotorisasi. |
| **FR-04.3** | Pemantauan Riwayat Absensi oleh Pengawas/Admin | Halaman **Riwayat absensi** bagi Pengawas/Admin menampilkan ringkasan dan daftar absensi seluruh petugas lintas lokasi klien, dilengkapi filter rentang tanggal, lokasi klien, shift, petugas, dan status kehadiran, serta panel detail untuk memverifikasi foto dokumentasi masuk/pulang, koordinat GPS, jarak dari titik lokasi klien, dan selisih waktu keterlambatan. |

---

## 5. Aturan Bisnis & Penanganan *Edge Cases*

### 5.1 Aturan Bisnis Utama

| Kode | Aturan Bisnis |
|---|---|
| **AB-01** | **Otoritas Jam Server (`Asia/Jakarta`):** Seluruh penentuan jendela shift, keterlambatan, dan timestamp Absen Masuk/Absen Pulang menggunakan jam server (`now()` di zona `Asia/Jakarta`), tidak pernah mempercayai jam atau zona waktu dari peramban klien. |
| **AB-02** | **Penentuan Mode oleh Server:** Server menentukan apakah petugas berhak melakukan `ABSEN MASUK` atau `ABSEN PULANG` berdasarkan jadwal kerja aktif dan rekaman absensi yang telah tercatat di PostgreSQL. Permintaan dari klien yang bertentangan dengan status server ditolak. |
| **AB-03** | **Wajib Foto Kamera Langsung:** Tidak tersedia input `<input type="file">` galeri; foto diambil langsung melalui stream kamera `getUserMedia` dan dikirim sebagai JPEG hasil tangkapan `<canvas>`. |
| **AB-04** | **Wajib Validasi GPS Multi-Lokasi:** Setiap pengajuan Absen Masuk maupun Absen Pulang wajib menyertakan koordinat GPS valid dan lolos pengecekan radius *geofence* lokasi klien tempat petugas dijadwalkan pada shift tersebut (`jarak_meter <= radius_meters`). |
| **AB-05** | **Satu Pasang Absensi per Jadwal Kerja:** Untuk setiap satu penugasan jadwal kerja (petugas + lokasi klien + shift + tanggal), sistem hanya mengizinkan maksimal 1 (satu) **Absen Masuk** dan 1 (satu) **Absen Pulang** (Absen Pulang hanya bisa dilakukan setelah Absen Masuk tercatat). |
| **AB-06** | **Privasi Foto Dokumentasi:** Foto absensi disimpan pada disk privat dan hanya boleh dilihat oleh petugas pemilik absensi tersebut atau pengguna dengan peran **Pengawas/Admin**. |
| **AB-07** | **Pelepasan Resource Kamera:** Stream kamera perangkat wajib segera dimatikan (`track.stop()`) saat foto diambil, saat petugas menekan tombol `Kembali`, atau saat halaman ditinggalkan/ditutup. |

### 5.2 Skenario *Edge Cases* & Penanganannya

| ID | Kondisi / *Edge Case* | Perilaku UI & Sistem yang Diharapkan |
|---|---|---|
| **EC-01** | **Izin kamera ditolak oleh pengguna/peramban** (`NotAllowedError` / `PermissionDeniedError`) | Tetap di state `camera-permission`; tampilkan info banner varian **`danger`** (`#B42318` / `#FDECEA`) yang menjelaskan akses kamera ditolak dan langkah mengaktifkannya melalui ikon izin peramban; tombol `Ambil foto` tidak muncul; petugas dapat mengklik `Aktifkan kamera` kembali setelah izin diubah. |
| **EC-02** | **Tidak ada kamera terpasang atau kamera dipakai aplikasi lain** (`NotFoundError`, `NotReadableError`, `OverconstrainedError`) | Tetap di state `camera-permission`; tampilkan banner **`danger`** dengan pesan spesifik (perangkat kamera tidak ditemukan atau sedang digunakan oleh aplikasi lain); hentikan setiap track yang sempat terbuka; sediakan tombol coba lagi (`Aktifkan kamera`). |
| **EC-03** | **Izin GPS ditolak, lokasi nonaktif, atau GPS timeout** (`PERMISSION_DENIED`, `POSITION_UNAVAILABLE`, `TIMEOUT`) | Karena validasi GPS **wajib**, sistem memblokir lanjut ke pengiriman absensi; tampilkan banner **`danger`** yang menyatakan izin/layanan lokasi diperlukan untuk verifikasi lokasi klien, disertai tombol **"Perbarui lokasi"** / **"Aktifkan kamera"** agar petugas dapat mengaktifkan GPS dan mencoba ulang tanpa memuat ulang seluruh halaman. |
| **EC-04** | **Petugas berada di luar radius GPS lokasi klien** (*out of geofence*) | Saat pratinjau/sebelum kirim: tampilkan indikator peringatan jarak di luar radius yang diizinkan. Saat pengiriman ke server: server menghitung ulang jarak Haversine dan menolak permintaan (HTTP 422) dengan pesan jelas (mis. *"Lokasi Anda berada di luar radius lokasi klien ([jarak] m dari batas [radius] m)."*); foto maupun record absensi **tidak disimpan**. Petugas dapat memperbarui GPS setelah berpindah ke dalam area klien. |
| **EC-05** | **Akurasi GPS terlalu rendah / koordinat tidak valid** | Server menolak koordinat di luar rentang geografis sah atau payload tanpa `latitude`/`longitude`. Jika perangkat melaporkan akurasi sangat buruk (mis. di atas ambang batas yang melebihi toleransi atau koordinat kosong), tampilkan peringatan agar petugas berpindah ke area dengan sinyal GPS lebih baik sebelum mengambil/mengirim ulang. |
| **EC-06** | **Di luar jendela waktu shift atau tidak memiliki jadwal kerja aktif** | Pada Langkah 01, server menandai tidak ada jendela absensi aktif; tombol `Aktifkan kamera` dinonaktifkan/tidak ditampilkan, kotak status menampilkan alasan spesifik (mis. *"Tidak ada jadwal kerja aktif saat ini"* atau *"Absen masuk dibuka mulai pukul HH.MM WIB"*). Jika terjadi pergantian menit sehingga jendela habis sebelum klik `Gunakan foto`, server menolak (HTTP 422) dan UI memperbarui status dengan pesan jelas. |
| **EC-07** | **Sudah Absen Masuk / Sudah Absen Pulang (termasuk klik ganda / multi-tab)** | Jika petugas sudah Absen Masuk dan belum masuk jendela Pulang, atau sudah Absen Masuk & Absen Pulang: tombol kirim terkunci dan panel status menampilkan waktu absen yang sudah tercatat. Di level server & PostgreSQL, batasan unik mencegah dua baris Absen Masuk atau dua baris Absen Pulang pada satu jadwal; permintaan duplikat ditolak dengan HTTP 409/422 dan UI melakukan sinkronisasi status terbaru. |
| **EC-08** | **Gagal unggah foto / koneksi terputus / server error (5xx/419)** | Status loading pada tombol `Gunakan foto` dihentikan dan tombol diaktifkan kembali agar bisa dicoba ulang; **foto pratinjau tidak dihapus** sehingga petugas tidak harus memfoto ulang kecuali ingin memilih `Ambil ulang`; tampilkan banner **`danger`** (*"Gagal mengunggah foto absensi. Periksa koneksi internet dan coba lagi."*). Jika sesi/CSRF kadaluwarsa (419), berikan pesan untuk menyegarkan halaman. |
| **EC-09** | **Manipulasi mode Masuk vs Pulang atau jam dari sisi klien** | Server mengabaikan klaim mode/jam dari klien dan mengevaluasi kondisi jadwal + database saat request tiba. Jika klien mencoba memaksa payload Absen Pulang saat belum Absen Masuk (atau sebaliknya), server menolak dengan HTTP 422 dan mencatat kejadian penolakan di log aplikasi. |
| **EC-10** | **File foto bukan JPEG/JPG atau melebihi 2 MB** | Validasi server `required|image|mimes:jpeg,jpg|max:2048` menolak unggahan tidak valid (HTTP 422) dengan pesan kesalahan Bahasa Indonesia yang jelas dan aman tanpa menyimpan file ke disk privat. |

---

## 6. Kebutuhan Non-Fungsional

### 6.1 Keamanan & Privasi Data
1. **Wajib HTTPS (Secure Context):** Karena sistem menggunakan Browser Media Capture API (`navigator.mediaDevices.getUserMedia`) dan `Geolocation API` (`navigator.geolocation`), seluruh lingkungan staging dan produksi **wajib** melayani aplikasi melalui **HTTPS** (`localhost` hanya digunakan untuk pengembangan lokal).
2. **Proteksi Request & Otorisasi:** Setiap aksi pengiriman absensi wajib dilindungi token CSRF (`X-CSRF-TOKEN`), autentikasi sesi aktif, serta otorisasi peran pada controller/Livewire component.
3. **Penyimpanan Foto Privat & Otorisasi Akses:** Foto absensi disimpan pada disk privat Laravel (`local` / disk privat non-publik, **bukan** `public` disk) dan hanya disajikan melalui rute kontroler khusus yang memverifikasi bahwa peminta adalah pemilik catatan absensi atau memiliki peran **Pengawas/Admin**.
4. **Validasi Gambar Server-Side:** Setiap file yang diunggah wajib lolos validasi MIME dan ukuran server-side: `required|image|mimes:jpeg,jpg|max:2048` (format JPEG/JPG, maksimal 2 MB).
5. **Kerahasiaan Konfigurasi:** Nilai sensitif seperti `APP_KEY`, kredensial basis data, maupun konfigurasi rahasia tidak boleh dicatat ke log, respons API, maupun dokumentasi.

### 6.2 Zona Waktu & Lokalisasi
- Konfigurasi aplikasi (`config/app.php`) ditetapkan ke `'timezone' => 'Asia/Jakarta'` dan `'locale' => 'id'`.
- Format tanggal & jam di antarmuka: `now()->translatedFormat('l, d F Y')` digabung `H.i` dan sufiks ` WIB` (contoh: `Senin, 14 Desember 2026 • 07.45 WIB`).
- Penyimpanan waktu di PostgreSQL tetap menjaga ketepatan waktu zona `Asia/Jakarta` secara konsisten di seluruh modul.

### 6.3 Aksesibilitas & Pengalaman Responsif (`DESIGN.md` §5 & §11.5)
1. **Fokus Keyboard:** Setiap tombol, tautan navigasi, dan kontrol interaktif memiliki focus ring terlihat (`focus-visible:ring-3 ring-primary/40`).
2. **Semantik & Screen Reader:**
   - Stepper menggunakan daftar terurut `<ol>` dengan atribut `aria-current="step"` pada langkah aktif;
   - Tautan sidebar aktif menggunakan atribut `aria-current="page"`;
   - Frame video pratinjau kamera memiliki teks alternatif (`aria-label="Pratinjau kamera"`);
   - Perubahan state penting (`"Kamera aktif"`, `"Foto diambil"`, status GPS, pesan error) diumumkan melalui `aria-live="polite"`.
3. **Indikator Non-Warna & Kontras:** Status tidak mengandalkan warna semata (pill `Kamera aktif` menyertakan label teks; pesan galat memakai varian `danger` dengan judul & isi deskriptif). Teks petunjuk di dalam media frame menggunakan warna kontras yang memenuhi WCAG AA (`#46606F` atau `#182B3B` di atas `#D7E3EB`).
4. **Target Sentuh & Tata Letak Responsif:**
   - Tinggi tombol minimal `48px` untuk memudahkan penggunaan sentuh di ponsel lapangan;
   - `< 1024px`: kolom kanan (`Informasi petugas` & `Alur absensi`) menumpuk di bawah kartu kiri, dan sidebar berubah menjadi drawer;
   - `< 640px`: rasio media frame menjadi `3/4` (portrait selfie), dan tombol aksi melebar penuh secara vertikal dengan tombol primer di posisi atas.

### 6.4 Keandalan, Basis Data & Kinerja
1. **Basis Data Target:** **PostgreSQL** (`DB_CONNECTION=pgsql`, database `db_absensi_cleaning_service`).
2. **Integritas Transaksional:** Pencatatan absensi dan penulisan berkas foto harus menjaga konsistensi atomik (tidak ada baris absensi yang menunjuk ke file yang gagal disimpan, dan tidak ada file yatim jika transaksi PostgreSQL gagal).
3. **Kinerja:** Halaman **Absensi foto** dan **Jadwal kerja** dimuat dengan kueri terindeks (menghindari N+1 query pada daftar jadwal dan riwayat absensi multi-lokasi); proses validasi GPS + unggah foto JPEG ≤ 2 MB ditargetkan selesai dalam ≤ 3 detik pada koneksi seluler standar (4G).

---

## 7. Metrik Keberhasilan

| Kategori | Metrik Keberhasilan | Target | Metode Pengukuran |
|---|---|---|---|
| **Keabsahan Operasional** | Persentase catatan absensi (Masuk & Pulang) yang memiliki foto valid + koordinat GPS di dalam radius *geofence* lokasi klien | **100%** | Audit database PostgreSQL (tidak ada record absensi tanpa `photo_path` dan status validasi GPS valid) |
| **Keandalan Alur Lapangan** | Tingkat keberhasilan petugas menyelesaikan alur Absen Masuk/Pulang pada percobaan pertama setelah izin diberikan | **≥ 95%** | Log keberhasilan vs kegagalan pengajuan absensi |
| **Kecepatan Proses** | Waktu rata-rata penyelesaian alur dari klik `Aktifkan kamera` hingga status hari ini terbarui (di luar waktu baca panduan) | **≤ 20 detik** | Pengukuran telemetri waktu unggah & respons server |
| **Keamanan & Privasi** | Kebocoran akses langsung foto absensi tanpa otorisasi (akses URL publik / lintas petugas tanpa peran Pengawas/Admin) | **0 insiden** | Pengujian otorisasi rute privat & audit konfigurasi disk penyimpanan |
| **Kualitas Antarmuka** | Kepatuhan terhadap daftar periksa aksesibilitas (`DESIGN.md` §11.5) dan tidak adanya elemen *preview-only* mockup di produksi | **100% lolos** | Pemeriksaan kode, audit aksesibilitas keyboard/screen-reader, dan pengujian responsif |

---

## 8. Daftar Kriteria Penerimaan

Sistem dinyatakan memenuhi PRD apabila seluruh kriteria penerimaan berikut terpenuhi dan terverifikasi:

### A. Multi-Lokasi Klien & Jadwal Kerja
- **AC-01:** Pengawas/Admin dapat menambah, mengubah, dan menonaktifkan lokasi klien beserta koordinat (`latitude`, `longitude`) dan radius *geofence* (meter).
- **AC-02:** Pengawas/Admin dapat membuat master shift serta menugaskan jadwal kerja (petugas + lokasi klien + shift + tanggal) dan sistem menolak jadwal tumpang tindih untuk petugas yang sama.
- **AC-03:** Petugas dapat melihat daftar jadwal kerjanya sendiri (termasuk nama lokasi klien dan jam shift), dan tidak dapat melihat maupun mengubah jadwal petugas lain.

### B. Absensi Foto & Validasi GPS
- **AC-04:** Halaman `Absensi foto` menampilkan data autentik petugas login, tanggal & jam server dalam format WIB (`Asia/Jakarta`), jadwal kerja aktif beserta lokasi klien, dan `STATUS HARI INI` yang sesuai kondisi database (tanpa elemen *preview-only* dari mockup).
- **AC-05:** Mode `ABSEN MASUK` atau `ABSEN PULANG` ditentukan sepenuhnya oleh server; permintaan dengan mode yang tidak sesuai kondisi jadwal dan catatan absensi hari ini ditolak oleh server.
- **AC-06:** Izin kamera (`getUserMedia`) dan GPS (`Geolocation API`) baru diminta setelah petugas mengklik tombol `Aktifkan kamera` (tidak langsung muncul saat halaman dibuka).
- **AC-07:** Saat kamera aktif (`camera-live`), pratinjau video tampil dengan pill `Kamera aktif`, stepper menyorot langkah `03 Ambil & tinjau foto`, dan informasi kesiapan GPS terhadap lokasi klien ditampilkan.
- **AC-08:** Saat tombol `Ambil foto` diklik (`photo-review`), foto pratinjau ditampilkan dari hasil tangkapan `<canvas>` (JPEG), seluruh media track kamera segera dihentikan (`track.stop()`), dan stepper `03` tetap tersorot aktif.
- **AC-09:** Saat tombol `Ambil ulang` diklik, foto sementara dibuang dan stream kamera aktif kembali; saat tombol `Kembali` diklik, seluruh track kamera berhenti dengan bersih.
- **AC-10:** Saat tombol `Gunakan foto` diklik dengan GPS berada di dalam radius *geofence* lokasi klien dan file JPEG valid (≤ 2 MB), server menyimpan waktu `now()` (WIB), koordinat GPS, jarak terhitung, dan foto ke disk privat, lalu memperbarui `STATUS HARI INI` serta `Riwayat absensi`.

### C. Penanganan *Edge Cases* & Keamanan
- **AC-11:** Jika izin kamera ditolak atau kamera tidak ditemukan/sedang dipakai aplikasi lain, sistem menampilkan pesan error varian `danger` yang jelas tanpa error JavaScript tak tertangani.
- **AC-12:** Jika izin GPS ditolak atau koordinat gagal diperoleh, absensi tidak dapat dikirim dan banner `danger` memandu petugas untuk mengaktifkan lokasi lalu mencoba ulang.
- **AC-13:** Jika koordinat GPS berada di luar radius *geofence* lokasi klien, server menolak absensi (HTTP 422), menampilkan informasi jarak terhadap batas radius, dan tidak menyimpan record absensi maupun file foto.
- **AC-14:** Jika petugas berada di luar jendela waktu shift atau sudah melakukan Absen Masuk dan Absen Pulang untuk jadwal terkait, sistem memblokir pengiriman ulang serta menolak duplikasi di server/PostgreSQL.
- **AC-15:** Jika unggah foto gagal karena gangguan jaringan/server, foto pratinjau tetap dipertahankan agar petugas dapat mencoba mengirim ulang tanpa mengulang dari awal (kecuali memilih `Ambil ulang`).
- **AC-16:** Server menolak berkas selain `jpeg`/`jpg` atau berukuran > `2048 KB` (`required|image|mimes:jpeg,jpg|max:2048`).
- **AC-17:** File foto tersimpan di disk privat dan tidak dapat diakses secara langsung melalui URL publik; pengaksesan oleh petugas lain yang bukan pemilik maupun pengguna tanpa autentikasi menghasilkan HTTP 403/401, sedangkan pemilik dan Pengawas/Admin dapat mengaksesnya.

### D. Riwayat, Lokalisasi & Aksesibilitas
- **AC-18:** Pengawas/Admin dapat memantau riwayat absensi lintas petugas dan lintas lokasi klien dengan filter tanggal, lokasi klien, petugas, dan status kehadiran, serta melihat detail foto dan jarak GPS.
- **AC-19:** Seluruh stempel waktu tercatat dan ditampilkan dalam zona waktu `Asia/Jakarta` (WIB) dan locale `id`.
- **AC-20:** Seluruh tombol dan tautan memiliki focus ring keyboard yang terlihat, stepper memakai `<ol>` dengan `aria-current="step"`, tautan navigasi aktif memakai `aria-current="page"`, perubahan status kamera/foto diumumkan via `aria-live="polite"`, tinggi tombol ≥ 48px, dan tata letak responsif berfungsi baik pada breakpoint `< 1024px` dan `< 640px`.
