# Server

Dokumentasi server: baseline sistem operasi dan layanan yang berjalan di atasnya.

## Isi folder

| Folder | Isi |
| --- | --- |
| [Operating System](Operating%20System/README.md) | Instalasi, hardening, dan troubleshooting Ubuntu Server 22.04/24.04 serta Windows 10/11 |
| [Services](Services/README.md) | Layanan yang dipasang di server: Docker, MySQL, Nginx, NFS, RSyslog |

## Urutan kerja yang disarankan

```text
Operating System/INSTALL.md
        ↓
Operating System/HARDENING.md
        ↓
Services/<layanan>/README.md
        ↓
Security/UFW + Security/Fail2Ban
        ↓
Backup/Rsync
```

- OS dipasang dan diperkeras lebih dulu, baru layanan ditambahkan, supaya
  baseline keamanan tidak tertimpa konfigurasi paket.
- Setiap layanan baru wajib melewati firewall (`Security/UFW`) dan, bila punya
  port publik, dipantau oleh Fail2Ban.
- Sebelum server dipakai produksi, pastikan ada jalur pencadangan
  (`Backup/`) dan langkah pemulihannya sudah dicoba.

## Konvensi

- Satu layanan satu folder, dengan `README.md` sebagai dokumen utama.
- Nama berkas baku: `INSTALL.md`, `HARDENING.md`, `TROUBLESHOOTING.md`.
- Perintah ditulis lengkap dan diikuti langkah validasi.
