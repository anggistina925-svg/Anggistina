# Rancangan Desain Sistem SiPus Kampus

**Sumber:** PRD Sistem Perpustakaan Kampus (SiPus Kampus), versi 1.0 Draft, 8 Desember 2026  
**Status dokumen:** Rancangan awal untuk review pemangku kepentingan  
**Teknologi acuan PRD:** Laravel 13+ dan MySQL

## 1. Tujuan dan Ruang Lingkup

Dokumen ini menerjemahkan kebutuhan PRD menjadi rancangan aplikasi web responsif/PWA untuk layanan perpustakaan kampus. Sistem menyediakan OPAC untuk publik, layanan anggota berbasis SSO, operasi pustakawan, administrasi, integrasi akademik, serta laporan.

MVP mencakup SSO dan sinkronisasi anggota, manajemen peran, katalog dan pencarian, inventaris dasar, sirkulasi beserta denda, surat bebas pustaka, audit, dan dasbor dasar. Reservasi buku/ruang, notifikasi, repositori, usulan pengadaan, serta akses e-resource dikembangkan bertahap mengikuti fase PRD. Pembayaran daring, pinjam antarperpustakaan, rekomendasi AI tingkat lanjut, dan aplikasi mobile native berada di luar lingkup versi pertama.

## 2. Prinsip Desain

- **Modular monolith terlebih dahulu:** satu aplikasi Laravel dengan batas modul dan layanan domain yang jelas. Pendekatan ini menjaga kesederhanaan operasi awal tanpa mengunci pemisahan layanan di masa depan.
- **Transaksi penting bersifat atomik:** perubahan status eksemplar, transaksi pinjam/kembali, denda, dan antrean reservasi dilakukan dalam transaksi basis data.
- **Data akademik memiliki sumber kebenaran eksternal:** autentikasi dan atribut akademik berasal dari IdP/SIAKAD; SiPus menyimpan identitas lokal dan snapshot atribut yang diperlukan untuk operasional.
- **Akses minimum dan dapat diaudit:** otorisasi diperiksa di sisi server untuk setiap operasi, dan perubahan data penting mencatat pelaku serta waktu.
- **Antarmuka responsif dan aksesibel:** alur utama mendukung desktop meja layanan dan ponsel anggota, mengikuti WCAG 2.1 AA serta bahasa Indonesia dan Inggris.
- **Integrasi dapat diganti:** penyedia SSO, notifikasi, pencarian, penyimpanan berkas, dan perangkat layanan dipisahkan di balik adapter.

## 3. Arsitektur Logis

```text
Browser / PWA
    |
    | HTTPS, REST API / server-rendered web
    v
Aplikasi Laravel (modular monolith)
    |-- Identity & Access
    |-- Membership Sync
    |-- Catalog & OPAC
    |-- Inventory
    |-- Circulation & Fines
    |-- Reservations & Facilities
    |-- Repository & Digital Access
    |-- Procurement
    |-- Reporting & Audit
    |-- Integration adapters
    |
    +--> MySQL: data operasional dan transaksi
    +--> Cache / queue: cache, pekerjaan latar, notifikasi
    +--> Penyimpanan objek: berkas digital dan dokumen
    +--> Sistem eksternal: IdP, SIAKAD, email/WhatsApp, penyedia e-resource
```

Aplikasi web dan API menggunakan lapisan domain yang sama. Controller menangani validasi permintaan dan respons; layanan aplikasi mengorkestrasi use case; aturan bisnis berada pada layanan domain; repository/ORM mengelola persistensi. Integrasi eksternal tidak dipanggil langsung dari controller.

Komponen pendukung seperti cache, antrean pekerjaan, dan penyimpanan objek dapat dipilih saat desain infrastruktur rinci. MySQL menjadi sumber kebenaran untuk transaksi. Cache maupun indeks pencarian tidak boleh menjadi sumber otoritatif status pinjaman atau ketersediaan eksemplar.

## 4. Modul dan Tanggung Jawab

