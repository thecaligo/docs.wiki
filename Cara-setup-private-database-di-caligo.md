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


# Contoh .my.cnf tuning

## **Config untuk Base Package (RAM 252MB, CPU 50%)**

```ini
# MariaDB configuration for Base Package
# Spek server: RAM 252MB, CPU 50%
# Tujuan: Mencegah aborted connections dengan fine-tuning timeout dan alokasi resource.

[client]
port = 3306
socket = /home/container/run/mysqld/mysqld.sock

[mysqld_safe]
socket = /home/container/run/mysqld/mysqld.sock
nice = 0

[mysqld]
# Basic Settings
pid-file = /home/container/run/mysqld/mysqld.pid
socket = /home/container/run/mysqld/mysqld.sock
port = 3306
basedir = /usr
datadir = /home/container/mysql
tmpdir = /tmp
lc_messages_dir = /usr/share/mysql
lc_messages = en_US
skip-external-locking
bind-address = 0.0.0.0

# Fine Tuning untuk Base Package
max_connections = 75  # Naikkan sedikit dari 50 ke 75, tapi masih aman di RAM 252MB
thread_cache_size = 8  # Cache lebih besar sedikit buat handling thread
sort_buffer_size = 512K  # Buffer sorting lebih besar untuk query lebih cepat
read_buffer_size = 512K  # Buffer read lebih besar untuk mengurangi load
read_rnd_buffer_size = 512K  # Buffer random read lebih besar buat read queries
join_buffer_size = 256K  # Buffer JOIN ditingkatkan
query_cache_size = 32M  # Query cache agak diperbesar
tmp_table_size = 16M  # Ukuran tabel sementara lebih besar buat query kompleks
max_heap_table_size = 16M  # Heap table size dinaikin buat proses query yang berat

# InnoDB Tuning untuk Base Package
innodb_buffer_pool_size = 96M  # Buffer pool sedikit dinaikkan
innodb_log_buffer_size = 4M  # Buffer log sedikit dinaikkan buat stabilitas transaksi
table_open_cache = 200  # Cache tabel terbuka dinaikkan buat kecepatan query

# Timeout Settings
wait_timeout = 1200  # Timeout koneksi idle lebih lama, biar client gak gampang di-drop
interactive_timeout = 1200  # Sama, lebih lama buat koneksi interactive
net_read_timeout = 60  # Timeout untuk baca dari jaringan, lebih lama buat ngurangi error
net_write_timeout = 60  # Timeout untuk tulis ke jaringan juga dinaikkan

# MyISAM Settings
myisam_recover_options = BACKUP
key_buffer_size = 64M
table_open_cache = 200
myisam_sort_buffer_size = 64M
concurrent_insert = 2

# Logging
general_log_file = /home/container/log/mysql/mysql.log
slow_query_log = 1
slow_query_log_file = /home/container/log/mysql/mariadb-slow.log
long_query_time = 5

# InnoDB Settings
default_storage_engine = InnoDB
innodb_file_per_table = 1

[mysqldump]
quick
quote-names
max_allowed_packet = 16M

[mysql]
#no-auto-rehash

[isamchk]
key_buffer = 16M

# Include configurations
!include /etc/mysql/mariadb.cnf
!includedir /etc/mysql/conf.d/
```

### **Penjelasan Fine-Tuning Base Package:**
- **Timeout dinaikkan**: Timeout `wait_timeout` dan `interactive_timeout` ditingkatkan ke 1200 detik untuk mencegah aborted connections saat ada koneksi yang idle, jadi koneksi gak cepet drop.
- **Buffer** seperti `read_buffer_size`, `read_rnd_buffer_size`, dan `join_buffer_size` dinaikkan untuk mempercepat query dan menghindari bottleneck yang bisa bikin client timeout.
- **InnoDB buffer pool** juga dinaikkan biar server bisa handle lebih banyak data tanpa kehabisan memori.

---

## **Config untuk Upgraded Package (RAM 1GB, CPU 150%)**

