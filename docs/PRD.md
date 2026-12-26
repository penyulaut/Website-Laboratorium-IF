# Product Requirements Document (PRD)
## Pengembangan Ulang Website Laboratorium Informatika (`Website-Laboratorium-IF`)

**Versi Dokumen:** 1.0  
**Tanggal:** 21 Desember 2026  
**Repository:** `penyulaut/Website-Laboratorium-IF`  
**Status:** Draft untuk Review & Persetujuan Pemilik Project  

---

## 1. Project Overview

**Website Laboratorium Informatika (Lab Infor)** adalah platform web resmi yang berfungsi sebagai pusat informasi publik, layanan digital laboratorium (jadwal, ketersediaan, dan pengajuan peminjaman/reservasi), serta sistem administrasi internal Laboratorium Informatika.

Berdasarkan hasil audit terhadap repository `penyulaut/Website-Laboratorium-IF`, proyek ini sebelumnya telah memiliki fondasi awal berupa aplikasi **React + Vite + Tailwind CSS v4** di sisi frontend dan **Express.js + MongoDB (Mongoose)** di sisi backend (`server/`). Namun, pengembangannya terhenti pada tahap prototipe awal sehingga masih terdapat banyak celah pada konsistensi UI/UX, kelengkapan fitur layanan dan administrasi, validasi logika bisnis, serta keamanan.

Pengembangan ulang ini bertujuan melanjutkan dan menyempurnakan platform secara terstruktur dan bertahap—dimulai dari **evaluasi kebutuhan dan perancangan UI/UX**, dilanjutkan dengan **redesign frontend**, lalu **penyempurnaan serta pengembangan backend dan database**.

---

## 2. Background & Problem Statement

### 2.1 Latar Belakang
Laboratorium Informatika (merujuk pada informasi kontak existing di Fakultas Teknik Universitas Sultan Ageng Tirtayasa) membutuhkan platform digital terpadu untuk melayani civitas akademika dalam mengakses informasi praktikum, jadwal penggunaan laboratorium, dokumen/modul pendukung, serta pengajuan peminjaman fasilitas secara terstruktur.

Pengembangan sebelumnya menghasilkan beberapa fitur dasar (status buka/tutup lab, artikel, kalender reservasi menggunakan FullCalendar, form reservasi, form kontak, dan panel admin sederhana), namun belum memiliki alur desain yang matang, belum mencakup manajemen inventaris, jadwal praktikum rutin, maupun akses dokumen, serta masih menyisakan beberapa bug teknis.

### 2.2 Rumusan Masalah (Berdasarkan Kondisi Repository Existing)
1. **Inkonsistensi & Kekurangan UI/UX Frontend:**
   - Masalah kontras visual (misalnya `Navbar.jsx` menambahkan class `bg-white` saat scroll sementara teks menu tetap putih; `Pengurus.jsx` menggunakan tabel putih dengan class `text-dark` yang tidak valid di Tailwind CSS).
   - Duplikasi kode pada halaman `Articles.jsx` dan `ArtikelFull.jsx`, serta belum tersedianya routing detail artikel (`/artikel/:id`) dan halaman 404.
   - `LabStatusBar` hanya dipasang di halaman utama (`App.jsx`) dan tidak tampil konsisten di halaman lain.
   - Navigasi utama belum menyediakan tautan langsung ke halaman Reservasi maupun Kepengurusan.
2. **Keterbatasan Layanan Laboratorium Digital:**
   - Kalender (`Calendar.jsx`) hanya menampilkan data `Reservasi` insidental dan belum memiliki modul terpisah untuk **Jadwal Praktikum/Kuliah Rutin**.
   - Belum ada mekanisme pelacakan status pengajuan reservasi oleh pemohon (atau notifikasi hasil persetujuan).
   - Belum ada informasi detail mengenai **Fasilitas & Inventaris** (hanya berupa 3 kartu statis di beranda) serta belum ada halaman **Dokumen/SOP/Modul Praktikum**.
   - Belum mendukung skenario multi-ruangan jika laboratorium memiliki lebih dari satu ruang.
3. **Bug Logika Bisnis & Celah Keamanan Backend:**
   - Endpoint `GET /reservasi` bersifat publik dan mengembalikan seluruh field dokumen reservasi termasuk `email` dan `nim` pemohon tanpa pembatasan (risiko privasi data).
   - Pengecekan bentrok jadwal pada `resvController.js` (`buatResv` & `updateResv`) tidak mengecualikan reservasi berstatus `Ditolak`, sehingga slot yang sudah ditolak tetap memblokir pengajuan baru.
   - `authController.js` dan `authMiddleware.js` memiliki fallback kredensial default (`admin@lab.local` / `admin123`) dan `JWT_SECRET` (`'dev-secret'`) yang berisiko jika environment variable tidak dikonfigurasi.
   - Endpoint `PATCH /artikel/:id` dan `DELETE /artikel/:id` sudah tersedia di backend, namun belum terhubung ke UI `AdminPanel.jsx`; penghapusan artikel juga belum menghapus file gambar terkait di `server/uploads/`.
   - Pesan error dan log pada `artikelController.js` masih menggunakan bahasa non-formal (`"Gaada njirr"`).
   - `README.md` tidak sinkron dengan kondisi aktual folder `server/` (tertulis masih kosong, padahal kode Express + Mongoose sudah ada).

---

## 3. Project Goals & Objectives

