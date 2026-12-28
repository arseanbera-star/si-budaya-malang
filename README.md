# SI Budaya Malang

Proyek sistem layanan reservasi budaya dan manajemen kuota berbasis Python dengan penerapan *integration testing*, analisis *code coverage*, *linting*, serta *Continuous Integration* (CI) menggunakan GitHub Actions.

## Struktur Proyek

```text
si-budaya-malang/
├── .github/
│   └── workflows/
│       └── ci.yml                  # Konfigurasi workflow CI (GitHub Actions)
├── src/
│   ├── __init__.py
│   ├── kuota_repo.py               # Modul manajemen data kuota
│   └── reservasi_service.py        # Modul layanan reservasi
├── tests/
│   ├── __init__.py
│   └── test_integrasi_booking.py   # Pengujian integrasi booking
├── .gitignore                      # Mengabaikan cache dan file sementara
├── README.md                       # Dokumentasi proyek
└── requirements.txt                # Daftar dependensi Python