Dokumentasi Pengujian – Portal Berita Kampus

D.1 Kebutuhan dan Kriteria Lulus

Pengujian dilakukan untuk memastikan bahwa Portal Berita Kampus telah memenuhi kebutuhan fungsional dan target layanan yang ditentukan pada dokumen docs/kebutuhan.md.

Pengujian mencakup fitur login penulis, pengelolaan berita, pengelolaan kategori, upload foto berita, serta pencarian dan pembacaan berita. Selain itu, dilakukan pengujian performa untuk mengetahui kemampuan sistem dalam menangani pengguna bersamaan.

Tabel 1. Kebutuhan dan Kriteria Lulus

Kebutuhan (P9)

Skenario uji

Kriteria lulus

Login penulis

Login menggunakan akun valid dan tidak valid

Akun valid berhasil masuk dan akun tidak valid ditolak

Pengelolaan berita

Tambah, ubah, hapus, dan terbitkan artikel

Seluruh operasi berhasil dan perubahan tersimpan

Pengelolaan kategori

Tampilkan kategori dan artikel berdasarkan kategori

Kategori tampil dan artikel sesuai kategori

Upload foto berita

Upload foto valid dan file tidak valid

Foto valid berhasil diunggah dan file tidak valid ditolak

Pencarian dan pembacaan berita

Buka daftar berita, detail artikel, dan pencarian berdasarkan kata kunci

Artikel tampil dan hasil pencarian sesuai kata kunci

Melayani pengguna bersamaan

k6: 25, 50, dan 100 VU, masing-masing 1 menit

p95 < 2 detik

Jarang mengalami kegagalan

Pantau http_req_failed selama load test

Error rate < 1%

Ketersediaan layanan

Uptime monitor setiap 5 menit selama minimal 24 jam

Target uptime 99,9% per bulan

Keterangan

Jumlah pengguna virtual pada pengujian beban dibatasi maksimal 100 VU sesuai ketentuan modul. Target latency sebesar p95 < 2 detik mengacu pada target layanan dalam dokumen kebutuhan sistem. Target uptime sebesar 99,9% per bulan juga mengacu pada dokumen P9.

Hasil pengujian aktual akan dicatat pada tabel hasil pengujian setelah seluruh skenario dijalankan.