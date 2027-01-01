# Runbook · Alert: error rate 5xx > 5% (pending 30 s)

**Pemilik:** Kelompok 10  
**Diperbarui:** 2027-01-01

**Grafana:** Alerting → Alert rules → tb-kel10 → error rate 5xx > 5%

## 1. Gejala dan dasbor

- Alert berubah dari Pending menjadi Firing.
- Endpoint `/health` dapat mengalami error 503.
- Halaman `/` dapat mengalami error 500.
- Hasil latihan D.2:
  - Database dihentikan: 09:10:07 (waktu terminal).
  - Pending: 16:10:40 WIB.
  - Firing: 16:11:10 WIB.
  - Selisih Pending ke Firing: 30 detik.
  - Database dinyalakan kembali: 09:16:17 (waktu terminal).

## 2. Cek cepat (maksimal 5 menit)

Periksa endpoint kesehatan aplikasi:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/health
```

Periksa status container:

```bash
docker compose ps
```

Periksa log aplikasi:

```bash
docker compose logs app --tail 20
```

## 3. Mitigasi (jika ... maka ...)

- Jika database mati, jalankan:

```bash
docker compose start db
```

- Tunggu sampai database berstatus `healthy`.
- Periksa kembali endpoint `/health` sampai menghasilkan HTTP 200.
- Jika deployment terbaru menyebabkan gangguan, lakukan rollback ke versi sebelumnya.

## 4. Eskalasi

- Jika 15 menit belum pulih, hubungi Incident Commander (IC) melalui grup WhatsApp kelompok.
- Jika data pribadi terdampak, IC menentukan tindakan dan penanggung jawab pemberitahuan.

## 5. Rollback

- Jika deployment menyebabkan gangguan, deploy ulang tag image sebelumnya melalui fitur Rollback Render.
- Insiden dinyatakan pulih jika `/health` mengembalikan HTTP 200 dan alert kembali Normal.