```ini
# MariaDB configuration for Upgraded Package
# Spek server: RAM 1GB, CPU 150%
# Tujuan: Mencegah aborted connections dengan fine-tuning timeout dan buffer besar.

[client]
port = 3306
socket = /home/container/run/mysqld/mysqld.sock

[mysqld_safe]
socket = /home/container/run/mysqld/mysqld.sock
nice = 0

[mysqld]
# Basic Settings
pid-file = /home/container/run/mysqld/mysqld.pid
socket = /home/container/run/mysqld/mysqld.sock
port = 3306
basedir = /usr
datadir = /home/container/mysql
tmpdir = /tmp
lc_messages_dir = /usr/share/mysql
lc_messages = en_US
skip-external-locking
bind-address = 0.0.0.0

# Fine Tuning untuk Upgraded Package
max_connections = 250  # Bisa handle lebih banyak koneksi
thread_cache_size = 32  # Cache thread lebih besar buat handle load lebih tinggi
sort_buffer_size = 2M  # Buffer sorting lebih besar
read_buffer_size = 2M  # Buffer read lebih besar buat query yang cepat
read_rnd_buffer_size = 2M  # Buffer random read juga besar
join_buffer_size = 1M  # Buffer JOIN lebih besar buat query JOIN yang berat
query_cache_size = 64M  # Query cache besar buat nyimpen hasil query
tmp_table_size = 64M  # Ukuran tabel sementara lebih besar buat handle data
max_heap_table_size = 64M  # Heap table juga dinaikkan

# InnoDB Tuning untuk Upgraded Package
innodb_buffer_pool_size = 512M  # Buffer pool besar buat performa maksimal
innodb_log_buffer_size = 16M  # Buffer log lebih besar buat stabilitas
table_open_cache = 400  # Cache tabel lebih besar

# Timeout Settings
wait_timeout = 1800  # Timeout idle connection lebih lama
interactive_timeout = 1800  # Sama dengan wait_timeout
net_read_timeout = 120  # Timeout untuk baca dari jaringan lebih lama
net_write_timeout = 120  # Timeout untuk tulis ke jaringan juga lebih lama

# MyISAM Settings
myisam_recover_options = BACKUP
key_buffer_size = 128M
table_open_cache = 400
myisam_sort_buffer_size = 128M
concurrent_insert = 2

# Logging
general_log_file = /home/container/log/mysql/mysql.log
slow_query_log = 1
slow_query_log_file = /home/container/log/mysql/mariadb-slow.log
long_query_time = 5

# InnoDB Settings
default_storage_engine = InnoDB
innodb_file_per_table = 1

[mysqldump]
quick
quote-names
max_allowed_packet = 64M

[mysql]
#no-auto-rehash

[isamchk]
key_buffer = 32M

# Include configurations
!include /etc/mysql/mariadb.cnf
!includedir /etc/mysql/conf.d/
```

### **Penjelasan Fine-Tuning Upgraded Package:**
- **Timeout** seperti `wait_timeout` dan `interactive_timeout` dinaikkan lebih lama untuk mencegah aborted connections pada sesi yang idle. Timeout jaringan juga lebih panjang.
- **Buffer** jauh lebih besar dari base package untuk mengakomodasi server yang lebih kuat, mengurangi kemungkinan aborted connections saat menangani banyak query dan load tinggi.
- **InnoDB buffer pool** besar untuk memanfaatkan RAM 1GB, menjaga performa tinggi untuk query yang lebih berat.

---

### **Kesimpulan**:
1. **Timeout dinaikkan** biar koneksi gak cepet drop pas idle atau koneksi lambat, terutama buat **Base Package** yang sering kena aborted connection.
2. **Buffer** dinaikkan buat lebih efisien menangani data dari client, mencegah bottleneck yang bisa menyebabkan aborted connection.
3. **Upgraded Package** bisa handle lebih banyak koneksi dan query, jadi fine-tuningnya lebih agresif di buffer dan koneksi maksimal.

Dengan tuning ini, harusnya bisa ngurangin banget aborted connections yang sering terjadi, terutama kalau banyak user yang akses DB-nya.
