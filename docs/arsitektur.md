# Arsitektur Portal Berita Kampus

Portal Berita Kampus merupakan sistem informasi yang digunakan untuk menyampaikan berita, informasi, dan kegiatan terbaru di lingkungan kampus. Pengguna sistem terdiri dari pembaca, penulis berita, serta admin atau redaksi yang bertugas mengelola publikasi berita. Permasalahan yang ingin diselesaikan adalah penyebaran informasi kampus yang belum terpusat sehingga pembaca kesulitan memperoleh informasi terbaru secara mudah. Sistem ini menyediakan fasilitas membaca berita, mengirim artikel, memberikan komentar, serta mengelola dan menerbitkan berita secara terpusat.

Dokumen terkait:
- [Kebutuhan Sistem](./kebutuhan.md)
- [Keputusan Solusi](./keputusan.md)
- [Architecture Decision Records](./adr/)

## D.1 Diagram Konteks (Level 1)

Diagram konteks menggambarkan interaksi antara Portal Berita Kampus dengan pihak-pihak yang menggunakan sistem. Pengguna dibagi menjadi pembaca, penulis berita, dan admin atau redaksi.

```mermaid
flowchart LR
pembaca["PEMBACA<br/>Membaca berita dan memberikan komentar"]
penulis["PENULIS<br/>Menulis dan mengirim artikel berita"]
admin["ADMIN / REDAKSI<br/>Memeriksa dan menerbitkan berita"]

sistem["PORTAL BERITA KAMPUS<br/>Sistem penyedia informasi dan publikasi berita kampus"]

pembaca -- "Mencari berita, mengirim komentar" --> sistem
sistem -- "Menampilkan berita dan komentar" --> pembaca

penulis -- "Mengirim artikel dan foto berita" --> sistem
sistem -- "Memberikan informasi status artikel" --> penulis

admin -- "Mengelola, menyunting, dan menerbitkan berita" --> sistem
sistem -- "Menampilkan data artikel dan komentar" --> admin

classDef kita fill:#0B1250,stroke:#0B1250,color:#fff
class sistem kita
```

Pada diagram tersebut, Portal Berita Kampus menjadi sistem utama yang berinteraksi langsung dengan tiga jenis pengguna. Pembaca dapat mencari berita dan memberikan komentar, penulis dapat mengirim artikel beserta foto, sedangkan admin atau redaksi bertugas memeriksa, menyunting, dan menerbitkan berita.

## D.2 Diagram Container (Level 2)

Diagram container menggambarkan komponen utama yang membentuk Portal Berita Kampus. Arsitektur menggunakan model Public Cloud dengan pendekatan IaaS. Provider yang menjadi kandidat adalah Amazon Web Services (AWS) dengan region Jakarta `ap-southeast-3` dan Google Cloud dengan region Jakarta `asia-southeast2`.

```mermaid
flowchart LR
user["PENGGUNA<br/>Browser Web"]

subgraph cloud["PUBLIC CLOUD IaaS · AWS Jakarta ap-southeast-3 / Google Cloud Jakarta asia-southeast2"]
    subgraph network["Jaringan Privat · VPC / VPC Network"]
        web["Aplikasi Portal Berita Kampus<br/>Laravel 11 · PHP 8.3 · Linux VM"]
        db[("Database Berita Kampus<br/>PostgreSQL · Linux VM terpisah")]
    end

    file[("Object Storage<br/>Amazon S3 / Google Cloud Storage")]
end

user -- "HTTPS" --> web
web -- "PostgreSQL Protocol, TLS · Port 5432" --> db
web -- "HTTPS REST API" --> file

classDef luar fill:#EEF0F8,stroke:#8A8FA0,stroke-dasharray: 5 5
class user luar
```

### Penjelasan Komponen

1. **Pengguna (Browser Web)**

   Pengguna mengakses Portal Berita Kampus melalui browser menggunakan koneksi HTTPS. Pengguna dapat membaca berita, mengirim artikel, memberikan komentar, serta mengelola publikasi sesuai hak aksesnya.

2. **Aplikasi Portal Berita Kampus**

   Aplikasi web ditempatkan pada Virtual Machine (VM) dan bertugas menjalankan seluruh fungsi utama portal, seperti pengelolaan berita, akun pengguna, kategori, komentar, dan publikasi artikel. Teknologi aplikasi yang diusulkan adalah Laravel 11 dan PHP 8.3 pada Linux VM.

3. **Database Berita Kampus**

   Database ditempatkan pada VM yang terpisah dari aplikasi untuk memisahkan beban pemrosesan dan penyimpanan data. PostgreSQL diusulkan sebagai DBMS untuk menyimpan akun penulis, data berita, kategori, komentar pembaca, dan informasi lainnya.

4. **Object Storage**

   Object storage digunakan untuk menyimpan file gambar atau foto berita yang diunggah oleh penulis. Kandidat layanan yang digunakan adalah Amazon S3 pada AWS atau Google Cloud Storage pada Google Cloud.

5. **Public Cloud IaaS**

   Infrastruktur sistem direncanakan menggunakan layanan Public Cloud IaaS. AWS dengan region Jakarta `ap-southeast-3` dan Google Cloud dengan region Jakarta `asia-southeast2` menjadi kandidat provider yang akan dibandingkan sebelum penetapan akhir.

### Komunikasi Antar Komponen

- Pengguna mengakses aplikasi menggunakan HTTPS.
- Aplikasi berkomunikasi dengan database menggunakan protokol PostgreSQL melalui koneksi TLS pada port 5432.
- Aplikasi mengakses object storage menggunakan HTTPS REST API.
- Database ditempatkan dalam jaringan privat dan aksesnya dibatasi hanya untuk aplikasi yang berwenang.

### Catatan Arsitektur

Arsitektur ini mengikuti keputusan sementara pada `keputusan.md`, yaitu ALT 2 (IaaS) dengan pendekatan Public Cloud. AWS dan Google Cloud masih berstatus kandidat sehingga belum ditetapkan sebagai provider final.

Laravel 11, PHP 8.3, dan PostgreSQL merupakan asumsi teknologi awal dalam rancangan ini dan perlu dikonfirmasi melalui keputusan teknis proyek. Pemilihan provider, spesifikasi VM, konfigurasi jaringan, dan layanan penyimpanan akan ditetapkan setelah perbandingan biaya dan pemeriksaan ketersediaan layanan di region Jakarta selesai dilakukan.