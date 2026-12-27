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

## D.2 Hasil Uji Fungsional

### Tabel 2. Hasil Uji Fungsional

| ID | Langkah | Diharapkan | Aktual | Status |
|---|---|---|---|---|
| F-01 | Buka halaman utama | 200, judul tampil | 200 | Lulus |
| F-02 | Simpan nama "Ani" | 302, Ani muncul di daftar | 302 | Lulus |
| F-03 | Simpan nama kosong (curl) | Ditolak, 400 | 400 | Lulus |
| F-04 | Kirim nama[]=x (curl) | Ditolak, 400 | 500 | Gagal |
| F-05 | Buka /tidak-ada | 404 | 404 | Lulus |
| F-06 | /health saat DB normal | 200, db ok | 200 | Lulus |
| F-07 | /health saat DB mati (lokal) | 503, tanpa detail rahasia | 503 | Lulus |

Hasil pengujian fungsional: 6 dari 7 pengujian berhasil. F-04 masih gagal karena menghasilkan HTTP 500, bukan HTTP 400.

## D.3 Hasil Load Test

### Tabel 3. Hasil Pengujian k6

| Jumlah VU | Durasi | p95 | Error Rate | Total Request |
|---|---|---|---|---|
| 10 VU | 1 menit | 29.78 ms | 0% | 590 |
| 25 VU | 1 menit | 58.05 ms | 0% | 1433 |
| 50 VU | 1 menit | 110.34 ms | 0% | 2785 |
| 100 VU | 1 menit | 443.51 ms | 0% | 4807 |

Seluruh pengujian memenuhi threshold p95 < 1000 ms dan error rate < 1%.

## D.4 Availability dan Reliability

### Tabel 4. Hasil Availability dan Reliability

| Pengukuran | Hasil |
|---|---|
| Lama monitoring | 24 jam |
| Total pemeriksaan | 288 kali |
| Pemeriksaan berhasil | 288 |
| Pemeriksaan gagal | 0 |
| Uptime selama monitoring | 100% |
| Waktu pulih uji 1 | 21 detik |
| Waktu pulih uji 2 | 22 detik |
| Waktu pulih uji 3 | 21 detik |
| MTTR | 21.33 detik |
| Kode selain 200 saat deploy Render | 0 |

MTTR dihitung dari rata-rata tiga pengujian pemulihan, yaitu 21.33 detik.

## G. Target vs Hasil

### G.1 Tabel 5. Target vs Hasil

| Kriteria | Target | Hasil | Status | Catatan |
|---|---|---|---|---|
| Fungsional | Semua test case berhasil | 6 dari 7 berhasil | Belum | F-04 menghasilkan 500, seharusnya 400 |
| p95 halaman utama | < 2 detik | 443.51 ms (100 VU) | Lulus | Masih di bawah target |
| Error rate | < 1% | 0% | Lulus | Tidak ada request gagal |
| Uptime /health | 99.9% per bulan | 100% selama 24 jam | Belum | Belum ada data monitoring satu bulan |

### G.2 Tabel 6. Usulan SLO Awal

| Yang diukur (SLI) | Hasil P10 | Usulan SLO awal |
|---|---|---|
| Uptime /health per bulan | 100% selama pengamatan 24 jam | Minimal 99.9% |
| p95 halaman utama pada 100 VU | 443.51 ms | < 2 detik |
| Error rate saat load test | 0% | < 1% |

### Kesimpulan

Berdasarkan hasil pengujian, aplikasi Portal Berita Kampus telah memenuhi target performa dan error rate sampai dengan 100 VU. Uptime selama pengamatan 24 jam mencapai 100%. Namun, pengujian fungsional masih memiliki satu kegagalan pada F-04 yang perlu diperbaiki. Pengukuran uptime bulanan juga masih perlu dilanjutkan.
