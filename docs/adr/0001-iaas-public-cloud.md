
# 0001 · Memilih IaaS pada Public Cloud

Status: Diusulkan
Tanggal: 2026-12-24

## Konteks

Portal Berita Kampus merupakan aplikasi web yang
digunakan pembaca, penulis, dan admin untuk
mengelola serta membaca berita kampus.

Jumlah pembaca normal diperkirakan 500 orang per
hari dan dapat meningkat menjadi 20.000 orang
ketika berita viral, atau sekitar 40 kali lipat.

Pada skenario 10.000 pengguna, kebutuhan sistem
diperkirakan mencapai 200 RPS, 16 vCPU yang dibagi
ke dalam 4 mesin, total RAM 4 GB, dan bandwidth
puncak 1,6 Gbps.

Target layanan adalah uptime 99,9% per bulan dan
latency p95 kurang dari 2 detik.

Kriteria dengan bobot tertinggi adalah performa
dan skalabilitas sebesar 30%, diikuti biaya
operasional sebesar 25%.

## Keputusan

Kami memilih ALT 2, yaitu Infrastructure as a
Service (IaaS) dengan model deployment Public
Cloud karena memperoleh nilai tertinggi sebesar
3,95 pada matriks keputusan.

Model ini memungkinkan aplikasi, database, dan
penyimpanan foto dipisahkan serta kapasitas
komputasi ditingkatkan ketika terjadi lonjakan
pengunjung.

## Alternatif yang ditolak

- ALT 1 – VPS (skor 3,05): biaya lebih murah,
  tetapi kapasitas dan ketersediaannya lebih
  terbatas apabila aplikasi dan database berada
  dalam satu server.

- ALT 3 – PaaS (skor 3,75): lebih mudah dikelola,
  tetapi fleksibilitas pemindahan aplikasi lebih
  terbatas.

- ALT 4 – Kubernetes (skor 3,60): mendukung
  skalabilitas container, tetapi pengelolaannya
  lebih kompleks dan berpotensi membutuhkan
  biaya lebih besar.

## Konsekuensi

- (+) Aplikasi, database, dan penyimpanan foto
  dapat dipisahkan.
- (+) Kapasitas server dapat ditingkatkan sesuai
  kebutuhan pengunjung.
- (+) Infrastruktur fleksibel untuk dikembangkan.
- (-) Tim harus mengelola VM, jaringan, dan
  keamanan infrastruktur.
- (-) Uji kepekaan menunjukkan ALT 2 tetap menang
  saat bobot performa turun menjadi 20 maupun
  naik menjadi 40, dengan skor masing-masing
  3,80 dan 4,10.
- (-) Risiko lock-in dikurangi dengan PostgreSQL,
  format backup standar, dan dokumentasi
  konfigurasi infrastruktur.
