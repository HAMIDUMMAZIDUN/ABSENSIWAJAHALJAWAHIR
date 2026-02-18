# Sistem Absensi Wajah & Geolocation (Web Based) 

![Laravel](https://img.shields.io/badge/Backend-Laravel-red?style=for-the-badge&logo=laravel)
![Face Recognition](https://img.shields.io/badge/Biometric-Face_Recognition-blue?style=for-the-badge&logo=faceid)
![GPS](https://img.shields.io/badge/Sensor-Geolocation-green?style=for-the-badge&logo=googlemaps)

Aplikasi Absensi Berbasis Website yang memungkinkan pengguna melakukan presensi menggunakan **Scan Wajah** dan validasi **Lokasi (GPS)**. Sistem ini fleksibel karena berbasis web (bisa diakses via Laptop/HP/Tablet) namun tetap ketat dalam membatasi area absen.

## Fitur Utama

### 1. Face Recognition (Deteksi Wajah)
- Menggunakan kamera depan/webcam untuk memindai wajah pengguna.
- Mencegah kecurangan "titip absen" karena wajah harus sesuai dengan data yang terdaftar.

### 2. Geofencing (Batasan Lokasi)
- **Radius Lock:** Tombol absen hanya bisa diklik jika pengguna berada di dalam radius yang ditentukan (misal: Area Sekolah/Kantor).
- **GPS Tracking:** Menyimpan titik koordinat (Latitude & Longitude) saat pengguna melakukan absen.

### 3. Multi-Platform
- Berbasis Website (Responsive).
- Bisa dibuka di Browser HP (Chrome/Safari) maupun Laptop.
- Tidak perlu install aplikasi tambahan.

## Teknologi yang Digunakan
- **Framework:** Laravel (PHP)
- **Database:** MySQL
- **Frontend:** HTML5, CSS3, JavaScript
- **Libraries:**
  - *Face-API.js* (untuk deteksi wajah di browser)
  - *Leaflet.js / Google Maps API* (untuk peta & lokasi)
  - *SweetAlert2* (untuk notifikasi cantik)

## Cara Penggunaan
1. **Login:** Masuk menggunakan akun terdaftar.
2. **Izin Akses:** Browser akan meminta izin Kamera & Lokasi (Wajib Allow).
3. **Deteksi Lokasi:** Sistem akan mengecek apakah Anda berada di dalam zona absensi.
   - ✅ *Jika di dalam zona:* Kamera akan aktif.
   - ❌ *Jika di luar zona:* Tombol absen terkunci.
4. **Scan Wajah:** Arahkan wajah ke kamera. Jika cocok, absen berhasil disimpan!

## Pengembang
**Hamid Abdul Aziz**

---
*© 2026 Absensi Wajah Al-Jawahir*
