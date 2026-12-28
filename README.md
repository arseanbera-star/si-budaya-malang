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
```

## Cara Menjalankan di Lokal

1. **Instalasi Dependensi:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Menjalankan Pengujian (Pytest) & Code Coverage:**
   ```bash
   python -m pytest --cov=src --cov-branch
   ```

3. **Menjalankan Pemeriksaan Gaya Kode (Flake8):**
   ```bash
   python -m flake8 src/ tests/ --max-line-length=88
   ```

## Hasil Pengujian Terakhir

- **Pytest:** `3 passed in 1.06s`
- **Total Coverage:** `96%`
  - `src/kuota_repo.py`: `100%`
  - `src/reservasi_service.py`: `88%`
- **Flake8:** Lulus tanpa error (`--max-line-length=88`)