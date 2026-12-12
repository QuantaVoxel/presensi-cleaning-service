# DESIGN.md — Absensi Foto (Malaka Mitra Global)

Design reference extracted from three screens of the **Absensi foto** (photo attendance) flow in `docs/ui-reference/`:
- `docs/ui-reference/Absensi foto – izin kamera – v2.png`
- `docs/ui-reference/Absensi foto – kamera aktif – v2.png`
- `docs/ui-reference/Absensi foto – v2.png`

Colors, borders and spacing were sampled from the PNGs at their native size (**1728 × 1117 px**, treated as 1×).
Font sizes and radii are measured estimates, so confirm them against the Figma source if you have it.

Target stack: **Laravel 13 · Livewire 4 · Blade · Tailwind CSS v4 (`vite-plus`) · PostgreSQL (`db_absensi_cleaning_service`)**. UI copy is Indonesian (`id`), timezone `Asia/Jakarta` (WIB).

---

## 1. Product context

| | |
|---|---|
| Product | Sistem Informasi — Absensi & Monitoring (`absensi-cleaning-service`) |
| Company | PT Malaka Mitra Global |
| User roles | **Petugas** (field/shift staff) & **Pengawas/Admin** (`users.role`: `petugas`, `pengawas`, `admin`) |
| Job of this screen | Record attendance (**Absen Masuk** & **Absen Pulang**) against an active **Jadwal Kerja** at an assigned **lokasi klien** by taking a live photo with the device camera and mandatory **GPS geofence validation** |
| Operational scope | Multi-location client placements (`client_locations`), shift-based schedules (`shifts`, `work_schedules`), live camera + GPS capture, and private attendance history monitoring |
| Tone | Calm, administrative, plain Indonesian, sentence case, instructions that say exactly what to do |

---

## 2. Screens / states

All three **Absensi foto** capture states share one shell (sidebar + header + stepper + two-column body) and differ inside the left "Dokumentasi kehadiran" card and the stepper. The server dynamically sets the card mode badge (`ABSEN MASUK` or `ABSEN PULANG`), the active **Jadwal Kerja** + **lokasi klien** placement, and **STATUS HARI INI** based on `now('Asia/Jakarta')` and existing records in PostgreSQL.

| # | State | Stepper | Frame content | Info banner | Secondary / Primary |
|---|---|---|---|---|---|
| 1 | `camera-permission` | Step 02 active *(or Step 01 if selecting among multiple non-overlapping shifts today)* | Camera icon, "Aktifkan kamera perangkat", helper text, hint | **Izin kamera diperlukan** *(switches to `danger` banner if camera/GPS permission is denied or out of shift window)* | Kembali / **Aktifkan kamera** |
| 2 | `camera-live` | Step 03 active | Live video, "Kamera aktif" badge, live GPS geofence readiness indicator | **Siap mengambil foto** *(with GPS distance/radius status or `danger` warning if outside geofence)* | Kembali / **Ambil foto** |
| 3 | `photo-review` | *(mock shows no step highlighted; production keeps Step 03 active, see §10)* | Captured photo (mock shows avatar placeholder) + GPS coordinates/radius indicator | **Pastikan foto terlihat jelas** *(or `danger` banner on geofence/upload error)* | Ambil ulang / **Gunakan foto** |

Flow: `Pilih absensi (Jadwal Kerja & mode server) → Aktifkan kamera & izin GPS → Ambil & tinjau foto`.
State 3 is the second half of step 03. When a **Petugas** has multiple non-overlapping active schedules on the same day across client locations, Step 01 lets them choose the matching schedule before activating the camera; otherwise the single active schedule is pre-selected by the server.

Related application screens in the same shell (see §6.1): **Beranda** (role-tailored summary), **Jadwal kerja** (personal schedule list for Petugas; shift & multi-location schedule assignment for Pengawas/Admin), **Riwayat absensi** (personal attendance log for Petugas; cross-location monitoring, GPS distance audit, and authorized private photo preview for Pengawas/Admin), plus Pengawas/Admin management views for **Lokasi Klien** and **Master Shift**.

---

## 3. Color tokens

