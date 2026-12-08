MOTORKU VERSI 2.0 - APLIKASI PENJUALAN MOTOR
================================================
Teknologi: PHP 8+, MySQL/MariaDB, HTML, CSS, JavaScript.

CARA INSTALASI (XAMPP WINDOWS)
1. Install dan jalankan Apache serta MySQL dari XAMPP Control Panel.
2. Salin folder MotorKu_V2 ke C:\xampp\htdocs\
3. Buka http://localhost/phpmyadmin
4. Pilih menu Import, pilih file database.sql dari folder MotorKu_V2, lalu klik Import/Go.
5. Jika username/password MySQL Anda berbeda, ubah pengaturan di config.php.
6. Buka http://localhost/MotorKu_V2/

AKUN DEMO
Admin: username admin | password password
Kasir: username kasir | password password

FITUR
- Login berbasis peran admin/kasir dan logout.
- Dashboard ringkasan stok, pelanggan, transaksi, pendapatan.
- Data motor (admin dapat menambah motor; daftar stok dapat dilihat kasir).
- Data pelanggan.
- Transaksi tunai/kredit, validasi stok, pengurangan stok, nomor invoice.
- Estimasi cicilan flat sederhana: (total - DP) / tenor. Ini simulasi tanpa bunga/biaya pembiayaan.
- Nota cetak, riwayat transaksi, laporan.
- Template skenario Blackbox Testing dan kalkulator skor UAT.

CATATAN
- Ini prototipe akademik. Sebelum digunakan secara nyata, tambahkan pengelolaan pengguna,
  edit/hapus pelanggan dan motor, unggah foto tervalidasi, audit log, backup, HTTPS,
  pembatasan akses lebih rinci, dan kebijakan privasi.
- UAT dan Blackbox Testing belum dianggap lulus otomatis. Jalankan tiap skenario dan
  catat hasil aktual berdasarkan pengujian nyata.
- Ganti password akun demo setelah instalasi.