| No | Tujuan (Goals) | Sasaran Terukur (Objectives) |
|---|---|---|
| 1 | **Modernisasi Tampilan & Pengalaman Pengguna** | Melakukan redesign UI/UX yang responsif (mobile & desktop), konsisten secara visual, aksesibel, dan bebas dari bug kontras/navigasi. |
| 2 | **Kemudahan Akses Informasi Publik** | Menyajikan profil lab, struktur pengurus dinamis, fasilitas & inventaris, dokumentasi kegiatan/artikel, dan kontak secara terstruktur dan mudah dicari. |
| 3 | **Digitalisasi Layanan Laboratorium** | Menyediakan jadwal praktikum & kalender kegiatan yang akurat, informasi ketersediaan ruangan real-time, pengajuan peminjaman tanpa bentrok, serta akses dokumen/SOP. |
| 4 | **Sistem Administrasi Terintegrasi** | Membangun dashboard admin dengan RBAC (Role-Based Access Control) untuk mengelola pengguna, jadwal, peminjaman, inventaris, artikel, dokumen, dan pesan masuk. |
| 5 | **Maintainability & Skalabilitas** | Menjaga arsitektur kode yang bersih dan modular di atas stack existing (React + Vite + Tailwind + Express + MongoDB) dengan dokumentasi API dan struktur folder yang rapi. |

---

## 4. Target Users & User Personas

Berikut identifikasi 4 kelompok pengguna utama beserta kebutuhan, tujuan penggunaan, dan hak aksesnya:

### 4.1 Pengunjung Umum (Calon Mahasiswa, Tamu, Mitra, Masyarakat)
- **Deskripsi:** Pihak eksternal atau calon pengguna yang ingin mengenal profil, fasilitas, dan aktivitas Laboratorium Informatika.
- **Tujuan Penggunaan:** Mengetahui profil lab, melihat dokumentasi kegiatan/artikel, mengecek status operasional lab, dan menghubungi pengelola lab.
- **Hak Akses:** Hanya baca (Read-Only) pada seluruh halaman publik dan pengiriman pesan melalui formulir kontak.

### 4.2 Mahasiswa (Mahasiswa Aktif Informatika / Peminjam)
- **Deskripsi:** Mahasiswa yang mengikuti praktikum atau membutuhkan akses ruangan/peralatan laboratorium untuk tugas akhir, riset, atau kegiatan akademik.
- **Tujuan Penggunaan:** Melihat jadwal praktikum, mengecek ketersediaan ruangan/alat, mengunduh modul/SOP/dokumen lab, mengajukan reservasi/peminjaman lab, serta memantau status pengajuannya.
- **Hak Akses:** Akses penuh halaman publik, unduh dokumen publik/akademik, ajukan peminjaman/reservasi, dan cek status pengajuan milik sendiri (**TBD**: apakah memerlukan login mahasiswa atau cukup menggunakan kode/email pelacakan).

### 4.3 Asisten Laboratorium
- **Deskripsi:** Mahasiswa terpilih yang bertugas membantu pelaksanaan praktikum, menjaga operasional harian lab, serta melakukan verifikasi teknis di lapangan.
- **Tujuan Penggunaan:** Mengubah status buka/tutup lab secara real-time, mengelola jadwal piket/praktikum, meninjau dan memproses pengajuan peminjaman harian, memperbarui kondisi inventaris, serta mempublikasikan dokumentasi kegiatan.
- **Hak Akses:** Login ke sistem administrasi dengan role khusus (`asisten`) untuk operasional harian (status lab, verifikasi peminjaman, kelola jadwal, kelola artikel/dokumen, update inventaris), **tanpa** hak mengelola akun admin/super-admin.

### 4.4 Admin Laboratorium (Kepala Lab / Koordinator / Super Admin)
- **Deskripsi:** Pengelola utama dan penanggung jawab sistem Laboratorium Informatika.
- **Tujuan Penggunaan:** Mengawasi seluruh aktivitas laboratorium melalui dashboard ringkasan, menyetujui/menolak peminjaman prioritas, mengelola struktur kepengurusan, mengelola akun asisten/admin, serta mengaudit data inventaris dan pesan masuk.
- **Hak Akses:** Akses penuh (Super Admin / Admin) ke seluruh modul sistem administrasi, termasuk manajemen pengguna dan konfigurasi sistem.

---

## 5. User Needs & Pain Points

| Pengguna | Kebutuhan Utama (Needs) | Masalah Saat Ini (Pain Points) |
|---|---|---|
| **Pengunjung Umum** | Informasi profil lab yang kredibel, dokumentasi kegiatan terbaru, dan kontak yang mudah dihubungi. | Tampilan beranda kurang rapi di beberapa ukuran layar, daftar pengurus masih hardcoded & tabel kurang terbaca. |
| **Mahasiswa** | Kepastian jadwal praktikum vs jadwal kosong, proses booking lab yang jelas, bukti/status persetujuan reservasi, serta akses modul/SOP. | Tidak ada jadwal praktikum rutin di kalender; reservasi tidak memberi kode tracking/notifikasi; slot yang sudah ditolak admin masih memblokir pengajuan; tidak ada halaman dokumen/inventaris. |
| **Asisten Lab** | Cara cepat mengubah status buka/tutup lab, memproses permintaan peminjaman, dan mengelola konten artikel/dokumentasi. | Belum ada pemisahan role asisten vs super admin; admin tidak bisa edit/hapus artikel lewat UI; pesan kontak tidak bisa ditandai selesai atau dihapus. |
| **Admin Lab** | Dashboard ringkasan operasional, kontrol penuh terhadap akun pengguna, data inventaris yang tercatat rapi, dan keamanan sistem yang terjamin. | Tidak ada dashboard statistik; tidak ada modul inventaris, jadwal rutin, dan dokumen; tidak bisa hapus/edit akun admin lain; kredensial fallback & eksposur data di API masih lemah. |

