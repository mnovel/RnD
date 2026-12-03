# INSTALL.md — Windows 11 (Produksi)

## 1. Informasi Umum

- OS : Windows 11 Pro (64-bit)
- Arsitektur : amd64 (x64)
- Tipe : VM / Bare Metal
- Peran : Sistem Produksi / Client / Monitoring

---

## 2. Instalasi OS

### 2.1 Konfigurasi Awal

- Language : English (United States) / Indonesia
- Region : Indonesia
- Timezone : (UTC+07:00) Bangkok, Hanoi, Jakarta
- Keyboard : US

📌 **Catatan Windows 11**

- Disarankan **Windows 11 Pro**
- Gunakan **Local Account** (bypass Microsoft Account jika perlu)
- TPM & Secure Boot aktif (default)

---

### 2.2 Konfigurasi Jaringan (IP Statis – Rekomendasi)

Gunakan IP statis untuk sistem produksi.

Contoh:

```
IP Address : 10.10.1.50
Subnet     : 255.255.255.0
Gateway    : 10.10.1.1
DNS        : 1.1.1.1, 8.8.8.8
```

📌 Lokasi konfigurasi:

```
Settings > Network & Internet > Advanced network settings
```

atau:

```
Control Panel > Network and Sharing Center > Change adapter settings
```

---

### 2.3 Konfigurasi Penyimpanan

Rekomendasi partisi:

| Drive | Fungsi           | Size    |
| ----- | ---------------- | ------- |
| C:\   | OS & Aplikasi    | ≥ 80 GB |
| D:\   | Data / Log / App | ≥ 50 GB |

Catatan:

- File system: **NTFS**
- Pisahkan OS dan data bila memungkinkan
- BitLocker **opsional** (hindari jika aplikasi sensitif performa)

---

### 2.4 User & Akses Remote

- Buat **Local User** (non-Microsoft Account)
- User memiliki hak **Administrator**
- Contoh user: `admin`

Remote Access:

- RDP **opsional**
- Batasi user dan IP jika diaktifkan

---

## 3. Pasca Instalasi

### 3.1 Windows Update

Pastikan sistem ter-update penuh:

```
Settings > Windows Update
Status : You're up to date
```

---

### 3.2 Instal Paket / Perangkat Lunak Dasar

Perangkat lunak dasar yang direkomendasikan:

- Google Chrome / Mozilla Firefox
- 7-Zip
- Notepad++
- Git
- PowerShell 7
- OpenSSH Client

---

### 3.3 Aktifkan OpenSSH Client (Opsional)

Aktifkan melalui:

```
Settings > Apps > Optional Features > OpenSSH Client
```

Verifikasi:

```powershell
ssh -V
```

---

## 4. Validasi Awal

Jalankan melalui **PowerShell**:

```powershell
systeminfo
ipconfig
Get-NetIPAddress
```

Pastikan:

- IP sesuai konfigurasi
- Jaringan aktif
- Sistem berjalan normal
