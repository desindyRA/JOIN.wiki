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
> dalam table Department dengan syntax `create table department` tabel tersebut merupakan sebuah tabel yang berfungsi untuk menyimpan sebuah informasi yang menyangkut dapartment atau memuat semua informasi yang nantinya berkaitan dengan dapartment, didalma table department terdapat sebuah `building` `dept_name` dan ` budget numeric`yang dimana pada `budget numeric` ini meruapakan sebuah primary key. 

![image](https://github.com/desindyRA/JOIN/assets/133197588/f76ab778-4af3-4236-9c18-4b7baea69c72)

* Table Course 
> dalam table course dengan syntax `create table Course` tabel tersebut merupakan sebuah tabel yang berfungsi untuk menyimpan sebuah informasi mata kuliah yang ditawarkan pada sebuah universitas atau memuat semua informasi yang nantinya berkaitan dengan course, didalam table course terdapat sebuah `course_id` `title` `dept_name` `credits` `check`, dan terdapat sebuah primary key `course_id` dan juga ada tambahan yaitu trdapat sebuah foreign key `dept_name` yang mereference dari table dapartment `dept_name`
_Foreign Key merupakan sebuah konsep didalam basis data yang resioal yang dimana digunakan untuk membangun seuatu hubungan antara satu table dengan table yang lain yang terdapat pada kolom dalam sebuah table dengan mengacu pada primary key dalam table lain _

![image](https://github.com/desindyRA/JOIN/assets/133197588/b14158b6-7029-43bf-97fd-2368af560aae)

* Table instructor
> dalam table instuctor dengan syntax `create table instructor` tabel tersebut merupakan sebuah table yang dimana berfungsi untuk menyimpan informasi terkait instruktur yang mengajar pada suatu universitas, didalam table sebuah `ID` `name` `dept_name` `salary`, kemudian terdapat sebuah primary key berupa`course_id` dan juga terdapat sebuah foreign key `dept_name` yang mereference ke table dapartment `dept_name`

![image](https://github.com/desindyRA/JOIN/assets/133197588/40e95ed2-6944-4cef-8eab-d9d0f70d592d)

* Table Section 
> dalam table instuctor dengan syntax `create table section` tabel tersebut merupakan sebuah table yang dimana berfungsi untuk menyimpan informasi terkait dengan bagian- bagian dari mata kuliah yang ditawarkan. Didalam table section terdapat sebuah `course_id` `sec_id` `semester` `check` `year` `building` `room_number` `time_slot_id`, kemudian terdapat sebuah primary key berupa`course_id` dan juga terdapat sebuah foreign key `course_id` yang mereference ke table course `course_id`, dan juga terdapat `bulding, room_number`
yang mereferences dalam table classroom `bulding, room_number`

![image](https://github.com/desindyRA/JOIN/assets/133197588/9215d77a-a455-41e0-bd04-acbfd30fd3e0)

* Table Teaches
> dalam table instuctor dengan syntax `create table teaches` tabel tersebut merupakan sebuah table yang dimana berfungsi untuk menyimpan informasi terkait dosen/instruktur mengajar mata kuliah tertentu di bagian tertentu. Didalam tabe Teaches terdapat sebuah `ID` `course_id` `sec_id` `semester` `year`. kemudian terdapat sebuah primary key berupa `(ID, course_id, sec_id, semester, year)` dan juga terdapat sebuah foreign key `(course_id,sec_id, semester, year)` yang mereference ke table section `(course_id,sec_id, semester, year)` dan juga terdapat `(ID)` yang mereferences ke table instructor`ID`