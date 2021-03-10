Oke teman - teman, terimakasih telah datang di GITHUB saya. Hari ini saya akan memberikan informasi tentang SQL desc, insert into, update, select. Ikuti terus selengkapnya di GITHUB saya.

Ada beberapa hal yang perlu diperhatikan, yaitu : 
* Sudah menginstall mysql di dalam server.
* Sudah membuat User baru.
* Sudah membuat Database dan Tabel.

Baik, langsung saja ke pembahasaanya.

...

A. SQL with desc

1. Masuk ke dalam user sql baru yang telah dibuat sebelumnya, dengan perintah "mysql -u namauser -p".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-lU6Xi89tSZE/YEh1brUpqWI/AAAAAAAABQ0/SCIrXMtXB-geiUM9xVz1Tp0lQe__yhU7QCLcBGAsYHQ/s0/9.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="254" data-original-width="1111" src="https://1.bp.blogspot.com/-lU6Xi89tSZE/YEh1brUpqWI/AAAAAAAABQ0/SCIrXMtXB-geiUM9xVz1Tp0lQe__yhU7QCLcBGAsYHQ/s0/9.png"/></a></div>

2. Lakukan pengecekan terhadap database, dengan perintah "show databases;".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-SYH5JRFeCfg/YEh15d1tbkI/AAAAAAAABRA/VkQTXxS8rO0eMlgXd5HSYI4aAZ4hf5mIACLcBGAsYHQ/s0/2.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="250" data-original-width="661" src="https://1.bp.blogspot.com/-SYH5JRFeCfg/YEh15d1tbkI/AAAAAAAABRA/VkQTXxS8rO0eMlgXd5HSYI4aAZ4hf5mIACLcBGAsYHQ/s0/2.png"/></a></div>

3. Masuk ke dalam database, dengan perintah "use namadatabase;".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-HHFUTVttC1Y/YEh2IhgBLUI/AAAAAAAABRE/qRu_2QJzqbE0m3DpIqEx9MxTRscOxWBXQCLcBGAsYHQ/s0/3.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="91" data-original-width="896" src="https://1.bp.blogspot.com/-HHFUTVttC1Y/YEh2IhgBLUI/AAAAAAAABRE/qRu_2QJzqbE0m3DpIqEx9MxTRscOxWBXQCLcBGAsYHQ/s0/3.png"/></a></div>

4. Lakukan pengecekan terhadap tabel yang sudah ada, dengan perintah "show table;"


<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-cDJOHh0fkNc/YEh2YNDLa2I/AAAAAAAABRM/0RpeUBvvSzkGw3nYw9iLGipgj9055729gCLcBGAsYHQ/s0/12.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="288" data-original-width="1350" src="https://1.bp.blogspot.com/-cDJOHh0fkNc/YEh2YNDLa2I/AAAAAAAABRM/0RpeUBvvSzkGw3nYw9iLGipgj9055729gCLcBGAsYHQ/s0/12.png"/></a></div>

5. Lakukan pengecekan terhadap isi tabel, dengan perintah "desc namatabel;".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-D0423mHqJ9c/YEh4vtzJUpI/AAAAAAAABRg/ghndXTGuRssugG0raRBI-P0Ak8iE5GCJQCLcBGAsYHQ/s0/19.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="244" data-original-width="815" src="https://1.bp.blogspot.com/-D0423mHqJ9c/YEh4vtzJUpI/AAAAAAAABRg/ghndXTGuRssugG0raRBI-P0Ak8iE5GCJQCLcBGAsYHQ/s0/19.png"/></a></div>

...

B. SQL with insert into

6. Lakukan perintah insert into untuk memasukan values terhadapa isi tabel, dengan perintah : 

   insert into namatabel (id_obat,nama_obat,stok,reg_date) values ('001MAG','proomaag',15,'10-03-2021');".

   note : Untuk data yang menggunakan varchar harus menggunakan tanda ' dan data yang menggunakan int tidak memerlukan tanda '.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-JoMSpMw0F9c/YEh5eGR7BVI/AAAAAAAABRs/m_YrpimdMP89tW8X8_BrLuQZ3vEPTpilACLcBGAsYHQ/s0/20.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="106" data-original-width="1347" src="https://1.bp.blogspot.com/-JoMSpMw0F9c/YEh5eGR7BVI/AAAAAAAABRs/m_YrpimdMP89tW8X8_BrLuQZ3vEPTpilACLcBGAsYHQ/s0/20.png"/></a></div>

...

C. SQL with select

7. Lakukan pengecekan terhadap hasil konfigurasi terhadap tabel, dengan perintah "select * from namatabel;".
   Ternyata ada kesalahan untuk nama tanggal.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-nlAh8zYcWO8/YEh5eP8ulPI/AAAAAAAABRo/lDMf_hTxCS8967FGjAUNn4pp5GdnIN6yACLcBGAsYHQ/s0/21.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="237" data-original-width="729" src="https://1.bp.blogspot.com/-nlAh8zYcWO8/YEh5eP8ulPI/AAAAAAAABRo/lDMf_hTxCS8967FGjAUNn4pp5GdnIN6yACLcBGAsYHQ/s0/21.png"/></a></div>

...

D. SQL with Update

8. Lakukan perintah update untuk mengubah konfigurasi data sebelumnya, dengan perintah : 

   "update namatabel set reg_date = '2021-03-10' where id_obat = '001MAG';".

   note : 'set' bertindak sebagai data yang mau diubah dan 'where' bertindak sebagai acuan posisi pada data yang mau diubah.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-bSP-6qqbhuo/YEh6Uwp8MAI/AAAAAAAABR0/7UoWges1OukNSOf4J4-RRmiCgxSYEPPZACLcBGAsYHQ/s0/22.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="85" data-original-width="1096" src="https://1.bp.blogspot.com/-bSP-6qqbhuo/YEh6Uwp8MAI/AAAAAAAABR0/7UoWges1OukNSOf4J4-RRmiCgxSYEPPZACLcBGAsYHQ/s0/22.png"/></a></div>

9. Lakukan pengecekan terhadap hasil konfigurasi terhadap tabel, dengan perintah "select * from namatabel;".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-K_PziFWPxus/YEh6VL7tU7I/AAAAAAAABR4/jDuxjbQtdYMQ8eY2YVjwA6HR0TKYeM6lgCLcBGAsYHQ/s0/23.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="174" data-original-width="634" src="https://1.bp.blogspot.com/-K_PziFWPxus/YEh6VL7tU7I/AAAAAAAABR4/jDuxjbQtdYMQ8eY2YVjwA6HR0TKYeM6lgCLcBGAsYHQ/s0/23.png"/></a></div>



* 
* 
* 
* 
* 


NAHHH MUDAH BUKAN ...
SELAMAT MENCOBA .....







