# Persyaratan Awal
Sebelum mulai, pastikan kamu sudah memenuhi syarat berikut:
- **Akun Caligo**: Pastikan kamu sudah mendaftar dan memiliki akun aktif di Caligo.
- **Layanan Private Database**: Pastikan kamu sudah memilih layanan private database di Caligo.
- **Pengetahuan Dasar tentang Database**: Memahami dasar-dasar SQL akan sangat membantu.

---

# Langkah-langkah Setup (Step by Step)

1. **Akses Portal Caligo**
   - Masuk ke [portal Caligo](https://portal.caligo.asia) dan login menggunakan akun kamu.

2. **Pilih Server Private Database**
   - Setelah login, navigasi ke bagian **"Layanan"** dan pilih server private database yang ingin kamu gunakan.

3. **Start Server**
   - Klik tombol **"Start"** untuk menghidupkan server private database kamu.

4. **Buat User Pertama (Root/Admin)**
   - Navigasi ke menu **"Console"**.
   - Jalankan perintah berikut untuk membuat user baru:
     ```sql
     CREATE USER 'usernamenya'@'%' IDENTIFIED BY 'passwordnyaa';
     ```
   - Selanjutnya, berikan akses root dengan perintah:
     ```sql
     GRANT ALL PRIVILEGES ON *.* TO 'usernamenya'@'%' WITH GRANT OPTION;
     ```

5. **Download SQL Client**
   - Untuk mengelola database, download SQL client, misalnya [HeidiSQL](https://www.heidisql.com/download.php).
   - Sesuaikan koneksi dengan detail berikut:
     - **IP**: Alamat server database kamu (dapat ditemukan di panel Caligo).
     - **Port**: Port yang telah ditentukan di panel.
     - **Credential**: Username dan password yang baru saja kamu buat.

---

# Contoh Penggunaan untuk Pengguna SA-MP

### Jika ingin menggunakan private database:
Kamu bisa mendefinisikan port untuk koneksi dengan cara berikut:
```cpp
new MySQLOpt:options = mysql_init_options();
 
mysql_set_option(options, SERVER_PORT, 50002); // Ganti dengan port sesuai panel
 
g_Sql = mysql_connect("127.0.0.1", "root", "mypass", "mydatabase", options);
```
**Catatan**: Pastikan untuk mengganti `50002` `127.0.0.1` `root` `mypass` dan `mydatabase` sesuai dengan yang kamu gunakan.

Jangan lupa baca [dokumentasi SA-MP MySQL](https://github.com/pBlueG/SA-MP-MySQL/wiki#mysql_set_option) untuk informasi lebih lanjut.