| Modul | Tanggung jawab utama |
|---|---|
| Identity & Access | Login SSO, sesi, pemetaan identitas eksternal, peran, kebijakan akses, dan logout. |
| Membership | Profil anggota, tipe anggota, status aktif/cuti/lulus, sinkronisasi dari SIAKAD, serta kartu anggota digital pada fase berikutnya. |
| Catalog & OPAC | Rekaman bibliografi, pencarian, faset, detail koleksi, lokasi, bahasa, dan status ketersediaan yang dibaca dari inventaris. |
| Inventory | Eksemplar, barcode, lokasi, kondisi, status, stock opname, label, dan riwayat perubahan. |
| Circulation | Aturan pinjam, checkout, pengembalian, perpanjangan, jatuh tempo, denda, pembayaran/pembebasan yang dicatat petugas, serta surat bebas pustaka. |
| Reservations & Facilities | Antrean reservasi koleksi dan pemesanan fasilitas berdasarkan slot; fase setelah MVP. |
| Repository & Digital Access | Metadata, unggahan, alur persetujuan, embargo, akses berkas, dan OAI-PMH; fase setelah MVP. |
| Procurement | Usulan koleksi, persetujuan, dan status usulan; fase setelah MVP. |
| Reporting | Dasbor dan laporan operasional dengan akses berbasis peran serta ekspor sesuai kebutuhan. |
| Audit & Integration | Jejak audit dan adapter untuk SSO/SIAKAD, notifikasi, e-resource, dan perangkat. |

## 5. Peran dan Akses

Peran awal mengikuti PRD: tamu, mahasiswa, dosen, tenaga kependidikan, pustakawan, dan administrator/kepala perpustakaan. Peran tidak cukup sebagai satu-satunya pemeriksaan: kebijakan harus mempertimbangkan kepemilikan data, status anggota, cakupan tugas petugas, serta status publikasi/embargo berkas.

| Kapabilitas | Tamu | Anggota | Pustakawan | Admin/kepala |
|---|---:|---:|---:|---:|
| Cari dan lihat katalog publik | Ya | Ya | Ya | Ya |
| Lihat riwayat pinjam sendiri | Tidak | Ya | Sesuai tugas | Sesuai kewenangan dan kebijakan |
| Pinjam/kembali di meja layanan | Tidak | Tidak | Ya | Jika diberi kewenangan |
| Kelola bibliografi dan eksemplar | Tidak | Tidak | Ya | Ya |
| Atur aturan sirkulasi dan hak akses | Tidak | Tidak | Terbatas | Ya |
| Lihat laporan agregat | Tidak | Terbatas | Sesuai tugas | Ya |

Pemeriksaan otorisasi dilakukan di server melalui policy/gate Laravel. Perubahan peran, pembebasan denda, koreksi transaksi, serta ekspor data sensitif memerlukan pencatatan audit; operasi yang berdampak tinggi dapat diwajibkan menyertakan alasan.

## 6. Model Data Konseptual

Entitas utama dan hubungan yang disarankan:

- **Member** menyimpan ID lokal, ID eksternal kampus, tipe, status, dan atribut minimum yang diperlukan. Satu anggota memiliki banyak **Loan**, **Reservation**, dan **Fine**.
- **BibliographicRecord** menyimpan metadata berstandar MARC21 atau Dublin Core. Satu rekaman memiliki banyak **Item**.
- **Item** memiliki barcode unik, lokasi, kondisi, dan status operasional. Item terhubung ke rekaman bibliografi dan dapat muncul dalam banyak histori transaksi, tetapi paling banyak memiliki satu pinjaman aktif.
- **Loan** merekam anggota, item, petugas, waktu pinjam, jatuh tempo, waktu kembali, serta jumlah perpanjangan. Satu transaksi dapat memiliki nol atau lebih **Fine**.
- **CirculationPolicy** menyimpan aturan yang dapat dikonfigurasi menurut tipe anggota dan jenis koleksi, termasuk batas jumlah, durasi, perpanjangan, dan tarif denda.
- **Reservation** menyimpan anggota, item/rekaman, posisi antrean, status, waktu kedaluwarsa pengambilan, serta riwayat pemenuhan.
- **Fine** mencatat nominal, alasan, status, pembayaran atau pembebasan, petugas, dan waktu perubahan.
- **Facility** dan **FacilityReservation** menyimpan fasilitas, slot waktu, pemesan, status, check-in, pembatalan, dan no-show.
- **DigitalAsset** dan **RepositorySubmission** menyimpan metadata, referensi penyimpanan berkas, pemilik, status tinjauan, tingkat akses, serta masa embargo.
- **ProcurementRequest** menyimpan pengusul, rincian usulan, status persetujuan, keputusan, dan catatan.
- **AuditLog** mencatat aktor, tindakan, jenis/ID objek, waktu, hasil, dan metadata perubahan yang aman untuk dicatat.

