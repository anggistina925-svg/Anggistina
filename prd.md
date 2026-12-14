PRD: Sistem Perpustakaan Kampus (SiPus Kampus)
Versi: 1.0 (Draft) | Tanggal: 8 Desember 2026 | 
Teknologi : Laravel 13+ mySQL
Status: Untuk review pemangku kepentingan
1. Ringkasan Produk
SiPus Kampus adalah platform terpadu untuk mengelola layanan perpustakaan perguruan tinggi: katalog daring (OPAC), sirkulasi peminjaman, koleksi digital (e-book, jurnal, repositori skripsi), reservasi ruang dan fasilitas, serta pelaporan untuk pustakawan dan pimpinan. Sistem menggantikan proses manual dan aplikasi yang terpisah-pisah dengan satu pengalaman yang terhubung ke data akademik kampus (SSO).
2. Latar Belakang dan Masalah
Kondisi yang umum ditemui di perpustakaan kampus saat ini:
• Pencarian koleksi lambat karena katalog tidak lengkap atau tidak diperbarui, sehingga mahasiswa tidak tahu apakah buku tersedia sebelum datang.
• Peminjaman dan pengembalian dicatat manual atau semi-manual, rawan salah catat dan antrean panjang di meja layanan.
• Denda keterlambatan sulit dilacak dan sering menimbulkan sengketa.
• Koleksi digital, repositori skripsi, dan langganan jurnal tersebar di beberapa portal dengan login berbeda.
• Pustakawan dan pimpinan tidak punya data yang cukup untuk menentukan pengadaan koleksi baru.
• Pemesanan ruang diskusi dan komputer dilakukan lewat kertas atau chat sehingga sering bentrok.
3. Tujuan dan Metrik Keberhasilan
Tujuan
Metrik
Target (6 bulan setelah peluncuran)
Mempermudah penemuan koleksi
Persentase pencarian yang menghasilkan klik ke detail koleksi
≥ 70%
Mempercepat layanan sirkulasi
Waktu rata-rata transaksi pinjam di meja layanan
≤ 45 detik
Meningkatkan pemanfaatan koleksi
Jumlah peminjaman dan unduhan koleksi digital per bulan
Naik 30% dari baseline
Mengurangi beban administrasi
Jumlah pencatatan manual
Turun ≥ 90%
Meningkatkan kepuasan
Skor kepuasan pengguna (CSAT)
≥ 4,2 dari 5
Keandalan
Ketersediaan sistem pada jam layanan
≥ 99,5%
4. Non-Tujuan (Di Luar Lingkup Versi 1)
• Sistem pembayaran daring penuh (denda dibayar di kasir kampus; integrasi payment gateway masuk fase berikutnya).
• Layanan pinjam antar perpustakaan (interlibrary loan) antar kampus.
• Rekomendasi koleksi berbasis AI tingkat lanjut.
• Aplikasi mobile native (versi 1 menggunakan web responsif/PWA).
5. Persona Pengguna
Mahasiswa (Rina, semester 5). Ingin mencari referensi tugas dengan cepat, memperpanjang pinjaman dari ponsel, dan mendapat pengingat sebelum jatuh tempo.
Dosen (Pak Budi). Ingin mengusulkan pengadaan buku untuk mata kuliah, mengakses jurnal dari luar kampus, dan membuat daftar bacaan (reading list) untuk kelas.
Pustakawan (Bu Sari). Ingin mengkatalog koleksi baru dengan cepat, memproses sirkulasi tanpa antre, dan melihat koleksi yang jarang dipinjam.
Administrator/Kepala Perpustakaan. Ingin laporan kinerja, pengelolaan hak akses, dan kendali atas aturan sirkulasi serta anggaran koleksi.
Tamu/Alumni. Ingin mencari katalog dan, jika diizinkan, mengakses layanan terbatas.
6. User Stories Utama
1.  Sebagai mahasiswa, saya ingin mencari buku berdasarkan judul, penulis, subjek, atau ISBN agar saya tahu ketersediaan dan lokasi rak sebelum ke perpustakaan.
2.  Sebagai mahasiswa, saya ingin memperpanjang pinjaman dan melihat tanggal jatuh tempo agar tidak terkena denda.
3.  Sebagai mahasiswa, saya ingin mereservasi buku yang sedang dipinjam orang lain dan diberi tahu saat tersedia.
4.  Sebagai mahasiswa, saya ingin memesan ruang diskusi pada jam tertentu agar kerja kelompok terjamin tempatnya.
5.  Sebagai dosen, saya ingin mengusulkan pengadaan buku dan memantau status usulan.
6.  Sebagai pustakawan, saya ingin memindai kartu anggota dan barcode buku untuk memproses pinjam/kembali dalam hitungan detik.
7.  Sebagai pustakawan, saya ingin mengimpor data bibliografi (MARC/ISBN) agar proses katalogisasi lebih cepat.
8.  Sebagai administrator, saya ingin mengatur aturan pinjam per tipe anggota dan melihat dasbor penggunaan.
7. Kebutuhan Fungsional
Prioritas: P0 = wajib untuk rilis pertama, P1 = penting, P2 = sebaiknya ada.
7.1 Autentikasi dan Manajemen Anggota
ID
Kebutuhan
Prioritas
F-01
Login SSO dengan akun kampus; tamu dapat mencari katalog tanpa login
P0
F-02
Sinkronisasi data anggota (mahasiswa, dosen, tendik) dari sistem akademik, termasuk status aktif/cuti/lulus
P0
F-03
Kartu anggota digital berisi QR/barcode
P1
F-04
Manajemen peran dan hak akses (mahasiswa, dosen, pustakawan, admin)
P0
7.2 Katalog dan Pencarian (OPAC)
ID
Kebutuhan
Prioritas
F-10
Pencarian sederhana dan lanjutan (judul, penulis, subjek, ISBN, penerbit, tahun)
P0
F-11
Filter dan faset: jenis koleksi, bahasa, tahun, lokasi, ketersediaan
P0
F-12
Halaman detail koleksi: sampul, abstrak, status eksemplar, lokasi rak, nomor panggil
P0
F-13
Saran ejaan dan pencarian toleran salah ketik
P1
F-14
Daftar favorit dan reading list yang dapat dibagikan
P2
7.3 Pengelolaan Koleksi (Katalogisasi dan Inventarisasi)
ID
Kebutuhan
Prioritas
F-20
Input dan edit data bibliografi sesuai standar (MARC21 atau Dublin Core)
P0
F-21
Impor data via ISBN lookup dan berkas MARC/CSV
P1
F-22
Manajemen eksemplar: barcode, lokasi, kondisi, status (tersedia, dipinjam, rusak, hilang)
P0
F-23
Cetak label barcode/nomor panggil
P1
F-24
Stock opname dengan pemindai barcode
P1
F-25
Penghapusan (weeding) koleksi dengan jejak audit
P2
7.4 Sirkulasi
ID
Kebutuhan
Prioritas
F-30
Peminjaman dan pengembalian via pemindaian kartu dan barcode
P0
F-31
Aturan sirkulasi per tipe anggota (maksimum buku, lama pinjam, jumlah perpanjangan)
P0
F-32
Perpanjangan mandiri oleh anggota jika tidak ada reservasi dari orang lain
P0
F-33
Reservasi buku dengan antrean otomatis dan notifikasi ketika tersedia
P1
F-34
Perhitungan denda otomatis, pencatatan pembayaran oleh petugas, dan fitur pembebasan denda dengan alasan
P0
F-35
Pemblokiran peminjaman bagi anggota dengan denda atau tunggakan melewati batas
P1
F-36
Surat bebas pustaka otomatis untuk syarat wisuda/yudisium
P0
F-37
Notifikasi jatuh tempo (email dan WhatsApp/push)
P1
7.4 Koleksi Digital dan Repositori
ID
Kebutuhan
Prioritas
F-40
Akses e-book dan e-journal berlangganan lewat SSO, termasuk akses dari luar kampus (proxy)
P1
F-41
Repositori institusi: unggah skripsi, tesis, disertasi, dan publikasi dosen dengan alur persetujuan
P0
F-42
Kontrol akses berkas (publik, hanya sivitas, tertunda embargo)
P1
F-43
Pemeriksaan kemiripan (plagiarisme) terintegrasi atau lewat tautan penyedia
P2
F-44
Metadata siap panen (OAI-PMH) agar terindeks Google Scholar dan Garuda
P1
7.5 Layanan Ruang dan Fasilitas
ID
Kebutuhan
Prioritas
F-50
Reservasi ruang diskusi dan komputer berdasarkan slot waktu
P1
F-51
Aturan batas durasi, pembatalan, dan penalti tidak hadir (no-show)
P1
F-52
Check-in lewat QR dan pencatatan kunjungan (gate/visitor log)
P1
7.6 Pengadaan dan Pelaporan
ID
Kebutuhan
Prioritas
F-60
Usulan pengadaan oleh dosen dan mahasiswa dengan alur persetujuan
P1
F-61
Dasbor: jumlah kunjungan, peminjaman, koleksi terpopuler, koleksi tidak pernah dipinjam, denda
P0
F-62
Laporan yang dapat diekspor (PDF/Excel) untuk akreditasi dan pimpinan
P1
F-63
Jejak audit seluruh perubahan data penting
P0
8. Kebutuhan Non-Fungsional
• Kinerja: hasil pencarian tampil ≤ 2 detik untuk 95% permintaan pada katalog hingga 500.000 rekaman; transaksi sirkulasi ≤ 1 detik.
• Skalabilitas: mampu melayani minimal 2.000 pengguna bersamaan pada masa ujian atau penyusunan skripsi.
• Ketersediaan: 99,5% pada jam layanan; pencadangan harian dengan uji pemulihan berkala.
• Keamanan: enkripsi saat transit (TLS), kata sandi tidak disimpan di sistem (SSO), kontrol akses berbasis peran, pencatatan audit, dan kepatuhan terhadap UU Pelindungan Data Pribadi (UU PDP).
• Privasi: riwayat pinjam hanya dapat dilihat oleh anggota bersangkutan dan petugas berwenang; data lama dianonimkan sesuai kebijakan retensi.
• Aksesibilitas dan kegunaan: desain responsif, mengikuti panduan WCAG 2.1 AA, dukungan bahasa Indonesia dan Inggris.
• Mode darurat: sirkulasi tetap dapat berjalan secara luring (offline) di meja layanan dan tersinkron saat koneksi pulih.
• Interoperabilitas: API terbuka (REST) dan dukungan standar SIP2/NCIP bila perlu untuk mesin swalayan atau gerbang RFID.
9. Alur Utama
Peminjaman di meja layanan: pustakawan memindai kartu anggota → sistem memvalidasi status dan tunggakan → pustakawan memindai barcode eksemplar → sistem menerapkan aturan sirkulasi dan menghitung tanggal jatuh tempo → bukti pinjam dikirim ke email atau aplikasi anggota.
Pengembalian dan denda: pustakawan memindai barcode → sistem menghitung keterlambatan dan denda → jika ada reservasi, eksemplar ditandai untuk anggota berikutnya dan notifikasi dikirim → denda tercatat pada akun anggota.
Pengajuan skripsi ke repositori: mahasiswa mengunggah berkas dan metadata → pembimbing/prodi memverifikasi → pustakawan memeriksa format dan menerbitkan → surat bebas pustaka dapat diterbitkan.
10. Model Data Tingkat Tinggi
Entitas utama: Anggota, Rekaman Bibliografi, Eksemplar, Transaksi Pinjam, Reservasi, Denda, Ruang/Fasilitas, Reservasi Ruang, Berkas Digital, Usulan Pengadaan, Log Audit.
Relasi pokok: satu rekaman bibliografi memiliki banyak eksemplar; satu anggota memiliki banyak transaksi, reservasi, dan denda; satu transaksi terkait satu eksemplar dan dapat menghasilkan nol atau lebih denda.
11. Integrasi
Sistem
Tujuan
SSO/Identity Provider kampus
Autentikasi dan sinkronisasi data anggota
Sistem Informasi Akademik
Status mahasiswa, syarat wisuda
Email, WhatsApp Gateway, push notification
Pengingat dan notifikasi
Penyedia e-book/e-journal
Akses langganan dan statistik penggunaan
Portal Garuda, Google Scholar, OAI-PMH
Visibilitas repositori
Perangkat keras: pemindai barcode, printer label, gerbang RFID (opsional)
Operasional layanan
12. Rencana Rilis
Fase
Cakupan
Perkiraan
MVP (Fase 1)
SSO, OPAC, katalogisasi dasar, sirkulasi, denda, surat bebas pustaka, dasbor dasar
3–4 bulan
Fase 2
Reservasi buku dan ruang, notifikasi, repositori institusi, usulan pengadaan
2–3 bulan
Fase 3
Akses e-resource via proxy, RFID/swalayan, pembayaran daring, analitik lanjutan
3 bulan
Peluncuran bertahap: uji coba pada satu fakultas selama 4–6 minggu sebelum dibuka untuk seluruh kampus, dengan migrasi data koleksi lama dan pelatihan pustakawan.
13. Risiko dan Mitigasi
Risiko
Dampak
Mitigasi
Data katalog lama tidak bersih atau tidak lengkap
Pencarian tidak akurat
Audit dan pembersihan data sebelum migrasi; impor bertahap
Resistensi pustakawan atau pengguna terhadap sistem baru
Adopsi rendah
Pelatihan, pendampingan, dan masa paralel dengan sistem lama
Gangguan koneksi di meja layanan
Layanan terhenti
Mode sirkulasi luring dengan sinkronisasi
Kebocoran data pribadi
Risiko hukum dan reputasi
Kontrol akses ketat, enkripsi, audit berkala, kebijakan retensi
Ketergantungan pada API sistem akademik
Data anggota tidak sinkron
Kontrak API yang jelas, cache, dan prosedur manual cadangan
14. Asumsi
• Kampus memiliki SSO atau dapat menyediakan data anggota lewat API/berkas terjadwal.
• Koleksi fisik sudah memiliki barcode atau dapat diberi barcode selama migrasi.
• Kebijakan sirkulasi dan tarif denda ditetapkan oleh pimpinan perpustakaan sebelum konfigurasi.
15. Pertanyaan Terbuka
1.  Apakah akan dibangun sendiri, memakai perangkat lunak sumber terbuka (misalnya SLiMS atau Koha), atau membeli solusi komersial?
2.  Berapa jumlah koleksi, anggota, dan cabang/perpustakaan fakultas yang harus dicakup?
3.  Apakah denda tetap dipakai, atau diganti dengan sanksi non-uang seperti penangguhan hak pinjam?
4.  Apakah RFID dan mesin pinjam mandiri masuk anggaran tahun pertama?
5.  Siapa pemilik produk (product owner) dan penanggung jawab data dari pihak kampus?
16. Lampiran: Usulan Aturan Sirkulasi Awal (Dapat Dikonfigurasi)
Tipe anggota
Maks. buku
Lama pinjam
Perpanjangan
Denda per hari
Mahasiswa S1
5
7 hari
2 kali
Rp1.000 per buku
Mahasiswa S2/S3
8
14 hari
2 kali
Rp1.000 per buku
Dosen
10
30 hari
3 kali
Tanpa denda, peringatan saja
Tenaga kependidikan
5
14 hari
2 kali
Rp1.000 per buku
Angka di atas hanya contoh awal dan perlu disesuaikan dengan kebijakan kampus.