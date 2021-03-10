Oke teman - teman, terimakasih telah datang di GITHUB saya. Hari ini saya akan memberikan informasi tentang bagaimana membuat user baru dan membuat database, serta membuat tabel. Ikuti terus selengkapnya di GITHUB saya.

Ada beberapa hal yang perlu diperhatikan sebelum membuat user baru, yaitu :
* Sudah menginstall mysql di dalam server.
* Sudah membuat user root yang bertindak sebagai owner dari sql.

Baik, langsung saja kita implementasikan untuk create user.

...

A. Create User  

1. Masuk ke dalam user root sql, dengan perintah "mysql -u root -p".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-Fnc9QjtCg4E/YEh0BD3LOcI/AAAAAAAABQM/MbPnQEu5u5MMyje23OKAI0iHO_BJUD1AQCLcBGAsYHQ/s0/2.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="258" data-original-width="1114" src="https://1.bp.blogspot.com/-Fnc9QjtCg4E/YEh0BD3LOcI/AAAAAAAABQM/MbPnQEu5u5MMyje23OKAI0iHO_BJUD1AQCLcBGAsYHQ/s0/2.png"/></a></div>

2. Lakukan pengecekan untuk melihat database apa saja yang tersedia, dengan perintah "show databases;".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-QstL5Zr6VqA/YEh0BNNC7XI/AAAAAAAABQI/6i6doyXv4DsQC2iDvVpGSA4FaSNzzEotACLcBGAsYHQ/s0/3.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="251" data-original-width="618" src="https://1.bp.blogspot.com/-QstL5Zr6VqA/YEh0BNNC7XI/AAAAAAAABQI/6i6doyXv4DsQC2iDvVpGSA4FaSNzzEotACLcBGAsYHQ/s0/3.png"/></a></div>

3. Kalian gunakan mysql, dengan perintah "use mysql;".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-qvNR6oj2FiQ/YEh0BLlXMSI/AAAAAAAABQE/Blnl80CpW48FOet5QsCxrKrKYiwW-3vgQCLcBGAsYHQ/s0/4.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="112" data-original-width="937" src="https://1.bp.blogspot.com/-qvNR6oj2FiQ/YEh0BLlXMSI/AAAAAAAABQE/Blnl80CpW48FOet5QsCxrKrKYiwW-3vgQCLcBGAsYHQ/s0/4.png"/></a></div>

4. Buatlah user baru yang akan digunakan, dengan perintah "CREATE USER 'namauser'@'localhost' IDENTIFIED BY 'password';"

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-1VBTKRjdZsQ/YEh0Bx60LhI/AAAAAAAABQQ/r8yv3fRYL5gmsQflS-_z05NRO-XUxtSlQCLcBGAsYHQ/s0/5.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="92" data-original-width="1061" src="https://1.bp.blogspot.com/-1VBTKRjdZsQ/YEh0Bx60LhI/AAAAAAAABQQ/r8yv3fRYL5gmsQflS-_z05NRO-XUxtSlQCLcBGAsYHQ/s0/5.png"/></a></div>

5. Lakukan Grant permission untuk hak akses terhadap user baru, dengan perintah "GRANT ALL PRIVILEGES ON * . * TO 'namauser'@'localhost';"

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-F785ithMkOo/YEh0Cco_gcI/AAAAAAAABQU/P-eYiX7StWAkZkIlrXBzcCsAc22znfJoACLcBGAsYHQ/s0/6.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="79" data-original-width="1023" src="https://1.bp.blogspot.com/-F785ithMkOo/YEh0Cco_gcI/AAAAAAAABQU/P-eYiX7StWAkZkIlrXBzcCsAc22znfJoACLcBGAsYHQ/s0/6.png"/></a></div>

6. Ketikkan perintah "flush privileges;".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-9a7j088aH2U/YEh0CqpzXuI/AAAAAAAABQY/3PyCmANH-cARWbHVeNijJvdBtdreSh9jwCLcBGAsYHQ/s0/7.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="77" data-original-width="713" src="https://1.bp.blogspot.com/-9a7j088aH2U/YEh0CqpzXuI/AAAAAAAABQY/3PyCmANH-cARWbHVeNijJvdBtdreSh9jwCLcBGAsYHQ/s0/7.png"/></a></div>

