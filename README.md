# Manajemen Jadwal Kuliah

Aplikasi desktop Java Swing untuk membantu mengelola jadwal perkuliahan.

## Teknologi
- Java Swing dan NetBeans GUI Builder (Matisse)
- Java with Ant
- MySQL melalui JDBC Connector/J
- XAMPP untuk database lokal

## Fitur
- Login dan profil mahasiswa
- CRUD jadwal, dosen, mata kuliah, dan ruangan
- Filter, pencarian, dan validasi bentrok jadwal
- Pratinjau, cetak, PDF dengan grafik, dan ekspor CSV untuk Excel

## Menjalankan versi Windows
Unduh paket Windows x64 dari [Releases](https://github.com/zaki21-rgb/manajemenjadwal/releases). Ekstrak folder lengkap. Nyalakan MySQL melalui XAMPP, impor database.sql, lalu jalankan EXE di dalam folder app-image. Pada database tanpa akun mahasiswa, gunakan tombol **Buat Akun Awal** di halaman Login.

## Source
Source project NetBeans Java with Ant, termasuk form Matisse `.form`, tersedia sebagai ZIP di halaman Releases.

## Status
v0.9.0-rc2 adalah release candidate. Source telah dikompilasi, form Matisse tervalidasi, dan startup JAR/EXE diperiksa. Uji manual lengkap serta setup akun awal terhadap MySQL masih perlu dilakukan.