| Token | Hex | Used for |
|---|---|---|
| `page` | `#F6F9FC` | App/page background |
| `surface` | `#FFFFFF` | Sidebar, cards, secondary button |
| `border` | `#DCE6EC` | 1px card borders, divider under brand, secondary button border |
| `tint` | `#E6F2F9` | Stepper bar, active nav item, info banner, status box |
| `media` | `#D7E3EB` | Camera / photo frame background |
| `media-icon` | `#8BA4B3` | Avatar silhouette placeholder |
| `brand` | `#145581` | Brand name, links, uppercase badges, tinted-box text, active nav, stepper text, panel titles inside the frame |
| `primary` | `#226ADD` | Primary button fill only |
| `ink` | `#182B3B` | Headings, field values, body text on white |
| `muted` | `#536A7A` | Subtitles, nav text, field labels, hints, footnotes |
| `success` | `#167154` | "Kamera aktif" dot + text |

**Contrast (computed):**

| Pair | Ratio | Note |
|---|---|---|
| `ink` on `surface` | 14.5 : 1 | Pass |
| `brand` on `surface` | 7.9 : 1 | Pass |
| `brand` on `tint` | 7.0 : 1 | Pass |
| white on `primary` | 5.0 : 1 | Pass |
| `success` on `surface` | 6.0 : 1 | Pass |
| `muted` on `page` | 5.4 : 1 | Pass |
| `muted` on `media` | **4.3 : 1** | Slightly under AA for small text; see §10 |

**Proposed (not in the mockups; required before shipping):**

| Token | Hex | Use |
|---|---|---|
| `primary-hover` | `#1D5BC0` | Primary button hover |
| `primary-active` | `#194FA6` | Primary button pressed |
| `danger` | `#B42318` | Error banner title/accent: camera/GPS permission denied, out-of-radius geofence, low GPS accuracy, outside shift window, upload failed |
| `danger-tint` | `#FDECEA` | Error banner background |
| `focus-ring` | `#226ADD` @ 40% | 3px focus ring |

---

## 4. Typography

Family: **Inter** (sans-serif). Fallback: `ui-sans-serif, system-ui, sans-serif`.
Weights: 400 / 500 / 600.

| Role | Size | Weight | Color | Example |
|---|---|---|---|---|
| Page title (H1) | 32px | 600 | `ink` | Absensi foto |
| Card / panel title | 20px | 500 | `ink` | Dokumentasi kehadiran, Informasi petugas |
| Brand name | 16px | 600, uppercase | `brand` | MALAKA MITRA GLOBAL |
| Brand sub / breadcrumb / eyebrow | 12px | 400, uppercase | `muted` | ABSENSI & MONITORING |
| Body / helper | 14px | 400 | `ink` or `muted` | Aktifkan kamera untuk mengambil foto dokumentasi. |
| Nav item | 14px | 400 (active: 500) | `muted` (active: `brand`) | Jadwal kerja |
| Field label | 11–12px | 400, uppercase, +tracking | `muted` | NAMA PETUGAS, LOKASI KLIEN |
| Field value | 16px | 600 | `ink` | Senin, 14 Desember 2026 • 07.45 WIB |
| Mode badge | 12px | 500, uppercase | `brand` | ABSEN MASUK / ABSEN PULANG |
| Banner title | 14px | 500 | `brand` | Izin kamera diperlukan |
| Banner body | 14px | 400 | `ink` | Izinkan akses pada peramban… |
| Frame title | 16px | 600 | `brand` | Aktifkan kamera perangkat |
| Frame hint | 13–14px | 400 | `muted` | Pilih "Aktifkan kamera"… |
| Button label | 14px | 600 | white / `brand` | Aktifkan kamera |
| Stepper (inactive) | 14px | 400 | `brand` | 01 Pilih absensi |
| Stepper (active) | 16px | 600 | `brand` | 02 Aktifkan kamera |
| Footnote | 12px | 400 | `muted` | Tampilan contoh • … |

Separator between related values is a bullet ` • ` (e.g. "Shift pagi • 08.00 – 16.00", "PT Malaka Mitra Global • Petugas").

---

## 5. Layout

```
┌────────────┬──────────────────────────────────────────────────────────┐
│ SIDEBAR    │ breadcrumb                       PT Malaka Mitra • Petugas│
│ 280px      │ H1 + subtitle                                            │
│ white      │ ┌──────────────────────────────────────────────────────┐ │
│            │ │ STEPPER  01 Pilih → 02 Aktifkan → 03 Ambil & tinjau  │ │
│ brand      │ └──────────────────────────────────────────────────────┘ │
│ ─────      │ ┌───────────────────────────┐ ┌────────────────────────┐ │
│ nav items  │ │ Dokumentasi kehadiran     │ │ Informasi petugas      │ │
│            │ │  [ media frame ~2:1 ]     │ │  nama / tanggal /      │ │
│            │ │  [ gps + info banner ]    │ │  lokasi klien / jadwal │ │
│            │ │  [Secondary] [Primary]    │ │  [ status hari ini ]   │ │
│            │ │                           │ ├────────────────────────┤ │
│            │ │                           │ │ Alur absensi (1·2·3)   │ │
│            │ └───────────────────────────┘ └────────────────────────┘ │
│            │ footnote (preview-only)                                  │
└────────────┴──────────────────────────────────────────────────────────┘
```

