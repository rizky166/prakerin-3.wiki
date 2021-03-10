Oke teman - teman, terimakasih telah datang di GITHUB saya. Hari ini saya akan memberikan informasi tentang SQL alter table, add, drop, modify, rename. Ikuti terus selengkapnya di GITHUB saya.

Ada beberapa hal yang perlu diperhatikan, yaitu :

* Sudah menginstall mysql di dalam server.
* Sudah membuat User baru.
* Sudah membuat Database dan Tabel.
* Baik, langsung saja ke pembahasaanya.

Baik, langsung saja ke pembahasaannya.

...

A. SQL with alter table add

1. Masuk ke dalam user sql baru yang telah dibuat sebelumnya, dengan perintah "mysql -u namauser -p".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-lU6Xi89tSZE/YEh1brUpqWI/AAAAAAAABQ0/SCIrXMtXB-geiUM9xVz1Tp0lQe__yhU7QCLcBGAsYHQ/s0/9.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="254" data-original-width="1111" src="https://1.bp.blogspot.com/-lU6Xi89tSZE/YEh1brUpqWI/AAAAAAAABQ0/SCIrXMtXB-geiUM9xVz1Tp0lQe__yhU7QCLcBGAsYHQ/s0/9.png"/></a></div>

2. Lakukan pengecekan terhadap database, dengan perintah "show databases;".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-SYH5JRFeCfg/YEh15d1tbkI/AAAAAAAABRA/VkQTXxS8rO0eMlgXd5HSYI4aAZ4hf5mIACLcBGAsYHQ/s0/2.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="250" data-original-width="661" src="https://1.bp.blogspot.com/-SYH5JRFeCfg/YEh15d1tbkI/AAAAAAAABRA/VkQTXxS8rO0eMlgXd5HSYI4aAZ4hf5mIACLcBGAsYHQ/s0/2.png"/></a></div>

3. Masuk ke dalam database, dengan perintah "use namadatabase;".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-HHFUTVttC1Y/YEh2IhgBLUI/AAAAAAAABRE/qRu_2QJzqbE0m3DpIqEx9MxTRscOxWBXQCLcBGAsYHQ/s0/3.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="91" data-original-width="896" src="https://1.bp.blogspot.com/-HHFUTVttC1Y/YEh2IhgBLUI/AAAAAAAABRE/qRu_2QJzqbE0m3DpIqEx9MxTRscOxWBXQCLcBGAsYHQ/s0/3.png"/></a></div>

4. Lakukan pengecekan terhadap tabel, dengan perintah "show table;".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-MHRaE-_Smso/YEh9zHT5uBI/AAAAAAAABSI/SCP36V0P9mckNKc8KmXWVN449fYZGZBNgCLcBGAsYHQ/s0/4.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="270" data-original-width="592" src="https://1.bp.blogspot.com/-MHRaE-_Smso/YEh9zHT5uBI/AAAAAAAABSI/SCP36V0P9mckNKc8KmXWVN449fYZGZBNgCLcBGAsYHQ/s0/4.png"/></a></div>

5. Buatlah tabel baru sebagai ujicoba, dengan perintah :
   create table namatabel (

   kolom_1 varchar(10) NOT NULL,

   kolom_2 int(5) NOT NULL,

   Primary key (kolom_1),

   reg_date date

   );

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-Q0mBxUK25ew/YEh9zACdjeI/AAAAAAAABSE/JLX_W3yMko8d0JYHYUltzkTmpa83y6esACLcBGAsYHQ/s0/5.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="203" data-original-width="596" src="https://1.bp.blogspot.com/-Q0mBxUK25ew/YEh9zACdjeI/AAAAAAAABSE/JLX_W3yMko8d0JYHYUltzkTmpa83y6esACLcBGAsYHQ/s0/5.png"/></a></div>

6. Lakukan pengecekan terhadap table yang sudah dibuat apakah sudah ada atau belum, dengan perintah "show table;"

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-Iey-3rX7OnU/YEh9zJE8pvI/AAAAAAAABSM/odRh3Kk9wl4Jsl6wFITjDwl3GhXt8wCvQCLcBGAsYHQ/s0/6.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="311" data-original-width="449" src="https://1.bp.blogspot.com/-Iey-3rX7OnU/YEh9zJE8pvI/AAAAAAAABSM/odRh3Kk9wl4Jsl6wFITjDwl3GhXt8wCvQCLcBGAsYHQ/s0/6.png"/></a></div>

7. Lakukan pengecekan juga terhadap isi tabel, dengan perintah "desc namatabel;".

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-1o_s_Mooflk/YEh-MxyAS-I/AAAAAAAABSc/uTxghJ2I2j4JSXIKHa9Q6M9LljdhrpZmgCLcBGAsYHQ/s0/7.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="265" data-original-width="792" src="https://1.bp.blogspot.com/-1o_s_Mooflk/YEh-MxyAS-I/AAAAAAAABSc/uTxghJ2I2j4JSXIKHa9Q6M9LljdhrpZmgCLcBGAsYHQ/s0/7.png"/></a></div>

8. Lakukan perintah alter table, dengan perintah "alter table namatabel add kolom_3 varchar(10);".

   note : perintah alter table add ini bertujuan untuk menambahkan isi dari tabel sebelumnya.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-WIFwDtm2bUY/YEh-MxrjfkI/AAAAAAAABSk/73tnTyprZFEU3sjMe-8jcWATS8jlaExbACLcBGAsYHQ/s0/8.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="155" data-original-width="744" src="https://1.bp.blogspot.com/-WIFwDtm2bUY/YEh-MxrjfkI/AAAAAAAABSk/73tnTyprZFEU3sjMe-8jcWATS8jlaExbACLcBGAsYHQ/s0/8.png"/></a></div>

