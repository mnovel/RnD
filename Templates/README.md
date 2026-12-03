# Templates

Kerangka dokumen untuk topik baru. Salin berkasnya ke folder tujuan, ganti
semua placeholder, lalu tambahkan tautannya ke indeks folder terkait.

| Berkas | Untuk | Contoh tujuan |
| --- | --- | --- |
| [INSTALL.template.md](INSTALL.template.md) | Instalasi & konfigurasi layanan (server dan client) | `Server/Services/<Layanan>/README.md` |
| [SERVICE.template.md](SERVICE.template.md) | Dokumentasi layanan yang sudah berjalan (versi, port, keamanan, backup, troubleshooting) | `Server/Services/<Layanan>/README.md` |
| [HARDENING.template.md](HARDENING.template.md) | Checklist pengerasan sistem | `Server/Operating System/<OS>/<versi>/HARDENING.md` |

## Bedanya INSTALL dan SERVICE

- **INSTALL** untuk dokumen langkah demi langkah saat memasang layanan dari nol
  (update sistem → install → konfigurasi → validasi).
- **SERVICE** untuk dokumen referensi layanan yang sudah berjalan: versi,
  port, lokasi data, prosedur keamanan, pencadangan, dan troubleshooting.

Kalau layanan masih baru dipasang, tulis `INSTALL` dulu; setelah stabil,
lengkapi dengan `SERVICE` (atau gabungkan bila dokumennya masih pendek).

## Placeholder yang harus diganti

`<NAMA_SERVICE>`, `<OS / Versi>`, `<versi paket>`, `<service>`, `<PORT>`,
`<IP_SERVER>`, `<CIDR>`, `<path konfigurasi>`, `<path data>`, `<path log>`,
`<user>`, `<paket>`, `<parameter>`, `<value>`, `<perintah uji koneksi>`,
`<langkah>`, `<perintah>`, `<URL>`.

Sisakan placeholder hanya bila memang belum diketahui, dan tandai dengan
`TODO:` agar kelihatan saat ditinjau.
