
# 0003 · Memilih Region Jakarta untuk Infrastruktur Cloud

Status: Diusulkan
Tanggal: 2026-12-24

## Konteks

Portal Berita Kampus menyimpan data akun
penulis, komentar pembaca, artikel, dan foto
berita sehingga keamanan dan lokasi penyimpanan
data perlu diperhatikan.

Berdasarkan pemeriksaan regulasi, proyek
memperhatikan UU No. 27 Tahun 2022 tentang
Pelindungan Data Pribadi dan PP No. 71 Tahun
2019 tentang Penyelenggaraan Sistem dan
Transaksi Elektronik.

Apabila kampus berstatus PTN dan sistem termasuk
PSE lingkup publik, penggunaan region Indonesia
menjadi persyaratan sesuai ketentuan yang berlaku.

Kandidat provider yang dibandingkan adalah AWS
region Jakarta (ap-southeast-3) dan Google Cloud
region Jakarta (asia-southeast2).

## Keputusan

Kami memilih region Jakarta, Indonesia sebagai
lokasi infrastruktur Portal Berita Kampus.

Provider final belum ditetapkan dan akan dipilih
setelah perbandingan biaya, ketersediaan VM,
jaringan, dan layanan penyimpanan selesai dilakukan.

## Alternatif yang ditolak

- Region di luar Indonesia: tidak menjadi pilihan
  awal karena pengguna utama berada di Indonesia
  dan terdapat kebutuhan untuk memperhatikan
  klasifikasi PSE serta ketentuan lokasi data.

- AWS Jakarta dan Google Cloud Jakarta: keduanya
  masih menjadi kandidat. Belum ada provider
  yang ditolak karena perbandingan akhir belum
  dilakukan.

## Konsekuensi

- (+) Infrastruktur berada lebih dekat dengan
  pengguna utama di Indonesia.
- (+) Mempermudah pemenuhan kebutuhan lokasi
  penyimpanan apabila diwajibkan oleh klasifikasi
  PSE.
- (-) Biaya layanan dapat berbeda dibandingkan
  region lainnya.
- (-) Ketersediaan VM, jaringan, dan object
  storage perlu diperiksa pada region pilihan.
- (-) Keputusan provider masih harus diselesaikan
  berdasarkan perbandingan biaya dan layanan.
