# Runbook · Alert: error rate 5xx > 5% (pending 30 s)
Pemilik: Kelompok No · Diperbarui: 2026-MM-DD
Grafana: Alerting › Alert rules › tb-kelNo › error rate 5xx > 5%
## 1. Gejala dan dasbor
- Alert Pending lalu Firing; /health menjawab 503; halaman / menjawab 500
- Uji kelompok (D.2): db mati JAM -> Pending +.. s -> Firing +.. s
## 2. Cek cepat (<= 5 menit)
curl -s -o /dev/null -w "%{http_code}\n" $URL/health
docker compose ps # lab: db Up (healthy)?
docker compose logs app --tail 20 # lab: PHP Fatal error / SQLSTATE?
- Production: tab Logs Render; deploy dalam 1 jam terakhir? (tab Actions)
## 3. Mitigasi (jika ... maka ...)
- db mati -> nyalakan db (lab: docker compose start db), tunggu /health 200
- deploy < 1 jam lalu -> rollback (langkah 5)
## 4. Eskalasi
- 15 menit belum pulih -> panggil IC (NAMA) lewat grup WA kelompok
- Data pribadi terdampak? -> NAMA memutuskan, NAMA menulis pemberitahuan
## 5. Rollback
- Render: deploy ulang tag image sebelumnya (fitur Rollback di Render)
- Pulih bila /health 200 dan alert kembali Normal