---

## 6. Functional Requirements

Setiap fitur diklasifikasikan statusnya terhadap kondisi repository saat ini:
- **[Existing]**: Sudah ada dan berjalan dasar.
- **[Perlu Diperbaiki]**: Sudah ada sebagian, namun memiliki bug, duplikasi, atau keterbatasan.
- **[Baru]**: Belum tersedia di repository dan diusulkan untuk dibangun.

### A. Informasi Publik

| ID | Fitur | Status | Deskripsi Kebutuhan Fungsional |
|---|---|---|---|
| **FR-PUB-01** | **Beranda (Landing Page)** | `[Perlu Diperbaiki]` | Menampilkan status lab real-time, hero section dengan CTA utama (Jadwal & Reservasi), ringkasan profil, highlight fasilitas, artikel terbaru, pratinjau jadwal, dan kontak. Memperbaiki layout responsif dan mengaktifkan `LabStatusBar` secara global. |
| **FR-PUB-02** | **Profil & Kepengurusan Lab** | `[Perlu Diperbaiki]` | Menampilkan visi, misi, profil lab, dan daftar pengurus/asisten lab. Mengubah data pengurus dari hardcoded (`Pengurus.jsx`) menjadi dinamis dari database (atau minimal JSON/CMS terkelola admin) serta memperbaiki UI tabel/kartu profil. |
| **FR-PUB-03** | **Informasi Layanan & FAQ** | `[Baru]` | Halaman/bagian khusus yang menjelaskan tata tertib, jam operasional, layanan praktikum, prosedur peminjaman laboratorium, serta **FAQ (Frequently Asked Questions)** sebagai pusat bantuan mandiri bagi mahasiswa dan pengunjung. |
| **FR-PUB-04** | **Fasilitas & Inventaris Publik** | `[Perlu Diperbaiki]` | Mengembangkan 3 kartu statis di `App.jsx` menjadi halaman katalog fasilitas ruangan (kapasitas, spesifikasi PC/jaringan) dan daftar inventaris/peralatan yang dapat dipinjam beserta status ketersediaannya. |
| **FR-PUB-05** | **Artikel & Dokumentasi Kegiatan** | `[Perlu Diperbaiki]` | Menggabungkan duplikasi `Articles.jsx` & `ArtikelFull.jsx`, menambahkan route detail artikel (`/artikel/:id`), kategori/tag (**Kegiatan, Pengumuman, Info Praktikum, Rekrutmen Asisten**), serta fitur pencarian/filter. |
| **FR-PUB-06** | **Informasi & Formulir Kontak** | `[Existing]` | Menampilkan alamat, telepon, email, jam operasional, peta lokasi (Google Maps embed), dan form pengiriman pesan (`POST /kontak`) dengan validasi input dan feedback yang jelas. |

### B. Layanan Laboratorium

| ID | Fitur | Status | Deskripsi Kebutuhan Fungsional |
|---|---|---|---|
| **FR-SRV-01** | **Status Operasional Lab Real-Time** | `[Existing]` | Menampilkan indikator Lab `BUKA` / `TUTUP` beserta waktu pembaruan terakhir di seluruh halaman publik (`GET /status`). |
| **FR-SRV-02** | **Informasi Jadwal Praktikum** | `[Baru]` | Menampilkan jadwal praktikum rutin/perkuliahan (mata kuliah, dosen/asisten, hari, jam, ruangan) secara terpisah dari reservasi insidental agar mahasiswa mudah membedakan jadwal tetap dan slot kosong. |
| **FR-SRV-03** | **Kalender Kegiatan Terpadu** | `[Perlu Diperbaiki]` | Menggunakan FullCalendar (`Calendar.jsx`) untuk menampilkan gabungan jadwal praktikum, kegiatan lab, dan reservasi yang **Disetujui** (dan opsional Pending tanpa mengekspos data pribadi seperti email/NIM). |
| **FR-SRV-04** | **Informasi Ketersediaan Slot Lab** | `[Baru]` | Menampilkan slot waktu yang tersedia vs terpakai per tanggal pada ruangan lab utama (1 ruangan) sebelum mahasiswa mengisi form reservasi. |
| **FR-SRV-05** | **Pengajuan Peminjaman / Reservasi Lab** | `[Perlu Diperbaiki]` | Form pengajuan peminjaman lab tanpa login (`Reservation.jsx`) dengan input identitas, keperluan, pemilihan slot tanggal/waktu, serta **upload surat peminjaman ruangan** (PDF/gambar). Validasi slot agar tidak bentrok dengan jadwal praktikum maupun reservasi `Pending`/`Disetujui` (mengecualikan `Ditolak`), serta memberikan kode booking / pelacakan status. |
| **FR-SRV-06** | **Akses Dokumen & Modul Lab** | `[Baru]` | Halaman repositori dokumen publik untuk mengunduh SOP, tata tertib, formulir surat peminjaman, dan modul praktikum berdasarkan kategori. |
| **FR-SRV-07** | **Survei Kepuasan Laboratorium** | `[Baru]` | Formulir survei kepuasan bagi mahasiswa/pengguna lab (penilaian fasilitas, kebersihan ruangan, dan pelayanan asisten dengan skala 1–5 serta kritik/saran) tanpa wajib login. Mendukung tampilan ringkasan indeks kepuasan layanan lab secara publik (**TBD**). |

### C. Sistem Administrasi

