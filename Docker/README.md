# Docker

Dokumentasi aplikasi yang disebar sebagai container Docker Compose. Untuk
instalasi Docker Engine-nya sendiri, lihat
[Server/Services/Docker](../Server/Services/Docker/README.md).

| Dokumen | Isi |
| --- | --- |
| [WAHA](WAHA/README.md) | WhatsApp HTTP API (Core) dengan Docker Compose: prasyarat resource, konfigurasi, validasi, keamanan |

## Catatan

- Setiap stack punya `docker-compose.yml` sendiri; jalankan dari foldernya agar
  nama project dan volume tidak bertabrakan.
- Simpan data di volume atau bind mount eksplisit, dan catat lokasinya di
  dokumen masing-masing.
- Port administrasi (dashboard, API key) jangan diekspos langsung ke internet.
