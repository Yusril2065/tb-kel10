# Kebutuhan Sistem – Portal Berita Kampus (Kasus No. 10)

## 1. Workload

### 1.1 Jenis Workload
Jenis workload yang digunakan adalah **Web Application** karena sistem berupa portal berita kampus yang dapat diakses melalui browser. Pengguna dapat membaca berita, mencari artikel, melihat kategori, dan mengakses foto yang terdapat pada artikel.

### 1.2 Pola Beban
Pola beban sistem bersifat **spiky (lonjakan)**. Dalam kondisi normal, portal memiliki sekitar 500 pembaca per hari. Namun, ketika terdapat berita viral, jumlah pembaca dapat meningkat hingga puluhan ribu orang dalam beberapa jam.

### 1.3 Waktu Puncak dan Rasio Beban
Beban tertinggi diperkirakan terjadi ketika kampus menerbitkan berita penting, pengumuman, atau informasi yang sedang viral.

Sebagai gambaran, apabila jumlah pembaca meningkat dari 500 menjadi 20.000, maka:

Rasio = 20.000 / 500 = 40 kali

Dengan demikian, lonjakan jumlah pembaca dapat mencapai sekitar 40 kali dibandingkan angka pembaca harian normal. Angka ini merupakan indikator perkiraan lonjakan pembaca, bukan rasio RPS hasil pengukuran.

### 1.4 Sumber Daya yang Berpotensi Habis
Sumber daya yang berpotensi menjadi bottleneck pertama adalah **jaringan (bandwidth)** karena berita yang dibaca pengguna memuat foto dan konten halaman. Ketika berita viral, banyak pengguna dapat mengakses halaman yang sama secara bersamaan.

Selain jaringan, CPU dan RAM juga perlu diperhatikan ketika jumlah permintaan meningkat.

### 1.5 Strategi Kapasitas
Strategi kapasitas yang digunakan adalah:

- Menggunakan auto scaling untuk menambah kapasitas aplikasi ketika terjadi lonjakan pengunjung.
- Menggunakan caching untuk menyimpan halaman atau konten yang sering diakses.
- Menggunakan object storage untuk menyimpan foto berita.
- Memisahkan layanan aplikasi dan database agar pengelolaan sumber daya lebih mudah.
- Menggunakan load balancing untuk membagi permintaan ke beberapa server aplikasi.

## 2. Asumsi dan Hasil Pengukuran

Pengukuran penggunaan resource dilakukan menggunakan perintah `docker stats` pada container aplikasi dan database.

### 2.1 Hasil Pengukuran Docker Stats

| Parameter | Aplikasi | Database |
|---|---:|---:|
| CPU | 0,00% | 0,00% |
| RAM | 29,76 MiB | 47,64 MiB |

Total penggunaan RAM container:

29,76 MiB + 47,64 MiB = 77,40 MiB

Catatan: Angka CPU 0,00% merupakan hasil pengamatan saat pengambilan data dan bukan hasil pengujian ketika aplikasi menerima beban tinggi.

### 2.2 Tabel Asumsi

| Asumsi | Nilai | Sumber / Alasan |
|---|---:|---|
| Pengguna bersamaan saat puncak | 10% | Asumsi untuk memperkirakan pengguna aktif secara bersamaan |
| Jeda antar-request | 5 detik | Asumsi pola akses pengguna |
| Waktu CPU per request | 50 ms | Asumsi sesuai ketentuan modul karena tidak menggunakan ApacheBench |
| RAM aplikasi | 29,76 MiB | Hasil `docker stats` |
| RAM database | 47,64 MiB | Hasil `docker stats` |
| Total RAM container | 77,40 MiB | Penjumlahan RAM aplikasi dan database |
| RAM sistem operasi | 500 MiB | Asumsi sesuai modul |
| Data awal | 5 GB | Asumsi berdasarkan kebutuhan penyimpanan foto dan konten |
| Pertumbuhan data per tahun | 5 GB | Asumsi berdasarkan kebutuhan penyimpanan tahunan |
| Ukuran satu halaman | 1 MB | Asumsi ukuran halaman beserta konten yang dikirim |
| Headroom | 30% | Cadangan kapasitas untuk mengantisipasi lonjakan beban |