| Element | Measurement (at 1728 px) |
|---|---|
| Sidebar | 280px wide, white, padding 24px, no right border (separated by page color) |
| Sidebar divider | 1px `border`, below brand block (y ≈ 100), 24px inset each side |
| Nav item | 48px tall, 8px gap between items (56px pitch), 12px left padding, radius 8 |
| Main content padding | 48px left/right |
| Breadcrumb | y ≈ 40 |
| H1 | y ≈ 84–107; subtitle ≈ 8px below |
| Stepper bar | full content width, 56px tall, square corners, `tint`, 24px gap to cards |
| Body grid | 2 columns ≈ **1.3fr / 1fr** (754px / 574px), gap ≈ 24px |
| Card | `surface`, 1px `border`, radius ≈ 8px, padding 24px, **no shadow** |
| Left card internals | header row → helper text → 16px → frame (704×342, ≈2:1) → 16px → banner (76px) → 16px → buttons (48px) |
| Right column | Informasi petugas card, then Alur absensi card, ~22–24px apart |
| Footnote | Below the cards, ~32px gap |

**Alignment:** all text left-aligned, except the empty/placeholder content inside the media frame, which is centered both ways.

### Responsive suggestions (not shown in mockups)

* `< 1024px`: stack the right column under the left card; sidebar becomes a drawer.
* `< 640px`: frame becomes `aspect-ratio: 3/4` (portrait selfie), buttons go full-width and stacked, primary on top.

---

## 6. Components

### 6.1 Sidebar nav
Items: Beranda · Jadwal kerja · **Absensi foto** · Riwayat absensi · Penilaian kinerja · Laporan · Pengaturan.
Default: `muted` text, transparent. Active: `tint` background, `brand` text, weight 500, with `aria-current="page"`. No icons.
* **Phase scope alignment (`PRD.md` §1.4 & §3):** `Beranda`, `Jadwal kerja`, `Absensi foto`, and `Riwayat absensi` are active Phase-1 modules (Pengawas/Admin also access multi-lokasi klien, master shift, and jadwal management within/alongside these routes). `Penilaian kinerja`, `Laporan`, and `Pengaturan` remain in the shell as future-phase placeholders and must be marked unavailable or restricted rather than showing fake data.

### 6.2 Stepper bar
Flat `tint` strip, fixed height `56px` (`h-14`) to avoid layout shift, three steps with `→` between them. Each step is `NN Label` (`01 Pilih absensi`, `02 Aktifkan kamera`, `03 Ambil & tinjau foto`). The active step is larger and bolder (16px / 600); the others are 14px / 400. All are `brand`. Rendered as `<ol>` with `aria-current="step"` on the active item.

### 6.3 Card
White, 1px `border`, radius 8, padding 24. Title 20px / 500. Optional right-aligned mode badge (`ABSEN MASUK` or `ABSEN PULANG`, server-determined from the active `work_schedule` and `attendances` state).

### 6.4 Media frame
`media` background, radius **16px**, fills card width, ~2:1.
* **Permission state:** 40px outline camera icon (`ink`), then title (`brand`, 16/600), body (`ink` 14), hint (`#46606F` / `ink`, 13–14px — see §10 contrast fix), centered. Clicking **Aktifkan kamera** triggers both `getUserMedia` and high-accuracy `Geolocation API` permission.
* **Live state:** `<video>` with `object-fit: cover`, mirrored (selfie view). Overlay badges: top-left status pill (`Kamera aktif`), bottom-left preview-only pill (remove in production). Below/inside the banner area, display live GPS geofence readiness (target client location, measured distance vs allowed `radius_meters`, and GPS accuracy in meters) plus a **Perbarui lokasi** action when needed.
* **Review state:** `<img>` of the captured JPEG photo (`canvas.toBlob(..., 'image/jpeg', 0.85)`). The mockup uses an avatar silhouette (`media-icon`) as a stand-in. Retains GPS coordinates & accuracy status for submission and allows **Perbarui lokasi** if the officer moved into the geofence radius.

