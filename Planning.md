# Sinau Satwa

**Platform manajemen petshop dan layanan perawatan hewan dalam satu sistem.**

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-5.2%20LTS-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
![Status](https://img.shields.io/badge/Status-Local%20Development-orange)

Sinau Satwa adalah aplikasi web untuk **satu lokasi petshop** yang menyatukan kebutuhan pelanggan dan operasional toko: katalog produk, pemesanan layanan dokter dan grooming, penitipan hewan, pengelolaan persediaan, pembayaran, pengiriman, serta dashboard staf berbasis peran.

> **Status proyek:** fitur inti tersedia di source code dan dapat diuji secara lokal. Website belum dinyatakan *go-live* untuk pelanggan nyata. Integrasi provider, uji penerimaan pengguna (UAT), dan kesiapan operasional produksi masih memerlukan verifikasi.

**Repository:** [github.com/rzqicndra/petshop](https://github.com/rzqicndra/petshop)

## Daftar Isi

- [Ringkasan Fitur](#ringkasan-fitur)
- [Teknologi](#teknologi)
- [Iterasi Pengembangan](#iterasi-pengembangan)
- [Hak Akses Pengguna](#hak-akses-pengguna)
- [Menjalankan Proyek](#menjalankan-proyek)
- [Pengujian](#pengujian)
- [Arsitektur dan Struktur Proyek](#arsitektur-dan-struktur-proyek)
- [Integrasi Eksternal](#integrasi-eksternal)
- [Status dan Pekerjaan Berikutnya](#status-dan-pekerjaan-berikutnya)
- [Dokumentasi Lanjutan](#dokumentasi-lanjutan)

## Ringkasan Fitur

| Area | Kemampuan utama |
| --- | --- |
| Akun & keamanan | Registrasi, OTP email, login, reset password, peran staf, pengaturan keamanan akun |
| Pelanggan | Profil hewan, alamat, kontak darurat, riwayat layanan dan transaksi |
| Layanan | Booking dokter dan grooming, penjadwalan staf/fasilitas, hasil perawatan |
| Penitipan | Dokumen kesehatan, verifikasi, alokasi unit, check-in/out, kabar harian, perpanjangan |
| Katalog & penjualan | Produk dan varian, pencarian/filter, keranjang, checkout, kasir |
| Persediaan | Stok per batch, FEFO, reservasi stok, pencatatan mutasi |
| Pembayaran | Invoice, simulasi lokal, adapter Midtrans, penerimaan tunai, rekonsiliasi |
| Pengiriman | Pengambilan di toko, kurir toko, opsi kurir instan, status dan bukti serah terima |
| Dashboard | Workspace pelanggan/staf, pengelolaan master data, notifikasi, ulasan, audit |
| Konten dinamis | Profil toko, banner, konten halaman, katalog dan layanan yang dikelola dari dashboard |

**Catatan:** "tersedia" berarti terdapat implementasi yang didokumentasikan di repository, **bukan** jaminan seluruh alur sudah berhasil diuji melalui layanan pihak ketiga secara nyata.

## Teknologi

| Komponen | Teknologi |
| --- | --- |
| Backend | Python 3.12, Django 5.2 LTS |
| Frontend | Django Templates, CSS, JavaScript |
| Database | PostgreSQL 17 |
| Background jobs | Celery dan Redis |
| Lingkungan | Docker, Docker Compose |
| Email lokal | Mailpit |
| Peta | Leaflet, OpenStreetMap, adapter openrouteservice (ORS) |
| Payment gateway | Adapter Midtrans (opsional, memerlukan kredensial) |
| Pengiriman | Alur kurir toko dan adapter Biteship (opsional) |
| Login eksternal | Google OAuth/OIDC (opsional) |

Arsitektur menggunakan pendekatan **modular monolith**: satu aplikasi Django dengan modul bisnis terpisah dan satu database utama.

## Iterasi Pengembangan

Pembagian berikut adalah **rekonstruksi tahapan berdasarkan fitur dan dokumen yang tersedia pada branch `main`**, bukan klaim bahwa setiap iterasi sama dengan satu commit atau memiliki tanggal rilis tersendiri.

| Iterasi | Fokus pengembangan | Hasil yang terdokumentasi |
| :---: | --- | --- |
| **01** | Fondasi aplikasi | Setup Django, PostgreSQL, Docker, struktur modul dan konfigurasi lokal |
| **02** | Autentikasi & otorisasi | OTP, login terpusat, pengelolaan akun, peran dan workspace |
| **03** | Data pelanggan & hewan | Profil hewan, alamat, kontak darurat, berkas privat |
| **04** | Layanan & reservasi | Booking dokter, grooming, jadwal, fasilitas dan catatan perawatan |
| **05** | Penitipan hewan | Dokumen, persetujuan, unit, check-in/out, kabar harian, perpanjangan |
| **06** | Katalog, kasir & stok | Produk/varian, keranjang, checkout, batch stok dan FEFO |
| **07** | Pembayaran & pengiriman | Invoice, simulasi/adapter pembayaran, opsi kurir dan pelacakan |
| **08** | Keamanan, QA & pengujian | Audit akses, validasi transaksi, perbaikan temuan dan concurrency tests |
| **09** | Penyempurnaan UI/UX | Dashboard, form, navigasi mobile, pengalaman katalog dan akun |
| **10** | Konten dinamis & master data | Editor konten, branding toko, publikasi produk/varian dan dashboard operasional |

### Iterasi 01 — Fondasi aplikasi

**Tujuan:** menyiapkan fondasi pengembangan dan pemisahan tanggung jawab kode.

- Struktur aplikasi Django per domain bisnis.
- PostgreSQL sebagai sumber data transaksi.
- Docker Compose untuk web, database, Redis, worker, scheduler, dan Mailpit.
- Inisialisasi `.env`, migrasi database, dan data demo.

**Referensi:** [`compose.yaml`](compose.yaml), [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

### Iterasi 02 — Autentikasi & hak akses

**Tujuan:** menyediakan akses aman bagi pelanggan dan staf melalui satu halaman login.

- Registrasi dan verifikasi OTP melalui email.
- Login, lupa password, pengaturan keamanan akun, dan dukungan MFA.
- Role-based access control (RBAC) dan dashboard sesuai peran.
- Pengelolaan akun/peran staf dengan pembatasan akses server-side.

**Modul:** `accounts/`.

### Iterasi 03 — Profil pelanggan dan hewan

**Tujuan:** menyiapkan data yang dibutuhkan sebelum pemesanan layanan atau pengiriman.

- Profil hewan, foto, data pemilik, dan kontak darurat.
- Alamat pelanggan dengan informasi penerima dan titik peta.
- Perubahan serta pengarsipan data tanpa merusak riwayat transaksi dan medis.
- Pengendalian akses terhadap dokumen dan berkas privat.

**Modul:** `customers/`, `core/`.

### Iterasi 04 — Booking dan layanan perawatan

**Tujuan:** mengelola jadwal serta pelaksanaan layanan dokter hewan dan grooming.

- Reservasi berdasarkan staf, shift, fasilitas, kapasitas, dan buffer.
- Perubahan jadwal dengan pemeriksaan bentrok.
- Catatan kunjungan, diagnosis, panduan, lampiran, dan riwayat revisi hasil dokter.
- Hasil pelayanan ditampilkan sesuai peran dan hak akses.

**Modul:** `scheduling/`, `care/`.

### Iterasi 05 — Penitipan hewan

**Tujuan:** mengelola siklus penitipan dari pengajuan hingga penjemputan.

- Pengunggahan dan verifikasi dokumen kesehatan.
- Peninjauan permohonan, penempatan unit, dan penugasan petugas.
- Check-in, pembaruan kondisi harian, dan check-out.
- Permintaan perpanjangan, persetujuan/penolakan, serta tagihan tambahan.

**Modul:** `boarding/`.

### Iterasi 06 — E-commerce dan persediaan

**Tujuan:** menghubungkan katalog pelanggan dengan stok yang sama pada operasional toko.

- Katalog berdasarkan jenis hewan, kategori, produk, dan varian.
- Pencarian, keranjang, checkout, serta opsi pengambilan di toko.
- Pengelolaan batch, tanggal kedaluwarsa, stok terpesan, dan metode FEFO.
- Ledger mutasi stok dan alur penjualan kasir.

**Modul:** `catalog/`, `inventory/`, `orders/`.

### Iterasi 07 — Pembayaran dan pengiriman

**Tujuan:** mendukung penyelesaian transaksi dan proses pemenuhan pesanan.

- Penerbitan invoice, simulasi pembayaran lokal, dan adapter Midtrans.
- Pencatatan pembayaran tunai, status pembayaran, dan rekonsiliasi.
- Opsi kurir toko dengan aturan jangkauan/kuota serta adapter kurir instan.
- Penugasan kurir, status pengantaran, dan bukti serah terima.

**Modul:** `billing/`, `delivery/`. **Batasan:** transfer refund melalui provider/bank tidak otomatis; alur refund pada UI pelanggan/staf telah dibatasi pada pembaruan UI/UX.

### Iterasi 08 — Audit keamanan dan quality assurance

**Tujuan:** memperbaiki keandalan transaksi dan otorisasi sebelum penggunaan yang lebih luas.

- Validasi akses objek, transaksi stok, booking, pembayaran, dan pengiriman.
- Penanganan kondisi provider ambigu, idempotensi, serta pengujian transaksi paralel.
- Audit konfigurasi/debug dan penguatan pembatasan data dashboard.
- Perbaikan temuan QA pada source code.

**Dokumentasi:** [`docs/PERBAIKAN_AUDIT_QA.md`](docs/PERBAIKAN_AUDIT_QA.md), [`docs/TESTING.md`](docs/TESTING.md). **Batasan:** rotasi kredensial provider dan verifikasi pemasangan tetap tindakan operasional tersendiri.

### Iterasi 09 — Penyempurnaan antarmuka dan UX

**Tujuan:** memudahkan pelanggan maupun staf mengakses fungsi utama.

- Penyatuan tampilan dashboard dan formulir master data.
- Penyempurnaan alur katalog, keranjang, checkout, profil hewan, dan alamat.
- Navigasi responsif untuk ponsel/tablet/desktop serta interaksi keyboard.
- Penyesuaian email OTP dan layar login/pengaturan akun.

**Dokumentasi:** [`docs/UPDATE_PENGALAMAN.md`](docs/UPDATE_PENGALAMAN.md).

### Iterasi 10 — Konten dinamis dan pengelolaan operasional

**Tujuan:** mengurangi kebutuhan mengubah source code untuk memperbarui konten dan produk toko.

- Pengelolaan logo, nama toko, tagline, kontak, jam layanan, dan konten halaman.
- Konten beranda, katalog, halaman layanan, kontak, ulasan, dan halaman akun.
- Pengelolaan produk beserta varian, harga, foto, dan ketentuan tayang katalog.
- Penyempurnaan dashboard staf, filter produk, dan komponen input.

**Dokumentasi:** [`docs/UPDATE_DINAMIS.md`](docs/UPDATE_DINAMIS.md).

## Hak Akses Pengguna

Sistem menggunakan satu halaman login. Setelah berhasil masuk, pengguna diarahkan ke workspace berdasarkan perannya.

| Peran | Akun demo | Workspace |
| --- | --- | --- |
| Pelanggan | `customer@sinau.test` | `/dashboard/` |
| Super Admin | `super_admin@sinau.test` | `/staf/super-admin/` |
| Owner Usaha | `owner@sinau.test` | `/staf/owner/` |
| Admin Operasional | `admin@sinau.test` | `/staf/admin/` |
| Dokter Hewan | `doctor@sinau.test` | `/staf/dokter/` |
| Groomer | `groomer@sinau.test` | `/staf/grooming/` |
| Petugas Penitipan | `caretaker@sinau.test` | `/staf/penitipan/` |

Akun demo dibuat melalui `seed_demo` dan menggunakan `DEMO_PASSWORD` yang dihasilkan secara acak di `.env` lokal. **Jangan mempublikasikan password atau isi `.env`.** Owner memiliki hak lihat; perubahan data memerlukan peran/izin yang sesuai.

## Menjalankan Proyek

### Prasyarat

- Git.
- Docker Desktop (Linux containers) dan Docker Compose v2.
- Python 3.12 untuk menjalankan script inisialisasi lokal.

### Instalasi — Windows CMD / PowerShell

```bash
git clone https://github.com/rzqicndra/petshop.git
cd petshop
py scripts/init_local.py
docker compose up -d --build
docker compose ps
docker compose exec web python manage.py seed_demo
```

> Jalankan `seed_demo` **setelah container `web` sehat/siap**. Inisialisasi membuat `.env` satu kali dan **tidak menimpa** `.env` yang sudah ada. Di Linux/macOS, gunakan `python3 scripts/init_local.py` untuk langkah ketiga.

### URL lokal

| Halaman | URL default |
| --- | --- |
| Website | <http://localhost:18000/> |
| Login pelanggan/staf | <http://localhost:18000/login/> |
| Dashboard pengelolaan | <http://localhost:18000/pengaturan/> |
| Mailpit (email uji) | <http://localhost:18025/> |

Port tersebut mengikuti nilai contoh `.env` pada repository. Jika port diubah, gunakan `APP_URL`/`WEB_PORT` dan `MAILPIT_WEB_PORT` sesuai pengaturan Anda.

### Menghentikan dan menjalankan kembali

```bash
docker compose down
docker compose up -d
```

**Penting:** hindari `docker compose down -v` jika data PostgreSQL, Redis, dan berkas privat masih dibutuhkan.

## Pengujian

Jalankan pemeriksaan berikut setelah seluruh layanan siap:

```bash
docker compose exec web python manage.py check
docker compose exec web python manage.py makemigrations --check --dry-run
docker compose exec web python manage.py test tests --noinput -v 2
```

Catatan verifikasi yang tersedia pada [`docs/VALIDATION.md`](docs/VALIDATION.md) bertanggal **12 November 2026** melaporkan **81 tes lulus** pada lingkungan pengujian saat itu, termasuk pengujian transaksi paralel. Angka tersebut adalah hasil yang terdokumentasi, **bukan hasil pengujian ulang yang dilakukan dalam penyusunan README ini**. Docker Compose secara penuh, UAT pengguna nyata, dan provider eksternal tetap perlu diuji pada lingkungan tujuan.

Lihat [`docs/TESTING.md`](docs/TESTING.md) untuk cakupan dan keterbatasan pengujian.

## Arsitektur dan Struktur Proyek

```text
petshop/
├── accounts/               # Autentikasi, OTP, role, keamanan akun
├── customers/              # Pelanggan, hewan, alamat
├── catalog/                # Produk, varian, kategori
├── inventory/              # Batch dan mutasi stok
├── orders/                 # Keranjang, checkout, transaksi penjualan
├── scheduling/             # Reservasi, staf, shift, fasilitas
├── care/                   # Pemeriksaan dokter dan grooming
├── boarding/               # Penitipan hewan
├── billing/                # Invoice, pembayaran, rekonsiliasi
├── delivery/               # Pengiriman dan kurir
├── engagement/             # Ulasan dan notifikasi
├── core/                   # Komponen bersama, audit, berkas privat
├── config/                 # Django settings, URL, Celery
├── templates/              # Template antarmuka
├── static/                 # CSS, JavaScript, aset
├── tests/                  # Pengujian
├── docs/                   # Dokumentasi teknis
├── scripts/                # Utilitas setup/pembaruan
├── compose.yaml            # Layanan Docker lokal
├── compose.production.yaml # Konfigurasi pendukung produksi
└── manage.py               # Django management CLI
```

Implementasi bisnis berpusat pada `services.py`; `forms.py` memvalidasi input; `views.py` menangani request/respons; `models.py` mendefinisikan data dan constraint. Detailnya tersedia di [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Integrasi Eksternal

| Integrasi | Mode pengembangan | Persyaratan penggunaan nyata |
| --- | --- | --- |
| OTP email | Mailpit | Konfigurasi SMTP, domain pengirim, dan uji inbox |
| Midtrans | Simulasi lokal | Kunci Sandbox/Production, webhook HTTPS, uji callback |
| Google Login | Nonaktif hingga dikonfigurasi | OAuth client dan redirect URI |
| Peta | Leaflet + OpenStreetMap | Verifikasi kebijakan tile dan koneksi internet |
| Perhitungan rute | Adapter ORS | API key yang sah untuk rute jalan nyata |
| Pengiriman pihak ketiga | Simulasi/adapter | Kredensial Biteship dan uji layanan |

Jangan menganggap adapter yang tersedia berarti integrasi provider telah aktif. Petunjuk setup ada di [`docs/INTEGRATIONS.md`](docs/INTEGRATIONS.md) dan [`docs/INTEGRASI_LOCAL_PRODUCTION.md`](docs/INTEGRASI_LOCAL_PRODUCTION.md).

## Status dan Pekerjaan Berikutnya

**Kondisi saat dokumentasi disusun (23 November 2026):** implementasi fungsional tersedia di repository untuk pengujian lokal. **Belum ada klaim bahwa aplikasi sudah live atau lolos UAT/penetration test untuk lingkungan produksi.**

Prioritas sebelum go-live:

1. **Validasi lingkungan:** build/restart Docker Compose, jalankan migrasi, test suite, dan uji lintas peran pada laptop/server target.
2. **Integrasi nyata:** konfigurasi SMTP, Midtrans Sandbox, ORS/opsi kurir, serta Google Login jika diperlukan; validasi webhook dan skenario gagal.
3. **Operasional:** isi data toko, harga, stok, staf, jadwal, batas kurir, serta kebijakan pembatalan dan data pribadi yang resmi.
4. **Keamanan:** rotasi seluruh kredensial yang relevan, HTTPS, MFA staf, backup dan uji restore, pengendalian akses, serta peninjauan konfigurasi production.
5. **UAT & deployment:** uji alur pelanggan/staf di perangkat nyata, perbaiki temuan, lalu siapkan prosedur monitoring dan rollback.

> **Rekomendasi pengembangan berikutnya:** fokus pada **stabilisasi dan kesiapan produksi**, bukan menambah modul bisnis baru sebelum tahapan di atas selesai.

## Dokumentasi Lanjutan

| Dokumen | Kegunaan |
| --- | --- |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Desain arsitektur, transaksi, dan batas sistem |
| [`docs/TESTING.md`](docs/TESTING.md) | Cakupan pengujian dan skenario UAT |
| [`docs/VALIDATION.md`](docs/VALIDATION.md) | Hasil verifikasi yang tercatat |
| [`docs/SECURITY.md`](docs/SECURITY.md) | Keamanan aplikasi dan deployment |
| [`docs/INTEGRATIONS.md`](docs/INTEGRATIONS.md) | Integrasi email, pembayaran, login, dan pengiriman |
| [`docs/OPEN_DECISIONS.md`](docs/OPEN_DECISIONS.md) | Data bisnis/keputusan yang belum final |
| [`docs/PERBAIKAN_AUDIT_QA.md`](docs/PERBAIKAN_AUDIT_QA.md) | Perbaikan hasil audit |
| [`docs/UPDATE_PENGALAMAN.md`](docs/UPDATE_PENGALAMAN.md) | Pembaruan UI/UX |
| [`docs/UPDATE_DINAMIS.md`](docs/UPDATE_DINAMIS.md) | Konten dan katalog dinamis |

---

Dikelola melalui repository [rzqicndra/petshop](https://github.com/rzqicndra/petshop). Dokumentasi ini merangkum struktur dan kemampuan yang terpublikasi pada branch `main`, serta sengaja memisahkan **fitur dalam source**, **hasil uji yang terdokumentasi**, dan **pekerjaan yang belum diverifikasi**.