Gunakan ID internal yang stabil dan batasan unik untuk barcode serta identitas eksternal. Gunakan foreign key dan indeks untuk relasi operasional. Riwayat yang dibutuhkan untuk audit atau laporan tidak dihapus saat rekaman utama berubah. Kebijakan retensi dan anonimisasi harus membedakan data transaksi yang masih wajib disimpan dari identitas pribadi yang sudah tidak diperlukan.

### Status operasional utama

- Item: `available`, `on_loan`, `reserved_for_pickup`, `damaged`, `lost`, `in_stocktake`.
- Loan: `active`, `returned`, `overdue`, `cancelled`.
- Reservation: `queued`, `ready`, `fulfilled`, `expired`, `cancelled`.
- Repository submission: `submitted`, `under_review`, `changes_requested`, `approved`, `published`, `rejected`.

Status final dan transisi resminya perlu dikonfirmasi bersama pemilik produk sebelum skema dan API dibekukan.

## 7. Alur Kritis

### Login dan sinkronisasi anggota

1. Pengguna diarahkan ke Identity Provider kampus melalui protokol yang disepakati.
2. Aplikasi memvalidasi respons autentikasi dan menghubungkan subject eksternal ke akun lokal.
3. Atribut anggota yang diperlukan disinkronkan dari klaim SSO atau API/berkas SIAKAD; perubahan status anggota diterapkan sesuai kebijakan.
4. Aplikasi membuat sesi aman dan menerapkan peran lokal. Tamu tetap dapat mengakses OPAC publik tanpa autentikasi.

Protokol dan sumber atribut anggota belum ditentukan PRD; keduanya harus dipastikan dengan tim kampus. Jangan menyimpan kata sandi SSO.

### Peminjaman di meja layanan

1. Petugas memindai kartu anggota dan sistem memeriksa identitas, status aktif, tunggakan, batas pinjaman, serta kewenangan petugas.
2. Petugas memindai barcode item.
3. Dalam satu transaksi basis data, sistem mengunci/memvalidasi item dan akun yang relevan, memeriksa aturan sirkulasi, membuat Loan, memperbarui status Item, dan menulis audit.
4. Sistem mengembalikan hasil transaksi dan tanggal jatuh tempo; bukti dikirim melalui kanal notifikasi jika tersedia.

Permintaan pemindaian berulang harus memiliki kunci idempotensi atau perlindungan setara untuk mencegah transaksi ganda. Penguncian dan constraint basis data mencegah dua petugas meminjamkan item yang sama secara bersamaan.

### Pengembalian dan denda

1. Petugas memindai barcode item dan sistem menemukan pinjaman aktif.
2. Sistem menghitung keterlambatan berdasarkan kalender dan aturan anggota yang berlaku pada transaksi, bukan mengubah transaksi lama mengikuti aturan baru.
3. Dalam satu transaksi, sistem menutup Loan, membuat catatan denda bila berlaku, lalu memperbarui status item.
4. Jika ada antrean reservasi, item dialokasikan sesuai urutan dan status diubah menjadi siap diambil; notifikasi dijadwalkan setelah transaksi berhasil.

Pembayaran dan pembebasan denda dicatat sebagai tindakan petugas dengan nilai, waktu, pelaku, dan alasan; integrasi pembayaran daring tidak termasuk versi pertama.

### Repositori dan surat bebas pustaka

Mahasiswa mengirim metadata dan berkas; pembimbing/prodi memverifikasi; pustakawan memeriksa format dan hak akses; setelah disetujui, rekaman diterbitkan dan akses mengikuti status publik/terbatas/embargo. Kelayakan surat bebas pustaka diperiksa terhadap pinjaman aktif, denda, dan kebijakan akademik yang dikonfigurasi, kemudian penerbitan surat dicatat.

## 8. Pencarian dan Kinerja

- OPAC menyediakan pencarian sederhana dan lanjutan pada judul, penulis, subjek, ISBN, penerbit, dan tahun, dengan faset jenis, bahasa, tahun, lokasi, serta ketersediaan.
- Rancangan awal dapat menggunakan indeks MySQL yang sesuai dan pencarian teks penuh. Evaluasi pada data representatif harus memastikan target PRD: hasil ≤2 detik untuk 95% permintaan pada katalog hingga 500.000 rekaman.
- Pencarian toleran salah ketik dan saran ejaan merupakan peningkatan P1. Adapter pencarian menjaga agar mesin khusus dapat ditambahkan bila pengujian menunjukkan MySQL tidak memenuhi target.
- Indeks yang dibangun ulang harus dapat dipulihkan dari data katalog utama. Ketersediaan di hasil pencarian boleh sedikit tertunda, tetapi halaman detail dan keputusan checkout memvalidasi status terbaru dari sumber operasional.
- Operasi sirkulasi harus memenuhi target ≤1 detik pada kondisi beban yang disepakati. Uji beban juga mencakup 2.000 pengguna bersamaan, terutama OPAC dan jalur baca.