### 6.5 Overlay pill
White background, fully rounded, 12px text, ~8×12px padding, 16px inset from frame edges.
* Status: 8px `success` dot + "Kamera aktif" in `success`.
* Preview-only: uppercase `brand` text (see §9).

### 6.6 Info banner
Full card width, **square corners**, padding 16px. Title 14/500, body 14/400, 4px between them.
* **`info` variant (default in mockup):** `tint` (`#E6F2F9`) background, title in `brand`, body in `ink`. Informational guidance & GPS readiness status (no border).
* **`danger` variant (required for production):** `danger-tint` (`#FDECEA`) background, title in `danger` (`#B42318`), body in `ink` (1px `danger`/30% subtle border optional). Used for camera/GPS permission denied, device unavailable, insecure context, out-of-radius geofence, low GPS accuracy, outside shift window, and upload failure.

### 6.7 Buttons
Both 48px tall, radius 8, 14px / 600. Row gap 12px, left-aligned (not full-width).

| Variant | Width | Fill | Border | Text |
|---|---|---|---|---|
| Secondary | ~180px | `surface` | 1px `border` | `brand` |
| Primary | ~200px | `primary` | none | white |

Secondary sits **left**, primary **right**. Primary is always the forward action. When GPS needs refreshing without retaking a photo (e.g., `EC-03` / `EC-04`), expose a compact secondary action **Perbarui lokasi** (`surface`, 1px `border`, `brand`, min 44–48px touch target).

### 6.8 Field (label + value)
Uppercase `muted` label (11–12px) over a 16/600 `ink` value. 60px pitch.
On the **Informasi petugas** card, include:
1. `NAMA PETUGAS` — authenticated user name (`auth()->user()->name`)
2. `TANGGAL & JAM` — authoritative server WIB clock (`Senin, 14 Desember 2026 • 07.45 WIB`)
3. `LOKASI KLIEN` — assigned client location name & address/geofence radius (e.g., `Menara Sudirman Lt. 1–5 • Radius 100 m`)
4. `JADWAL KERJA` — shift name & hours (`Shift pagi • 08.00 – 16.00`)

### 6.9 Status box ("STATUS HARI INI")
`tint` background, square corners, padding 16px. Label 11–12px uppercase `brand`; value 14/500 `brand` (or `danger` when blocked/outside window if paired with an explanation).
Server-computed dynamic values:
* *Belum absen masuk* (ready for `ABSEN MASUK`)
* *Sudah absen masuk • HH.MM WIB* (waiting for check-out window, or ready for `ABSEN PULANG`)
* *Sudah absen pulang • HH.MM WIB* (both check-in and check-out completed; capture locked)
* *Tidak ada jadwal kerja aktif hari ini* / *Di luar jendela waktu absen* (capture locked)

### 6.10 Numbered list ("Alur absensi")
Plain `1 2 3` numerals, 14px `ink`, 32px pitch, followed by a `muted` note.
Updated copy covers selecting `Absen Masuk` or `Absen Pulang` per **Jadwal Kerja** & **lokasi klien**, granting **kamera dan lokasi GPS** access, and capturing/reviewing the photo.

---

## 7. Interaction & state rules

| Trigger | Result |
|---|---|
| Open page | Server evaluates `now('Asia/Jakarta')`, active `work_schedules`, and existing `attendances` to set mode (`ABSEN MASUK` / `ABSEN PULANG` / locked) and `STATUS HARI INI`. State 1 (`camera-permission`) renders. **Neither camera nor GPS permission is requested on load.** If no active schedule or outside shift window, **Aktifkan kamera** is disabled/hidden with a clear reason. |
| Select schedule (Step 01) | When a Petugas has multiple non-overlapping active schedules today, switching the selected schedule updates **LOKASI KLIEN**, **JADWAL KERJA**, mode badge, and **STATUS HARI INI** via Livewire (`AttendanceCapturePage`). |
| Click **Aktifkan kamera** | Verify `window.isSecureContext`; request `getUserMedia` and `navigator.geolocation.getCurrentPosition({ enableHighAccuracy: true, timeout: 15000, maximumAge: 0 })`. On grant of both → State 2 (`camera-live`), stepper moves to `03 Ambil & tinjau foto`, and GPS readiness (distance vs client radius) displays. If camera or GPS is denied/unavailable → remain in State 1 with a `danger` banner. |
| Click **Perbarui lokasi** | Re-runs `getCurrentPosition` (`maximumAge: 0`) to refresh `latitude`, `longitude`, `accuracy_meters`, and client geofence status without reloading the page or discarding a captured photo in State 3. |
| Click **Ambil foto** | Capture `<video>` to `<canvas>` → `image/jpeg` (`0.85`) → State 3 (`photo-review`), keep stepper `03` highlighted, and **immediately stop all camera media tracks** (`stream.getTracks().forEach(t => t.stop())`). |
| Click **Ambil ulang** | Discard captured photo blob/Object URL, restart camera stream → State 2 (`camera-live`). |
| Click **Gunakan foto** | Disable button + show loading state; submit `FormData` (`photo`, `work_schedule_id`, `latitude`, `longitude`, `accuracy_meters`) with `X-CSRF-TOKEN` to `POST /absensi-foto`. On success: refresh `STATUS HARI INI` via Livewire event (`attendance-recorded`). On failure (geofence/network/validation): keep captured photo in State 3 memory so Petugas can fix location or retry without retaking. |
| Click **Kembali** | Return to the previous page, or State 1 when in State 2/3. Always stop all media tracks (`track.stop()`), also on `pagehide` / `beforeunload` / Livewire navigation. |

