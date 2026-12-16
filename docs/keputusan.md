# Keputusan Solusi · Portal Berita Kampus

## 1. Cek regulasi (syarat wajib dulu)

| Pertanyaan | Kasus kami | Regulasi → perlakuan |
| :--- | :--- | :--- |
| Ada data pribadi? | ya, akun penulis dan komentar pembaca | UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi → menjadi persyaratan perlindungan dan keamanan data pengguna |
| Instansi pemerintah? | Mengikuti skenario PSE privat. Jika kampus berstatus PTN dan sistem termasuk PSE lingkup publik, wajib menggunakan region Indonesia | PP No. 71 Tahun 2019 → lokasi pengelolaan, pemrosesan, dan penyimpanan sistem serta data mengikuti klasifikasi PSE |
| Kesehatan atau bank? | Tidak | Permenkes dan POJK tidak berlaku pada kasus ini |
| Dibuka online? | ya, portal berita dapat diakses oleh masyarakat melalui internet | Ketentuan PSE → Kewajiban pendaftaran PSE sesuai kategori penyelenggara dan peraturan yang berlaku |


## 2. Alternatif

| Alternatif | Layanan + padanan (2 provider) | Estimasi biaya dasar/bulan | Lolos? |
|---|---|---:|---|
| ALT 1 | VPS: Biznet Gio NEO Lite SS 2.2 dan IDCloudHost Basic Standard. Keduanya menyediakan VPS dengan 2 vCPU dan RAM 2 GB. | Biznet Gio: Rp109.000; IDCloudHost: Rp87.000. | Lolos bersyarat |
| ALT 2 | IaaS: Google Compute Engine dan Amazon EC2. Keduanya menyediakan mesin virtual untuk menjalankan aplikasi dan database secara terpisah. | Belum ditetapkan. Perlu dihitung melalui kalkulator harga masing-masing provider berdasarkan region dan spesifikasi yang sama. | Lolos bersyarat |
| ALT 3 | PaaS: Google App Engine dan Azure App Service. Keduanya menyediakan platform untuk menjalankan aplikasi tanpa mengelola seluruh infrastruktur server. | Google App Engine F2: sekitar Rp1.204.500; Azure App Service B2: sekitar Rp421.575. | Lolos bersyarat |
| ALT 4 | Kubernetes: Google Kubernetes Engine (GKE) dan Amazon Elastic Kubernetes Service (EKS). Keduanya menyediakan layanan Kubernetes terkelola untuk menjalankan aplikasi berbasis container. | Biaya pengelolaan cluster sekitar Rp1.204.500 pada masing-masing provider sebelum memperhitungkan kredit gratis dan biaya worker node. | Lolos bersyarat |

**Catatan Perhitungan:**

1. Perhitungan layanan berbasis jam menggunakan asumsi 730 jam per bulan.
2. Kurs perencanaan yang digunakan adalah Rp16.500/USD, bukan kurs transaksi yang dijamin.
3. Harga VPS ALT 1 merupakan harga paket dasar yang dipublikasikan provider.
4. Harga Google App Engine dan Azure App Service merupakan estimasi komponen layanan aplikasi, bukan total biaya sistem.
5. Biaya Kubernetes pada ALT 4 hanya memperhitungkan pengelolaan cluster. Biaya mesin virtual worker node, penyimpanan, jaringan, database, dan backup belum termasuk.
6. Biaya akhir setiap alternatif perlu dihitung dengan spesifikasi dan asumsi penggunaan yang setara. Komponen yang perlu diperhitungkan meliputi komputasi, database, penyimpanan foto, transfer data, dan backup.
7. Status **Lolos bersyarat** berarti alternatif dapat dipertimbangkan untuk skenario PSE lingkup privat, tetapi tetap harus diperiksa kembali kesesuaian lokasi penyimpanan, keamanan, dan ketentuan layanan penyedia cloud.

## 3. Kriteria dan bobot (total 100)

Kriteria penilaian ditentukan berdasarkan kebutuhan Portal Berita Kampus, terutama kemampuan menangani lonjakan pengunjung, biaya operasional, keamanan data, dan kemudahan pengelolaan sistem.

| No. | Kriteria | Bobot | Alasan |
|---|---|---:|---|
| 1 | Performa dan Skalabilitas | 30 | Portal harus mampu menangani lonjakan pengunjung ketika berita menjadi viral. |
| 2 | Biaya Operasional | 25 | Biaya harus sesuai dengan kemampuan anggaran pengelola kampus. |
| 3 | Keamanan dan Kepatuhan | 20 | Sistem menyimpan akun penulis dan komentar pembaca sehingga data harus dilindungi. |
| 4 | Ketersediaan dan Keandalan | 10 | Portal harus dapat diakses pembaca dengan gangguan seminimal mungkin. |
| 5 | Kemudahan Pengelolaan | 10 | Kampus tidak memiliki programmer khusus sehingga pengelolaan layanan harus mudah. |
| 6 | Fleksibilitas dan Portabilitas | 5 | Sistem diharapkan dapat dikembangkan atau dipindahkan ke layanan cloud lain. |
| | **Total** | **100** | |


**Bobot Tertinggi:** Performa dan Skalabilitas (30) karena portal berita memiliki pola beban spiky. Ketika berita menjadi viral, jumlah pengunjung dapat meningkat hingga puluhan ribu dalam beberapa jam sehingga layanan cloud harus mampu menyesuaikan kapasitasnya.

