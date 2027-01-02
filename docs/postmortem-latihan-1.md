# Postmortem (Latihan): Gangguan Database Portal Berita Kampus

**Tanggal:** 2027-01-02  
**Tingkat insiden:** SEV-1
**Status:** Draf  
**Prinsip:** Tanpa menyalahkan individu

## 1. Ringkasan

Pada latihan insiden, aplikasi Portal Berita Kampus mengalami gangguan ketika database dihentikan sementara. Grafana mendeteksi peningkatan error rate dan mengubah status alert dari Pending menjadi Firing. Tim kemudian melakukan pemulihan database sesuai Runbook.

## 2. Dampak

Berdasarkan hasil pengujian k6:

- Durasi pengujian: 5 menit.
- Total pemeriksaan: 5.457.
- Pemeriksaan berhasil: 4.430.
- Pemeriksaan gagal: 1.027.
- Persentase pemeriksaan gagal: 18,81%.
- Rata-rata waktu respons: 100,59 ms.
- Persentil ke-95 (p95): 359,82 ms.

**Durasi dampak:** [isi berdasarkan waktu database dihentikan sampai layanan pulih].

## 3. Linimasa (WIB)

| **Jam (WIB)** | **Kejadian** | **Keputusan/tindakan** |
|---|---|---|
| 14:55:10 | Notulis menghentikan database (`docker compose stop db`). | Memulai simulasi gangguan. |
| 14:55:20 | Alert Grafana berubah menjadi **Pending**. | IC mengidentifikasi gangguan berdasarkan alert. |
| 14:55:50 | Alert Grafana berubah menjadi **Firing**. | IC melakukan triase dan menentukan tingkat SEV. |
| 14:57:00 | Database dinyalakan kembali (`docker compose start db`). | Operasi melakukan mitigasi sesuai Runbook. |
| 14:57:19 | Endpoint `/health` menghasilkan HTTP 200. | Operasi memastikan aplikasi merespons normal. |
| 14:56:40 | History Grafana mencatat status **Normal**. | IC memantau pemulihan alert. |

**Catatan:** Waktu status Normal (14:56:40) tercatat lebih awal daripada pemeriksaan `/health` yang berhasil (14:57:19). Urutan ini perlu diverifikasi kembali melalui History Grafana dan terminal sebelum laporan ditetapkan sebagai final.

## 4. Akar masalah dan faktor pendukung

**Akar masalah:**

Database dihentikan sementara sebagai bagian dari simulasi gangguan. Akibatnya, aplikasi tidak dapat mengakses database dan sebagian permintaan menghasilkan kegagalan.

**Faktor pendukung:**

- Aplikasi bergantung pada database untuk menjalankan proses tertentu.
- Penghentian database menyebabkan peningkatan error rate.
- Alert Grafana membantu mendeteksi gangguan.
- Runbook menjadi panduan untuk melakukan pemeriksaan dan pemulihan.

## 5. Hal yang berjalan baik, kurang baik, dan beruntung

**Yang berjalan baik:**

- Grafana berhasil mendeteksi peningkatan error rate.
- Alert berubah dari Pending menjadi Firing.
- Database dapat dinyalakan kembali.
- Endpoint `/health` menunjukkan HTTP 200 setelah pemulihan.

**Yang perlu diperbaiki:**

- Pencatatan waktu penghentian dan pemulihan database perlu dilakukan lebih konsisten.
- Runbook perlu menjelaskan pemeriksaan log dan verifikasi pemulihan secara lebih rinci.
- Komunikasi status insiden perlu dicatat dengan waktu yang jelas.

**Yang beruntung:**

- Gangguan dilakukan dalam lingkungan praktikum.
- Database berhasil dinyalakan kembali.
- Tidak ada laporan kehilangan data dalam latihan ini.

## 6. Tindak lanjut

| Tindakan | Pemilik | Tenggat |
|---|---|---|
| Memperjelas langkah pemeriksaan log di Runbook | Anggota Operasi | [02-01-2027] |
| Menambahkan pencatatan waktu insiden | Notulis | [02-01-2027]] |
| Memperjelas prosedur komunikasi insiden | IC/Komunikasi | [02-01-2027]] |
| Melakukan review dan perbaikan Runbook melalui PR | Kelompok 10 | [02-01-2027]] |

## 7. Kesimpulan

Latihan menunjukkan bahwa monitoring dan alert Grafana dapat membantu mendeteksi gangguan aplikasi akibat database yang tidak tersedia. Pemulihan dilakukan dengan menjalankan kembali database dan memeriksa endpoint kesehatan aplikasi. Hasil latihan menjadi dasar untuk memperbaiki Runbook dan prosedur penanganan insiden berikutnya.
