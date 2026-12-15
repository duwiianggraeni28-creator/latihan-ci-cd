# Latihan CI/CD Automation

**Nama:** Rizki Duwi Anggraeni  
**NIM:** E41250306  
**Golongan:** A

## Deskripsi
Proyek ini merupakan latihan penerapan automasi CI/CD menggunakan GitHub Actions untuk memeriksa kualitas kode Python secara otomatis.

## Tools yang Digunakan
- Python
- Pytest
- Ruff
- Black
- Pre-commit
- Git dan GitHub Actions

## Pengujian Kode
Pengujian dilakukan menggunakan Pytest untuk memastikan fungsi berjalan dengan benar. Pengukuran code coverage digunakan untuk mengetahui persentase kode yang telah diuji.

## Code Coverage
Batas minimum code coverage yang diterapkan pada pipeline adalah **80%**.

## Pipeline CI/CD
GitHub Actions menjalankan beberapa pemeriksaan secara otomatis:
1. Instalasi dependencies.
2. Pemeriksaan kode menggunakan Ruff.
3. Pemeriksaan format menggunakan Black.
4. Pengujian menggunakan Pytest.
5. Pemeriksaan batas minimum code coverage.

## Kesimpulan
Penerapan CI/CD membantu proses pemeriksaan kualitas kode menjadi lebih otomatis. Dengan adanya linting, formatting, testing, dan code coverage, kesalahan kode dapat diketahui lebih awal sebelum perubahan digabungkan ke branch utama.