# HARDENING.md — Windows 10 (Produksi)

## 1. Tujuan

Dokumen ini berisi langkah **hardening keamanan Windows 10** untuk meminimalkan risiko:

- Akses tidak sah
- Malware / ransomware
- Penyalahgunaan RDP
- Kebocoran data internal

Digunakan setelah **INSTALL.md** selesai.

---

## 2. Hardening User & Akun

### 2.1 Akun Lokal

- Gunakan **Local Account**, bukan Microsoft Account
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
- Kombinasi huruf besar, kecil, angka, simbol
- Masa berlaku password aktif (opsional)

Atur melalui:

```
secpol.msc > Account Policies > Password Policy
```

---

## 3. Windows Update & Patch

- Aktifkan **Automatic Updates**
- Jangan menunda pembaruan keamanan

Cek status:

```powershell
Get-WindowsUpdateLog
```

---

## 4. Windows Defender Hardening

### 4.1 Pastikan Aktif

Aktifkan:

- Real-time protection
- Cloud-delivered protection
- Automatic sample submission
- Tamper Protection

Path:

```
Windows Security > Virus & threat protection
```

---

### 4.2 Pengecualian Defender (Jika Aplikasi Internal)

Tambahkan **hanya jika diperlukan**, misalnya:

- Folder aplikasi internal
- Folder data besar

⚠️ Jangan mengecualikan seluruh drive.

---

## 5. Firewall Hardening

### 5.1 Status Firewall

Pastikan **ON** untuk semua profile:

- Domain
- Private
- Public

Cek:

```powershell
Get-NetFirewallProfile
```

---

### 5.2 Aturan Inbound

Praktik terbaik:

- Blokir semua inbound secara default
- Izinkan hanya:

  - RDP (jika digunakan)
  - Aplikasi internal
  - Monitoring agent

---

## 6. Remote Desktop (RDP) Hardening

### 6.1 Aktifkan RDP (Jika Diperlukan)

```
Settings > System > Remote Desktop
```

---

### 6.2 Batasi User RDP

Hanya user tertentu:

```
System Properties > Remote > Select Users
```

---

### 6.3 Keamanan RDP

Rekomendasi:

- Ubah port RDP (opsional)
- Aktifkan Network Level Authentication (NLA)
- Batasi IP via firewall

---

## 7. Hardening Service

### 7.1 Nonaktifkan Service yang Tidak Diperlukan

Contoh service yang **umumnya bisa dinonaktifkan** (sesuaikan kebutuhan):

- Xbox Services
- Bluetooth (jika tidak digunakan)
- Print Spooler (jika tidak ada printer)
- Remote Registry

Cek:

```powershell
services.msc
```

---

## 8. Startup & Scheduled Task

### 8.1 Startup Apps

- Nonaktifkan aplikasi startup yang tidak perlu

Path:

```
Task Manager > Startup
```

---

### 8.2 Scheduled Tasks

- Tinjau scheduled task yang mencurigakan
- Nonaktifkan task yang tidak dikenal

---

## 9. File System & Izin Akses

### 9.1 Folder Aplikasi

- Batasi izin folder aplikasi
- Hindari **Everyone : Full Control**

---

### 9.2 Folder Bersama (Jika Ada)

- Gunakan user khusus
- Nonaktifkan akses anonim

---

## 10. Network Hardening

### 10.1 SMB Hardening

- Disable SMBv1

Cek:

```powershell
Get-WindowsOptionalFeature -Online -FeatureName SMB1Protocol
```

Nonaktifkan:

```powershell
Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol
```

---

### 10.2 Network Discovery

- Nonaktifkan jika tidak diperlukan

```
Control Panel > Network and Sharing Center
```

---

## 11. Hardening Browser

Rekomendasi:

- Gunakan Chrome / Firefox terbaru
- Nonaktifkan ekstensi yang tidak perlu
- Aktifkan pembaruan otomatis browser

---

## 12. Logging & Audit

### 12.1 Event Viewer

Aktifkan logging untuk:

- Login berhasil / gagal
- Error sistem
- Aplikasi crash

Path:

```
Event Viewer > Windows Logs
```

---

### 12.2 Time Sync

Pastikan waktu sinkron:

```powershell
w32tm /query /status
```

---

## 13. Backup & Recovery

Rekomendasi:

- Backup minimal:

  - Data penting
  - Konfigurasi aplikasi

- Simpan backup di media terpisah / network

---

## 14. Keamanan Fisik

- Aktifkan kunci layar otomatis
- Nonaktifkan boot dari USB (jika memungkinkan)
- Password BIOS / UEFI (opsional)

---

## 15. Checklist Hardening

- [ ] Akun lokal digunakan
- [ ] Kebijakan password diterapkan
- [ ] Windows Update aktif
- [ ] Defender aktif & diperbarui
- [ ] Firewall aktif
- [ ] RDP dibatasi
- [ ] Service tidak perlu dinonaktifkan
- [ ] SMBv1 dinonaktifkan
- [ ] Backup tersedia