| ID | Fitur | Status | Deskripsi Kebutuhan Fungsional |
|---|---|---|---|
| **FR-ADM-01** | **Login & Autentikasi (RBAC)** | `[Perlu Diperbaiki]` | Login menggunakan email & password dengan JWT. Memperluas role dari `super` & `admin` menjadi minimal `super_admin`, `admin`, dan `asisten` (serta opsi `mahasiswa` jika login mahasiswa diaktifkan). Menghapus hardcoded default credentials di kode sumber. |
| **FR-ADM-02** | **Dashboard Admin** | `[Baru]` | Halaman ringkasan pasca-login yang menampilkan metrik cepat: status lab saat ini, jumlah reservasi `Pending`, jumlah pesan kontak belum dibaca, ringkasan inventaris, dan jadwal hari ini. |
| **FR-ADM-03** | **Manajemen Pengguna & Pengurus** | `[Perlu Diperbaiki]` | Super Admin dapat membuat, melihat, mengubah role, mereset password, dan menonaktifkan/menghapus akun admin/asisten, serta mengelola data profil pengurus lab. |
| **FR-ADM-04** | **Manajemen Jadwal Praktikum** | `[Baru]` | CRUD jadwal praktikum/kegiatan rutin (mendukung jadwal berulang mingguan atau per semester) yang otomatis terintegrasi ke Kalender Kegiatan dan pengecekan bentrok reservasi. |
| **FR-ADM-05** | **Manajemen Peminjaman / Reservasi** | `[Perlu Diperbaiki]` | Admin/Asisten dapat melihat daftar reservasi beserta **pratinjau/unduh surat peminjaman ruangan**, memfilter status/tanggal, serta menyetujui (`Disetujui`) atau menolak (`Ditolak`) sesuai keterangan dengan catatan/alasan penolakan, atau menghapus data reservasi. |
| **FR-ADM-06** | **Manajemen Inventaris & Fasilitas** | `[Baru]` | CRUD data ruangan dan barang inventaris lab (kode barang, nama, kategori, jumlah, kondisi: Baik/Rusak/Maintenance, ketersediaan). |
| **FR-ADM-07** | **Manajemen Artikel & Dokumentasi** | `[Perlu Diperbaiki]` | Melengkapi fitur tambah artikel yang sudah ada dengan fitur **Edit** dan **Hapus** artikel di UI AdminPanel, termasuk pembersihan file gambar lama di server saat artikel dihapus. |
| **FR-ADM-08** | **Manajemen Dokumen** | `[Baru]` | Upload, kategorisasi, pembaruan, dan penghapusan dokumen/modul/SOP lab (PDF/DOCX) untuk ditampilkan di halaman Dokumen publik. |
| **FR-ADM-09** | **Manajemen Pesan Kontak** | `[Perlu Diperbaiki]` | Melihat daftar pesan masuk (`GET /kontak`), menandai pesan sudah dibaca/ditindaklanjuti, dan menghapus pesan spam/lama. |
| **FR-ADM-10** | **Manajemen & Rekap Survei Kepuasan** | `[Baru]` | Melihat dashboard rekapitulasi skor kepuasan per aspek dan per periode/semester, membaca daftar saran/masukan, serta mengekspor laporan survei untuk evaluasi Ketua Lab. |

---

## 7. Non-Functional Requirements

| Kategori | Spesifikasi Kebutuhan |
|---|---|
| **Usability & Accessibility** | Antarmuka responsif (mobile `360px+`, tablet `768px+`, desktop `1280px+`), rasio kontras teks memenuhi standar WCAG AA, feedback error/sukses yang jelas di setiap aksi form. |
| **Performance** | Waktu muat awal halaman publik (First Contentful Paint) < 2,5 detik pada koneksi standar; aset gambar dioptimasi (WebP/kompresi); ukuran payload API efisien dengan paginasi pada list artikel, reservasi, dan inventaris. |
| **Maintainability** | Struktur kode modular (pemisahan `services/api`, `components`, `pages`, `hooks` di frontend; `routes`, `controllers`, `models`, `middlewares`, `validators` di backend), bebas duplikasi komponen, dan lolos `eslint` tanpa error. |
| **Reliability** | Validasi input konsisten di sisi client dan server; penanganan error global di Express agar server tidak crash saat input tidak valid; mekanisme pencegahan *double-booking* jadwal. |
| **Compatibility** | Mendukung browser modern versi terbaru (Chrome, Edge, Firefox, Safari). |

---

## 8. User Stories

1. **Sebagai Pengunjung Umum**, saya ingin melihat profil, fasilitas, dan dokumentasi kegiatan Lab Informatika dengan tampilan yang rapi di HP maupun laptop, sehingga saya memahami layanan dan aktivitas lab.
2. **Sebagai Pengunjung Umum**, saya ingin mengirim pertanyaan melalui form kontak dan melihat konfirmasi pengiriman yang jelas, sehingga saya yakin pesan saya diterima pengelola lab.
3. **Sebagai Mahasiswa**, saya ingin melihat jadwal praktikum dan agenda lab pada kalender yang membedakan jadwal rutin dan reservasi, sehingga saya tahu kapan lab kosong.
4. **Sebagai Mahasiswa**, saya ingin mengajukan reservasi laboratorium untuk tanggal dan slot waktu yang tersedia serta mendapatkan status/kode pelacakan, sehingga saya tahu apakah pengajuan saya disetujui atau ditolak.
5. **Sebagai Mahasiswa**, saya ingin mengunduh SOP peminjaman dan modul praktikum dari satu halaman dokumen, sehingga saya tidak perlu mencari file di berbagai grup chat.
6. **Sebagai Asisten Lab**, saya ingin mengubah status lab (Buka/Tutup) dengan cepat dan memproses pengajuan reservasi yang masuk beserta catatan alasan jika ditolak, sehingga operasional harian berjalan lancar.
7. **Sebagai Admin Lab**, saya ingin melihat ringkasan reservasi pending, mengelola daftar inventaris alat, dan memperbarui artikel maupun struktur pengurus dari satu dashboard, sehingga administrasi lab terdokumentasi dengan baik.
8. **Sebagai Super Admin**, saya ingin mengelola akun asisten dan admin (tambah, ubah role, hapus), sehingga hak akses sistem tetap terkendali saat terjadi pergantian kepengurusan.

