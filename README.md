# Manajemen Jadwal Kuliah

Aplikasi desktop Java Swing untuk mengelola jadwal perkuliahan Universitas Pamulang.

## Unduh Windows

Unduh **ManajemenJadwalKuliah-v1.0.1-Windows-x64.zip** dari [rilis terbaru](https://github.com/zaki21-rgb/manajemenjadwal/releases/latest). Paket Windows menyertakan Java Runtime, jadi Java tidak perlu dipasang.

**XAMPP/MySQL masih diperlukan** karena aplikasi menggunakan server database lokal.

1. Ekstrak seluruh ZIP ke folder biasa.
2. Pasang XAMPP jika belum ada, lalu Start MySQL.
3. Impor `database.sql` dari ZIP melalui phpMyAdmin.
4. Buka folder `ManajemenJadwalKuliah` dan jalankan `ManajemenJadwalKuliah.exe`. Biarkan folder `app` dan `runtime` tetap bersama EXE.
5. Tekan **Buat Akun**, daftarkan nama dan NIM, lalu login. NIM dipakai sebagai password.

## Fitur

- Login dan pendaftaran akun mahasiswa
- Dashboard akademik
- CRUD jadwal, dosen, mata kuliah, dan ruangan
- Filter, pencarian, dan validasi bentrok jadwal
- Pratinjau, cetak, ekspor PDF JasperReports, dan ekspor CSV

## Pengujian

Build Ant berhasil dengan JDK 17. Dua puluh uji integrasi lulus pada database sementara, termasuk daftar/login, CRUD, validasi bentrok, filter laporan, dan ekspor PDF/CSV. Sembilan file form Matisse tervalidasi. Database uji dihapus setelah pengujian.

ZIP Windows menyertakan Java Runtime. MySQL tetap perlu dipasang dan dijalankan di komputer penguji.
