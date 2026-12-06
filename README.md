# Halo Minna (Monitoring Integrasi Narapidana)
### Aplikasi Layanan Informasi Pembinaan dan Program Integrasi Warga Binaan Pemasyarakatan

**Halo Minna** merupakan aplikasi berbasis Android yang dikembangkan untuk memberikan kemudahan akses informasi kepada keluarga atau penjamin Warga Binaan Pemasyarakatan (WBP) di lingkungan Lapas Banceuy.

Aplikasi ini menjadi sarana transparansi informasi yang menghubungkan keluarga WBP dengan informasi kegiatan pembinaan dan program integrasi yang dijalani oleh WBP melalui integrasi data dengan Internal Sistem Lapas Banceuy.

## 🎯 Tujuan Pengembangan

Halo Minna dikembangkan untuk:

- Mempermudah keluarga atau penjamin dalam memperoleh informasi mengenai kegiatan pembinaan WBP.
- Memberikan akses informasi terkait program integrasi yang diikuti atau diambil oleh WBP.
- Meningkatkan transparansi pelayanan informasi kepada keluarga WBP.
- Mendukung transformasi digital dalam pelayanan pemasyarakatan.

## ✨ Fitur Utama

### 1. Akses Menggunakan Kode Khusus
Setiap WBP memiliki kode akses tersendiri yang diberikan kepada keluarga atau penjamin melalui proses pengambilan formulir program integrasi.

Kode tersebut digunakan untuk mengakses informasi yang berkaitan dengan WBP yang bersangkutan.

### 2. Informasi Kegiatan Pembinaan
Menyajikan informasi mengenai kegiatan pembinaan yang diikuti oleh WBP.

### 3. Informasi Program Integrasi
Memberikan informasi mengenai program integrasi yang diikuti atau diambil oleh WBP, meliputi:

- Pembebasan Bersyarat (PB).
- Cuti Bersyarat (CB).
- Asimilasi.

**Arsitektur Integrasi**

Halo Minna terhubung dengan Internal Sistem Lapas Banceuy melalui API Laravel untuk memperoleh informasi dari sebagian data yang dikelola dalam database Sistem.

Internal Sistem Lapas Banceuy berperan sebagai sumber data operasional, sedangkan Halo Minna berfungsi sebagai media penyampaian informasi kepada keluarga WBP.

## 🔐 Mekanisme Akses

1. Keluarga atau penjamin mengambil formulir program integrasi.
2. Petugas memberikan kode akses khusus untuk WBP yang bersangkutan.
3. Keluarga memasukkan kode akses melalui aplikasi Halo Minna.
4. Aplikasi menampilkan informasi kegiatan pembinaan dan program integrasi WBP sesuai dengan data yang tersedia.

Setiap kode akses memiliki keterkaitan dengan WBP tertentu sehingga informasi yang ditampilkan disesuaikan dengan WBP yang bersangkutan.

## 📱 Platform

- Android Application
- Flutter-based Mobile Application
- Integrated with Lapas Banceuy Information System

## 🚀 Status Pengembangan

**Development Status: Completed**

Halo Minna telah menyelesaikan tahap pengembangan dan memasuki tahap sosialisasi serta implementasi kepada keluarga Warga Binaan Pemasyarakatan.

## 🏛️ Pengembang

**Halo Minna**  
Digital Information Service for Correctional Facilities

Dikembangkan untuk mendukung peningkatan kualitas pelayanan informasi dan transformasi digital di lingkungan pemasyarakatan.

---

*Halo Minna — Mendekatkan Informasi, Menghubungkan Keluarga.*