---

## 9. User Flow

### 9.1 Alur Pengajuan & Persetujuan Peminjaman Lab
```
[Mahasiswa] Buka Halaman Jadwal / Ketersediaan
     │
     ▼
Cek Slot Kosong (Kalender & Ketersediaan Ruangan)
     │
     ▼
Isi Form Reservasi (Nama, NIM, Email, Keperluan, Ruangan/Tanggal/Slot)
     │
     ▼
[Backend] Validasi Input & Cek Bentrok (Jadwal Rutin + Reservasi Pending/Disetujui)
     ├── Bentrok ──► Tampilkan Pesan Error ("Slot sudah terisi")
     └── Tersedia ─► Simpan Status "Pending" + Beri Kode Booking / Konfirmasi
                         │
                         ▼
[Asisten/Admin] Tinjau di Dashboard Manajemen Peminjaman
     ├── Setujui ──► Status "Disetujui" ──► Tampil di Kalender Publik
     └── Tolak ────► Status "Ditolak" (+ Alasan) ──► Slot Kembali Terbuka
```

### 9.2 Alur Login & Administrasi Sistem
```
[Admin / Asisten] Akses /admin/login
     │
     ▼
Input Email & Password ──► POST /auth/login
     ├── Gagal ──► Pesan Error Kredensial
     └── Sukses ─► Terima JWT + Role (super_admin / admin / asisten)
                       │
                       ▼
                 Dashboard Admin
     ┌─────────────────┼─────────────────┐
     ▼                 ▼                 ▼
[Semua Role Admin]  [Admin/Asisten]   [Khusus Super Admin]
- Status Lab        - Reservasi       - Manajemen Akun User
- Profil/Dashboard  - Jadwal Rutin    - Manajemen Pengurus
                    - Artikel/Dokumen
                    - Inventaris & Kontak
```

---

## 10. Sitemap & Information Architecture

### 10.1 Halaman Publik & Layanan
- `/` — **Beranda** (Status Lab Bar, Hero, Ringkasan Tentang Kami, Highlight Fasilitas, Artikel Terbaru, Pratinjau Jadwal, Kontak & Peta)
- `/profil` (atau `/#tentang` + `/pengurus`) — **Profil & Kepengurusan Lab** (Visi Misi, Struktur Pengurus Dinamis, Tata Tertib)
- `/fasilitas` — **Fasilitas & Inventaris** (Daftar Ruangan, Spesifikasi, Katalog Peralatan/Inventaris)
- `/jadwal` — **Jadwal & Kalender Kegiatan** (Jadwal Praktikum Rutin + Kalender FullCalendar Terintegrasi)
- `/reservasi` — **Pengajuan Peminjaman Lab** (Cek Ketersediaan + Form Pengajuan + Cek Status Pengajuan)
- `/artikel` — **Artikel & Dokumentasi Kegiatan** (Daftar Artikel, Pencarian/Filter Kategori)
  - `/artikel/:id` — **Detail Artikel** (Halaman khusus baca artikel lengkap)
- `/dokumen` — **Pusat Dokumen & Modul** (SOP, Formulir, Modul Praktikum)
- `/survei` — **Survei Kepuasan Lab** (Form penilaian layanan lab & informasi indeks kepuasan)
- `/faq` — **Pusat Bantuan & FAQ** (Pertanyaan umum seputar praktikum & prosedur peminjaman lab)

### 10.2 Halaman Administrasi (Terproteksi Auth)
- `/admin/login` — **Login Admin / Asisten**
- `/admin` — **Dashboard Admin** (Ringkasan metrik & quick actions)
- `/admin/status` — **Kontrol Status Lab** (Buka/Tutup & catatan operasional)
- `/admin/jadwal` — **Manajemen Jadwal Praktikum**
- `/admin/reservasi` — **Manajemen Peminjaman / Reservasi**
- `/admin/inventaris` — **Manajemen Fasilitas & Inventaris**
- `/admin/artikel` — **Manajemen Artikel & Dokumentasi** (Create, Edit, Delete)
- `/admin/dokumen` — **Manajemen Dokumen**
- `/admin/kontak` — **Pesan Kontak Masuk**
- `/admin/survei` — **Rekap Survei Kepuasan**
- `/admin/pengguna` — **Manajemen Pengguna & Pengurus** (Khusus Super Admin)

---

## 11. Feature Prioritization (MoSCoW)

Prioritas disusun berdasarkan urgensi perbaikan fondasi, dampak terhadap pengguna, dan urutan pengembangan bertahap (Frontend → Backend & Database).

