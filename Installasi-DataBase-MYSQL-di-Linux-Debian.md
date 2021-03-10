Oke teman - teman, terimakasih telah datang di GITHUB saya. Hari ini saya akan memberikan informasi tentang seputar DataBase dan Installasi DataBase MYSQL di dalam Linux/Debian. Ikuti terus selengkapnya di GITHUB saya.

Apa itu DataBase ? ... Database atau basis data adalah kumpulan data yang dikelola sedemikian rupa berdasarkan ketentuan tertentu yang saling berhubungan sehingga mudah dalam pengelolaannya. Melalui pengelolaan tersebut pengguna dapat memperoleh kemudahan dalam mencari informasi, menyimpan informasi dan membuang informasi. Adapun pengertian lain dari database adalah sistem yang berfungsi sebagai mengumpulkan file, tabel, atau arsip yang terhubung dan disimpan dalam berbagai media elektronik.
Terdapat 5 jenis database yang selama ini beroperasi di perangkat kita. Dari 5 jenis database tersebut terdapat 15 macam produk yang memiliki fungsi berbeda-beda. Berikut jenis-jenis database beserta fungsinya : 

A. Operational Database
   Operational Database atau biasa disebut dengan database OLTP (On Line Transaction Processing), berguna untuk mengelola data yang dinamis secara langsung atau real-time. Jenis ini memungkinkan para pengguna dapat melakukan, melihat, dan memodifikasi data. Modifikasi tersebut bisa berupa mengubah, menambah, 
menghapus data secara langsung melalui perangkat keras yang digunakan.
Contoh jenis dari database ini adalah : 
   * JSON
   * XML

B. Database warehouse
   Database Warehouse adalah sistem basis data yang biasa digunakan untuk pelaporan dan analisis data. Sistem ini dianggap sebagai komponen inti dari business intelligence. Database Warehouse merupakan repositori sentral data yang terpadu dari satu atau lebih sumber yang berbeda. Database tersebut juga menyimpan data terkini dan historis dengan satu tempat yang digunakan untuk membuat laporan analisis.
Contoh jenis dari database ini adalah : 
   * Microsoft SQL Server

C. Distributed Database
   Distributed Database adalah basis data yang perangkat penyimpanannya tidak terpasang pada perangkat komputer yang sama. 
Basis data tersebut disimpan di beberapa perangkat komputer yang terletak di tempat yang sama atau tersebar melalui jaringan komputer lainnya yang saling berhubungan.
   Melalui administratornya, basis data dapat mendistribusikan sekumpulan data di beberapa lokasi yang berada di server jaringan terorganisir. Karena sistem yang begitu unik, 
basis data terdistribusi bisa meningkatkan kinerja bagi end user dengan membiarkan transaksi melalui proses mesin yang banyak sehingga tidak fokus pada satu mesin saja. Contoh jenis dari database ini adalah : 
   * Microsoft Access (Office)

D. Relational Database
   Relational Database atau basis data relasional adalah basis data yang mengorganisir berdasarkan model hubungan data. Banyak sekali perangkat lunak yang menggunakan sistem ini untuk mengatur dan memelihara basis data melalui hubungan setiap data. Umumnya, semua sistem menggunakan Structured Query Language (SQL) sebagai bahasa pemrograman untuk pemeliharaan basis data dan query.
   * MySQL
   * PostgreSQL
   * MariaDB
   * MongoDB
   * Oracle Database
   * SAP HANA
   * IBM Db2
   * MemSQL
   * Interbase
   * Firebird

E. End-User Database
   * SQLite
     SQLite adalah sistem manajemen basis data yang ada pada library pemrograman C. Berbeda dengan sistem lainnya, SQLite bukan merupakan mesin database client server. SQLite tertanam ke dalam program akhir sehingga cocok digunakan dalam mendukung penyimpanan data akhir end user.
SQLite sangat populer digunakan sebagai perangkat lunak database untuk penyimpanan lokal / klien melalui perangkat lunak aplikasi seperti peramban web. 
Sistem ini merupakan sistem yang paling banyak digunakan melalui sistem operasi, peramban web, dan sistem embedded yang lebih luas seperti ponsel.

Pada kesempatan kali ini, saya akan membahas mengenai database MYSQL dan bagaimana cara installasi database MYSQL di dalam server Linux/Debian.

