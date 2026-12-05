# Manajemen Jadwal Kuliah

Aplikasi desktop Java Swing untuk mengelola jadwal perkuliahan Universitas Pamulang.

## Unduh dan uji

Unduh paket **Java 17** dari [GitHub Releases](https://github.com/zaki21-rgb/manajemenjadwal/releases/latest) dengan nama `ManajemenJadwalKuliah-v1.0.0-Java17.zip`.

Persyaratan: Java 17 atau lebih baru dan MySQL lokal (misalnya XAMPP).

1. Ekstrak seluruh isi ZIP.
2. Nyalakan MySQL di XAMPP.
3. Impor `database.sql` melalui phpMyAdmin.
4. Jalankan `dist/ManajemenJadwalKuliah.jar` (di Windows: `java -jar dist/ManajemenJadwalKuliah.jar`).
5. Pilih **Buat Akun**, daftarkan nama dan NIM, lalu login. NIM dipakai sebagai password.
6. Uji fitur CRUD dan laporan di dalam aplikasi.

Koneksi standar: `localhost:3306`, user `root`, password kosong. Petunjuk lengkap ada di dalam ZIP.

## Fitur

- Login dan pendaftaran akun mahasiswa
- Dashboard akademik
- CRUD jadwal, dosen, mata kuliah, dan ruangan
- Filter, pencarian, dan validasi bentrok jadwal
- Preview, cetak, ekspor PDF JasperReports, dan ekspor CSV
- Source JFrame Form Matisse (.java dan .form) ada di paket project NetBeans Java with Ant lokal; paket rilis ini menyediakan JAR siap uji beserta dependensi dan SQL.

## Pemeriksaan rilis

Build Ant berhasil dengan JDK 17. Dua puluh uji integrasi lulus pada database uji terpisah, termasuk login, CRUD, konflik jadwal, filter laporan, dan ekspor PDF/CSV. Semua 9 file form Matisse tervalidasi.

Paket rilis menyediakan JAR lintas platform dan membutuhkan Java 17. EXE Windows mandiri belum tersedia.
