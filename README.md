# Latihan CI/CD — Tugas Pertemuan 12 (Automasi CI/CD)

Repositori ini berisi latihan penerapan pipeline CI (Continuous Integration)
dengan GitHub Actions untuk proyek Python sederhana: fungsi `tambah(a, b)` dan
`kurang(a, b)` di `main.py` beserta pengujiannya di `test_main.py`.

## Struktur Berkas

| Berkas | Keterangan |
| --- | --- |
| `main.py` | Kode aplikasi (`tambah`, `kurang`) |
| `test_main.py` | Unit test pytest untuk `tambah` dan `kurang` |
| `requirements.txt` | Dependensi dengan versi terpin (`ruff`, `black`, `pytest`, `pytest-cov`, `pre-commit`) |
| `pyproject.toml` | Konfigurasi Ruff, Black, dan coverage |
| `.pre-commit-config.yaml` | Hook pre-commit (`ruff`, `ruff-format`) |
| `.github/workflows/ci.yml` | Workflow GitHub Actions (job `quality`) |

## Menjalankan Lint dan Test Secara Lokal

Aktifkan virtual environment terlebih dahulu, lalu pasang dependensi:

```bash
python -m venv .venv
# Windows (PowerShell): .venv\Scripts\Activate.ps1
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

Jalankan pemeriksaan satu per satu:

```bash
ruff check .                              # lint
black --check .                           # cek format
pytest --cov=. --cov-report=term-missing --cov-fail-under=80   # test + coverage gate 80%
```

Pasang hook pre-commit agar lint dan format otomatis berjalan saat `git commit`:

```bash
pre-commit install
pre-commit run --all-files                # jalankan manual untuk semua berkas
```

## Ringkasan Pipeline CI

Workflow `.github/workflows/ci.yml` memiliki satu job `quality` yang berjalan di
`ubuntu-latest` dengan Python 3.11:

1. `actions/checkout@v4` — mengambil kode repositori.
2. `actions/setup-python@v5` — memasang Python 3.11 dengan cache `pip`.
3. `pip install -r requirements.txt` — memasang dependensi versi terpin.
4. `ruff check .` — lint (aturan `E`, `F`, `I`, `N`, `W`).
5. `black --check .` — pemeriksaan format kode.
6. `pytest --cov=. --cov-report=xml --cov-fail-under=80` — menjalankan test,
   menghasilkan `coverage.xml`, dan menegakkan ambang coverage 80%.
7. `codecov/codecov-action@v5` — mengunggah `coverage.xml` ke Codecov
   (opsional, `fail_ci_if_error: false` sehingga tidak memblokir pipeline).

Pipeline terpicu pada `push` ke `main`, `pull_request` ke `main`, dan
`workflow_dispatch`. Job `quality` menjadi required status check pada branch
protection `main`, sehingga Pull Request hanya dapat di-merge jika job tersebut
hijau dan branch sudah mutakhir dengan `main`.

## Threshold Coverage

Ambang coverage ditetapkan **80%** melalui opsi `--cov-fail-under=80` pada
langkah `Run Tests with Coverage`. Pengukuran hanya menghitung kode aplikasi
(`main.py`); berkas test dikecualikan melalui `[tool.coverage.run]` di
`pyproject.toml`. Jika coverage di bawah 80%, langkah tersebut gagal dan
pipeline berstatus merah.
