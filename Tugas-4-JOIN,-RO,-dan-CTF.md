 # Connect Database
1. Membuka DBeaver kemudian mengconectkannya ke mariadb dengan cara klik  `Database => New Database Connection => pillih Mariadb => Next`

![image](https://github.com/desindyRA/JOIN/assets/133197588/fa6b077c-8348-4d16-81b0-8f35a5c21908)

2.  Kemudian akan muncul tampilan seperti gambar dibawah ini maka isikan `Password` yang sudah di buat pada waktu menginstall MariaDB jika sudah 
klik `Finish` tetapi jika ingin mencoba apakah `Password` yang digunakan  sudah benar maka klik `Test Connection` jika muncul notifikasi seperti 
dibawah ini maka berhasil mengconnectkannya ke MariaDB

![image](https://github.com/desindyRA/JOIN/assets/133197588/aea80439-8f5a-43ef-836a-04d3e862761a)

# Syntax Membuat Database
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
> dalam table teaches dengan syntax `create table teaches` tabel tersebut merupakan sebuah table yang dimana berfungsi untuk menyimpan informasi terkait dosen/instruktur mengajar mata kuliah tertentu di bagian tertentu. Didalam tabe Teaches terdapat sebuah `ID` `course_id` `sec_id` `semester` `year`. Kemudian terdapat sebuah primary key berupa `(ID, course_id, sec_id, semester, year)` dan juga terdapat sebuah foreign key `(course_id,sec_id, semester, year)` yang mereference ke table section `(course_id,sec_id, semester, year)` dan juga terdapat `(ID)` yang mereferences ke table instructor`ID`

![image](https://github.com/desindyRA/JOIN/assets/133197588/afe2b063-bc7b-4758-bcd7-fafbe8ee2cb1)

* Table Student 
> dalam table student dengan syntax `create table student` tabel tersebut merupakan sebuah table yang dimana berfungsi untuk menyimpan informasi terkait dengan mahasiswa yang terdapat dialam suatu universitas. Didalam tabe student terdapat sebuah `ID` `name` `dept_name` `tot_cred`. kemudian terdapat sebuah primary key berupa `ID` dan juga terdapat sebuah foreign key `(dept_name)` yang mereferences ke table dapartment `dept_name`

![image](https://github.com/desindyRA/JOIN/assets/133197588/65a087a4-75b1-40ed-831d-cc5635a81062)

* Table Takes
> dalam table takes dengan syntax `create table takes` tabel tersebut merupakan sebuah table yang dimana berfungsi untuk menyimpan informasi tentang mata kuliah apa saja yang telah diambil oleh mahasiswa dalam suatu universitas. Didalam tabel takes terdapat sebuah `ID` `course_id` `sec_id` `semester` `year` `grade`.  Kemudian terdapat sebuah primary key berupa `(ID, course_id, sec_id, semester, year)`, dan juga terdapat sebuah foreign key `(course_id,sec_id, semester, year)` yang mereferences ke table section `(course_id,sec_id, semester, year)` dan juga terdapat `(ID)` yang mereferences ke table student `ID` 

![image](https://github.com/desindyRA/JOIN/assets/133197588/9524c7ac-5627-4daf-9db7-8bf5dcc68938)

* Table Advisor
> dalam table advisor dengan syntax `create table advisor` tabel tersebut merupakan sebuah table yang dimana berfungsi untuk menghubungkan instruktur yang berperan sebagai pembimbing dari mahasiswa  Didalam tabel advisor terdapat sebuah `s_ID` `i_ID` . Kemudian terdapat sebuah primary key berupa `(ID)`,  dan juga terdapat sebuah foreign key `(s_ID)` yang mereferences ke table student `(ID)` 

![image](https://github.com/desindyRA/JOIN/assets/133197588/df018ee5-12ee-4adf-aa7b-8accaddceb44)

* Table Time_slot
> dalam table time_slot dengan syntax `create table time_slot` tabel tersebut merupakan sebuah table yang dimana berfungsi untuk menyimpan sebuah informasi terkait waktu  atau jadwal kuliah  Didalam tabel takes terdapat sebuah `time_slot_id` `day` `start_hr` `start_min` `end_hr` `end_min` Kemudian terdapat sebuah primary key berupa `(time_slot_id, day, start_hr, start_min)`

![image](https://github.com/desindyRA/JOIN/assets/133197588/76af20be-1acd-4036-9c60-b8ecdff3b788)

* Table Prereq
> dalam table prereq dengan syntax `create table prereq` tabel tersebut merupakan sebuah table yang dimana berfungsi untuk menyimpan suatu mata kuliah yang memiliki sebuah prasayarat terdapat sebuah `course_id` `prereq_id`, Kemudian terdapat sebuah primary key berupa `(course_id, prereq_id)` dan juga  terdapat sebuah foreign key `(course_id)` yang mereferences ke table course `(course_id)` 

![image](https://github.com/desindyRA/JOIN/assets/133197588/077c6463-9a94-419f-97cf-bd978539d545)

* Insert_Into
> dalam perintah insert into digunakan untuk memasukkan data baru kedalam table `time_slot` yang dimana terdapat value, value ini nanti berrfungi sebagai pernyataan untuk menguraikan nilai-nilai yang akan dimasukkan kedalam kolom table `time_slot` secara berurutan, semisal ada `insert into time_slot values ( 'A', 'M', 8, 0, 8, 50);` maka `A` masuk ke dalam kolom `time_slot`, `M` masuk ke dalam kolom `day`, `8` masuk ke dalam kolom `start_hr`, `o` masuk ke dalam kolom `start_min`, `8` masuk ke dalam kolom `end_hr`, `50` masuk ke dalam kolom `end_min` dan seterusnya.

![image](https://github.com/desindyRA/JOIN/assets/133197588/4470468d-fda8-44ad-8534-25ad7e13ea39)


3. Jika sudah maka di exceute satu persatu sesuai urutan, dari yang tidak ada foreign key nya terlebih dahulu dikarenakan jika neg excute yang ada foreign key nya terlebih dahulu maka akan terjadi eror, dikarenakan foreign key mereferences kedalam tabel lain.

![image](https://github.com/desindyRA/JOIN/assets/133197588/d08de99a-ff49-4c2d-9160-2207e61e5843)

# Create View

1. Mebuat `create view Soal_1 as` yang diamana berfungsi untuk membuat sebuah tampilan baru bernama `Soal_1`, kemudian syntax `select student.name, department.dept_name` yang berfungsi untuk memilih dua kolom yaitu  `name` dari tabel `student` dan juga `dept_name` dari table `departmen`, setelah itu terdapat `from student, department` yang dimana digunakan untuk mengidenifikasi tampilan `student` dan `department`, setelah itu terdapat where student.dept_name = department.dept_name` yang dimana digunakan untuk mengecek nilai yang cocok antara kolom `dept_name` dalan table `student` dan `dept_name` dalan table `department`

![image](https://github.com/desindyRA/JOIN/assets/133197588/96ae74bb-f968-4e85-8da8-7b1f25a95367)

2. Mebuat `create view Soal_2 as` yang diamana berfungsi untuk membuat sebuah tampilan baru bernama `Soal_2`, kemudian syntax `select student.name, department.dept_name` yang berfungsi untuk memilih dua kolom yaitu  `name` dari tabel `student` dan juga `dept_name` dari table `departmen`, setelah itu terdapat `from student` `join department on student.dept_name = department.dept_name` yang dimana digunakan untuk menggabungkan table `student` dan `department` menggunakan operasi join berdasarkan dengan kesamaan nilai kolom dari `dept_name`, setelah itu terdapat `where student.tot_cred > 100;` yang dimana digunakan untuk menyaring baris dimana nilai dari `tot_cred` dari table `student` lebih besar dari 100.

![image](https://github.com/desindyRA/JOIN/assets/133197588/65f60eb5-cbf9-4988-9028-733926a102aa)

3.  Mebuat `create view Soal_3 as` yang diamana berfungsi untuk membuat sebuah tampilan baru bernama `Soal_3`, kemudian syntax `select A.name as student_name, B.name as instructor_name, C.dept_name` yang berfungsi untuk memilih tiga kolom yang masing masing diberikan sebuah alias yaitu  `name` dari tabel `student` dan juga `name` dari table `instructor` dan `dept_name` dari table `department`, setelah itu terdapat `from student A, instructor B, department C` yang dimana digunakan untuk mengidentifikasikan tiga table `student`, `instructor` dan `department` setelah itu terdapat `where A.dept_name = B.dept_name and C.dept_name = B.dept_name;` yang dimana digunakan untuk menyaring baris dimana nilai dalam kolom `dept_name` dari table `student` sama dengan nilai dalam kolom  `dept_name` dari table `instructor` dan juga nilai `dept_name` dari table `instructor` sama dengan nilai dalam kolom `dept_name` dari table `department`

4. Trakhir jangan lupa untuk mengexecute satu persatu agar data yang diberikan masuk kedalam database atau bisa juga dengan cara mengurutkan sesuai perintah exceut nya kemudian tekan `ctrl+ a`, `alt + x` maka akan diexceute semua sesuai barisan.

![image](https://github.com/desindyRA/JOIN/assets/133197588/53b8a08d-54b5-4937-b651-d4179b6726ee)


![image](https://github.com/desindyRA/JOIN/assets/133197588/83328413-bb7b-4b29-9a97-17b36793ab26)


# Hasil
1. **soal_1**

![image](https://github.com/desindyRA/JOIN/assets/133197588/74c1e12a-e399-44fb-97e7-d144e75d695a)

2. **soal_2**

![image](https://github.com/desindyRA/JOIN/assets/133197588/03ac3e22-a7aa-4c2d-af53-9947d05d77de)

3. **soal_3**

![image](https://github.com/desindyRA/JOIN/assets/133197588/cefb6d40-8fcb-4f52-985b-bd8e7766d1a3)
