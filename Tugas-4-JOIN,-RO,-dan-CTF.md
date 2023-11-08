 ### Connect Database
1. Membuka DBeaver kemudian mengconectkannya ke mariadb dengan cara klik  `Database => New Database Connection => pillih Mariadb => Next`

![image](https://github.com/desindyRA/JOIN/assets/133197588/fa6b077c-8348-4d16-81b0-8f35a5c21908)

2.  Kemudian akan muncul tampilan seperti gambar dibawah ini maka isikan `Password` yang sudah di buat pada waktu menginstall MariaDB jika sudah 
klik `Finish` tetapi jika ingin mencoba apakah `Password` yang digunakan  sudah benar maka klik `Test Connection` jika muncul notifikasi seperti 
dibawah ini maka berhasil mengconnectkannya ke MariaDB

![image](https://github.com/desindyRA/JOIN/assets/133197588/aea80439-8f5a-43ef-836a-04d3e862761a)

### Syntax Mebuat Database
1. Membuat `Create` databsase dengan nama `sampel_university` dalam syntax ini digunakan untuk membuat sebuah databse dengan nama `sampel_university` dalam database ini akan memuat semua table yang akan kita buat nantinya. kemuian membuat syntax `use sampel_university` yang dimana perintah syntax ini gunakan untukmengubah isi basis data yang aktif menjadi `sampel_univerisity`

![image](https://github.com/desindyRA/JOIN/assets/133197588/88d00ac6-35dc-4dd1-ae02-a66896e4fc25)

2. Kemudian adalah membuat sebuah table yang dimana didalam database `sampel_university` terdapat beberapa tabel, adapun penjelasan dari setiap tabel adalah sebagai berikut. 
* Table Classrom
>  dalam table classroom dengan syntax `create table classroom` tabel tersebut merupakan sebuah tabel yang berfungsi untuk menyimpan informasi terkait ruang kelas, didalam table classroom terdapat sebuah `bulding``room_number` `capacty`, yang dimana dari ketiga 3 atrribut tersebut `room_number` `capacty` merupakan sebuah primary key _primary key merupakan sebuah konsep didalam basis data yang dimana terdapat sekumpulan kolom pada sebuah tabel yang berfungsi untuk mengidentifikasi setiap tabel yang unik yang dimaksud adalah tidak boleh diperkenankan duplikat jika memiliki nilai yang sama_

![image](https://github.com/desindyRA/JOIN/assets/133197588/f57d8a5a-fc30-4624-9363-a44dec3f4ecd)

* Table Department 
> dalam table Department dengan syntax `create table department` tabel tersebut meruapakan sebuah tabel yang berfungsi untuk menyipan sebuah informasi yang menyangkut dapartment atau memuat semua informasi yang nantinya berkaitan dengan dapartment, didalma table department terdapat sebuah `building` `dept_name` ` budget numeric`yang dimana pada `budget numeric` ini meruapakan sebuah primary key. 

![image](https://github.com/desindyRA/JOIN/assets/133197588/f76ab778-4af3-4236-9c18-4b7baea69c72)

* Table Course 
> dalam table Department dengan syntax `create table department` tabel tersebut meruapakan sebuah tabel yang berfungsi untuk menyipan sebuah informasi yang menyangkut dapartment atau memuat semua informasi yang nantinya berkaitan dengan dapartment