**Required error & edge-case states (aligned with `PRD.md` §5.2 `EC-01`–`EC-10` and `ARCHITECTURE.md` §6.4):**
* **Camera permission denied** (`NotAllowedError` / `PermissionDeniedError`): remain in `camera-permission`, show `danger` banner guiding browser permission reset.
* **No camera / camera busy / constraint error** (`NotFoundError`, `NotReadableError`, `OverconstrainedError`): stop any partial track, show specific `danger` banner with retry action.
* **Insecure context** (`!window.isSecureContext`): block camera/GPS activation, show `danger` banner stating HTTPS is required.
* **GPS permission denied / location unavailable / GPS timeout** (`PERMISSION_DENIED`, `POSITION_UNAVAILABLE`, `TIMEOUT`): mandatory GPS validation blocks submission; show `danger` banner + **Perbarui lokasi** / **Aktifkan kamera** retry.
* **Outside client geofence radius** (`distance_meters > radius_meters`): show pre-submit distance warning; server rejects with HTTP 422 (`Lokasi Anda berada di luar radius lokasi klien ([jarak] m dari batas [radius] m).`) without saving photo or DB row; keep photo in `photo-review` for retry after moving inside radius.
* **Low GPS accuracy / invalid coordinates** (`EC-05`): reject invalid coords or poor accuracy above threshold with `danger` banner asking Petugas to move to a clearer GPS signal spot and tap **Perbarui lokasi**.
* **Outside shift window / no active schedule** (`EC-06`): lock capture on Step 01, or reject HTTP 422 if window expired before submit and sync `STATUS HARI INI`.
* **Already checked in / checked out / duplicate submit** (`EC-07`): lock submit button; PostgreSQL `lockForUpdate()` + `UNIQUE (work_schedule_id, mode)` rejects duplicates (HTTP 409/422) and syncs UI status.
* **Upload failed / network error (5xx) / expired session or CSRF (419/401)** (`EC-08`): re-enable **Gunakan foto**, **retain captured photo in `photo-review`**, show `danger` banner with retry or reload prompt.
* **Invalid file type or > 2 MB** (`EC-10`): server `StoreAttendanceRequest` rejects HTTP 422 with clear Indonesian message without writing to disk.

---

## 8. Copy (Indonesian, verbatim)

Put these in `lang/id/absensi.php` instead of hard-coding them in Blade.

