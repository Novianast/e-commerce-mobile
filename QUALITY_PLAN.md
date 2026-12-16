
# Quality Management Plan

## 1. Informasi Proyek

- Nama proyek: E-Commerce Mobile
- Metodologi: Agile Scrum
- Periode: Satu semester
- Penanggung jawab: Project Manager dan Tech Lead

## 2. Objektif Kualitas

| Parameter | Target |
|---|---|
| Critical Bug | 0 bug |
| Unit Test Coverage | > 80% |
| Waktu muat katalog | < 2 detik |
| Latensi API | < 500 ms pada 100 concurrent users |
| Acceptance Criteria | 100% untuk fitur Done |
| Code Review | Minimal 1 approval dari tim lain |
| Security Vulnerability | 0 temuan pada pemeriksaan wajib |
| Kepatuhan DoD | 100% untuk fitur Done |

## 3. Standar Engineering

- Mengacu pada ISO/IEC 25010.
- Menggunakan Git dan GitHub dengan strategi GitFlow.
- Menggunakan penamaan variabel camelCase.
- Menggunakan struktur database yang konsisten.
- Melakukan code review melalui Pull Request.
- Memperbarui dokumentasi API melalui Swagger atau Postman.
- Tidak menyimpan password dan API key secara hardcoded.
- Mengalokasikan 15–20% kapasitas Sprint untuk technical debt.

## 4. Quality Assurance (QA)

| Aktivitas | Jadwal | Penanggung Jawab |
|---|---|---|
| Penetapan standar kualitas | Awal Sprint | Project Manager |
| Penyusunan Acceptance Criteria | Sprint Planning | Product Owner |
| Pemeriksaan standar coding | Setiap Pull Request | Tech Lead |
| Audit proses pengembangan | Akhir Sprint | Project Manager |
| Pemeriksaan Technical Debt | Akhir Sprint | Tech Lead |

## 5. Quality Control (QC)

| Aktivitas | Jadwal | Penanggung Jawab |
|---|---|---|
| Unit Testing | Setiap perubahan kode | Developer |
| Integration Testing | Setiap integrasi modul | Developer dan QA |
| Code Review | Sebelum merge | Reviewer |
| Security Testing | Sebelum rilis | QA dan Tech Lead |
| Performance Testing | Akhir Sprint | QA |
| UAT | Sebelum penerimaan fitur | Product Owner dan pengguna uji |

## 6. Testing Strategy

| Jenis Testing | Objek Pengujian |
|---|---|
| Unit Testing | Validasi login dan subtotal |
| Integration Testing | Katalog, keranjang, dan database |
| System Testing | Keseluruhan aplikasi |
| Performance Testing | API dan halaman katalog |
| Security Testing | Autentikasi dan akses pengguna |
| UAT | Login dan add-to-cart |

## 7. Alur Pengendalian Kualitas

1. Sprint Planning
2. Development dan Unit Testing
3. Cross-Peer Review
4. Integration dan System Testing
5. User Acceptance Testing
6. Validasi Definition of Done
7. Release

Apabila pengujian gagal, developer melakukan perbaikan dan pengujian ulang.

## 8. Matriks RACI

| Aktivitas | PM | Tech Lead | Dev | QA | PO |
|---|---|---|---|---|---|
| Quality Plan | A/R | C | I | C | C |
| Acceptance Criteria | C | C | I | C | A/R |
| Pengembangan kode | I | A | R | C | I |
| Code Review | I | A | R | C | I |
| Unit Testing | I | A | R | C | I |
| System Testing | I | A | C | R | I |
| UAT | I | C | C | R | A |
| Pengelolaan akses server | I | A/R | I | I | I |
| Release | A | R | C | C | I |
| Technical Debt | A | R | R | C | I |
| Evaluasi Sprint | A/R | C | C | C | C |

Keterangan:
- R: Responsible
- A: Accountable
- C: Consulted
- I: Informed

## 9. Pengukuran Kualitas

| Indikator | Metode | Frekuensi |
|---|---|---|
| Code Coverage | Laporan unit testing | Setiap commit |
| Defect Density | Defect per 1.000 baris kode | Akhir Sprint |
| Kepatuhan DoD | Persentase task memenuhi DoD | Akhir Sprint |
| AC Pass Rate | Persentase fitur lulus AC | Akhir Sprint |
| API Response Time | Performance testing | Sebelum rilis |
| Technical Debt | Technical Debt Log | Akhir Sprint |