### Must Have (Prioritas Utama - Fase 1 & 2)
1. **Redesign UI/UX & Perbaikan Bug Frontend:** Perbaikan kontras `Navbar`, konsistensi `LabStatusBar`, penggabungan duplikasi `Articles`/`ArtikelFull`, halaman detail `/artikel/:id`, halaman `404`, dan responsivitas seluruh halaman.
2. **Perbaikan Keamanan & Logika Backend Existing:**
   - Hapus fallback kredensial default & `JWT_SECRET` hardcoded.
   - Proteksi data pribadi pada endpoint publik `GET /reservasi` (sembunyikan `email`/`nim` untuk publik).
   - Perbaiki logika bentrok reservasi agar tidak memblokir slot yang berstatus `Ditolak`.
   - Lengkapi UI Edit & Hapus Artikel + pembersihan file gambar di server.
3. **Dashboard Admin & RBAC Dasar:** Pemisahan tampilan dashboard yang rapi dengan sidebar/navigasi admin serta role `super_admin`, `admin`, dan `asisten`.
4. **Manajemen & Tampilan Jadwal Praktikum:** Pemisahan jadwal praktikum rutin dari reservasi insidental pada Kalender Kegiatan.
5. **Pengajuan & Manajemen Peminjaman yang Lengkap:** Penambahan kode tracking/cek status pengajuan dan alasan penolakan dari admin.

### Should Have (Prioritas Menengah - Fase 3)
1. **Manajemen & Katalog Fasilitas/Inventaris:** Data ruangan dan peralatan lab yang dikelola dari database (menggantikan kartu statis di beranda).
2. **Pusat Dokumen & Manajemen Dokumen:** Upload dan unduh SOP, tata tertib, serta modul praktikum (PDF).
3. **Manajemen Pengurus Dinamis:** Memindahkan data pengurus di `Pengurus.jsx` ke database agar bisa diperbarui setiap periode kepengurusan tanpa edit kode.
4. **Manajemen Pesan Kontak Lanjutan:** Status *Sudah Dibaca* dan fitur hapus pesan di Admin Panel.
5. **Halaman FAQ & Pusat Bantuan:** Daftar pertanyaan umum untuk mengurangi pertanyaan berulang di form kontak.
6. **Survei Kepuasan Laboratorium:** Form survei kepuasan pengguna lab dan rekapitulasi evaluasinya di Admin Panel.

### Could Have (Opsional / Pengembangan Lanjutan - Fase 4)
1. **Notifikasi Email Otomatis:** Pengiriman email konfirmasi saat reservasi dibuat, disetujui, atau ditolak.
2. **Ekspor Data:** Ekspor jadwal atau laporan peminjaman/inventaris ke format CSV/PDF.
3. **Peminjaman Alat/Inventaris Spesifik:** Opsi memilih unit barang inventaris tertentu saat mengajukan reservasi (bukan hanya ruangan).
4. **Akun Mahasiswa (SSO / Registrasi):** Login mahasiswa untuk melihat riwayat peminjaman pribadi tanpa perlu kode tracking manual.

---

## 12. UI/UX Requirements

1. **Konsistensi Tema & Identitas Visual:**
   - Mendukung fitur pilihan tema **Light Mode / Dark Mode** (*theme toggle*) yang tersimpan di preferensi browser pengguna.
   - Palet warna utama (di luar basis dark `zinc-900` + `violet` existing) berstatus **TBD** dan akan ditentukan pada tahap desain UI/UX.
   - Memastikan seluruh komponen (termasuk tabel pengurus, FullCalendar, form input, dan dropdown) selaras dengan mode tema aktif dan memiliki kontras teks yang jelas.
2. **Layout & Navigasi:**
   - Navbar responsif (desktop & mobile drawer) dengan menu yang jelas: Beranda, Profil, Fasilitas, Jadwal, Reservasi, Artikel, Dokumen, Kontak.
   - `LabStatusBar` tampil konsisten di bagian atas seluruh halaman publik.
   - Admin Panel menggunakan layout dashboard profesional (Sidebar navigasi + Header + Area konten) untuk menggantikan tampilan satu halaman panjang yang menumpuk (`AdminPanel.jsx` saat ini).
3. **Interaksi & Feedback:**
   - Menggunakan komponen *loading skeleton/spinner*, *toast notification* atau alert yang konsisten, serta dialog konfirmasi sebelum aksi destruktif (hapus data/tolak reservasi).
   - Validasi form inline sebelum submit.

---

## 13. Technical Requirements

### 13.1 Stack Teknologi (Dipertahankan Sesuai Repository)
- **Frontend:**
  - React `^19.1.1` + React DOM `^19.1.1`
  - Vite `^7.1.2` (`@vitejs/plugin-react`)
  - Tailwind CSS `^4.1.12` (`@tailwindcss/vite`)
  - React Router DOM `^6.28.0`
  - FullCalendar `^6.1.19` (`@fullcalendar/react`, `daygrid`, `timegrid`, `list`)
  - Remix Icon `^4.6.0`
- **Backend:**
  - Node.js + Express.js `^5.1.0`
  - MongoDB + Mongoose `^8.6.0`
  - JWT (`jsonwebtoken ^9.0.2`) & `bcryptjs ^2.4.3`
  - `multer ^2.0.2` untuk upload gambar & dokumen
  - `cors ^2.8.5`, `dotenv ^16.4.5`

### 13.2 Rancangan Struktur Database (MongoDB Collections)
- **Existing (Perlu Penyesuaian):**
  - `admins` / `users`: `email`, `passwordHash`, `role` (`super_admin`, `admin`, `asisten`), `nama`, `isActive`, `createdAt`.
  - `statuslabs`: `status` (`Buka` | `Tutup`), `catatan`, `terakhirDiubah`, `diubahOleh`.
  - `artikels`: `judul`, `slug`, `kategori`, `isi`, `gambar`, `penulis`, `tanggal`.
  - `resvs` (Reservasi): `kodeBooking`, `nama`, `nim`, `email`, `keperluan`, `suratPeminjaman` (path file surat peminjaman), `tanggal`, `waktuMulai`, `waktuSelesai`, `status` (`Pending` | `Disetujui` | `Ditolak`), `catatanAdmin`, `diprosesOleh`, `createdAt`.
  - `kontaks`: `nama`, `email`, `pesan`, `isRead`, `tanggal`.
