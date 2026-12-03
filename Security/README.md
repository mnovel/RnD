# Security

Dokumentasi keamanan host dan jaringan: firewall dan proteksi brute-force.
Keduanya dipasang **setelah** layanan selesai dikonfigurasi, agar aturan port
sesuai kenyataan.

| Dokumen | Cakupan | Prasyarat |
| --- | --- | --- |
| [UFW](UFW/README.md) | Kebijakan firewall host: default deny, port SSH/HTTP/HTTPS, validasi, rollback | Akses `sudo`, daftar port yang dipakai |
| [Fail2Ban](Fail2Ban/README.md) | Blokir brute-force SSH dan layanan web, jail & filter, unban | UFW sudah aktif, log layanan tersedia |

## Urutan penerapan

```text
Security/UFW          # kunci dulu port yang tidak dipakai
        ↓
Security/Fail2Ban     # pantau log, blokir percobaan berulang
        ↓
Server/Services/RSyslog   # kirim log ke server terpusat
```

## Aturan aman

- **Selalu buka port SSH sebelum mengaktifkan UFW**, dan uji dari sesi kedua;
  kalau tidak, akses bisa terkunci.
- Simpan aturan firewall di repo/kontrol versi agar bisa dipulihkan setelah
  rebuild.
- Fail2Ban hanya membaca log; tanpa log yang benar (mis. `nginx` tanpa
  `access.log`) jail tidak akan pernah memicu.
- Untuk IP yang salah terblokir, gunakan `fail2ban-client set <jail> unbanip <IP>`.

## Konvensi

Dokumen keamanan mengikuti urutan: prasyarat → arsitektur → langkah →
validasi → rollback → referensi. Setiap perintah yang berisiko memutus akses
diberi peringatan eksplisit.
