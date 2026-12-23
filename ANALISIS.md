# Analisis Kasus: Tim dengan 15 Developer

## 1. Identifikasi Masalah

Berdasarkan skenario, terdapat 15 developer yang melakukan commit langsung ke branch `main`, belum menerapkan CI/CD, memiliki test coverage sebesar 25%, dan mengalami bug production setiap minggu.

### Masalah Utama

| No. | Masalah                   | Dampak                                                           |
| --- | ------------------------- | ---------------------------------------------------------------- |
| 1   | Tidak ada branch strategy | Konflik merge dan branch utama berisiko rusak.                   |
| 2   | Tidak ada code review     | Kesalahan dan kode berkualitas rendah dapat masuk ke production. |
| 3   | Tidak ada CI/CD           | Bug tidak terdeteksi secara otomatis sebelum deployment.         |
| 4   | Test coverage hanya 25%   | Sebagian besar kode belum diuji sehingga risiko regresi tinggi.  |
| 5   | Tidak ada quality gate    | Tidak ada standar minimum untuk memastikan kualitas kode.        |

### Akar Masalah

Kurangnya standarisasi proses integrasi kode. Seluruh developer bekerja tanpa aturan yang jelas mengenai branching, code review, pengujian, dan proses deployment.

## 2. Standar yang Harus Diterapkan Pertama

### Prioritas 1 — Branch Protection dan Code Review (Minggu 1–2)

**Alasan:** Branch utama harus dilindungi agar perubahan yang belum diperiksa tidak langsung masuk ke `main`.

**Aksi:**

- Mengaktifkan branch protection pada branch `main`.
- Mewajibkan Pull Request (PR).
- Mewajibkan minimal satu reviewer sebelum perubahan digabungkan.

### Prioritas 2 — Continuous Integration (Minggu 3–4)

**Alasan:** CI membantu mendeteksi kesalahan build, lint, dan test lebih awal.

**Aksi:**

- Menggunakan GitHub Actions.
- Menjalankan lint dan unit test secara otomatis.
- Menjalankan pipeline setiap ada push dan Pull Request.

### Prioritas 3 — Meningkatkan Test Coverage (Minggu 5–8)

**Alasan:** Coverage 25% masih terlalu rendah untuk memberikan kepercayaan terhadap kualitas aplikasi.

**Aksi:**

- Menambahkan unit test pada modul penting.
- Meningkatkan coverage secara bertahap sebesar 10% setiap dua minggu.
- Memprioritaskan kode yang paling sering mengalami bug.

### Prioritas 4 — Quality Gate dan Continuous Deployment (Minggu 9–12)

**Alasan:** Setelah proses integrasi dan pengujian berjalan stabil, tim dapat menerapkan pemeriksaan kualitas dan deployment otomatis.

**Aksi:**

- Menetapkan batas minimum test coverage pada pipeline CI.
- Menggunakan coverage reporting.
- Menerapkan deployment otomatis ke staging setelah seluruh pemeriksaan berhasil.

## 3. Roadmap Implementasi 3 Bulan

| Periode               | Fokus                       | Rencana Implementasi                                                                                                                                                            |
| --------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bulan 1 — Fondasi     | Standarisasi proses         | Mengaktifkan branch protection, menerapkan conventional commits, mewajibkan PR dan satu reviewer, membuat CI dasar, serta melakukan sosialisasi standar kepada tim.             |
| Bulan 2 — Peningkatan | Kualitas pengujian          | Meningkatkan coverage menjadi 50%, mewajibkan unit test untuk fitur baru, menggunakan Codecov, membuat checklist code review, dan melakukan refactoring pada lima modul kritis. |
| Bulan 3 — Otomatisasi | Quality gate dan deployment | Menerapkan coverage threshold pada CI, mengaktifkan quality gate, melakukan deployment otomatis ke staging, serta mengevaluasi efektivitas pipeline.                            |

## 4. Kesimpulan

Permasalahan utama tim bukan hanya rendahnya test coverage, tetapi juga belum adanya proses integrasi kode yang terstandarisasi.

Penerapan branch protection, code review, CI/CD, dan quality gate secara bertahap dapat mengurangi risiko kesalahan kode masuk ke production. Dengan roadmap tiga bulan, tim diharapkan mampu meningkatkan kualitas perangkat lunak, mengurangi bug production, dan menciptakan proses pengembangan yang lebih terstruktur.
