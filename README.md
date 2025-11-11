# 🎓 Modul Praktikum: Menggunakan **Laragon + Laravel (Web Server Nginx)**

## 📘 Tujuan Pembelajaran

Setelah mengikuti tutorial ini, mahasiswa mampu:

1. Menggunakan Laragon sebagai local development environment.
2. Menjalankan aplikasi Laravel dengan web server **Nginx**.
3. Mengonfigurasi file `.env` Laravel.
4. Menjalankan dan melakukan migrasi database Laravel.

---

## 🧩 1. Persiapan Awal

### A. Software yang Dibutuhkan

1. **Laragon Full**
   Unduh di: [https://laragon.org/download/](https://laragon.org/download/)
   Pilih versi **Full (not Portable)** agar semua komponen terpasang otomatis (PHP, MySQL, Nginx, Composer, NodeJS).

2. **Aplikasi Laravel**
   Gunakan project Laravel yang sudah disediakan oleh dosen/instruktur.
   Misalnya file project bernama:

   ```file name
   laravel_app.zip
   ```

---

## 🧰 2. Instalasi Laragon

1. Jalankan installer Laragon.
2. Biarkan semua opsi default, lalu klik **Install**.
3. Setelah selesai, buka **Laragon** → klik tombol **Start All**
   (ini akan menjalankan MySQL, Nginx, PHP FastCGI, dsb).

> ✅ Pastikan muncul status:
>
> ```status
> Nginx running
> MySQL running
> ```

---

## 🗂️ 3. Menempatkan Project Laravel

1. Buka folder Laragon, biasanya berada di:

   ```path
   C:\laragon\www
   ```

2. Ekstrak project Laravel ke dalam folder tersebut, misalnya:

   ```path
   C:\laragon\www\laravel_app
   ```

3. Setelah itu, buka Laragon → klik kanan → pilih:

   ```pointer
   Menu > www > laravel_app
   ```

   Maka otomatis akan membuka di browser, contohnya:

   ```url
   http://laravel_app.test
   ```

   (Laragon otomatis membuat virtual host `.test`).

---

## ⚙️ 4. Mengganti Web Server ke **Nginx**

1. Buka Laragon → klik tombol **Menu → Preferences → Services & Ports**
   Pastikan web server yang aktif adalah **Nginx**, bukan Apache.

2. Jika masih menggunakan Apache, ubah di:

   ```pointer
   Menu → Preferences → General
   ```

   Ganti “Preferred Web Server” menjadi **Nginx**.

3. Klik **Save**, lalu restart Laragon (**Stop All → Start All**).

---

## 📄 5. Konfigurasi `.env` Laravel

Masuk ke folder project Laravel:

```path
C:\laragon\www\laravel_app
```

Buka file `.env` menggunakan text editor (Notepad++ / VS Code).

Contoh isi dasar yang perlu diperiksa atau disesuaikan:

```dotenv
APP_NAME="LaravelApp"
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://laravel_app.test

LOG_CHANNEL=stack
LOG_LEVEL=debug

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_app
DB_USERNAME=root
DB_PASSWORD=
```

> 💡 Catatan:
>
> * **DB_USERNAME**: default user MySQL Laragon adalah `root`
> * **DB_PASSWORD**: biasanya **kosong** pada Laragon
> * **DB_DATABASE**: sesuaikan dengan nama database yang akan dibuat di phpMyAdmin.

---

## 🧮 6. Membuat Database di Laragon (phpMyAdmin)

1. Buka browser dan akses:

   ```url
   http://localhost/phpmyadmin
   ```

2. Login:

   ```form
   Username: root
   Password: (kosongkan)
   ```

3. Klik tab **Database → Create database**

   ```add
   Database name: laravel_app
   Collation: utf8mb4_general_ci
   ```

   Lalu klik **Create**.

---

## 🔑 7. Generate App Key Laravel

Buka terminal dari folder project Laravel:

```path
C:\laragon\www\laravel_app
```

Klik kanan → pilih **Terminal** atau **Cmder Here** (Laragon sudah menyediakan).

Jalankan perintah:

```bash
php artisan key:generate
```

Output yang muncul:

```bash
Application key set successfully.
```

---

## 🗄️ 8. Migrasi Database Laravel

Masih di terminal project Laravel, jalankan:

```bash
php artisan migrate
```

Jika berhasil, akan muncul:

```bash
Migrating: 2021_08_15_000000_create_users_table
Migrated:  2021_08_15_000000_create_users_table (50.20ms)
```

> 💡 Jika error seperti *“Unknown database”*, pastikan database `laravel_app` sudah dibuat dan file `.env` benar.

---

## 🧠 9. Menjalankan Aplikasi Laravel

Masih di terminal, jalankan:

```bash
php artisan serve
```

Namun karena kita menggunakan **Laragon + Nginx**, sebaiknya langsung buka di browser:

```url
http://laravel_app.test
```

Jika halaman Laravel muncul, maka konfigurasi sudah sukses ✅

---

## 🔍 10. Troubleshooting Umum

| Masalah                                     | Penyebab                                 | Solusi                                                         |
| ------------------------------------------- | ---------------------------------------- | -------------------------------------------------------------- |
| `404 Not Found`                             | Salah folder project / Nginx belum aktif | Pastikan folder project di `C:\laragon\www` dan Nginx berjalan |
| `SQLSTATE[HY000] [1049] Unknown database`   | Database belum dibuat                    | Buat database sesuai `.env`                                    |
| `Access denied for user 'root'@'localhost'` | Password MySQL salah                     | Kosongkan password di `.env`                                   |
| Tidak bisa akses `.test` domain             | Virtual Host belum aktif                 | Restart Laragon, pastikan DNS virtual host aktif otomatis      |

---

## 📚 11. Kesimpulan

Dalam modul ini mahasiswa telah belajar:

* Menginstal dan menjalankan Laragon dengan web server **Nginx**
* Mengonfigurasi project **Laravel** agar terhubung dengan database
* Menjalankan migrasi database menggunakan `php artisan migrate`
* Mengakses aplikasi Laravel secara lokal melalui domain `.test`

---

## 🧩 Tugas Tambahan (Opsional)

1. Tambahkan satu route baru di `routes/web.php` bernama `/profile`.
2. Buat controller `ProfileController` dengan satu fungsi `index()` yang menampilkan halaman profil sederhana.
3. Buat view `profile.blade.php` di folder `resources/views`.