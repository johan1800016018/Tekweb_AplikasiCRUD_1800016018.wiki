Kali ini kita akan membuat tabel user untuk lajutan dari project yang pertama yaitu Sistem Login, kita akan membuat tabel berisi user yang telah melakukan regitrasi dn datanya disimpan di database sistem_login. ada beberapa tool yang diperlukan seperti jquery dan bootstarp anda dapat mngunduhnya di www.jquery.com dan untuk bootstrap di www.bootstrap.com

1. pertama buat file baru bernama User_view.php dan simpan di folder App/Models, ketik kode berikut ini

![image](https://user-images.githubusercontent.com/62320775/87784739-10f38880-c861-11ea-88b4-dadeceaf0bb0.png)

2. selanjutnya kita akan membuat file yang bakal ditampilkan untuk user User_view.php simpan di folder App/Views, disini kita akan menggunakan atau memanggil bootstrap dan jquery secara online sehingga kita tidak perlu mendownloadnya 
-> jquery "https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.11.2/css/all.min.css"
-> bootstrap "https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css"
yang dimana kedua link diatas yang akan mempercantik tampilan tabel user, ketik kode berikut ini

![image](https://user-images.githubusercontent.com/62320775/87788577-c590a880-c867-11ea-89d1-0c93fa56b720.png)

![image](https://user-images.githubusercontent.com/62320775/87785553-8ad84180-c862-11ea-9b71-8f18e38567c5.png)

![image](https://user-images.githubusercontent.com/62320775/87785579-9af02100-c862-11ea-86b3-917bf70ace1e.png)

![image](https://user-images.githubusercontent.com/62320775/87785615-aa6f6a00-c862-11ea-997d-703aa7bbfedb.png)

![image](https://user-images.githubusercontent.com/62320775/87785645-b8bd8600-c862-11ea-88b6-82fcaa0466ec.png)

![image](https://user-images.githubusercontent.com/62320775/87785694-d0950a00-c862-11ea-8f1a-0f6e8546fbeb.png)

![image](https://user-images.githubusercontent.com/62320775/87785725-dc80cc00-c862-11ea-8b35-3922b6c5659b.png)


3. kemudian kita perlu membuat file controller baru , User_login.php dan simpan di App/controller . disini kita akan melakukan konfigurasi untuk memanggil user_view yang akan ditampilkan kita akan menggunakan public function index dan memanggil fungsi user_view. ketik kode berikut ini

![image](https://user-images.githubusercontent.com/62320775/87784955-78113d00-c861-11ea-955b-480cbaec3dc2.png)

4. kemudian cek apakah user_view bisa ditampilkan oleh function index, akses di web broswer http://localhost/login/public/user_login pastikan xampp anda berjalan di port 3306 dan gunakan data internet untuk mendownload resource bootstrap dan jquery karena kita mengunakannya secara daring, jika berhasil maka akan mucul tampilan berikut ini.

![image](https://user-images.githubusercontent.com/62320775/87787206-734e8800-c865-11ea-94e4-d0cbe4b03a73.png)

![image](https://user-images.githubusercontent.com/62320775/87786510-38982000-c864-11ea-95de-a1176c5e138c.png)

kemudian cek apakah output yang ditampilkan oleh user_view sesuai dengan nama-nama user yang telah terdaftar di tabel user dengan database sistem_login.

-> kemudian kita akan menguji fungsi edit apakah sudah berjalan dengan semestinya, saya akan mengubah password milik user bernama rizky zulfikar yang semula hariminggu23 menjadi harisenin.

![image](https://user-images.githubusercontent.com/62320775/87787300-98db9180-c865-11ea-96f6-4373cfb3a285.png)

setelah user rizky zulfikar di edit passwordnya

![image](https://user-images.githubusercontent.com/62320775/87787368-b6106000-c865-11ea-9654-4efd0845cb3c.png)

-> selanjutnya kita uji fungsi delete apakah bekerja dengan baik ?, sebagai contoh saya akan menghapus user rizky zulfikar 
sistem akan menampilkan alret untuk konfirmasi delete user

![image](https://user-images.githubusercontent.com/62320775/87787491-ea841c00-c865-11ea-8968-df7696a66424.png)

setelah saya mengkonfirmasi yes semua data terkait user rizky zulfikar hilang tetapi apakah di database sistem_login hilang ? ternyata juga hilang jadi bisa dikatakan bahwa fungsi delet bekerja dengan baik.

![image](https://user-images.githubusercontent.com/62320775/87787766-61211980-c866-11ea-9dc3-cfab1d5336a9.png)

tampilan di databases sistem_login
![image](https://user-images.githubusercontent.com/62320775/87787825-77c77080-c866-11ea-8a0a-a4e46a6674ca.png)

-> kemudian kita uji fungsi tambah user apakah sudah bekerja dengan semestinya. contoh saya akan menambahkan user paul pogba seperti form dibawah ini

![image](https://user-images.githubusercontent.com/62320775/87788008-c8d76480-c866-11ea-83c4-75133c3776e4.png)

setelah data saya tambahkan.

![image](https://user-images.githubusercontent.com/62320775/87788088-f4f2e580-c866-11ea-9a13-838aa08e2fb4.png)

kemudian saya memastikan apakah user paul pogba sudah terregistrasi di atau tersimpan di tabel user , ternyata sudah . jadi fungsi tambah data sudah bekerja dengan semestinya

![image](https://user-images.githubusercontent.com/62320775/87788226-31bedc80-c867-11ea-9255-729af834049d.png)

sekian dari saya maafkan jika ada kata-kata yang kurang pas kepada Allah SWT saya mohon ampun wassalamualaikum warahmatulahi wabarokatuh. salam teknologi






