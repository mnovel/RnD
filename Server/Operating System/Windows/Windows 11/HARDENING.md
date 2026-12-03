# HARDENING.md — Windows 11 (Produksi)

## 1. Tujuan

Dokumen ini menjelaskan **langkah hardening keamanan Windows 11** untuk sistem produksi guna:

- Mengurangi attack surface
- Mencegah akses tidak sah
- Menjaga stabilitas & integritas sistem

Dilakukan setelah **INSTALL.md**.

---

## 2. Hardening Akun & Autentikasi

### 2.1 Akun Pengguna

- Gunakan **Local Account**
- Nonaktifkan akun yang tidak digunakan
- Ganti nama default Administrator (opsional)

Cek user:

```powershell
net user
```

---

### 2.2 Kebijakan Password

Rekomendasi:

- Minimum 12 karakter
- Kompleksitas aktif
- Kebijakan lockout aktif

Path:

```
secpol.msc > Account Policies
```

---

## 3. Windows Update & Manajemen Patch

- Pembaruan otomatis **ON**
- Jangan menunda pembaruan keamanan

Cek status:

```powershell
Get-HotFix
```

---

## 4. Windows Security / Hardening Defender

### 4.1 Microsoft Defender

Pastikan aktif:

- Real-time protection
- Cloud-delivered protection
- Tamper Protection
- Controlled Folder Access (opsional)

Path:

```
Windows Security > Virus & threat protection
```

---

### 4.2 Pengecualian Defender

Tambahkan **hanya jika diperlukan** untuk aplikasi internal.
⚠️ Jangan mengecualikan seluruh drive.

---

## 5. Firewall Hardening

### 5.1 Status Firewall

Pastikan semua profile **ON**:

```powershell
Get-NetFirewallProfile
```

---

### 5.2 Aturan Firewall

Praktik terbaik:

- Default: blokir inbound
- Izinkan hanya:

  - RDP (jika digunakan)
  - Aplikasi internal
  - Monitoring agent

---

## 6. Remote Desktop (RDP) Hardening

### 6.1 Konfigurasi RDP

- Aktifkan **Network Level Authentication (NLA)**
- Batasi user RDP

Path:

```
Settings > System > Remote Desktop
```

---

### 6.2 Proteksi RDP

Rekomendasi:

- Batasi IP via firewall
- Ubah port RDP (opsional)
- Nonaktifkan RDP jika tidak digunakan

---

## 7. Hardening Service & Fitur

### 7.1 Nonaktifkan Service yang Tidak Digunakan

Contoh umum:

- Xbox Services
- Bluetooth (jika tidak digunakan)
- Print Spooler (jika tidak ada printer)
- Remote Registry

Cek:

```powershell
services.msc
```

---

### 7.2 Fitur Windows

- Disable SMBv1

```powershell
Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol
```

---

## 8. Hardening Jaringan

- Nonaktifkan Network Discovery (jika tidak diperlukan)
- Nonaktifkan file sharing publik
- Pastikan DNS trusted

---

## 9. Hardening Aplikasi & Startup

### 9.1 Aplikasi Startup

- Nonaktifkan startup yang tidak perlu

```
Task Manager > Startup
```

---

### 9.2 Scheduled Tasks

- Tinjau scheduled task yang mencurigakan
- Nonaktifkan task yang tidak dikenal

---

## 10. Logging & Audit

- Aktifkan logging login berhasil & gagal
- Tinjau Event Viewer secara berkala

```
Event Viewer > Windows Logs
```

---

## 11. Backup & Recovery

Rekomendasi:

- Backup data penting
- Backup konfigurasi aplikasi
- Simpan di media terpisah / network

---

## 12. Keamanan Fisik & Boot

- Kunci layar otomatis aktif
- Nonaktifkan boot dari USB (jika memungkinkan)
- Password BIOS / UEFI
- Secure Boot aktif (default Windows 11)

---

## 13. Checklist Hardening

- [ ] Akun lokal digunakan
- [ ] Kebijakan password aktif
- [ ] Windows Update aktif
- [ ] Defender aktif & diperbarui
- [ ] Firewall aktif
- [ ] RDP dibatasi / dinonaktifkan
- [ ] SMBv1 dinonaktifkan
- [ ] Backup tersedia
