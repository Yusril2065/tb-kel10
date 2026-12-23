# Portal Berita Kampus · Kelompok 10 (Kasus No. 10)
Portal Berita Kampus merupakan sistem informasi berbasis web yang digunakan untuk mengelola dan menyampaikan berita serta informasi kegiatan kampus secara daring. Sistem ini membantu pihak kampus dalam mempublikasikan artikel, informasi, dan pengumuman agar dapat diakses dengan mudah oleh mahasiswa maupun masyarakat umum.

## Anggota
| NIM | Nama | Peran (Tabel 0) |
|-----|------|-----------------|
| 24161562067 | Muhammad Khafidz M. | Analis Kebutuhan (docs/kebutuhan.md) | 
| 24161562065 | Muhammad Yusril Ihza Shidiq | Analis Keputusan (docs/keputusan.md + spreadsheet matrik) | 
| 24161562075 | Muhammad Daffa Rizantha | Analis Arsitektur (docs/arsitektur.md + diagram Mermaid) | 
| 24161562072 | Ahmad Fauzi Saputra | Penulis ADR (docs/adr/0001 s.d. 0003) | 

## Aplikasi dasar
Aplikasi dasar yang digunakan adalah Buku Tamu dari repository cc-24161562065-app milik Muhamad Yusril Ihza S. dipilih karena sudah memiliki struktur aplikasi berbasis PHP dan PostgreSQL yang dapat dijadikan fondasi untuk pengembangan Portal Berita Kampus. Selain itu, aplikasi telah digunakan dalam praktikum Docker Compose (P7) dan Kubernetes (P8), sehingga dapat dikembangkan sesuai kebutuhan proyek.

## Cara menjalankan
- Docker Compose (P7): Jalankan perintah docker compose up -d --build, kemudian buka aplikasi melalui http://localhost:8080.
- Kubernetes (P8): Manifest Kubernetes tersedia di k8s/app.yaml. Terapkan menggunakan perintah kubectl apply -f k8s/app.yaml.

## Dokumen desain
- [Kebutuhan](docs/kebutuhan.md)
- [Keputusan](docs/keputusan.md)
- [Arsitektur](docs/arsitektur.md)
- [ADR](docs/adr/)
