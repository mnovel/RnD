# AI

Dokumentasi layanan otomasi dan AI yang dijalankan dengan Docker Compose.

| Dokumen | Isi |
| --- | --- |
| [N8N](N8N/README.md) | n8n + PostgreSQL lewat `docker-compose.yml`, konfigurasi kredensial di `.env.example`, dan skrip `init-data.sh` |

## Catatan

- Salin `.env.example` menjadi `.env` dan ganti kredensial database sebelum
  `docker compose up -d`; berkas `.env` tidak boleh di-commit.
- Data n8n berada di volume PostgreSQL. Tanpa volume itu, seluruh workflow
  hilang saat container dibuat ulang.
- Bila diakses dari internet, letakkan di belakang reverse proxy dengan HTTPS
  dan autentikasi; jangan buka port secara langsung.