7. Keluar dari mysql, dengan tekan "ctrl + c".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-1Xdm6TOAtZk/YEh0ClWjrZI/AAAAAAAABQc/hGQhgrr3epUhbQoWTK0CTnenp4cTixfUwCLcBGAsYHQ/s0/8.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="91" data-original-width="601" src="https://1.bp.blogspot.com/-1Xdm6TOAtZk/YEh0ClWjrZI/AAAAAAAABQc/hGQhgrr3epUhbQoWTK0CTnenp4cTixfUwCLcBGAsYHQ/s0/8.png"/></a></div>

...


B. Create Database and Table

1. Masuk ke dalam user sql baru yang telah dibuat sebelumnya, dengan perintah "mysql -u namauser -p".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-lU6Xi89tSZE/YEh1brUpqWI/AAAAAAAABQ0/SCIrXMtXB-geiUM9xVz1Tp0lQe__yhU7QCLcBGAsYHQ/s0/9.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="254" data-original-width="1111" src="https://1.bp.blogspot.com/-lU6Xi89tSZE/YEh1brUpqWI/AAAAAAAABQ0/SCIrXMtXB-geiUM9xVz1Tp0lQe__yhU7QCLcBGAsYHQ/s0/9.png"/></a></div>

2. Buatlah database baru dengan perintah, "create database namadatabase;".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-BEEE38kkBvU/YEh1bvStnWI/AAAAAAAABQw/y-Slak6JAkkap5Z7ScRmt_Qprj0u_zOWACLcBGAsYHQ/s0/10.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="63" data-original-width="687" src="https://1.bp.blogspot.com/-BEEE38kkBvU/YEh1bvStnWI/AAAAAAAABQw/y-Slak6JAkkap5Z7ScRmt_Qprj0u_zOWACLcBGAsYHQ/s0/10.png"/></a></div>

3. Lakukan pengecekan terhadap database, dengan perintah "show databases;".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-SYH5JRFeCfg/YEh15d1tbkI/AAAAAAAABRA/VkQTXxS8rO0eMlgXd5HSYI4aAZ4hf5mIACLcBGAsYHQ/s0/2.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="250" data-original-width="661" src="https://1.bp.blogspot.com/-SYH5JRFeCfg/YEh15d1tbkI/AAAAAAAABRA/VkQTXxS8rO0eMlgXd5HSYI4aAZ4hf5mIACLcBGAsYHQ/s0/2.png"/></a></div>

4. Masuk ke dalam database yang telah dibuat, dengan perintah "use namadatabase;".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-HHFUTVttC1Y/YEh2IhgBLUI/AAAAAAAABRE/qRu_2QJzqbE0m3DpIqEx9MxTRscOxWBXQCLcBGAsYHQ/s0/3.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="91" data-original-width="896" src="https://1.bp.blogspot.com/-HHFUTVttC1Y/YEh2IhgBLUI/AAAAAAAABRE/qRu_2QJzqbE0m3DpIqEx9MxTRscOxWBXQCLcBGAsYHQ/s0/3.png"/></a></div>


5. Buatlah Tabel di dalam database yang telah dibuat, dengan perintah :
   create table obat  (

   id_obat varchar(20) NOT NULL,

   nama_obat varchar(30) NOT NULL,

   stok int(50) NOT NULL,

   PRIMARY KEY (id_obat),

   reg_date date

   ); 


<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-bGPIQsozv-w/YEh2YBi3FsI/AAAAAAAABRU/hB8IdedzHb4YxzqF4LyQ0_ob_wmAy1LxgCLcBGAsYHQ/s0/11.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="306" data-original-width="661" src="https://1.bp.blogspot.com/-bGPIQsozv-w/YEh2YBi3FsI/AAAAAAAABRU/hB8IdedzHb4YxzqF4LyQ0_ob_wmAy1LxgCLcBGAsYHQ/s0/11.png"/></a></div>

6. Lakukan pengecekan terhadap table yang sudah dibuat apakah sudah ada atau belum, dengan perintah "show table;"

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-cDJOHh0fkNc/YEh2YNDLa2I/AAAAAAAABRM/0RpeUBvvSzkGw3nYw9iLGipgj9055729gCLcBGAsYHQ/s0/12.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="288" data-original-width="1350" src="https://1.bp.blogspot.com/-cDJOHh0fkNc/YEh2YNDLa2I/AAAAAAAABRM/0RpeUBvvSzkGw3nYw9iLGipgj9055729gCLcBGAsYHQ/s0/12.png"/></a></div>



* 
* 
* 
* 
* 

NAHHHH MUDAH BUKAN ...
SELAMAT MENCOBA ......










