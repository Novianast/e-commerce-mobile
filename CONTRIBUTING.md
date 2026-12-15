
# Contributing Guidelines

## E-Commerce Mobile

Dokumen ini berisi standar kualitas pengembangan aplikasi E-Commerce Mobile sebagai bagian dari penerapan Manajemen Kualitas dan Testing Strategy.

## Definition of Done (DoD)

Setiap pekerjaan dalam Sprint harus memenuhi kriteria berikut:

- [ ] Kode telah melalui Cross-Team Peer Review dengan minimal satu approval dari kelompok lain.
- [ ] Lolos Static Code Analysis tanpa error kritis atau security vulnerability.
- [ ] Seluruh Unit Test lulus dengan Code Coverage lebih dari 80%.
- [ ] Dokumentasi API melalui Swagger atau Postman telah diperbarui.
- [ ] Lolos UAT internal untuk skenario login dan add-to-cart tanpa crash.
- [ ] Tidak terdapat Technical Debt kategori Reckless pada branch utama.
- [ ] Seluruh Acceptance Criteria telah terpenuhi.
- [ ] Tidak terdapat Critical Bug dan kredensial hardcoded.
- [ ] Latensi API kurang dari 500 ms pada beban 100 concurrent users.
- [ ] Technical Wiki telah diperbarui.

## Prosedur Code Review

1. Developer membuat feature branch.
2. Developer melakukan pengujian kode.
3. Developer mengajukan Pull Request.
4. Primary Reviewer dan Secondary Reviewer melakukan pemeriksaan.
5. Developer memperbaiki temuan review.
6. Reviewer memberikan approval.
7. Kode digabungkan setelah seluruh pemeriksaan wajib terpenuhi.

## Ketentuan

Pekerjaan yang belum memenuhi seluruh Definition of Done tidak dapat dinyatakan selesai dan harus dikembalikan ke Product Backlog.

Dokumen ini merupakan rancangan standar kualitas untuk simulasi proyek E-Commerce Mobile pada tugas individu Manajemen Proyek Perangkat Lunak.