| Key | Text |
|---|---|
| `title` | Absensi foto |
| `subtitle` | Dokumentasikan kehadiran menggunakan kamera perangkat. |
| `steps.1 / 2 / 3` | Pilih absensi / Aktifkan kamera / Ambil & tinjau foto |
| `card.title` | Dokumentasi kehadiran |
| `mode.in` | ABSEN MASUK |
| `mode.out` | ABSEN PULANG |
| `permission.helper` | Aktifkan kamera untuk mengambil foto dokumentasi. |
| `permission.title` | Aktifkan kamera perangkat |
| `permission.body` | Kamera dan lokasi GPS akan digunakan untuk memvalidasi absensi. |
| `permission.hint` | Pilih "Aktifkan kamera", lalu izinkan akses kamera dan lokasi di peramban. |
| `permission.banner_title` | Izin kamera dan lokasi diperlukan |
| `permission.banner_body` | Izinkan akses kamera dan lokasi GPS pada peramban untuk melanjutkan absensi. |
| `live.helper` | Posisikan wajah di tengah, lalu ambil foto dokumentasi. |
| `live.badge` | Kamera aktif |
| `live.banner_title` | Siap mengambil foto |
| `live.banner_body` | Pastikan wajah terlihat jelas, pencahayaan cukup, dan posisi berada di dalam radius lokasi klien. |
| `review.helper` | Tinjau foto sebelum melanjutkan absensi. |
| `review.banner_title` | Pastikan foto terlihat jelas |
| `review.banner_body` | Gunakan pencahayaan yang cukup dan pastikan wajah terlihat sebelum mengirim absensi. |
| `btn.back` | Kembali |
| `btn.enable` | Aktifkan kamera |
| `btn.capture` | Ambil foto |
| `btn.retake` | Ambil ulang |
| `btn.use` | Gunakan foto |
| `btn.refresh_location` | Perbarui lokasi |
| `officer.title` | Informasi petugas |
| `officer.name` / `datetime` / `location` / `schedule` | NAMA PETUGAS / TANGGAL & JAM / LOKASI KLIEN / JADWAL KERJA |
| `status.label` | STATUS HARI INI |
| `status.none` | Belum absen masuk |
| `status.checked_in` | Sudah absen masuk • :time WIB |
| `status.checked_out` | Sudah absen pulang • :time WIB |
| `status.no_schedule` | Tidak ada jadwal kerja aktif hari ini |
| `status.outside_window` | Di luar jendela waktu absen |
| `gps.ready` | Lokasi terverifikasi (:distance m dari batas :radius m) |
| `gps.out_of_radius` | Lokasi Anda berada di luar radius lokasi klien (:distance m dari batas :radius m). |
| `gps.denied` | Izin lokasi GPS diperlukan untuk validasi kehadiran di lokasi klien. |
| `flow.title` | Alur absensi |
| `flow.1` | Pilih Absen Masuk atau Absen Pulang sesuai jadwal kerja dan lokasi klien. |
| `flow.2` | Izinkan akses kamera dan lokasi GPS pada perangkat. |
| `flow.3` | Ambil foto, lalu periksa pratinjau dan status GPS sebelum mengirim. |
| `flow.note` | Jika foto belum sesuai, pilih Ambil ulang. |

Voice rules seen in the copy: sentence case, imperative verbs for actions ("Ambil foto", "Gunakan foto"), the same noun for the same thing throughout, and a hint line that says what happens next.

---

## 9. Preview-only elements (remove in production)

These exist to label the mockup and should **not** ship:

* "Contoh data untuk pratinjau desain" (Informasi petugas card)
* "SIMULASI TAMPILAN KAMERA" pill on the live frame
* "SIMULASI PRATINJAU FOTO" and "Foto asli ditampilkan setelah pengambilan" in the review frame
* Footnotes: "Tampilan contoh • Nama, jadwal, tanggal dan jam bersifat ilustratif." (and variants)
* Placeholder "Nama petugas" and the fixed date/time/schedule/location, which come from `auth()->user()`, the server WIB clock, active `WorkSchedule` + `ClientLocation` in PostgreSQL, and live `Geolocation API` status

---

## 10. Inconsistencies & recommendations

1. **Stepper in State 3 has no active step.** States 1 and 2 highlight the current step, but the review screen does not. Highlight **03** here too.
2. **Layout shift.** The active step label is larger, so the stepper is ~4px taller when a step is highlighted; in State 3 the whole page sits 4px higher. Give the bar a fixed `h-14` so the layout is stable.
3. **Step 03 covers two screens** (live + review). Keep it as one step, or add a sub-label such as "Tinjau" for State 3.
4. **Low contrast hint.** `muted` on `media` is 4.3 : 1. Use `#46606F` (or `ink`) for text inside the frame.
5. **Banner meaning.** Info banners are all the same `tint` style. For errors (permission denied, upload failed) add the `danger` variant so errors are not styled like helpful tips.
6. **Left card bottom padding** is ~46px versus 24px elsewhere. Treat it as `min-height` matching the right column, not as extra padding.
7. **Nav has no icons**, so the active state relies on color and background only. That is fine, but add `aria-current="page"` to the active link.

---

## 11. Laravel 13 implementation notes

### 11.1 Tailwind tokens (`resources/css/app.css`)

```css
@import "tailwindcss";

@theme {
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;

  --color-page: #f6f9fc;
  --color-surface: #ffffff;
  --color-line: #dce6ec;
  --color-tint: #e6f2f9;
  --color-media: #d7e3eb;
  --color-media-icon: #8ba4b3;
  --color-brand: #145581;
  --color-primary: #226add;
  --color-primary-hover: #1d5bc0;
  --color-ink: #182b3b;
  --color-muted: #536a7a;
  --color-success: #167154;
  --color-danger: #b42318;
  --color-danger-tint: #fdecea;

  --radius-card: 0.5rem;   /* 8px  */
  --radius-media: 1rem;    /* 16px */
}
```