## 9. API dan Integrasi

Sediakan REST API berversi untuk operasi yang dibutuhkan UI dan integrasi resmi. Contoh kelompok endpoint konseptual:

- `GET /api/v1/catalog` dan `GET /api/v1/catalog/{id}` untuk pencarian dan detail publik.
- `GET /api/v1/me/loans`, `POST /api/v1/me/loans/{id}/renew`, dan `GET /api/v1/me/reservations` untuk anggota.
- Endpoint operasional sirkulasi untuk checkout, return, pembayaran/pembebasan denda yang dibatasi peran petugas.
- Endpoint administrasi terbatas untuk anggota, aturan, katalog, laporan, dan audit sesuai policy.
- Endpoint OAI-PMH dan berkas repositori ditambahkan pada fase repositori.

Semua endpoint mengembalikan validasi dan kesalahan secara konsisten, menggunakan pagination/filter yang dibatasi, memvalidasi input, dan menerapkan rate limiting untuk jalur publik. Integrasi sistem eksternal menggunakan adapter dan kredensial terkelola; pekerjaan sinkronisasi/notifikasi dijalankan secara asinkron bila aman. Webhook dan pekerjaan yang dapat diulang harus idempoten.

Integrasi yang direncanakan: IdP/SSO, SIAKAD, email/WhatsApp/push, penyedia e-book/jurnal, OAI-PMH, pemindai dan printer barcode, serta SIP2/NCIP atau RFID jika diputuskan.

## 10. Operasi Luring di Meja Layanan

PRD mewajibkan sirkulasi tetap berjalan saat koneksi terganggu. Rancangan PWA dapat menyimpan antrean operasi terbatas secara lokal dan mengirimkannya kembali saat koneksi pulih. Setiap operasi menyertakan ID unik, waktu perangkat, petugas, dan data pemindaian minimum; data lokal dilindungi dan dihapus setelah sinkronisasi berhasil.

Karena status item dan batas pinjaman mungkin berubah saat offline, sistem harus menandai transaksi offline sebagai tertunda hingga direkonsiliasi. Konflik seperti item sudah dipinjam di lokasi lain tidak boleh disamarkan sebagai sukses definitif; sediakan hasil rekonsiliasi dan antrean tinjauan petugas. Perilaku offline yang diizinkan, batas waktu, konflik, dan perlindungan perangkat perlu diuji serta disetujui sebelum rilis.

## 11. Keamanan, Privasi, dan Audit

- Wajibkan TLS untuk seluruh komunikasi; gunakan mekanisme sesi aman, perlindungan CSRF untuk UI berbasis cookie, dan rotasi sesi setelah login/perubahan hak akses.
- Validasi token/respons SSO, state/nonce, issuer, audience, dan masa berlaku sesuai protokol yang dipilih. Rahasia integrasi tidak disimpan di repositori kode.
- Terapkan prinsip least privilege, policy per resource, pembatasan akses lintas unit bila ada cabang, dan autentikasi ulang untuk tindakan administratif sensitif bila sesuai.
- Jangan mencatat kata sandi, token, isi berkas privat, atau data sensitif berlebihan di log. Riwayat peminjaman hanya dapat dilihat anggota terkait dan petugas yang berwenang.
- Audit perubahan katalog, status anggota, aturan, pinjaman, denda, pembebasan, hak akses, repositori, dan ekspor laporan. Audit harus sukar diubah melalui jalur aplikasi biasa.
- Tetapkan retensi, anonimisasi, dasar pemrosesan, prosedur akses/koreksi, pencadangan, dan respons insiden agar sesuai UU PDP serta kebijakan kampus.
- Berkas unggahan divalidasi tipe dan ukurannya, dipindai sesuai kemampuan infrastruktur, disimpan di luar web root/private object storage, dan hanya disajikan setelah pemeriksaan otorisasi.

## 12. Ketersediaan, Backup, dan Observabilitas