## 4. Matriks keputusan (skor 1–5)

Keterangan: 1 = sangat kurang, 2 = kurang, 3 = cukup, 4 = baik, 5 = sangat baik.

| Kriteria | Bobot | ALT 1 | ALT 2 | ALT 3 | ALT 4 |
|---|:---:|:---:|:---:|:---:|:---:|
| Performa dan Skalabilitas | 30 | 2 | 5 | 4 | 5 |
| Biaya Operasional | 25 | 5 | 3 | 3 | 2 |
| Keamanan dan Kepatuhan | 20 | 2 | 4 | 4 | 4 |
| Ketersediaan dan Keandalan | 10 | 3 | 4 | 4 | 4 |
| Kemudahan Pengelolaan | 10 | 3 | 3 | 5 | 2 |
| Fleksibilitas dan Portabilitas | 5 | 4 | 4 | 2 | 4 |
| **Nilai Total** | **100** | **3,05** | **3,95** | **3,75** | **3,60** |

**Alasan Pemberian Skor:**

- **ALT 1 – VPS:** Biaya relatif terjangkau dan mudah dipahami, tetapi kapasitas dan ketersediaan lebih terbatas jika seluruh aplikasi dan database berada dalam satu server.
- **ALT 2 – IaaS:** Memiliki fleksibilitas tinggi karena aplikasi, database, dan penyimpanan dapat dipisahkan serta kapasitas server dapat ditingkatkan.
- **ALT 3 – PaaS:** Lebih mudah dikelola karena sebagian infrastruktur ditangani penyedia, tetapi fleksibilitas pemindahan aplikasi dapat lebih terbatas.
- **ALT 4 – Kubernetes:** Mendukung penskalaan aplikasi dan pengelolaan container, tetapi konfigurasi dan operasionalnya lebih kompleks serta berpotensi membutuhkan biaya lebih besar.

ALT 2 memperoleh nilai tertinggi dalam simulasi awal karena memiliki keseimbangan antara performa, skalabilitas, keamanan, dan fleksibilitas.

## 5. Uji kepekaan
Uji kepekaan dilakukan dengan mengubah bobot kriteria Performa dan Skalabilitas sebesar ±10 poin. Bobot kriteria lainnya disesuaikan secara proporsional agar total bobot tetap 100.

| Skenario | Bobot Performa dan Skalabilitas | Nilai ALT 1 | Nilai ALT 2 | Nilai ALT 3 | Nilai ALT 4 | Pemenang |
|---|---:|---:|---:|---:|---:|---|
| Bobot turun 10 poin | 20 | 3,20 | 3,80 | 3,71 | 3,40 | ALT 2 |
| Bobot awal | 30 | 3,05 | 3,95 | 3,75 | 3,60 | ALT 2 |
| Bobot naik 10 poin | 40 | 2,90 | 4,10 | 3,79 | 3,80 | ALT 2 |

**Kesimpulan Uji Kepekaan:**

Berdasarkan simulasi, ALT 2 tetap memperoleh nilai tertinggi meskipun bobot Performa dan Skalabilitas dinaikkan atau diturunkan sebesar 10 poin. Artinya, keputusan sementara memilih IaaS cukup stabil terhadap perubahan bobot kriteria tersebut.

## 6. Keputusan
Berdasarkan hasil matriks keputusan dan uji kepekaan, ALT 2 – IaaS memperoleh nilai tertinggi sebesar 3,95. Oleh karena itu, ALT 2 menjadi alternatif yang direkomendasikan sementara. Penetapan keputusan akhir dilakukan setelah perbandingan biaya keseluruhan dan pemeriksaan ketersediaan layanan pada region Indonesia selesai dilakukan.

- **Alternatif:** ALT 2 – IaaS, karena:
  1. Mendukung pemisahan aplikasi, database, dan penyimpanan foto.
  2. Kapasitas komputasi dapat ditingkatkan ketika terjadi lonjakan pengunjung.
  3. Memberikan fleksibilitas dalam pengelolaan dan pengembangan sistem.

- **Model deployment:** Public Cloud dengan pendekatan IaaS.

- **Provider dan region:** Provider yang dibandingkan adalah Amazon Web Services (AWS) dengan region Jakarta `ap-southeast-3` dan Google Cloud dengan region Jakarta `asia-southeast2`. Keduanya menjadi kandidat untuk perbandingan biaya dan layanan sebelum pemilihan akhir.

- **Risiko lock-in dan exit plan:** Ketergantungan terhadap layanan khusus penyedia cloud dapat menyulitkan pemindahan sistem. Untuk mengurangi risiko tersebut, aplikasi menggunakan teknologi yang umum, database PostgreSQL, format backup standar, serta dokumentasi konfigurasi infrastruktur. File foto disimpan dalam format umum agar dapat dipindahkan ke layanan penyimpanan lain. Jika perlu berpindah provider, database dan file dapat diekspor, kemudian aplikasi dipasang kembali pada infrastruktur tujuan.

- **Ditinjau ulang bila:** Biaya operasional melebihi anggaran, jumlah pengunjung meningkat secara signifikan, kebutuhan penyimpanan bertambah, target uptime tidak tercapai, atau terdapat perubahan regulasi dan kebijakan penyedia cloud.