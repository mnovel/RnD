# Services

Dokumentasi instalasi dan konfigurasi layanan yang berjalan di server. Semua
contoh memakai Ubuntu Server 24.04 LTS.

## Daftar layanan

| Layanan | Dokumen | Cakupan |
| --- | --- | --- |
| Docker | [Docker/README.md](Docker/README.md) | Docker Engine + Compose plugin, user non-root, keamanan dasar, uninstall |
| FreeIPA | [FreeIPA/README.md](FreeIPA/README.md) | Identitas terpusat: LDAP, Kerberos, dan DNS untuk autentikasi terpusat |
| Grafana + Prometheus | [Grafana/Prometheus/README.md](Grafana/Prometheus/README.md) | Metrik & dashboard: Prometheus, Grafana, Node Exporter |
| Grafana + Loki | [Grafana/Loki/README.md](Grafana/Loki/README.md) | Log terpusat: Loki + Promtail + Grafana lewat Docker Compose |
| MySQL | [Mysql/README.md](Mysql/README.md) | Instalasi MySQL Server, konfigurasi awal, keamanan dasar |
| Nginx | [Nginx/README.md](Nginx/README.md) | Nginx + PHP + ekstensi, vhost, TLS; daftar blokir di [blacklist.txt](Nginx/blacklist.txt) |
| NFS | [NFS (Network File System)/README.md](NFS%20(Network%20File%20System)/README.md) | NFS server & client, export, mount, validasi |
| PostgreSQL | [PostgreSQL/README.md](PostgreSQL/README.md) | Instalasi PostgreSQL Server, peran & basis data, keamanan dasar |
| Redis | [Redis/README.md](Redis/README.md) | Redis Server: cache/queue, autentikasi, batas memori |
| RSyslog | [RSyslog/README.md](RSyslog/README.md) | Log terpusat: server penerima dan client pengirim |
| Supervisor | [Supervisor/README.md](Supervisor/README.md) | Menjaga proses aplikasi tetap berjalan (queue worker, daemon) |

Folder `Grafana/` mengelompokkan dua stack observability (Prometheus dan Loki);
indeksnya ada di [Grafana/README.md](Grafana/README.md).

## Pola dokumen layanan

Setiap dokumen layanan berisi, berurutan:

1. Prasyarat (OS, akses, port, dependensi).
2. Instalasi dan enable service.
3. Konfigurasi server (lokasi berkas, contoh isi, restart).
4. Konfigurasi client, bila layanan client-server.
5. Struktur direktori dan log.
6. Validasi (`systemctl status`, uji koneksi/port).
7. Keamanan: batasi port, autentikasi/TLS, least privilege.
8. Monitoring & logging (integrai RSyslog/ELK/Prometheus).
9. Troubleshooting: gejala, penyebab, solusi.
10. Referensi resmi.

Kerangka untuk layanan baru ada di
[Templates/SERVICE.template.md](../../Templates/SERVICE.template.md).

## Catatan

- Buka port hanya setelah layanan divalidasi di lokal (`127.0.0.1`), lalu
  lewatkan UFW.
- Untuk layanan dengan data (MySQL, NFS, PocketBase, dsb.), tentukan lokasi
  penyimpanan dan jadwal pencadangan sebelum dipakai produksi.
- Jangan mengekspos Docker API (`2375`) atau dashboard admin ke internet.
