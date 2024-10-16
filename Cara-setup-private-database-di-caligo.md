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
```cnf
# MariaDB database server configuration file.
#
# You can copy this file to one of:
# - "/etc/mysql/my.cnf" to set global options,
# - "~/.my.cnf" to set user-specific options.

# This will be passed to all mysql clients
[client]
port = 3306
socket = /home/container/run/mysqld/mysqld.sock

# Here is entries for some specific programs
[mysqld_safe]
socket = /home/container/run/mysqld/mysqld.sock
nice = 0

[mysqld]
sql_mode = ""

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

# Fine Tuning
max_connections = 2000
connect_timeout = 30
wait_timeout = 1200
interactive_timeout = 1200
max_allowed_packet = 128M
thread_cache_size = 128
sort_buffer_size = 4M
bulk_insert_buffer_size = 16M
tmp_table_size = 32M
max_heap_table_size = 32M

# MyISAM
myisam_recover_options = BACKUP
key_buffer_size = 128M
table_open_cache = 400
myisam_sort_buffer_size = 512M
concurrent_insert = 2
read_buffer_size = 2M
read_rnd_buffer_size = 1M

# Query Cache Configuration
query_cache_limit = 32M
query_cache_size = 64M

# Logging and Replication
general_log_file = /home/container/log/mysql/mysql.log
#general_log = 1
slow_query_log = 1
slow_query_log_file = /home/container/log/mysql/mariadb-slow.log
long_query_time = 5

expire_logs_days = 10
max_binlog_size = 100M

# InnoDB
default_storage_engine = InnoDB
innodb_buffer_pool_size = 2G
innodb_log_buffer_size = 8M
innodb_file_per_table = 1
innodb_open_files = 400
innodb_io_capacity = 1000
innodb_flush_method = O_DIRECT

# Timeout & Network Optimizations
net_read_timeout = 120
net_write_timeout = 120
skip-name-resolve

# Galera-related settings
[galera]
bind-address = 0.0.0.0

[mysqldump]
quick
quote-names
max_allowed_packet = 16M

[mysql]
#no-auto-rehash # faster start of mysql but no tab completion

[isamchk]
key_buffer = 16M

# Additional settings
!include /etc/mysql/mariadb.cnf
!includedir /etc/mysql/conf.d/
```