Usage: `bg-page text-ink`, `border border-line rounded-card`, `bg-tint text-brand`, `bg-primary hover:bg-primary-hover text-white`.

### 11.2 Suggested Blade components (`resources/views/components`)

```
layouts/app.blade.php          sidebar + header + slot
sidebar.blade.php              nav, active via request()->routeIs()
stepper.blade.php              props: current (1|2|3)
card.blade.php                 props: title, badge
alert.blade.php                props: variant (info|danger), title
button.blade.php               props: variant (primary|secondary)
field.blade.php               props: label (value in slot)
attendance/camera-frame.blade.php   states: permission | live | review
```

Livewire 4 page components (`app/Livewire/`): `HomeDashboard`, `WorkScheduleManager`, `AttendanceCapturePage` (manages schedule context, server mode badge, `Informasi petugas`, and `STATUS HARI INI`, refreshing on `attendance-recorded`), `AttendanceHistoryIndex`, `ClientLocationManager`, and `ShiftManager`.

### 11.3 Page structure

```blade
<x-layouts.app>
  <x-stepper :current="$step" />
  <div class="grid gap-6 lg:grid-cols-[1.3fr_1fr]">
    <x-card :title="__('absensi.card.title')" :badge="$modeLabel">
      <x-attendance.camera-frame />   {{-- resources/js/attendance-capture.js + Alpine drives the 3 states & GPS --}}
    </x-card>
    <div class="space-y-6">
      <x-card :title="__('absensi.officer.title')">
        {{-- NAMA PETUGAS, TANGGAL & JAM (WIB), LOKASI KLIEN, JADWAL KERJA + STATUS HARI INI --}}
      </x-card>
      <x-card :title="__('absensi.flow.title')">…</x-card>
    </div>
  </div>
</x-layouts.app>
```

### 11.4 Behaviour & backend

Aligned with [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/DATABASE-SCHEME.md](docs/DATABASE-SCHEME.md):

* **Database (`PostgreSQL`):** `DB_CONNECTION=pgsql`, database `db_absensi_cleaning_service`. Core domain tables: `users` (`role IN ('petugas', 'pengawas', 'admin')`, `is_active`), `client_locations` (`latitude NUMERIC(10,7)`, `longitude NUMERIC(10,7)`, `radius_meters` default `100`, range `10`–`5000`), `shifts` (`is_overnight`, check-in/check-out windows & tolerances), `work_schedules` (partial unique index `uq_work_schedules_user_date_shift_active`), and `attendances` (separate event rows for `mode IN ('check_in', 'check_out')` with `UNIQUE (work_schedule_id, mode)`, `recorded_at TIMESTAMPTZ`, `geofence_status`, `photo_disk = 'local'`, and **no `SoftDeletes`**).
* **Secure context & browser capture (`resources/js/attendance-capture.js`):** Both `getUserMedia` (`{ video: { facingMode: "user" }, audio: false }`) and `Geolocation API` (`enableHighAccuracy: true, timeout: 15000, maximumAge: 0`) require HTTPS (or `localhost` in dev). Capture via `<canvas>` → `canvas.toBlob(cb, "image/jpeg", 0.85)`; always call `stream.getTracks().forEach(t => t.stop())` on capture, retake, leave, `pagehide`/`beforeunload`, and success.
* **Form submission & request validation (`AttendanceSubmissionController` + `StoreAttendanceRequest`):** Submit to `POST /absensi-foto` using `FormData` + `X-CSRF-TOKEN` (`photo`, `work_schedule_id`, `latitude`, `longitude`, `accuracy_meters`). Validate server-side: `photo` (`required|image|mimes:jpeg,jpg|max:2048`), `latitude` (`required|numeric|between:-90,90`), `longitude` (`required|numeric|between:-180,180`), `accuracy_meters` (`nullable|numeric|min:0|max:100000`), and `work_schedule_id` (`required|integer|exists:work_schedules,id`).
* **Mandatory GPS validation (`App\Services\GeofenceService`):** Server loads `ClientLocation` directly from the authenticated officer's `WorkSchedule` in PostgreSQL (never trusting client coordinates/radius claims) and computes **Haversine** distance ($R = 6{,}371{,}000\text{ m}$). Rejects `distance_meters > radius_meters` or unacceptable `accuracy_meters` with **HTTP 422** before writing any file or attendance row.
* **Authoritative server clock, mode & atomic persistence (`App\Services\AttendanceService`):** Never trust the client clock or client mode claim. Set `'timezone' => 'Asia/Jakarta'` and `'locale' => 'id'` in `config/app.php`; use `CarbonImmutable::now('Asia/Jakarta')` and format with `translatedFormat('l, d F Y')` + `H.i` + `" WIB"`. `AttendanceService` resolves active `WorkSchedule` (including `is_overnight` shifts spanning `work_date - 1 day`), gates `ABSEN MASUK` (`check_in`, computing `on_time` / `late` + `late_minutes`) vs `ABSEN PULANG` (`check_out`, requiring existing `check_in`, computing `on_time` / `early_leave` + `early_leave_minutes`), locks `WorkSchedule` with `lockForUpdate()` inside `DB::transaction()`, writes the JPEG to private disk `local`, and deletes the file in a compensating `catch` block (`Storage::disk('local')->delete($storedPath)`) if the PostgreSQL transaction fails.
* **Schedule conflict prevention (`App\Services\ScheduleService`):** Validates anti-overlap across `work_date - 1`, `work_date`, and `work_date + 1` (covering overnight shifts) before assigning multi-location shifts.
* **Private photo storage & authorized delivery (`AttendancePhotoController` + `AttendancePolicy`):** Store photos on private disk `local` (`storage/app/private/attendances/{YYYY}/{MM}/{DD}/schedule-{id}-{mode}-{uuid}.jpg`), never `public`. Serve exclusively via `GET /absensi/foto/{attendance}` protected by `auth`, `active`, and `AttendancePolicy::viewPhoto` (owner or `pengawas`/`admin`), with `Cache-Control: private, no-store, max-age=0` and `X-Content-Type-Options: nosniff`.