Apa itu MYSQL ? ... MySQL adalah sebuah sistem untuk manajemen basis data relasional. Banyak sekali produk-produk IT yang dibuat dengan menggunakan komponen utama MySQL. Beberapa aplikasi seperti WordPress, Google, Flickr, Youtube, Facebook, Joomla, phpBB, Drupal, dan MODx menggunakan sistem ini untuk manajemen basis data relasional mereka.
Berikut adalah contoh installasi MYSQL di dalam server Linux/Debian,

Ada beberapa hal yang perlu diperhatikan sebelum mengInstall MYSQL di dalam Linux/Debian, yaitu : 
* Perhatikan repository terlebih dulu.
* Lakukan update repository terlebih dulu.
* Lakukan pengecekan koneksi, dengan ping google.com.

Baik, langsung saja ke pembahasaanya : 

1. Install paket MYSQL, dengan perintah "apt-get install mysql-server".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-jKAK5feNY-Q/YEhuJKVIELI/AAAAAAAABPk/EoqO8DcYyq08FglcfEM71c8ddazyl7xDACLcBGAsYHQ/s0/1.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="488" data-original-width="800" src="https://1.bp.blogspot.com/-jKAK5feNY-Q/YEhuJKVIELI/AAAAAAAABPk/EoqO8DcYyq08FglcfEM71c8ddazyl7xDACLcBGAsYHQ/s0/1.png"/></a></div>

2. Lakukan pengecekan apakah mysql sudah aktif atau belum, dengan perintah "sysemctl status mysql".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-LNa8-G9lMNw/YEhuJFDVNfI/AAAAAAAABPg/TE-kYAOpPAE8tZ4aoIUo0MysCzkf5iPWACLcBGAsYHQ/s0/2.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="249" data-original-width="803" src="https://1.bp.blogspot.com/-LNa8-G9lMNw/YEhuJFDVNfI/AAAAAAAABPg/TE-kYAOpPAE8tZ4aoIUo0MysCzkf5iPWACLcBGAsYHQ/s0/2.png"/></a></div>

3. Installasi use root untuk menjaga keamanan sql, dengan perintah "mysql_secure_installation".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-6FiwoyFH73s/YEhuJOzYmnI/AAAAAAAABPc/WzkR1QwbZYYx-DR2-RuTVA6xN3BcISg9wCLcBGAsYHQ/s0/3.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="309" data-original-width="645" src="https://1.bp.blogspot.com/-6FiwoyFH73s/YEhuJOzYmnI/AAAAAAAABPc/WzkR1QwbZYYx-DR2-RuTVA6xN3BcISg9wCLcBGAsYHQ/s0/3.png"/></a></div>

4. Ketikkan password kalian ( tenang saja, jika yang kalian tulis itu tidak terlihat.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-MwticexfR7Q/YEhuJ4rEplI/AAAAAAAABPo/EBvW1el5-4g4aNtle3ucmbdD0rLzpv8IgCLcBGAsYHQ/s0/4.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="233" data-original-width="615" src="https://1.bp.blogspot.com/-MwticexfR7Q/YEhuJ4rEplI/AAAAAAAABPo/EBvW1el5-4g4aNtle3ucmbdD0rLzpv8IgCLcBGAsYHQ/s0/4.png"/></a></div>

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/--3o20J7OPMk/YEhuKPXdINI/AAAAAAAABPs/6cbNn1q8Q7MqCPX3HEiEqm2BJBd7umbYQCLcBGAsYHQ/s0/5.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="471" data-original-width="654" src="https://1.bp.blogspot.com/--3o20J7OPMk/YEhuKPXdINI/AAAAAAAABPs/6cbNn1q8Q7MqCPX3HEiEqm2BJBd7umbYQCLcBGAsYHQ/s0/5.png"/></a></div>

5. Lakukan pengecekan untuk mengetahui versi berapa untuk sql sendiri, dengan perintah "mysqladmin -u root -p version".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-7ajVc4dytoU/YEhuKSb__DI/AAAAAAAABPw/yPKOzbiQw8MeeSytOefyRPrPIaIu543hACLcBGAsYHQ/s0/6.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="234" data-original-width="803" src="https://1.bp.blogspot.com/-7ajVc4dytoU/YEhuKSb__DI/AAAAAAAABPw/yPKOzbiQw8MeeSytOefyRPrPIaIu543hACLcBGAsYHQ/s0/6.png"/></a></div>



* 
* 
* 
* 
* 

NAHHHHHH MUDAH BUKAN ...
SELAMAT MENCOBA ........





