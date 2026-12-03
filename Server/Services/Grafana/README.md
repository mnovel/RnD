# Grafana

Folder ini mengelompokkan dua stack observability yang berdiri sendiri. Keduanya
memakai Grafana sebagai antarmuka, tetapi datanya berbeda: satu metrik, satu log.

| Dokumen | Sumber data | Komponen |
| --- | --- | --- |
| [Prometheus](Prometheus/README.md) | Metrik (time series) | Prometheus, Node Exporter, Grafana |
| [Loki](Loki/README.md) | Log | Loki, Promtail, Grafana (Docker Compose) |

## Memilih

- Butuh grafik CPU/RAM/disk/HTTP dan alert berbasis angka → **Prometheus**.
- Butuh menelusuri log aplikasi/nginx dan menghubungkannya ke metrik → **Loki**.
- Keduanya bisa berjalan bersamaan; jalankan satu instance Grafana, lalu
  tambahkan Prometheus dan Loki sebagai data source.

## Catatan

- Port Prometheus (`9090`) dan Loki (`3100`) jangan dibuka ke internet; akses
  lewat Grafana atau tunnel dengan autentikasi.
- Retensi data diatur di masing-masing stack; sesuaikan dengan kapasitas disk
  sebelum dipakai produksi.
