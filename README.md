![Poster Smart Parking System](Poster%20Smart%20Parking.png)

Smart Parking System

Smart Parking System adalah aplikasi simulasi pengelolaan parkir berbasis Python yang menerapkan konsep **Object Oriented Programming (OOP)**. Sistem ini dirancang untuk membantu proses pencatatan kendaraan, pengelolaan slot parkir, serta monitoring area parkir secara lebih terstruktur dan efisien.

---

Anggota Kelompok

- Arya Satria W
- Andhika Putra Sigit
- Muhammad Fariduddin Al Attar

---

Latar Belakang

Sistem parkir yang masih menggunakan metode manual sering menimbulkan berbagai masalah, seperti antrean kendaraan yang panjang, kesalahan pencatatan data kendaraan, serta kesulitan dalam mengetahui slot parkir yang masih tersedia.

Seiring berkembangnya teknologi digital, dibutuhkan sistem parkir yang lebih modern, cepat, dan terorganisir. Oleh karena itu, dibuat **Smart Parking System** untuk membantu pengelolaan parkir secara otomatis sehingga proses pencatatan kendaraan dan monitoring slot parkir menjadi lebih mudah dan akurat.

Selain itu, project ini juga menjadi penerapan konsep **Pemrograman Berorientasi Objek (Object Oriented Programming/OOP)** menggunakan bahasa Python.

---

Rumusan Masalah

- Bagaimana membuat sistem parkir yang lebih efektif dan otomatis?
- Bagaimana menerapkan konsep OOP pada sistem parkir pintar?
- Bagaimana sistem dapat mengelola slot parkir dan data kendaraan secara terstruktur?
- Bagaimana sistem dapat menghitung dan menampilkan data parkir secara otomatis?

---

Tujuan Project

- Membuat simulasi sistem parkir pintar menggunakan Python.
- Mempermudah pengelolaan data kendaraan dan slot parkir.
- Mengurangi kesalahan pencatatan data parkir secara manual.
- Membantu proses monitoring parkir menjadi lebih efisien.
- Menerapkan konsep OOP dalam penyelesaian masalah nyata.

---

Manfaat Project

- Mempermudah proses pengelolaan area parkir.
- Membantu pengguna mengetahui slot parkir yang tersedia.
- Mengurangi antrean kendaraan saat mencari tempat parkir.
- Membuat pencatatan data kendaraan lebih rapi dan terstruktur.
- Membantu petugas dalam memantau kondisi area parkir secara lebih efektif.

---

Analisis Sistem

### Sistem Lama (Manual)

Pada sistem parkir manual, pencatatan kendaraan masih dilakukan secara tertulis oleh petugas. Proses ini membutuhkan waktu yang cukup lama dan berisiko terjadi kesalahan pencatatan data. Selain itu, pengguna sulit mengetahui slot parkir yang kosong sehingga sering menyebabkan antrean kendaraan terutama pada jam sibuk.

### Sistem Baru (Smart Parking System)

Smart Parking System mampu menyimpan data kendaraan secara otomatis, menampilkan status slot parkir secara langsung, serta membantu proses kendaraan masuk dan keluar dengan lebih terstruktur. Sistem ini membuat pengelolaan parkir menjadi lebih cepat, efisien, dan akurat.

---

#Konsep OOP yang Digunakan

### 1. Class dan Object

Class digunakan sebagai rancangan objek, sedangkan object merupakan implementasi dari class tersebut.

Class yang digunakan:

- `Kendaraan`
- `Mobil`
- `Motor`
- `SlotParkir`
- `SistemParkir`

### 2. Inheritance

Inheritance digunakan agar class turunan dapat mewarisi atribut dan method dari class induk.

- `Mobil` mewarisi class `Kendaraan`
- `Motor` mewarisi class `Kendaraan`

### 3. Encapsulation

Digunakan untuk melindungi data agar tidak dapat diakses secara langsung dari luar class.

### 4. Polymorphism

Memungkinkan method yang sama digunakan pada objek yang berbeda.

---

Fitur Sistem

- Registrasi Kendaraan
- Cek Slot Parkir
- Parkir Kendaraan
- Status Slot Parkir
- Laporan Kendaraan Parkir
- Monitoring Area Parkir
- Pengelolaan Slot Parkir
- Kendaraan Keluar dari Area Parkir

---

Alur Sistem

```text
Kendaraan Masuk
      ↓
Cek Slot Kosong
      ↓
Parkir Kendaraan
      ↓
Simpan Data
      ↓
Tampilkan Laporan
      ↓
Kendaraan Keluar
```

---

Implementasi Program

Class Kendaraan

Menyimpan informasi dasar kendaraan:

- Plat nomor
- Nama pemilik
- Waktu masuk

Method:
- `info()`

Class Mobil dan Motor

Turunan dari class `Kendaraan` yang menggunakan konsep inheritance.

Class SlotParkir

Mengelola data slot parkir:

- Nomor slot
- Status slot
- Data kendaraan

Method:
- `parkir_kendaraan()`
- `keluar_kendaraan()`

Class SistemParkir

Mengelola seluruh aktivitas parkir:

- Menambahkan slot parkir
- Menampilkan status slot
- Menampilkan laporan kendaraan

---

Contoh Output Program

```text
Mobil dengan plat S 4558 BU berhasil parkir di slot 1
Motor dengan plat L 4271 AH berhasil parkir di slot 2

-STATUS SLOT PARKIR-
Slot 1 : Terisi
Slot 2 : Terisi
Slot 3 : Kosong

-LAPORAN KENDARAAN PARKIR-
Slot 1
Plat Nomor   : S 4558 BU
Pemilik      : Andhika

Slot 2
Plat Nomor   : L 4271 AH
Pemilik      : Arya
```

---

Kelebihan

- Pengelolaan parkir lebih mudah dan cepat.
- Data kendaraan tersimpan lebih rapi.
- Monitoring area parkir lebih efisien.
- Status slot parkir dapat ditampilkan secara otomatis.
- Mengimplementasikan konsep OOP secara lengkap.

---

Kekurangan

- Masih berupa simulasi berbasis terminal/console.
- Belum menggunakan database.
- Data belum tersimpan secara permanen.
- Belum terhubung dengan sensor parkir otomatis.
- Belum mendukung RFID.
- Belum mendukung pembayaran digital.

---

Kesimpulan

Smart Parking System berhasil menerapkan konsep Pemrograman Berorientasi Objek (OOP) berupa **Class, Object, Inheritance, Encapsulation, dan Polymorphism**.

Sistem mampu melakukan simulasi pengelolaan parkir mulai dari kendaraan masuk, pengecekan slot, laporan kendaraan, hingga kendaraan keluar. Dengan adanya sistem ini, proses manajemen parkir menjadi lebih efektif, terstruktur, dan memiliki potensi untuk dikembangkan menjadi sistem parkir modern di masa depan.

---

Teknologi yang Digunakan

- Python 3
- Object Oriented Programming (OOP)
- Datetime Module

---

Lisensi

Project ini dibuat untuk keperluan tugas praktikum dan pembelajaran Pemrograman Berorientasi Objek (PBO).


