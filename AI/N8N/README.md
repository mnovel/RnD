# n8n dengan PostgreSQL

Menjalankan n8n dengan PostgreSQL sebagai database.

## Menjalankan

Untuk menjalankan n8n dengan PostgreSQL, jalankan docker-compose berikut dari
folder ini:

**PENTING:** Sebelum menjalankannya, ganti user dan password default pada
berkas `.env.example`, lalu salin menjadi `.env` (compose membaca berkas itu
secara otomatis).

```bash
docker-compose up -d
```

Untuk menghentikannya:

```bash
docker-compose stop
```

## Konfigurasi

Nama database, user, dan password default untuk PostgreSQL dapat diubah pada
berkas `.env.example` di direktori ini:

| Variabel | Keterangan |
| --- | --- |
| `N8N_VERSION` | Tag image n8n dan runner, mis. `stable` |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | Kredensial superuser dan nama database |
| `POSTGRES_NON_ROOT_USER`, `POSTGRES_NON_ROOT_PASSWORD` | User aplikasi yang dipakai n8n (dibuat oleh `init-data.sh`) |
| `RUNNERS_AUTH_TOKEN` | Token autentikasi antara n8n dan container runner |

Berkas pendukung di folder ini:

- `docker-compose.yml` — service `postgres`, `n8n`, dan `n8n-runner`.
- `init-data.sh` — dijalankan otomatis oleh image PostgreSQL saat inisialisasi
  data untuk membuat user non-root dan memberi hak akses.
- `.env.example` — contoh konfigurasi; jangan di-commit setelah diubah.

Data tersimpan pada volume `db_storage` (PostgreSQL) dan `n8n_storage`
(`/home/node/.n8n`), sehingga tetap ada saat container dibuat ulang.
