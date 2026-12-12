# Indeks Dokumentasi — Absensi & Monitoring (PT Malaka Mitra Global)

Baca dokumen **sesuai cakupan tugas** saja (jangan memuat seluruh `docs/` sekaligus):

| Kebutuhan Tugas | Dokumen Acuan | Isi Ringkas |
|---|---|---|
| **UI, CSS/Tailwind, Blade, Copy ID, JS Kamera** | [../DESIGN.md](../DESIGN.md) | Token warna, tipografi, tata letak shell, 3 state kamera (`camera-permission`, `camera-live`, `photo-review`), teks verbatim `lang/id/absensi.php`, dan aksesibilitas. |
| **Backend Laravel, Service, Policy, Upload** | [ARCHITECTURE.md](ARCHITECTURE.md) | Struktur target `app/` (belum dibuat), alur `FormData` + Haversine + transaksi atomik disk `local`, RBAC, keamanan, dan strategi tes Pest. |
| **Migrasi PostgreSQL, Model, Query** | [DATABASE-SCHEME.md](DATABASE-SCHEME.md) | DDL PostgreSQL 5 tabel domain (`users`, `client_locations`, `shifts`, `work_schedules`, `attendances`), indeks, kueri operasional, urutan migrasi, dan `SoftDeletes`. |
| **Kebutuhan Bisnis, Edge Case & AC** | [PRD.md](PRD.md) | Persona, matriks hak akses, `FR-01`–`FR-04`, `AB-01`–`AB-07`, `EC-01`–`EC-10`, dan `AC-01`–`AC-20`. |

## Diagram Referensi (Hanya Baca Bila Perlu Visualisasi)

- [reference/DATABASE-DIAGRAM.md](reference/DATABASE-DIAGRAM.md) — ERD Mermaid & aturan `ON DELETE`.
- [reference/USE-CASE-DIAGRAM.md](reference/USE-CASE-DIAGRAM.md) — Diagram Use Case (`UC-01`–`UC-08`) & spesifikasi aktor.
- [reference/SQUENCE-DIAGRAM.md](reference/SQUENCE-DIAGRAM.md) — Sequence diagram alur kamera, GPS, error, dan CRUD pengawas.
- [reference/DIAGRAM-ACTIVITY.md](reference/DIAGRAM-ACTIVITY.md) — Activity diagram 3 swimlane.
- `docs/ui-reference/` — 3 mockup PNG referensi UI (buka hanya saat memvalidasi tampilan visual).