### 2.3 Keterangan Pengukuran

Pengujian ApacheBench (`ab`) tidak dilakukan sehingga nilai RPS aktual tidak tersedia. Oleh karena itu, perhitungan kebutuhan CPU menggunakan asumsi waktu CPU per request sebesar 50 ms atau 0,05 detik sesuai ketentuan Modul Praktikum 9.

Penggunaan RAM yang dicatat merupakan hasil pengamatan Docker Stats, bukan pengukuran pada kondisi beban puncak.

## 3. Perhitungan Kebutuhan Sistem

Perhitungan dilakukan untuk dua skenario, yaitu 1.000 pengguna dan 10.000 pengguna.

### 3.1 Skenario 1.000 Pengguna

**1. Menghitung pengguna bersamaan**

Rumus:

Pengguna bersamaan = Total pengguna × Persentase pengguna bersamaan

Perhitungan:

= 1.000 × 10%

= 100 pengguna

**2. Menghitung request per detik (RPS)**

Rumus:

RPS = Pengguna bersamaan / Jeda antar-request

Perhitungan:

= 100 / 5

= 20 RPS

**3. Menghitung kebutuhan vCPU**

Rumus:

vCPU kerja = RPS × Waktu CPU per request

Perhitungan:

= 20 × 0,05

= 1 vCPU

Menambahkan headroom 30%:

= 1 × 1,3

= 1,3 vCPU

Dibulatkan menjadi **2 vCPU**.

**4. Menghitung kebutuhan RAM**

Rumus:

RAM = (RAM aplikasi dan database + RAM OS) × 1,3

Perhitungan:

= (77,40 + 500) × 1,3

= 577,40 × 1,3

= 750,62 MiB

Dibulatkan menjadi **1 GB RAM**.

**5. Menghitung kebutuhan disk satu tahun**

Rumus:

Disk satu tahun = Data awal + Pertumbuhan data tahunan

Perhitungan:

= 5 GB + 5 GB

= 10 GB

Kebutuhan disk dengan backup:

= 10 GB × 2

= **20 GB**.

**6. Menghitung bandwidth puncak**

Rumus:

Bandwidth = RPS × Ukuran halaman × 8

Perhitungan:

= 20 × 1 MB × 8

= **160 Mbps**.

### 3.2 Skenario 10.000 Pengguna

**1. Menghitung pengguna bersamaan**

Rumus:

Pengguna bersamaan = Total pengguna × Persentase pengguna bersamaan

Perhitungan:

= 10.000 × 10%

= 1.000 pengguna

**2. Menghitung request per detik (RPS)**

Rumus:

RPS = Pengguna bersamaan / Jeda antar-request

Perhitungan:

= 1.000 / 5

= 200 RPS

**3. Menghitung kebutuhan vCPU**

Rumus:

vCPU kerja = RPS × Waktu CPU per request

Perhitungan:

= 200 × 0,05

= 10 vCPU

Menambahkan headroom 30%:

= 10 × 1,3

= 13 vCPU

Karena kebutuhan melebihi 8 vCPU, kapasitas dibagi menjadi beberapa mesin.

= 4 mesin × 4 vCPU

= **16 vCPU total**.

**4. Menghitung kebutuhan RAM**

Rumus:

RAM = (RAM aplikasi dan database + RAM OS) × 1,3

Perhitungan:

= (77,40 + 500) × 1,3

= 577,40 × 1,3

= 750,62 MiB

Dibulatkan menjadi **1 GB RAM per mesin**.

Untuk 4 mesin:

= 4 × 1 GB

= **4 GB RAM total**.

**5. Menghitung kebutuhan disk satu tahun**

Rumus:

Disk satu tahun = Data awal + Pertumbuhan data tahunan

Perhitungan:

= 5 GB + 5 GB

= 10 GB

Kebutuhan disk dengan backup:

= 10 GB × 2

= **20 GB**.

**6. Menghitung bandwidth puncak**

