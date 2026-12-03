# RnD — Dokumentasi Infrastruktur

Kumpulan runbook **instalasi, hardening, dan troubleshooting** untuk server,
layanan, keamanan, dan pencadangan. Dokumen di repo ini dipakai sebagai acuan
operasional: setiap langkah ditulis apa adanya (perintah siap salin), beserta
cara memvalidasi dan memulihkannya.

Setiap folder punya `README.md` sebagai indeks, dan setiap dokumen mengikuti
pola nama yang sama agar mudah dicari dan diaudit.

## Peta isi

```text
RnD/
├── AI/                         Otomasi & layanan AI
│   └── N8N/
├── Backup/                     Pencadangan & sinkronisasi data
│   └── Rsync/
├── Docker/                     Aplikasi container (compose stack)
│   └── WAHA/
├── Security/                   Keamanan host & jaringan
│   ├── Fail2Ban/
│   └── UFW/
├── Server/
│   ├── Operating System/       Baseline sistem operasi
│   │   ├── Ubuntu/
│   │   │   ├── 22.04/
│   │   │   └── 24.04/
│   │   └── Windows/
│   │       ├── Windows 10/
│   │       └── Windows 11/
│   └── Services/               Layanan yang berjalan di server
│       ├── Docker/
│       ├── FreeIPA/
│       ├── Grafana/
│       │   ├── Loki/
│       │   └── Prometheus/
│       ├── Mysql/
│       ├── NFS (Network File System)/
│       ├── Nginx/
│       ├── PostgreSQL/
│       ├── Redis/
│       ├── RSyslog/
│       └── Supervisor/
└── Templates/                  Kerangka dokumen baru
```

## Indeks dokumen

### Server

| Area | Dokumen | Status |
| --- | --- | --- |
| [Operating System](Server/Operating%20System/README.md) | Ubuntu 22.04: INSTALL, HARDENING, TROUBLESHOOTING | Lengkap |
| | Ubuntu 24.04: INSTALL, HARDENING, TROUBLESHOOTING | Lengkap |
| | Windows 10: INSTALL, HARDENING | TROUBLESHOOTING belum ada |
| | Windows 11: INSTALL, HARDENING | TROUBLESHOOTING belum ada |
| [Services](Server/Services/README.md) | Docker, FreeIPA, Grafana (Prometheus & Loki), MySQL, NFS, Nginx, PostgreSQL, Redis, Rsyslog, Supervisor | Lengkap |

### Security

| Dokumen | Isi |
| --- | --- |
| [UFW](Security/UFW/README.md) | Firewall host: kebijakan port, aturan dasar, validasi |
| [Fail2Ban](Security/Fail2Ban/README.md) | Proteksi brute-force SSH dan layanan web |

### Backup

| Dokumen | Isi |
| --- | --- |
| [Rsync](Backup/Rsync/README.md) | Instalasi dan konfigurasi rsync untuk sinkronisasi/pencadangan |

### AI & Otomasi

| Dokumen | Isi |
| --- | --- |
| [N8N](AI/N8N/README.md) | n8n + PostgreSQL dengan Docker Compose |

### Docker (aplikasi container)

| Dokumen | Isi |
| --- | --- |
| [WAHA](Docker/WAHA/README.md) | WhatsApp HTTP API (Core) dengan Docker Compose |

### Templates

| Berkas | Dipakai untuk |
| --- | --- |
| [INSTALL.template.md](Templates/INSTALL.template.md) | Panduan instalasi layanan (server + client) |
| [HARDENING.template.md](Templates/HARDENING.template.md) | Checklist hardening sistem |
| [SERVICE.template.md](Templates/SERVICE.template.md) | Dokumentasi layanan yang sudah berjalan |

## Konvensi

- **Satu topik, satu folder.** Setiap folder kategori atau topik punya
  `README.md` sebagai indeks. Folder versi OS dikecualikan karena isinya hanya
  berkas baku (`Ubuntu/24.04/`, `Windows/11/`).
- **Nama berkas baku:** `INSTALL.md` (pasang & konfigurasi awal),
  `HARDENING.md` (pengerasan & kepatuhan), `TROUBLESHOOTING.md` (gejala,
  penyebab, solusi).
- **Versi OS adalah folder**, bukan akhiran nama berkas:
  `Ubuntu/24.04/INSTALL.md`.
- **Placeholder ditulis dengan kurung sudut** (`<NAMA_SERVICE>`, `<PORT>`,
  `<IP_SERVER>`) dan harus diganti sebelum dokumen dipakai.
- **Tulis perintah lengkap** dengan blok kode `bash`/`powershell`, dan
  sertakan langkah validasi setelah setiap perubahan berisiko.
- **Sebutkan dampak.** Perubahan yang bisa memutus akses (firewall, SSH,
  hardening) wajib diberi peringatan uji di staging.

## Cara memakai

1. Pilih OS di `Server/Operating System/` lalu ikuti `INSTALL.md` → `HARDENING.md`.
2. Pasang layanan yang dibutuhkan dari `Server/Services/`.
3. Terapkan `Security/UFW` dan `Security/Fail2Ban` sebelum server dibuka ke jaringan.
4. Siapkan pencadangan mengikuti `Backup/`.

Untuk topik baru, salin berkas dari `Templates/` ke folder tujuan, ganti
placeholder, lalu tambahkan tautannya ke indeks folder terkait.

## Catatan

- Semua contoh memakai alamat/nama generik; ganti dengan nilai lingkungan Anda.
- Dokumen belum diuji ulang terhadap versi paket terbaru. Periksa kembali
  perintahnya bila OS atau layanan sudah naik versi.
