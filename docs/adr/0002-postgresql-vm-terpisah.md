
# 0002 · Menggunakan PostgreSQL pada VM Terpisah

Status: Diusulkan
Tanggal: 2026-12-17

## Konteks

Portal Berita Kampus membutuhkan database untuk
menyimpan akun penulis, data berita, kategori,
komentar pembaca, dan informasi lainnya.

Berdasarkan kebutuhan.md, data awal diperkirakan
sebesar 5 GB dengan pertumbuhan sekitar 5 GB
per tahun. Kebutuhan disk satu tahun termasuk
backup diperkirakan sebesar 20 GB.

Database perlu dipisahkan dari aplikasi agar
beban pemrosesan dan penyimpanan dapat dikelola
secara lebih terstruktur.

## Keputusan

Kami memilih PostgreSQL sebagai DBMS dan
menempatkannya pada VM terpisah dari VM aplikasi
di lingkungan Public Cloud IaaS.

Koneksi aplikasi ke database menggunakan
protokol PostgreSQL melalui TLS pada port 5432.

## Alternatif yang ditolak

- MySQL: tidak dipilih karena rancangan awal
  kelompok menetapkan PostgreSQL sebagai DBMS
  yang akan digunakan. Perbandingan skor antara
  keduanya belum tersedia.

- NoSQL: tidak dipilih karena data portal berita
  memiliki hubungan antartabel, seperti akun,
  berita, kategori, dan komentar, yang sesuai
  dengan model database relasional.

## Konsekuensi

- (+) Mendukung hubungan data secara relasional.
- (+) Database terpisah dari aplikasi sehingga
  pengelolaan resource lebih terstruktur.
- (+) PostgreSQL dapat digunakan pada berbagai
  provider cloud.
- (-) Tim bertanggung jawab terhadap backup,
  pembaruan, dan pemeliharaan database.
- (-) Database perlu diamankan menggunakan
  jaringan privat dan koneksi TLS.
- (-) Jika jumlah data bertambah, kapasitas
  penyimpanan dan resource database perlu
  ditingkatkan.