- **Baru (Usulan):**
  - `schedules` (Jadwal Praktikum): `mataKuliah`, `kelas`, `dosenPengampu`, `asisten`, `ruangan`, `hari` (0-6), `waktuMulai`, `waktuSelesai`, `semester`, `isActive`.
  - `inventories` (Inventaris & Fasilitas): `kodeBarang`, `nama`, `kategori` (`Ruangan` | `Perangkat Komputer` | `Jaringan` | `Riset` | `Lainnya`), `jumlah`, `kondisi` (`Baik` | `Rusak Ringan` | `Rusak Berat` | `Maintenance`), `lokasi`, `deskripsi`, `gambar`.
  - `documents` (Dokumen Lab): `judul`, `kategori` (`SOP` | `Modul Praktikum` | `Formulir` | `Tata Tertib`), `filePath`, `ukuranFile`, `diunggahOleh`, `createdAt`.
  - `pengurus` (Struktur Organisasi): `nama`, `nim`, `jabatan`, `divisi`, `periode`, `urutan`, `foto`.
  - `surveys` (Survei Kepuasan): `nama` (opsional/anonim), `nim` (opsional), `kategoriLayanan` (`Praktikum` | `Peminjaman Lab` | `Fasilitas Umum`), `ratingFasilitas` (1–5), `ratingPelayanan` (1–5), `ratingKebersihan` (1–5), `saran`, `periode`, `createdAt`.

### 13.3 Arsitektur API (RESTful)
- Standardisasi response JSON (`{ success, message, data, meta }`) dan HTTP status code yang konsisten.
- Pemisahan service API di frontend (`src/services/api.js`) dengan konfigurasi terpusat `VITE_API_BASE` dan interceptor penanganan token expired (`401`).

---

## 14. Security Requirements

1. **Autentikasi & Manajemen Secret:**
   - Wajib menghapus fallback hardcoded `'dev-secret'` pada `JWT_SECRET` dan kredensial default di `authController.js`; aplikasi harus gagal start atau mewajibkan `.env` yang valid di production.
   - Implementasi masa berlaku token yang wajar dan penanganan logout/token invalid di frontend.
2. **Otorisasi (RBAC):**
   - Middleware `authRequired` dan `requireRole([...])` diterapkan ketat pada seluruh endpoint mutasi (`POST`, `PATCH`, `DELETE`) kecuali endpoint publik (`POST /reservasi`, `POST /kontak`, `POST /auth/login`).
3. **Perlindungan Data Pribadi (Privacy):**
   - Endpoint publik `GET /reservasi` (untuk kalender) tidak boleh mengembalikan `email`, `nim`, atau data pribadi pemohon—hanya mengembalikan data jadwal (`keperluan`, `tanggal`, `waktuMulai`, `waktuSelesai`, `status`, `ruangan`). Data lengkap hanya dapat diakses oleh admin terautentikasi.
4. **Validasi Input & Upload File:**
   - Validasi tipe file (MIME type + ekstensi) dan batas ukuran file pada `multerConfig.js` (terpisah antara gambar max 2MB dan dokumen PDF max 5–10MB).
   - Sanitasi input dan pembatasan *rate limiting* (misalnya `express-rate-limit`) pada endpoint publik (`POST /kontak`, `POST /reservasi`, `POST /auth/login`) untuk mencegah spam dan brute-force.
5. **Konfigurasi CORS:**
   - Membatasi `cors()` hanya untuk origin frontend yang diizinkan pada environment production (tidak wildcard `*`).

---

## 15. Constraints & Dependencies

### 15.1 Batasan (Constraints)
- Pengembangan harus dilakukan secara bertahap: **Evaluasi & UI/UX → Redesign Frontend → Pengembangan Backend & Database**.
- Tetap menggunakan stack existing (React, Vite, Tailwind CSS v4, React Router, FullCalendar, Express.js, MongoDB) tanpa migrasi framework besar kecuali ada alasan teknis yang mendesak.
- Penyimpanan file upload sementara masih menggunakan filesystem lokal (`server/uploads/`) kecuali diputuskan menggunakan object storage eksternal.

### 15.2 Ketergantungan (Dependencies)
- Ketersediaan instance **MongoDB** (lokal atau MongoDB Atlas) dan konfigurasi environment variables (`.env`) di frontend (`VITE_API_BASE`) dan backend (`MONGO_URI`, `PORT`, `JWT_SECRET`).
- Konten aktual dari pemilik project: daftar resmi ruangan lab, daftar inventaris awal, dokumen SOP/modul, serta data kepengurusan periode aktif.

---

## 16. Success Metrics

| Aspek | Indikator Keberhasilan (KPI) |
|---|---|
| **Kualitas Frontend** | 0 bug visual/kontras pada breakpoint mobile & desktop; `npm run build` dan `npm run lint` berjalan tanpa error. |
| **Fungsionalitas Layanan** | 100% alur utama (cek jadwal, ajukan reservasi, cek bentrok, unduh dokumen, kirim kontak) berjalan end-to-end tanpa error server (`5xx`). |
| **Efisiensi Administrasi** | Admin/Asisten dapat memproses persetujuan reservasi, mengubah status lab, serta mengelola artikel/inventaris/dokumen sepenuhnya melalui UI Admin tanpa akses database langsung. |
| **Keamanan** | Tidak ada data sensitif (`email`, `nim`, `passwordHash`) yang bocor di endpoint publik; seluruh endpoint admin terlindungi RBAC. |

