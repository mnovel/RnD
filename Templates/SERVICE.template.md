# <NAMA_SERVICE> — <Ringkasan singkat fungsi>

Satu paragraf: layanan ini untuk apa, dipakai siapa, dan pada lingkungan apa
(production / data center / lab). Sebutkan versi yang dipakai.

| | |
| --- | --- |
| Versi | `<versi paket>` |
| OS | `<Contoh: Ubuntu 24.04 LTS>` |
| Port | `<PORT/tcp>` |
| Data | `<lokasi penyimpanan data>` |
| Dependensi | `<paket / layanan lain>` |

## 1. Prasyarat

- Akses `root` / `sudo`
- RAM/disk minimal: `<angka>`
- Port `<PORT>` belum dipakai layanan lain
- `<dependensi lain>`

## 2. Instalasi

```bash
sudo apt update
sudo apt install -y <paket>
```

Aktifkan agar berjalan saat boot:

```bash
sudo systemctl enable --now <service>
systemctl status <service> --no-pager
```

## 3. Konfigurasi

Berkas utama: `<path konfigurasi>`

```bash
sudo cp <path konfigurasi> <path konfigurasi>.bak
sudo nano <path konfigurasi>
```

Parameter penting:

| Parameter | Nilai | Keterangan |
| --- | --- | --- |
| `<parameter>` | `<value>` | `<alasan>` |

Terapkan:

```bash
sudo <service> -t          # uji sintaks, bila tersedia
sudo systemctl reload <service>
```

## 4. Struktur direktori & log

```text
<path konfigurasi>
<path data>
<path log>
```

- Log aplikasi: `<path log>`
- Log systemd: `journalctl -u <service>`

## 5. Validasi

```bash
systemctl is-active <service>
ss -tlnp | grep <PORT>
<perintah uji koneksi / query>
```

Yang harus terlihat:

- Service `active (running)`
- Port `<PORT>` listen, tidak ada error di log
- Uji fungsi utama berhasil

## 6. Keamanan

- Batasi akses: `sudo ufw allow from <CIDR> to any port <PORT>`
- Aktifkan autentikasi / TLS bila tersedia: `<langkah>`
- Jalankan sebagai user khusus, bukan `root`: `<user>`
- Jangan ekspos port administrasi ke internet

## 7. Monitoring & logging

- Kirim log ke RSyslog terpusat: lihat `Server/Services/RSyslog/README.md`
- Pantau: `<metrik penting>`
- Rotasi log: `<logrotate config>`

## 8. Pencadangan & pemulihan

- Apa yang dicadangkan: `<data/config>`
- Perintah cadangan: `<perintah>`
- Cara memulihkan: `<langkah restore>`

## 9. Troubleshooting

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Service gagal start | Salah sintaks konfigurasi | Cek `journalctl -u <service> -n 50` |
| Port tidak listen | Firewall / service mati | `ss -tlnp`, `ufw status` |
| Client tidak bisa konek | Jaringan / DNS | Uji `ping` dan `curl` ke `<IP>:<PORT>` |

## 10. Catatan & referensi

- Perubahan konfigurasi wajib diuji di staging sebelum production.
- Dokumentasi resmi: `<URL>`
- Panduan terkait: `Security/UFW`, `Security/Fail2Ban`, `Backup/`