Target ketersediaan adalah 99,5% pada jam layanan. Rancangan operasi harus mencakup pemeriksaan kesehatan aplikasi dan dependensi, log terstruktur tanpa data pribadi yang tidak perlu, metrik latensi/error/antrean, serta peringatan untuk kegagalan sinkronisasi SIAKAD dan notifikasi.

Lakukan backup harian untuk basis data dan penyimpanan berkas, lindungi salinan backup, dan uji pemulihan berkala. Tetapkan target RPO/RTO bersama pemilik layanan karena PRD belum memberikan angka. Jalankan migrasi skema secara terkontrol dan siapkan prosedur rollback/forward-fix untuk rilis.

## 13. Strategi Pengujian dan Kriteria Penerimaan

- **Unit:** aturan sirkulasi, hitung jatuh tempo/denda, kelayakan perpanjangan, status anggota, dan transisi status.
- **Integrasi:** transaksi MySQL, penguncian item, pencegahan checkout ganda, pembuatan audit, antrean notifikasi, SSO/SIAKAD melalui stub, dan akses berkas.
- **End-to-end:** login, pencarian dan detail, checkout/return, perpanjangan, repositori, pemesanan fasilitas, serta alur petugas sesuai fase rilis.
- **Keamanan dan aksesibilitas:** pemeriksaan otorisasi per peran, privasi riwayat pinjam, validasi unggahan, keyboard/screen reader, kontras, dan WCAG 2.1 AA.
- **Kinerja dan ketahanan:** persentil ke-95 pencarian ≤2 detik pada 500.000 rekaman, sirkulasi ≤1 detik, simulasi 2.000 pengguna bersamaan, pemulihan backup, serta sinkronisasi operasi offline.
- **Uji penerimaan:** validasi dengan satu fakultas selama pilot 4–6 minggu, termasuk migrasi sampel data, pelatihan, dan prosedur layanan saat gangguan.

Metrik produk pascapeluncuran mengikuti PRD: klik ke detail dari pencarian ≥70%, transaksi pinjam meja ≤45 detik, pemanfaatan koleksi naik 30% dari baseline, pencatatan manual turun ≥90%, CSAT ≥4,2/5, dan ketersediaan ≥99,5% pada jam layanan.

## 14. Tahapan Implementasi

| Tahap | Cakupan desain |
|---|---|
| MVP / Fase 1 | SSO dan anggota, OPAC, katalogisasi/inventaris dasar, sirkulasi, denda, surat bebas pustaka, audit, dasbor dasar. Estimasi PRD: 3–4 bulan. |
| Fase 2 | Reservasi buku dan ruang, notifikasi, repositori, usulan pengadaan. Estimasi PRD: 2–3 bulan. |
| Fase 3 | Akses e-resource melalui proxy, RFID/swalayan, pembayaran daring, analitik lanjutan. Estimasi PRD: 3 bulan. |

Estimasi merupakan acuan PRD dan perlu divalidasi terhadap jumlah cabang, data migrasi, kesiapan integrasi, kapasitas tim, serta proses pengadaan.

## 15. Keputusan Terbuka dan Risiko

Sebelum implementasi, pemangku kepentingan perlu menetapkan:

1. Bangun sendiri, adaptasi SLiMS/Koha, atau solusi komersial; rancangan ini hanya menggambarkan target sistem dan tidak mengunci keputusan tersebut.
2. Jumlah koleksi, anggota, cabang, volume transaksi, perangkat, serta kebijakan pemisahan data per cabang.
3. Protokol SSO, atribut dan jadwal sinkronisasi SIAKAD, serta pemilik data akademik.
4. Tarif dan pengecualian denda, kalender hari operasional, aturan pemblokiran, dan kewenangan pembebasan.
5. Lingkup dan batasan operasi offline, termasuk cara menangani konflik antarpetugas/lokasi.
6. Kebijakan retensi data, RPO/RTO, format ekspor, dan persyaratan audit/akreditasi.
7. Pemilik produk, penanggung jawab data, anggaran RFID, serta kanal notifikasi yang disetujui.

Risiko utama adalah kualitas data katalog lama, perubahan/ketergantungan API akademik, resistensi pengguna, konektivitas meja layanan, dan kebocoran data. Mitigasi meliputi audit dan migrasi bertahap, kontrak integrasi serta prosedur manual cadangan, pelatihan/pilot, antrean offline dengan rekonsiliasi, dan kontrol akses/enkripsi/audit berkala.
