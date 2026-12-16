
# Sprint 1 Review Report

## 1. Informasi Sprint

- Proyek: E-Commerce Mobile
- Sprint: Sprint 1
- Durasi: 2 minggu
- Metodologi: Agile Scrum
- Jumlah User Story: 8
- Penanggung jawab: Project Manager dan Tech Lead

## 2. Sprint Goal

Menghasilkan fitur dasar aplikasi E-Commerce Mobile yang meliputi registrasi, login, katalog produk, dan pengelolaan keranjang belanja.

## 3. Status Fungsionalitas

Hasil evaluasi berdasarkan skenario Sprint 1:

| ID | Fitur | Hasil AC | Status DoD |
|---|---|---|---|
| US-01 | Registrasi | Lulus | Done |
| US-02 | Login | Lulus | Done |
| US-03 | Katalog produk | Lulus | Done |
| US-04 | Detail produk | Lulus | Done |
| US-05 | Pencarian produk | Gagal | Backlog |
| US-06 | Add-to-cart | Lulus | Done |
| US-07 | Ubah jumlah produk | Lulus | Backlog |
| US-08 | Hapus produk | Lulus | Done |

US-05 belum memenuhi Acceptance Criteria.
US-07 belum memenuhi DoD karena code coverage baru mencapai 75%.

## 4. Evaluasi Kualitas Sprint

| Indikator | Hasil |
|---|---|
| Total User Story | 8 |
| Acceptance Criteria Lulus | 7 |
| Acceptance Criteria Gagal | 1 |
| User Story Done | 6 |
| User Story Backlog | 2 |
| AC Pass Rate | 87,5% |
| Kepatuhan DoD | 75% |

Perhitungan:

- AC Pass Rate = (7 / 8) x 100% = 87,5%
- Kepatuhan DoD = (6 / 8) x 100% = 75%

## 5. Defect Density

| ID | Temuan Bug | Severity | Tindak Lanjut |
|---|---|---|---|
| BUG-01 | Gambar produk kurang proporsional | Low | Perbaikan UI |
| BUG-02 | Jarak komponen katalog tidak konsisten | Low | Penyesuaian layout |
| BUG-03 | Katalog tidak diperbarui setelah koneksi kembali | Medium | Perbaikan refresh |

Distribusi bug:

| Severity | Jumlah |
|---|---|
| Low | 2 |
| Medium | 1 |
| High | 0 |
| Critical | 0 |
| Total | 3 |

Asumsi jumlah baris kode: 1.500 LOC.

Defect Density = 3 / 1,5 = 2 defect/KLOC.

## 6. Technical Debt Log

| ID | Technical Debt | Kategori | Rencana Sprint 2 | Estimasi |
|---|---|---|---|---|
| TD-01 | Belum menggunakan caching gambar | Deliberate-Prudent | Implementasi image caching | 4 jam |
| TD-02 | Komponen UI belum reusable | Deliberate-Prudent | Refactoring komponen UI | 3 jam |

Total estimasi penyelesaian: 7 jam.

Alokasi kapasitas Sprint 2 untuk technical debt: 15–20%.

## 7. Stakeholder Feedback

| Masukan | Tindak Lanjut |
|---|---|
| Pencarian produk kurang akurat | Memperbaiki logika pencarian |
| Tampilan katalog kurang konsisten | Penyesuaian UI/UX |
| Pengelolaan keranjang perlu ditingkatkan | Penambahan unit test |
| Koneksi tidak stabil | Perbaikan mekanisme refresh |

## 8. Kesimpulan

Berdasarkan skenario evaluasi Sprint 1, sebanyak enam user story memenuhi Definition of Done dan dua user story dikembalikan ke Product Backlog.

Sprint 2 difokuskan pada perbaikan fitur pencarian, peningkatan code coverage, penyelesaian bug, dan pengurangan technical debt.
