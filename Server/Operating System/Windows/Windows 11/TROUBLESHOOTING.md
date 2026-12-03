# TROUBLESHOOTING.md — Windows 11 (Produksi)

Dokumen ini berisi panduan troubleshooting umum Windows 11 pada sistem produksi,
melengkapi **INSTALL.md** dan **HARDENING.md**.

Semua perintah dijalankan di **PowerShell** dengan hak Administrator.

---

## 1. Cek Status Sistem & Service

```powershell
systeminfo
Get-Service | Where-Object Status -ne 'Running' | Select-Object Name, DisplayName, Status
Get-ComputerInfo | Select-Object WindowsProductName, OsVersion, OsBuildNumber
Get-CimInstance Win32_Tpm | Select-Object IsEnabled_InitialValue, SpecVersion
Confirm-SecureBootUEFI
```

Pada Windows 11, `Confirm-SecureBootUEFI` harus `True` dan TPM 2.0 aktif. Bila
TPM mati, Windows Update dan BitLocker bisa menolak berjalan.

---

## 2. Masalah Jaringan

```powershell
ipconfig /all
Get-NetIPAddress -AddressFamily IPv4
Get-NetRoute -DestinationPrefix 0.0.0.0/0
Test-NetConnection 8.8.8.8 -Port 53
Resolve-DnsName example.com
```

Cek berurutan: IP/gateway benar → ping gateway → ping internet → resolusi DNS.
Windows 11 memakai `Resolve-DnsName` (bukan `nslookup`) agar hasilnya mengikuti
cache resolver sistem.

Reset stack jaringan bila konfigurasi rusak (perlu restart):

```powershell
netsh winsock reset
netsh int ip reset
ipconfig /release
ipconfig /renew
```

Bila adapter hilang setelah update driver:

```powershell
Get-NetAdapter
pnputil /enum-devices /class Net
```

---

## 3. RDP Tidak Bisa Login

```powershell
Get-Service TermService
Get-NetTCPConnection -LocalPort 3389 -State Listen
Get-NetFirewallRule -DisplayGroup "Remote Desktop" | Select-Object DisplayName, Enabled, Direction
```

Penyebab umum dan solusinya:

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| RDP tidak bisa diaktifkan | Kebijakan/edisi tidak mendukung | Gunakan Windows 11 Pro, cek `secpol.msc` |
| Login gagal terus | User tidak di grup Remote Desktop Users | `net localgroup "Remote Desktop Users" <user> /add` |
| Putus saat login | NLA tidak cocok dengan klien | Aktifkan NLA, perbarui klien RDP |
| Bisa ping, RDP gagal | Port 3389 diblokir firewall | Izinkan aturan RDP untuk profil yang dipakai |

Riwayat login gagal:

```powershell
Get-WinEvent -LogName Security -FilterXPath "*[System[(EventID=4625)]]" -MaxEvents 20
```

---

## 4. Disk Penuh

```powershell
Get-PSDrive C
Get-ChildItem C:\ -Directory | ForEach-Object {
  [pscustomobject]@{ Folder = $_.FullName; GB = [math]::Round((Get-ChildItem $_.FullName -Recurse -Force -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum / 1GB, 2) }
} | Sort-Object GB -Descending
```

Lokasi yang biasanya membesar:

- `C:\Windows\Temp`, `C:\Windows\SoftwareDistribution\Download`
- `C:\Windows\Logs`, `C:\Windows\Panther`
- `C:\Users\<user>\AppData\Local\Temp`
- `C:\Windows.old` (sisa upgrade, bisa dihapus lewat **Disk Cleanup**)
- File `pagefile.sys` / `hiberfil.sys`

Bersihkan komponen Windows Update:

```powershell
Stop-Service wuauserv, bits
Remove-Item C:\Windows\SoftwareDistribution\Download\* -Recurse -Force
Start-Service wuauserv, bits
```

Nonaktifkan hibernasi bila ruang masih kurang:

```powershell
powercfg /hibernate off
```

---

## 5. Firewall Memblokir Akses

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
Get-NetFirewallRule -Enabled True -Direction Inbound | Where-Object Action -eq 'Allow' |
  Select-Object DisplayName, Profile, LocalPort | Sort-Object DisplayName
```

Uji sementara dengan menonaktifkan satu profil **hanya untuk diagnosis**, lalu
aktifkan kembali:

```powershell
Set-NetFirewallProfile -Profile Domain -Enabled False
Set-NetFirewallProfile -Profile Domain -Enabled True
```

Bila aplikasi tetap terblokir padahal aturan sudah Allow, cek aturan `Block`
yang lebih spesifik:

```powershell
Get-NetFirewallRule -Direction Inbound -Action Block | Select-Object DisplayName, Enabled
```

---

## 6. Windows Update Gagal

```powershell
Get-Service wuauserv, bits, cryptsvc
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10
```

Langkah perbaikan berurutan:

1. Jalankan **Settings > System > Troubleshoot > Other troubleshooters > Windows Update**.
2. Reset folder distribusi (perintah pada bagian 4).
3. Daftarkan ulang komponen update:

```powershell
net stop wuauserv
net stop cryptSvc
net stop bits
ren C:\Windows\System32\catroot2 catroot2.old
net start cryptSvc
net start bits
net start wuauserv
```

Windows 11 menolak update build baru bila persyaratan perangkat tidak terpenuhi
(TPM 2.0, Secure Boot, RAM 4 GB, disk 64 GB). Periksa dengan **PC Health Check**
atau:

```powershell
Get-CimInstance Win32_Tpm | Select-Object SpecVersion, IsEnabled_InitialValue
Confirm-SecureBootUEFI
```

---

## 7. Boot / Error Sistem

```powershell
sfc /scannow
DISM /Online /Cleanup-Image /CheckHealth
DISM /Online /Cleanup-Image /RestoreHealth
Get-WinEvent -FilterHashtable @{LogName='System'; Level=1,2} -MaxEvents 30
```

Mode Aman (Safe Mode): tahan `Shift` saat klik **Restart**, lalu
`Troubleshoot > Advanced options > Startup Settings > Restart`.

Bila sistem tidak mau boot, gunakan Windows Recovery Environment (`WinRE`)
untuk `Startup Repair`, `System Restore`, atau `Uninstall Updates`.

---

## 8. Log Penting

| Lokasi | Isi |
| --- | --- |
| Event Viewer > Windows Logs > System | Driver, service, error boot |
| Event Viewer > Windows Logs > Application | Aplikasi dan crash |
| Event Viewer > Windows Logs > Security | Login berhasil/gagal (4624/4625) |
| `C:\Windows\Logs\CBS\CBS.log` | Hasil `sfc` / komponen |
| `C:\Windows\WindowsUpdate.log` | Riwayat Windows Update |
| `C:\Windows\Panther\` | Log instalasi/upgrade |

Ekspor log untuk analisis di mesin lain:

```powershell
wevtutil epl System C:\Temp\system.evtx
```
