# Sinau Satwa

**Aplikasi web untuk membantu pengelolaan petshop dan layanan perawatan hewan.**

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-5.2%20LTS-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
![Status](https://img.shields.io/badge/Status-Local%20Development-orange)

Sinau Satwa dikembangkan untuk memudahkan pengelolaan sebuah petshop dalam satu aplikasi. Kegiatan seperti mencatat data pelanggan, mengatur jadwal layanan, mengelola penitipan hewan, menjual produk, dan memantau stok biasanya saling berkaitan. Karena itu, sistem ini dirancang agar pelanggan dan staf bisa menjalankan kegiatan tersebut tanpa perlu berpindah-pindah aplikasi.

Aplikasi ini ditujukan untuk **satu lokasi petshop**. Pelanggan dapat mengakses layanan dan produk melalui website, sedangkan staf memiliki halaman kerja sesuai dengan tugas dan hak aksesnya.

**Kondisi proyek:** fitur utama sudah tersedia dalam source code untuk pengembangan dan pengujian lokal. Namun, aplikasi belum dinyatakan siap digunakan secara langsung dalam operasional bisnis. Beberapa hal, terutama pengujian pengguna, konfigurasi layanan pihak ketiga, serta persiapan server produksi, masih perlu dipastikan.

**Repository:** [github.com/rzqicndra/petshop](https://github.com/rzqicndra/petshop)

## Daftar Isi

- [Fitur Utama](#fitur-utama)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Tahapan Pengembangan](#tahapan-pengembangan)
- [Hak Akses Pengguna](#hak-akses-pengguna)
- [Cara Menjalankan Proyek](#cara-menjalankan-proyek)
- [Pengujian](#pengujian)
- [Struktur Proyek](#struktur-proyek)
- [Integrasi Eksternal](#integrasi-eksternal)
- [Kondisi Proyek dan Langkah Berikutnya](#kondisi-proyek-dan-langkah-berikutnya)
- [Dokumentasi Pendukung](#dokumentasi-pendukung)

## Fitur Utama

Secara umum, fitur Sinau Satwa dibagi berdasarkan kebutuhan pelanggan dan pekerjaan staf di petshop.

| Bagian | Fitur yang disediakan |
| --- | --- |
| Akun pengguna | Registrasi, verifikasi email dengan OTP, login, reset password, dan pengaturan keamanan akun |
| Data pelanggan | Profil pelanggan, data hewan peliharaan, alamat, dan kontak darurat |
| Layanan perawatan | Pemesanan dokter hewan dan grooming, pengaturan jadwal, serta catatan hasil layanan |
| Penitipan hewan | Pengajuan penitipan, pemeriksaan dokumen, penempatan unit, check-in, pembaruan harian, dan check-out |
| Penjualan produk | Katalog, pencarian produk, keranjang, checkout, serta transaksi melalui kasir |
| Persediaan | Pencatatan stok per batch, mutasi barang, reservasi stok, dan metode FEFO |
| Pembayaran | Invoice, pencatatan pembayaran tunai, simulasi pembayaran lokal, dan adapter Midtrans |
| Pengiriman | Pengambilan di toko, kurir toko, opsi kurir pihak ketiga, dan pencatatan status pesanan |
| Pengelolaan sistem | Dashboard berdasarkan peran, notifikasi, ulasan, serta pencatatan aktivitas |
| Konten website | Informasi toko, banner, halaman, produk, dan layanan yang dapat dikelola dari dashboard |

Daftar tersebut merangkum kemampuan yang tercatat pada repository. Keberadaan fitur di source code tidak selalu berarti seluruh prosesnya sudah diuji dengan layanan eksternal yang aktif.

## Teknologi yang Digunakan

| Kebutuhan | Teknologi |
| --- | --- |
| Backend | Python 3.12 dan Django 5.2 LTS |
| Frontend | Django Templates, CSS, dan JavaScript |
| Database | PostgreSQL 17 |
| Proses latar belakang | Celery dan Redis |
| Lingkungan pengembangan | Docker dan Docker Compose |
| Pengujian email lokal | Mailpit |
| Peta | Leaflet dan OpenStreetMap |
| Layanan rute | Adapter openrouteservice (ORS) |
| Pembayaran | Adapter Midtrans (opsional) |
| Pengiriman pihak ketiga | Adapter Biteship (opsional) |
| Login Google | OAuth/OIDC (opsional) |

Aplikasi menggunakan pendekatan **modular monolith**. Artinya, sistem masih berada dalam satu proyek Django dan menggunakan satu database utama, tetapi fitur-fitur bisnis dipisahkan ke dalam modul masing-masing. Pemisahan ini membantu agar perubahan pada satu bagian lebih mudah dipahami dan dikelola.

## Tahapan Pengembangan

Untuk menjelaskan perkembangan proyek dengan lebih mudah, saya membaginya menjadi **empat iterasi utama**. Pembagiannya dibuat berdasarkan fungsi yang saling berkaitan, mulai dari fondasi aplikasi, layanan petshop, transaksi penjualan, sampai perbaikan sistem.

Perlu dicatat bahwa empat iterasi ini adalah **cara merangkum modul dan dokumentasi yang ada**, bukan catatan tanggal pengerjaan atau urutan commit yang sudah diperiksa satu per satu. Bagian pengujian di setiap iterasi juga menjelaskan hal-hal yang perlu dibuktikan, bukan menyatakan semuanya pasti sudah lolos.

| Iterasi | Fokus | Hasil yang dituju |
| :---: | --- | --- |
| **01** | Fondasi aplikasi dan pengguna | Sistem dapat dijalankan secara lokal, dengan data dan hak akses pengguna yang jelas |
| **02** | Layanan dan operasional petshop | Pemesanan serta pengelolaan layanan dokter, grooming, dan penitipan berada dalam satu sistem |
| **03** | Penjualan dan transaksi | Produk, stok, pembayaran, dan pengiriman saling terhubung |
| **04** | Pengujian dan penyempurnaan | Sistem lebih stabil, lebih nyaman digunakan, dan memiliki daftar persiapan sebelum rilis |

### Iterasi 01 — Fondasi Aplikasi dan Manajemen Pengguna

Pada iterasi pertama, fokus utamanya adalah menyiapkan dasar aplikasi. Bagian ini penting karena hampir semua fitur berikutnya menggunakan data akun, pelanggan, dan hewan peliharaan yang sama. Jika pengelolaan pengguna belum tertata, akan lebih sulit mengatur siapa yang boleh melihat atau mengubah data ketika jumlah fitur bertambah.

**Pekerjaan yang dicakup:**

1. **Menyiapkan lingkungan aplikasi.** Proyek menggunakan Django 5.2 LTS dan PostgreSQL 17. Docker Compose dipakai untuk menjalankan layanan pendukung, termasuk Redis, Celery, dan Mailpit. Pengaturan lokal disimpan melalui file `.env`, sementara perubahan struktur database ditangani lewat migration.
2. **Membagi kode berdasarkan kebutuhan.** Fitur akun, pelanggan, dan fungsi umum dipisahkan ke modul seperti `accounts`, `customers`, dan `core`. Logika proses bisnis ditempatkan pada service layer agar tidak seluruhnya menumpuk di `views.py`.
3. **Membuat sistem akun.** Alur yang disediakan meliputi registrasi, verifikasi email melalui OTP, login, pemulihan password, dan pengaturan akun. Konfigurasi tambahan digunakan untuk autentikasi tertentu jika dibutuhkan.
4. **Mengatur hak akses.** Sistem membedakan akses pelanggan, Super Admin, Owner, Admin Operasional, Dokter Hewan, Groomer, dan Petugas Penitipan. Pembatasan tidak hanya mengandalkan tampilan menu, tetapi juga perlu berlaku pada permintaan yang masuk ke server.
5. **Menyimpan data pelanggan dan hewan.** Profil pemilik, data hewan, alamat, serta kontak darurat disiapkan agar dapat digunakan dalam pemesanan layanan maupun transaksi produk.

**Contoh alur penggunaan:** pelanggan melakukan registrasi, memverifikasi email, lalu login. Setelah berhasil masuk, pelanggan dapat melengkapi data diri dan hewan peliharaan. Untuk akun staf, halaman yang ditampilkan mengikuti peran masing-masing.

**Hasil yang ingin dicapai:** aplikasi memiliki struktur awal yang rapi, bisa dijalankan pada lingkungan lokal, dan sudah memiliki dasar pengelolaan pengguna untuk mendukung fitur berikutnya.

**Hal yang perlu dicek:**

- Docker dapat dihentikan dan dijalankan kembali tanpa menghilangkan data yang seharusnya tersimpan.
- Email OTP dan pemulihan akun dapat diuji melalui Mailpit.
- Pengguna tidak bisa membuka halaman atau mengubah data yang bukan haknya hanya dengan mengganti alamat URL.
- Data pelanggan dan hewan tetap terhubung dengan benar ketika digunakan oleh fitur lain.

**Modul:** `accounts/`, `customers/`, `core/`, `config/`.

**Dokumen terkait:** [`compose.yaml`](compose.yaml), [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md), dan [`docs/SECURITY.md`](docs/SECURITY.md).

### Iterasi 02 — Layanan dan Operasional Petshop

Setelah fondasi aplikasi tersedia, bagian berikutnya berfokus pada kegiatan layanan. Tujuannya agar proses yang awalnya perlu dicatat secara terpisah, seperti memilih jadwal dokter, memesan grooming, atau menitipkan hewan, dapat ditangani melalui satu alur yang lebih jelas bagi pelanggan maupun staf.

**Pekerjaan yang dicakup:**

1. **Pemesanan dokter hewan.** Sistem mencatat pilihan layanan dan menghubungkannya dengan jadwal dokter, shift, ketersediaan fasilitas, kapasitas, serta jeda antarsesi. Pemeriksaan jadwal diperlukan untuk menghindari pemesanan yang bertabrakan.
2. **Pemesanan grooming.** Pelanggan dapat memilih layanan grooming, sementara pengaturannya berkaitan dengan jadwal groomer, fasilitas, dan catatan perawatan.
3. **Pencatatan hasil layanan.** Kunjungan dan hasil pemeriksaan atau perawatan disimpan agar riwayatnya dapat dilihat kembali oleh pengguna yang memang memiliki izin.
4. **Pengelolaan penitipan hewan.** Alurnya mencakup pengajuan, dokumen kesehatan, pemeriksaan persyaratan, persetujuan, penempatan unit, check-in, laporan kondisi harian, sampai check-out.
5. **Penyesuaian pemesanan.** Sistem juga memuat alur untuk perubahan jadwal, pembatalan sesuai ketentuan, serta perpanjangan penitipan yang dapat memengaruhi biaya.

**Contoh alur penggunaan:** pelanggan memilih hewan dan layanan, lalu menentukan jadwal atau periode penitipan. Sistem perlu memeriksa ketersediaan terlebih dahulu. Setelah pemesanan diajukan, staf menangani proses berikutnya sampai layanan selesai dan riwayatnya tercatat.

**Hasil yang ingin dicapai:** data pelanggan, jadwal staf, fasilitas, dan catatan layanan tidak berdiri sendiri. Seluruhnya dapat digunakan dalam proses pemesanan dan pelayanan yang saling berhubungan.

**Hal yang perlu dicek:**

- Jadwal atau unit yang sudah penuh tidak dapat dipesan lagi, termasuk ketika ada permintaan bersamaan.
- Perubahan jadwal tetap mempertimbangkan ketersediaan staf dan fasilitas.
- Dokumen kesehatan dan hasil pemeriksaan hanya bisa diakses pengguna yang berwenang.
- Setiap perubahan penting pada proses penitipan tercatat dengan status yang sesuai.

**Modul:** `scheduling/`, `care/`, `boarding/`, `customers/`.

**Dokumen terkait:** [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) dan [`docs/TESTING.md`](docs/TESTING.md).

### Iterasi 03 — Penjualan, Stok, Pembayaran, dan Pengiriman

Pada iterasi ketiga, perhatian beralih ke penjualan produk dan proses transaksi. Bagian ini tidak cukup hanya menampilkan produk dan membuat halaman checkout. Data stok juga harus diperhatikan, sebab pembelian melalui website dan transaksi melalui kasir dapat mengambil barang dari persediaan yang sama.

**Pekerjaan yang dicakup:**

1. **Mengelola katalog.** Produk dikelompokkan berdasarkan kategori dan dapat memiliki varian, foto, harga, serta status publikasi. Pelanggan juga memiliki fasilitas pencarian dan filter produk.
2. **Membuat proses keranjang dan checkout.** Pelanggan memilih varian serta jumlah barang, menentukan alamat atau opsi ambil di toko, kemudian melanjutkan ke pembuatan pesanan.
3. **Mendukung transaksi kasir.** Staf dapat mencatat penjualan di toko tanpa memisahkan pencatatan stok dari transaksi yang dilakukan melalui website.
4. **Mengelola persediaan.** Data stok dicatat berdasarkan batch, termasuk tanggal kedaluwarsa bila relevan. Sistem juga mencatat pergerakan stok, stok yang sudah dipesan, dan penggunaan prinsip FEFO (*first expired, first out*).
5. **Mengelola pembayaran.** Pesanan dihubungkan dengan invoice dan status pembayaran. Tersedia pencatatan pembayaran tunai, simulasi pembayaran lokal, serta adapter Midtrans yang harus dikonfigurasi sebelum digunakan dengan provider sebenarnya.
6. **Mengatur pengiriman.** Pelanggan dapat menggunakan opsi pengambilan di toko atau layanan pengiriman yang tersedia. Sistem mencatat proses dan status pemenuhan pesanan, termasuk bukti serah terima jika digunakan.

**Contoh alur penggunaan:** pelanggan memilih produk, menambahkannya ke keranjang, lalu melakukan checkout. Pada tahap tersebut, harga dan ketersediaan barang perlu diperiksa ulang. Setelah pesanan dan tagihan dibuat, pembayaran diproses sesuai metode yang tersedia. Berikutnya, staf menyiapkan barang untuk diambil atau dikirim.

**Hasil yang ingin dicapai:** penjualan produk, pencatatan stok, pembayaran, dan pengiriman dapat ditelusuri dalam satu alur. Hal ini membantu staf memeriksa status pesanan tanpa harus mencocokkan catatan dari beberapa sistem yang berbeda.

**Hal yang perlu dicek:**

- Harga dan stok selalu diperiksa di sisi server saat checkout.
- Dua transaksi pada waktu bersamaan tidak membuat jumlah stok menjadi tidak sesuai.
- Notifikasi atau callback pembayaran yang diterima lebih dari sekali tidak membuat pembayaran tercatat ganda.
- Ketika transaksi gagal di tengah proses, data pesanan, pembayaran, dan stok tetap konsisten.
- Perhitungan biaya serta status pengiriman sesuai dengan layanan yang benar-benar dikonfigurasi.

**Modul:** `catalog/`, `inventory/`, `orders/`, `billing/`, `delivery/`.

**Dokumen terkait:** [`docs/INTEGRATIONS.md`](docs/INTEGRATIONS.md), [`docs/INTEGRASI_LOCAL_PRODUCTION.md`](docs/INTEGRASI_LOCAL_PRODUCTION.md), dan [`docs/PERBAIKAN_AUDIT_QA.md`](docs/PERBAIKAN_AUDIT_QA.md).

> **Catatan:** adapter Midtrans maupun Biteship yang tersedia di kode tidak berarti pembayaran atau pengiriman melalui provider tersebut sudah aktif. Pengujian lokal, sandbox, dan produksi merupakan tahap yang berbeda.

### Iterasi 04 — Pengujian dan Penyempurnaan Sistem

Iterasi terakhir berfokus pada merapikan dan memeriksa kembali sistem yang sudah dibangun. Setelah modul-modul utama saling terhubung, masalah sering muncul bukan hanya pada satu fitur, tetapi juga saat fitur tersebut digunakan secara bersamaan atau oleh pengguna dengan hak akses berbeda. Karena itu, pengujian dan perbaikan antarmuka menjadi bagian penting sebelum proyek dipertimbangkan untuk digunakan secara nyata.

**Pekerjaan yang dicakup:**

1. **Pemeriksaan keamanan dan alur transaksi.** Bagian yang ditinjau mencakup izin akses, data milik pengguna, konsistensi transaksi, pesan kesalahan, informasi sensitif, dan pencatatan aktivitas.
2. **Pengujian ulang fitur.** Alur pemesanan layanan, persediaan, pembayaran, dan pengiriman perlu diuji kembali, termasuk kemungkinan dua permintaan berjalan pada waktu yang hampir bersamaan. Hasil yang benar-benar diuji didokumentasikan secara terpisah.
3. **Perbaikan tampilan dan pengalaman pengguna.** Navigasi, form, dashboard, katalog, keranjang, checkout, dan halaman akun dirapikan agar lebih mudah dipahami. Tampilan juga perlu diperiksa pada layar ponsel, tablet, dan desktop.
4. **Pengelolaan konten melalui dashboard.** Informasi toko, banner, kontak, jam layanan, produk, varian, serta konten halaman dibuat agar dapat diperbarui oleh staf yang berwenang tanpa harus mengubah kode untuk setiap pembaruan rutin.
5. **Persiapan penggunaan di lingkungan nyata.** Dokumentasi mencakup konfigurasi layanan pihak ketiga, kebutuhan data awal, pengaturan keamanan, backup dan restore, serta daftar hal yang masih perlu diputuskan sebelum aplikasi dijalankan pada server produksi.

**Contoh alur penggunaan:** pengelola memperbarui informasi atau produk melalui dashboard. Setelah perubahan disimpan, tampilan di sisi pelanggan seharusnya ikut menyesuaikan. Proses ini perlu diuji bersama pemeriksaan hak akses dan fitur lain yang mungkin terdampak.

**Hasil yang ingin dicapai:** aplikasi lebih mudah digunakan dan dipelihara, sementara pekerjaan yang belum selesai dapat terlihat dengan jelas. Iterasi ini juga menjadi dasar untuk menentukan apakah proyek sudah layak masuk ke tahap uji penerimaan pengguna (UAT).

**Hal yang perlu dicek:**

- Pengujian otomatis serta pemeriksaan manual pada setiap peran sudah dijalankan di lingkungan yang akan digunakan.
- Perubahan produk, harga, dan konten muncul dengan benar tanpa membuka akses yang tidak seharusnya.
- Kredensial tidak tersimpan sembarangan, HTTPS sudah disiapkan, serta backup dan restore benar-benar diuji.
- Integrasi email, pembayaran, peta, dan pengiriman diperiksa sesuai konfigurasi yang akan dipakai.
- UAT bersama pihak yang akan menggunakan sistem, prosedur deployment, monitoring, dan rollback telah dipersiapkan sebelum rilis.

**Modul:** `core/`, `engagement/`, `templates/`, `static/`, `tests/`, `docs/`, serta modul lain yang terkait.

**Dokumen terkait:** [`docs/PERBAIKAN_AUDIT_QA.md`](docs/PERBAIKAN_AUDIT_QA.md), [`docs/UPDATE_PENGALAMAN.md`](docs/UPDATE_PENGALAMAN.md), [`docs/UPDATE_DINAMIS.md`](docs/UPDATE_DINAMIS.md), dan [`docs/VALIDATION.md`](docs/VALIDATION.md).

**Catatan akhir iterasi:** tersedianya perbaikan dan dokumen pengujian belum cukup untuk menyatakan aplikasi siap produksi. Hasil pengujian pada server tujuan, integrasi provider, dan persetujuan pengguna tetap perlu dipastikan.

## Hak Akses Pengguna

Sinau Satwa menggunakan halaman login yang sama untuk pelanggan dan staf. Setelah login, pengguna diarahkan ke halaman kerja berdasarkan perannya. Akun berikut disediakan untuk kebutuhan data demo lokal.

| Peran | Email demo | Halaman kerja |
| --- | --- | --- |
| Pelanggan | `customer@sinau.test` | `/dashboard/` |
| Super Admin | `super_admin@sinau.test` | `/staf/super-admin/` |
| Owner Usaha | `owner@sinau.test` | `/staf/owner/` |
| Admin Operasional | `admin@sinau.test` | `/staf/admin/` |
| Dokter Hewan | `doctor@sinau.test` | `/staf/dokter/` |
| Groomer | `groomer@sinau.test` | `/staf/grooming/` |
| Petugas Penitipan | `caretaker@sinau.test` | `/staf/penitipan/` |

Akun demo dibuat dengan perintah `seed_demo`. Password tersimpan dalam `DEMO_PASSWORD` yang dibuat secara acak di file `.env` lokal. **Jangan mengunggah `.env` atau membagikan password ke repository.** Akses Owner bersifat melihat data, sedangkan perubahan data mengikuti izin masing-masing peran.

## Cara Menjalankan Proyek

Panduan berikut digunakan untuk menjalankan aplikasi secara lokal.

### Persiapan

Pastikan perangkat sudah memiliki Git, Docker Desktop dengan Linux containers dan Docker Compose v2, serta Python 3.12 untuk menjalankan script inisialisasi.

### Instalasi di Windows CMD atau PowerShell

```bash
git clone https://github.com/rzqicndra/petshop.git
cd petshop
py scripts/init_local.py
docker compose up -d --build
docker compose ps
docker compose exec web python manage.py seed_demo
```

Jalankan `seed_demo` setelah container `web` siap. Script inisialisasi akan membuat `.env` jika belum ada dan tidak menimpa file `.env` yang sudah tersedia. Untuk Linux atau macOS, langkah inisialisasi dapat menggunakan `python3 scripts/init_local.py`.

### Alamat akses lokal

| Kebutuhan | URL default |
| --- | --- |
| Halaman website | <http://localhost:18000/> |
| Login | <http://localhost:18000/login/> |
| Halaman pengelolaan | <http://localhost:18000/pengaturan/> |
| Mailpit | <http://localhost:18025/> |

Alamat dan port tersebut mengikuti contoh pengaturan `.env`. Jika port diubah, sesuaikan dengan konfigurasi `APP_URL`/`WEB_PORT` dan `MAILPIT_WEB_PORT`.

### Menghentikan dan membuka kembali aplikasi

```bash
docker compose down
docker compose up -d
```

Gunakan `docker compose down` untuk menghentikan layanan. **Hindari `docker compose down -v` jika volume berisi data yang masih diperlukan**, karena opsi `-v` akan menghapus volume yang dikelola Compose.

## Pengujian

Setelah container siap, pemeriksaan dasar dan pengujian otomatis bisa dijalankan dengan perintah berikut.

```bash
docker compose exec web python manage.py check
docker compose exec web python manage.py makemigrations --check --dry-run
docker compose exec web python manage.py test tests --noinput -v 2
```

Berdasarkan catatan [`docs/VALIDATION.md`](docs/VALIDATION.md) tertanggal **12 November 2026**, terdapat laporan **81 pengujian lulus** pada lingkungan yang digunakan saat itu, termasuk pengujian transaksi yang berjalan bersamaan. Angka ini diambil dari dokumentasi proyek, **bukan hasil menjalankan ulang tes saat README ditulis**.

Pengujian otomatis juga belum menggantikan kebutuhan untuk memeriksa seluruh aplikasi melalui Docker Compose pada perangkat tujuan, mencoba layanan pihak ketiga yang digunakan, dan meminta calon pengguna menjalankan skenario UAT. Penjelasan lebih lanjut tersedia pada [`docs/TESTING.md`](docs/TESTING.md).

## Struktur Proyek

Berikut gambaran folder utama pada repository.

```text
petshop/
├── accounts/               # Akun, OTP, peran, keamanan
├── customers/              # Profil pelanggan, hewan, alamat
├── catalog/                # Produk, varian, kategori
├── inventory/              # Batch dan perubahan stok
├── orders/                 # Keranjang, checkout, pesanan
├── scheduling/             # Jadwal, shift, fasilitas, reservasi
├── care/                   # Pemeriksaan dokter dan grooming
├── boarding/               # Penitipan hewan
├── billing/                # Tagihan dan pembayaran
├── delivery/               # Pengiriman
├── engagement/             # Ulasan dan notifikasi
├── core/                   # Fitur umum dan audit
├── config/                 # Pengaturan Django dan Celery
├── templates/              # Template halaman
├── static/                 # CSS, JavaScript, dan aset
├── tests/                  # Pengujian
├── docs/                   # Dokumentasi
├── scripts/                # Script pendukung
├── compose.yaml            # Docker Compose lokal
├── compose.production.yaml # Konfigurasi pendukung produksi
└── manage.py               # Perintah pengelolaan Django
```

Secara umum, `models.py` digunakan untuk struktur data, `forms.py` untuk validasi input, `views.py` untuk menangani request dan respons, sedangkan proses bisnis yang lebih kompleks ditempatkan pada `services.py`. Pembahasan arsitektur yang lebih lengkap dapat dilihat di [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Integrasi Eksternal

Beberapa layanan tambahan memerlukan konfigurasi tersendiri. Dalam pengembangan lokal, sebagian alur masih dapat dijalankan melalui simulasi atau layanan pengujian.

| Layanan | Penggunaan saat pengembangan | Hal yang diperlukan untuk penggunaan nyata |
| --- | --- | --- |
| Email OTP | Mailpit | Pengaturan SMTP dan pengujian email ke penerima sebenarnya |
| Midtrans | Simulasi lokal | Kredensial Sandbox/Production dan pengujian webhook HTTPS |
| Google Login | Opsional, perlu konfigurasi | OAuth client dan redirect URI |
| Peta | Leaflet dan OpenStreetMap | Koneksi internet serta pemenuhan ketentuan penggunaan tile |
| Perhitungan rute | Adapter ORS | API key yang sesuai |
| Pengiriman pihak ketiga | Simulasi atau adapter | Kredensial Biteship dan pengujian layanan |

Panduan konfigurasi tersedia di [`docs/INTEGRATIONS.md`](docs/INTEGRATIONS.md) dan [`docs/INTEGRASI_LOCAL_PRODUCTION.md`](docs/INTEGRASI_LOCAL_PRODUCTION.md). Adanya adapter di repository tidak dapat dijadikan bukti bahwa layanan pihak ketiga sudah berjalan pada lingkungan produksi.

## Kondisi Proyek dan Langkah Berikutnya

**Kondisi yang tercatat per 23 November 2026:** modul utama tersedia di repository dan dapat dijadikan dasar pengujian lokal. Akan tetapi, belum ada dasar yang cukup untuk menyatakan website sudah *go-live* atau seluruh kebutuhan keamanan dan operasional produksi telah terpenuhi.

Sebelum aplikasi digunakan oleh petshop secara nyata, beberapa pekerjaan berikut perlu diprioritaskan:

1. **Memastikan lingkungan aplikasi berjalan baik.** Bangun ulang container, jalankan migration, cek data persisten, dan ulangi pengujian pada perangkat atau server yang akan digunakan.
2. **Menguji integrasi yang dipilih.** Konfigurasikan SMTP, Midtrans Sandbox, layanan rute, kurir, atau Google Login sesuai kebutuhan, lalu uji juga kondisi ketika layanan gagal atau memberikan respons tidak sesuai.
3. **Melengkapi kebutuhan operasional toko.** Masukkan data staf, jadwal, produk, harga, stok, layanan, dan aturan bisnis yang benar-benar akan digunakan.
4. **Menyiapkan keamanan dan pemulihan data.** Periksa HTTPS, pengelolaan password dan secret, pengamanan akun staf, backup, serta proses restore database.
5. **Melakukan UAT dan menyiapkan deployment.** Minta calon pengguna mencoba alur penting di perangkat nyata. Temuan perlu diperbaiki sebelum menentukan jadwal rilis, monitoring, dan prosedur rollback.

Untuk saat ini, pengembangan sebaiknya lebih banyak diarahkan pada **memastikan fitur yang ada bekerja dengan benar**, bukan langsung menambah banyak fitur baru. Dengan begitu, masalah pada proses utama bisa ditemukan dan diperbaiki sebelum aplikasi digunakan lebih luas.

## Dokumentasi Pendukung

| Dokumen | Isi |
| --- | --- |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Struktur aplikasi dan alur proses bisnis |
| [`docs/TESTING.md`](docs/TESTING.md) | Pengujian dan skenario yang perlu diperiksa |
| [`docs/VALIDATION.md`](docs/VALIDATION.md) | Catatan hasil validasi |
| [`docs/SECURITY.md`](docs/SECURITY.md) | Pengamanan aplikasi |
| [`docs/INTEGRATIONS.md`](docs/INTEGRATIONS.md) | Pengaturan integrasi eksternal |
| [`docs/OPEN_DECISIONS.md`](docs/OPEN_DECISIONS.md) | Hal yang masih membutuhkan keputusan |
| [`docs/PERBAIKAN_AUDIT_QA.md`](docs/PERBAIKAN_AUDIT_QA.md) | Catatan perbaikan hasil audit |
| [`docs/UPDATE_PENGALAMAN.md`](docs/UPDATE_PENGALAMAN.md) | Pembaruan tampilan dan pengalaman pengguna |
| [`docs/UPDATE_DINAMIS.md`](docs/UPDATE_DINAMIS.md) | Pengelolaan konten dan data dinamis |

---

Repository: [rzqicndra/petshop](https://github.com/rzqicndra/petshop).

README ini dibuat untuk menjelaskan tujuan aplikasi, bagian-bagian yang dikembangkan, dan cara menjalankannya. Informasi mengenai fitur, pengujian, serta pekerjaan yang belum selesai sengaja dipisahkan agar kondisi proyek tidak terlihat lebih siap daripada kenyataannya.