---

## 17. Development Roadmap

Pengembangan dibagi menjadi 4 fase terstruktur:

### Fase 1: Evaluasi, Perancangan UI/UX & Desain Sistem
- Finalisasi keputusan **TBD** pada PRD ini bersama pemilik project.
- Penyusunan wireframe dan desain UI/UX (konsistensi dark/light theme, layout dashboard admin, tampilan kalender & ketersediaan).
- Penetapan kontrak API (API Contract) dan skema database final.

### Fase 2: Redesign & Penyempurnaan Frontend (Mock / Integrasi Bertahap)
- Refactor struktur folder frontend (`components/`, `pages/`, `layouts/`, `services/`).
- Perbaikan bug existing (`Navbar`, `LabStatusBar` global, `Pengurus`, penggabungan `Articles` & `ArtikelFull`, tambah `/artikel/:id` & halaman 404).
- Implementasi UI baru: halaman Fasilitas & Inventaris, halaman Pusat Dokumen, halaman Jadwal & Reservasi (dengan cek ketersediaan & tracking), serta layout Dashboard Admin baru.

### Fase 3: Pengembangan & Penguatan Backend + Database
- Perbaikan keamanan & bug existing (`authMiddleware`, hapus hardcoded secret, validasi bentrok reservasi, proteksi field sensitif `GET /reservasi`, cleanup file upload saat delete artikel).
- Implementasi modul backend baru: `Schedule` (Jadwal Praktikum), `Inventory` (Fasilitas & Inventaris), `Document` (Dokumen), `Pengurus`, serta perluasan RBAC (`super_admin`, `admin`, `asisten`).
- Integrasi penuh Frontend ↔ Backend ↔ MongoDB dan pengujian *end-to-end*.

### Fase 4: Testing, Deployment & Dokumentasi
- Pengujian fungsional (UAT bersama asisten/admin lab) dan pengujian keamanan dasar.
- Pembaruan `README.md` dan dokumentasi API agar akurat dengan kondisi aktual.
- Deployment ke server/hosting dan pemantauan awal.

---

## 18. Future Improvements

Fitur-fitur berikut dapat dipertimbangkan setelah sistem inti berjalan stabil:
1. Integrasi notifikasi email (Nodemailer/SMTP) atau WhatsApp gateway untuk pemberitahuan status reservasi otomatis.
2. **Portal LMS Praktikum Terintegrasi** *(referensi Ketua Lab: `https://labinformatika.com/`)*:
   - Sistem akun mahasiswa & validasi NIM.
   - Kartu Praktikan (PDF) & Absensi Praktikum berbasis **QR Code** real-time.
   - Pengumpulan tugas praktikum, sistem penilaian oleh asisten, dan dashboard progres keaktifan.
   - Pengunduhan **Sertifikat Praktikum** otomatis berdasarkan kelayakan presensi dan nilai.
3. Pelaporan dan ekspor statistik penggunaan lab bulanan/semester (PDF/Excel).
4. Peminjaman inventaris/alat berbasis QR Code untuk mempermudah serah terima barang di laboratorium.
5. Migrasi penyimpanan file (`uploads/`) ke Cloud Object Storage (mis. S3 / Cloudinary) jika volume dokumentasi dan modul meningkat.

---

## Lampiran: Status Keputusan & Daftar TBD (To Be Determined)

### Keputusan yang Sudah Dikonfirmasi Pemilik Project
1. **Jumlah Ruangan Lab:** Berlaku untuk **1 ruangan lab utama** (tidak memerlukan pemisahan multi-ruangan pada reservasi).
2. **Akses Mahasiswa:** Pengajuan reservasi dan akses dokumen **tanpa login/akun**. Mahasiswa cukup mengisi form peminjaman dan melampirkan **surat peminjaman ruangan**, lalu memantau status dengan kode booking.
3. **Alur Persetujuan Peminjaman:** Persetujuan atau penolakan reservasi dilakukan oleh Asisten/Admin sesuai keterangan/keperluan peminjaman dengan pencatatan alasan/catatan.
4. **Mode Tema:** Website akan mendukung pilihan **Light Mode dan Dark Mode**.

### Daftar Keputusan yang Masih Membutuhkan Konfirmasi (TBD)
1. **Palet Warna Desain:** Penentuan skema warna utama untuk Light Mode dan Dark Mode pada tahap perancangan UI/UX.
2. **Ruang Lingkup Inventaris Publik:** Apakah halaman publik hanya menampilkan fasilitas & alat yang dapat dipinjam, atau seluruh daftar inventaris laboratorium.
3. **Target Deployment:** Lokasi hosting backend Express & database MongoDB, serta kepastian penggunaan domain `devlabfortirta.cloud` (yang tercatat di `vite.config.js`).
4. **Adopsi Fitur LMS Praktikum (`labinformatika.com`):** Konfirmasi apakah fitur LMS penuh (akun mahasiswa, absensi QR Code, pengumpulan tugas, dan sertifikat praktikum) tetap ditempatkan di *Future Improvements* (tahap lanjutan) atau perlu diprioritaskan lebih awal.
5. **Visibilitas Hasil Survei Kepuasan:** Konfirmasi apakah ringkasan skor/indeks kepuasan lab ditampilkan di halaman publik (mis. Beranda atau `/survei`) atau hanya dapat diakses oleh Admin/Ketua Lab.
