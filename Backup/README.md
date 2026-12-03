# Backup

Dokumentasi pencadangan dan sinkronisasi data antar server.

| Dokumen | Cakupan |
| --- | --- |
| [Rsync](Rsync/README.md) | Instalasi rsync di Ubuntu 24.04, sinkronisasi lokal/remote, verifikasi hasil |

## Hal yang wajib ditentukan sebelum pencadangan

1. **Apa yang dicadangkan** — data aplikasi, konfigurasi, dan basis data
   (dump, bukan hanya berkasnya).
2. **Ke mana** — disk terpisah, server lain, atau object storage; jangan satu
   disk dengan sumbernya.
3. **Seberapa sering** — jadwal harian/mingguan, dan berapa lama disimpan.
4. **Bagaimana memulihkan** — prosedur restore yang sudah pernah dicoba, bukan
   hanya asumsi.
5. **Apakah berhasil** — log, ukuran, dan pemeriksaan berkala terhadap hasil
   salinan.

## Pola perintah

```bash
# salinan harian dengan rsync, lalu cek ukuran hasil
rsync -aHAX --delete /srv/data/ /backup/data/
du -sh /backup/data
```

Untuk basis data, hentikan tulis atau pakai dump konsisten lebih dulu:

```bash
mysqldump --single-transaction --routines --triggers <db> > /backup/<db>-$(date +%F).sql
```

## Catatan

- `--delete` menghapus berkas di tujuan yang sudah tidak ada di sumber; salah
  menulis sumber/tujuan bisa menghapus data. Uji dengan `--dry-run` lebih dulu.
- Cadangan yang belum pernah di-restore belum terbukti berguna.