9. Lakukan pengecekan lagi terhadap isi tabel, dengan perintah "desc namatabel;".
   
   note : Bisa dilihat bahwa terdapat tambahan kolom_3.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-PIVvPArQ8-Q/YEh-MxLIgXI/AAAAAAAABSg/MfaVtaQkhVAdkZf_J3pJLzU2DqqG9WCfgCLcBGAsYHQ/s0/9.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="289" data-original-width="788" src="https://1.bp.blogspot.com/-PIVvPArQ8-Q/YEh-MxLIgXI/AAAAAAAABSg/MfaVtaQkhVAdkZf_J3pJLzU2DqqG9WCfgCLcBGAsYHQ/s0/9.png"/></a></div>

...

B. SQL with alter table drop

10. Lakukan perintah alter table, dengan perintah "alter table namatabel drop kolom_3;".

   note : Perintah alter table drop ini bertujuan untuk menghapus isi dari tabel sebelumnya.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-CnVCVViKs7g/YEh_zxwTo9I/AAAAAAAABS8/Cm5GuqXFonkHc56WAH05djnupFiJcghYQCLcBGAsYHQ/s0/10.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="125" data-original-width="680" src="https://1.bp.blogspot.com/-CnVCVViKs7g/YEh_zxwTo9I/AAAAAAAABS8/Cm5GuqXFonkHc56WAH05djnupFiJcghYQCLcBGAsYHQ/s0/10.png"/></a></div>

...

C. SQL with alter table modify

11. Lakukan perintah alter table, dengan perintah "alter table namatabel modify kolom_3 varchar(30);".

    note : Perintah alter table modify ini bertujuan untuk mengubah isi dari tabel sebelumnya.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-NYXW7_er1wk/YEh_z4-4mDI/AAAAAAAABS4/IuAu7VTaIm8C97Hf1v_FIbiWxSBAz9wFACLcBGAsYHQ/s0/11.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="126" data-original-width="875" src="https://1.bp.blogspot.com/-NYXW7_er1wk/YEh_z4-4mDI/AAAAAAAABS4/IuAu7VTaIm8C97Hf1v_FIbiWxSBAz9wFACLcBGAsYHQ/s0/11.png"/></a></div>


12. Lakukan pengecekan lagi terhadap isi tabel, dengan perintah "desc namatabel;".

    note : Bisa dilihat perubahannya, bahwa kolom_3 sudah tidak ada juga.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-mpmJ90SEtJY/YEh_zqsuVVI/AAAAAAAABS0/lzdaBXDRqGA4nsaGeRrM46gXnAKX6gAzACLcBGAsYHQ/s0/12.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="258" data-original-width="749" src="https://1.bp.blogspot.com/-mpmJ90SEtJY/YEh_zqsuVVI/AAAAAAAABS0/lzdaBXDRqGA4nsaGeRrM46gXnAKX6gAzACLcBGAsYHQ/s0/12.png"/></a></div>

...

D. SQL with alter table rename

13. Lakukan perintah alter table, dengan perintah "alter table namatabel rename to namatabelbaru;"

    note : Perintah alter table rename ini bertujuan untuk mengganti nama dari tabel sebelumnya.

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-Q-CJ96TcpGY/YEiAecX0mcI/AAAAAAAABTM/R91fqVFMqqsOI3bfU9nXoGF5dGb8j_DRQCLcBGAsYHQ/s0/13.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="61" data-original-width="738" src="https://1.bp.blogspot.com/-Q-CJ96TcpGY/YEiAecX0mcI/AAAAAAAABTM/R91fqVFMqqsOI3bfU9nXoGF5dGb8j_DRQCLcBGAsYHQ/s0/13.png"/></a></div>

14. Lakukan pengecekan terhadap tabel apakah nama tabel sudah berubah, dengan perintah "show table;"

SEBELUM

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-Iey-3rX7OnU/YEh9zJE8pvI/AAAAAAAABSM/odRh3Kk9wl4Jsl6wFITjDwl3GhXt8wCvQCLcBGAsYHQ/s0/6.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="311" data-original-width="449" src="https://1.bp.blogspot.com/-Iey-3rX7OnU/YEh9zJE8pvI/AAAAAAAABSM/odRh3Kk9wl4Jsl6wFITjDwl3GhXt8wCvQCLcBGAsYHQ/s0/6.png"/></a></div>

SESUDAH

<div class="separator" style="clear: both;"><a href="https://1.bp.blogspot.com/-RsVSYFvtNSw/YEiAedOmwYI/AAAAAAAABTI/NrvW8BBODCkB_JevvtUdv0ufxHQ_nmjpQCLcBGAsYHQ/s0/14.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="309" data-original-width="505" src="https://1.bp.blogspot.com/-RsVSYFvtNSw/YEiAedOmwYI/AAAAAAAABTI/NrvW8BBODCkB_JevvtUdv0ufxHQ_nmjpQCLcBGAsYHQ/s0/14.png"/></a></div>


* 
* 
* 
* 
* 


NAHHH MUDAH BUKAN ...

SELAMAT MENCOBA .....
