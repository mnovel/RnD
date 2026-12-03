# Indeks Dokumentasi Sistem Operasi

Dokumentasi ini berisi **standar instalasi, hardening, dan troubleshooting sistem operasi** yang digunakan pada lingkungan **production, data center, dan enterprise**.

Dokumen ini menjadi **single source of truth (SSOT)** untuk baseline OS yang digunakan oleh tim infrastruktur.

Struktur dirancang agar:

- Konsisten lintas OS
- Mudah diaudit & di-review
- Siap digunakan oleh tim **DevOps, SysAdmin, Network, dan Cyber Security**

---

## 📁 Struktur Direktori

```text
Operating-System/
├── Ubuntu/
│   ├── 22.04/
│   │   ├── INSTALL.md
│   │   ├── HARDENING.md
│   │   └── TROUBLESHOOTING.md
│   │
│   ├── 24.04/
│   │   ├── INSTALL.md
│   │   ├── HARDENING.md
│   │   └── TROUBLESHOOTING.md
│   │
│   └── README.md
│
├── Windows/
│   ├── Windows 10/
│   │   ├── INSTALL.md
│   │   ├── HARDENING.md
│   │   └── TROUBLESHOOTING.md
│   │
│   ├── Windows 11/
│   │   ├── INSTALL.md
│   │   ├── HARDENING.md
│   │   └── TROUBLESHOOTING.md
│   │
│   └── README.md
│
└── README.md
```

---

## 🖥️ Sistem Operasi yang Didukung

### 🐧 Linux

#### 🔹 Ubuntu Server 22.04 LTS

- Status: **Stabil / Siap Produksi**
- Digunakan untuk:

  - VM Production
  - Server legacy
  - Aplikasi enterprise stabil

#### 🔹 Ubuntu Server 24.04 LTS

- Status: **LTS Terbaru**
- Digunakan untuk:

  - Deployment baru
  - Container Host
  - Kubernetes Node
  - Lingkungan Keamanan Tinggi

---

### 🪟 Windows

#### 🔹 Windows 10 Pro

- Status: **Stabil / Produksi**
- Digunakan untuk:

  - Client production
  - Monitoring system
  - Kiosk / Display
  - Aplikasi internal

#### 🔹 Windows 11 Pro

- Status: **Standar Saat Ini & Masa Depan**
- Digunakan untuk:

  - Endpoint modern
  - Deployment baru
  - High security workstation

---

## 📄 Standar Dokumen OS

Setiap sistem operasi **WAJIB** memiliki file berikut:

| Dokumen            | Deskripsi                               |
| ------------------ | --------------------------------------- |
| INSTALL.md         | Instalasi OS & konfigurasi dasar        |
| HARDENING.md       | Hardening keamanan sesuai praktik terbaik |
| TROUBLESHOOTING.md | Masalah umum & solusi teknis            |

---

## 🔐 Keamanan & Kepatuhan

Dokumentasi hardening mengacu pada:

- CIS Benchmark (Linux & Windows)
- Microsoft Security Baseline
- Praktik Terbaik Firewall & Jaringan
- Prinsip Hak Akses Minimum (Least Privilege)
- Audit & Logging

> ⚠️ **Catatan Penting:**
> Beberapa hardening dapat memengaruhi aplikasi.
> **Wajib diuji di staging / test environment sebelum production.**

---

## 🛠️ Target Pengguna

Dokumentasi ini ditujukan untuk:

- DevOps Engineer
- System Administrator
- Network Engineer
- Cyber Security Engineer
- IT Infrastructure Team
- IT Auditor

---

## 🔁 Alur Implementasi Standar

```text
INSTALL.md
   ↓
HARDENING.md
   ↓
APLIKASI / SERVICE
   ↓
VALIDASI
   ↓
PRODUCTION
```

---

## 🚀 Rencana Pengembangan

- [ ] Tambah OS Legacy (Ubuntu 20.04)
- [ ] CIS Benchmark Mapping Detail
- [ ] Automation Script (Bash / PowerShell)
- [ ] Ansible Role & GPO Reference
- [ ] Diagram Arsitektur Infrastruktur
- [ ] Integrasi SIEM / Central Logging