### 11.5 Accessibility checklist

* Visible keyboard focus ring (`focus-visible:ring-3 ring-primary/40`) on every button and link.
* The live-video frame needs a text alternative, e.g. `aria-label="Pratinjau kamera"`; announce state changes (`"Kamera aktif"`, `"Foto diambil"`, GPS readiness updates, and `danger` errors) with `aria-live="polite"`.
* Stepper: `<ol>` with `aria-current="step"` on the active item; active sidebar link uses `aria-current="page"`.
* Don't rely on color alone for `"Kamera aktif"`, GPS status, or error banners; text labels and descriptive titles cover every state.
* Buttons have ≥ 48px height, which is good for touch.

---

## 12. Reference documents (`docs/`)

All system specifications and diagrams live in `docs/` and govern implementation alongside this design guide:

| Document | Scope |
|---|---|
| [docs/PRD.md](docs/PRD.md) | Product requirements (`FR-01`–`FR-04`), user roles (`Petugas`, `Pengawas/Admin`), business rules (`AB-01`–`AB-07`), edge cases (`EC-01`–`EC-10`), and acceptance criteria (`AC-01`–`AC-20`) |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Laravel 13 + Livewire 4 architecture, `AttendanceService`, `GeofenceService`, `ScheduleService`, `FormData` upload flow, private disk `local`, and security controls |
| [docs/DATABASE-SCHEME.md](docs/DATABASE-SCHEME.md) | PostgreSQL (`db_absensi_cleaning_service`) schema, 5 domain tables + 7 Laravel tables, DDL, constraints, indexes, and SoftDeletes policy |
| [docs/USE-CASE-DIAGRAM.md](docs/USE-CASE-DIAGRAM.md) | Mermaid Use Case diagram (`UC-01`–`UC-08`), actors, and role authorization matrix |
| [docs/DATABASE-DIAGRAM.md](docs/DATABASE-DIAGRAM.md) | Mermaid ERD for core domain tables and full Laravel infrastructure tables |
| [docs/SQUENCE-DIAGRAM.md](docs/SQUENCE-DIAGRAM.md) | Mermaid Sequence diagrams covering page load, camera + GPS capture, failure recovery, schedule/location management, and private photo access |
| [docs/DIAGRAM-ACTIVITY.md](docs/DIAGRAM-ACTIVITY.md) | Mermaid Activity diagrams with 3 swimlanes (*User*, *Browser*, *Laravel & PostgreSQL*) for field attendance and supervisor management |
| [docs/ui-reference/](docs/ui-reference/) | Original high-resolution PNG mockups (`Absensi foto – izin kamera – v2.png`, `Absensi foto – kamera aktif – v2.png`, `Absensi foto – v2.png`) |