Rumus:

Bandwidth = RPS × Ukuran halaman × 8

Perhitungan:

= 200 × 1 MB × 8

= **1.600 Mbps atau 1,6 Gbps**.

### 3.3 Tabel Ringkasan Kebutuhan

| Kebutuhan | 1.000 Pengguna | 10.000 Pengguna |
|---|---:|---:|
| Pengguna bersamaan | 100 | 1.000 |
| Request per detik | 20 RPS | 200 RPS |
| vCPU setelah headroom | 2 vCPU | 4 × 4 vCPU |
| RAM per mesin | 1 GB | 1 GB |
| Jumlah mesin aplikasi | 1 mesin | 4 mesin |
| Total RAM | 1 GB | 4 GB |
| Disk satu tahun | 10 GB | 10 GB |
| Disk termasuk backup | 20 GB | 20 GB |
| Bandwidth puncak | 160 Mbps | 1.600 Mbps |

Catatan:
- Kebutuhan CPU dan RAM merupakan estimasi berdasarkan asumsi dan hasil pengamatan Docker Stats, bukan hasil pengujian beban produksi.
- Kapasitas disk menggunakan asumsi data awal 5 GB dan pertumbuhan 5 GB per tahun. Nilai tersebut tidak dikalikan berdasarkan jumlah pengguna karena kebutuhan penyimpanan kasus ini terutama diperkirakan berasal dari artikel dan foto.
- Perhitungan bandwidth menggunakan asumsi ukuran halaman sebesar 1 MB dan belum memperhitungkan optimasi caching atau CDN.

## 4. Target Layanan

Target layanan ditentukan agar portal berita kampus dapat diakses dengan baik oleh pembaca dan dapat digunakan oleh penulis untuk mengelola berita.

### 4.1 Uptime

Target uptime: **99,9% per bulan**.

Dengan asumsi satu bulan terdiri dari 30 hari, batas waktu tidak tersedia sekitar 43,2 menit per bulan.

### 4.2 Latency

Target latency: **p95 < 2 detik**.

Artinya, minimal 95% permintaan halaman utama diharapkan dapat diselesaikan dalam waktu kurang dari 2 detik.

### 4.3 Target Tambahan

- Sistem mampu menangani lonjakan jumlah pembaca ketika berita viral.
- Foto berita dapat ditampilkan tanpa memperlambat akses halaman secara berlebihan.
- Data artikel dan akun penulis tersimpan dengan baik.
- Database memiliki mekanisme backup secara berkala.

## 5. Kebutuhan Fungsional

1. **Login Penulis**  
   Sistem menyediakan fitur login agar penulis dapat masuk menggunakan akun masing-masing.

2. **Pengelolaan Berita**  
   Penulis dapat menambahkan, mengubah, menghapus, dan menerbitkan artikel berita.

3. **Pengelolaan Kategori**  
   Sistem menyediakan kategori berita untuk mengelompokkan artikel berdasarkan topik.

4. **Upload Foto Berita**  
   Penulis dapat mengunggah foto untuk melengkapi artikel yang diterbitkan.

5. **Pencarian dan Pembacaan Berita**  
   Pengunjung dapat melihat daftar berita, membuka artikel, dan mencari berita berdasarkan kata kunci.

---

**Kesimpulan**

Berdasarkan analisis kebutuhan, Portal Berita Kampus memiliki pola beban yang cenderung mengalami lonjakan ketika berita menjadi viral. Oleh karena itu, sistem membutuhkan arsitektur yang mendukung caching, load balancing, penyimpanan foto terpisah, dan auto scaling.

Pada skenario 1.000 pengguna, kebutuhan diperkirakan sebesar 2 vCPU dan 1 GB RAM. Pada skenario 10.000 pengguna, kebutuhan diperkirakan sebesar 16 vCPU yang dibagi ke dalam 4 mesin, dengan total RAM 4 GB. Estimasi ini menggunakan asumsi yang telah dijelaskan dan perlu divalidasi kembali melalui pengujian beban apabila sistem akan diterapkan pada lingkungan produksi.