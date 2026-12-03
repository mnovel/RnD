# 🚀 Panduan Instalasi Rsync di Ubuntu 24.04

Dokumentasi lengkap untuk instalasi dan konfigurasi rsync pada Ubuntu 24.04
(Noble Numbat).

## 🧰 Prasyarat
- Ubuntu 24.04 LTS
- User dengan hak `sudo`
- Koneksi internet aktif

## 🔄 STEP 1: Perbarui Sistem
```bash
sudo apt update && sudo apt upgrade -y
```

## 📦 STEP 2: Instalasi Rsync
```bash
sudo apt install rsync -y
```

## ✅ STEP 3: Verifikasi Instalasi
```bash
rsync --version
```
Output yang diharapkan:
```
rsync  version 3.2.7  protocol version 31
...
```

## ⚙️ STEP 4: Konfigurasi Dasar (Opsional)
### 4.1 Buat berkas konfigurasi daemon rsync:
```bash
sudo nano /etc/rsyncd.conf
```

### 4.2 Contoh konfigurasi dasar:
```ini
[backup]
    path = /path/to/backup
    comment = Backup Directory
    read only = no
    list = yes
    uid = root
    gid = root
```

## 🚦 STEP 5: Jalankan sebagai Service (Opsional)
```bash
sudo systemctl enable rsync
sudo systemctl start rsync
sudo systemctl status rsync
```

## 🛠️ STEP 6: Perintah Rsync yang Sering Dipakai
| Perintah | Keterangan |
|---------|-------------|
| `rsync -avz /source/ /destination/` | Sinkronisasi lokal |
| `rsync -avz -e ssh user@remote:/remote/dir/ /local/dir/` | Unduh dari remote |
| `rsync -avz -e ssh /local/dir/ user@remote:/remote/dir/` | Unggah ke remote |
| `rsync -avz --delete /source/ /destination/` | Sinkronisasi sekaligus menghapus berkas yang tidak ada di sumber |
| `rsync -avz --dry-run --delete -e ssh /source/ /destination/` | Uji (dry-run) sinkronisasi remote dengan pratinjau penghapusan |

## 🔍 STEP 7: Opsi Rsync Penting
| Opsi | Fungsi |
|--------|----------|
| `-a` | Mode arsip (mempertahankan permission) |
| `-v` | Output verbose |
| `-z` | Kompresi saat transfer |
| `-h` | Output dalam satuan yang mudah dibaca |
| `--progress` | Menampilkan progres transfer |
| `--exclude` | Mengecualikan berkas/direktori tertentu |
| `--delete` | Menghapus berkas di tujuan yang tidak ada di sumber |
| `--dry-run` | Mode simulasi (tidak ada perubahan nyata) |

## 🗑️ STEP 8: Uninstal Rsync
```bash
sudo apt remove rsync -y
```

## 📌 STEP 9: Troubleshooting
- **Permission denied**: pastikan user punya akses ke direktori yang dibaca/ditulis
- **Connection refused**: cek apakah daemon rsync berjalan (`sudo systemctl status rsync`)
- **Masalah SSH**: untuk transfer remote, pastikan SSH berfungsi normal

## 🔗 Referensi
- Halaman manual: `man rsync`
- Dokumentasi Ubuntu: https://help.ubuntu.com/community/rsync
