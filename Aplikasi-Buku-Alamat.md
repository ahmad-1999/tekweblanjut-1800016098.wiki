Aplikasi yang akan kita buat adalah aplikasi buku alamat yang memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data. Skema Aplikasi Buku Tamu tersimpan dalam perangkat lokal dan dijalankan melalui aplikasi browser yang tersedia (Chrome, Mozila, Safari). Aplikasi tersebut akan berkomunikasi dengan data yang tersedia pada server melalui aplikasi PHP. Dengan menggunakan Angular dan NodeJS.

    Langkah - langkah pembuatan antara lain sebagai berikut :

1. Install NodeJS dan Angular terlebih dahulu.

2. Membuat project baru pada Angular , hal ini dapat dilakukan melalui cmd(command line). yaitu dengan memasukkan perintah ng new buku-alamat, kemudian akan muncul output dialog would you like to add Angular Routing ? (y/N). kemudian ketikkan Y untuk membuat Angular routing yang berfungsi untuk mengatur navigasi halaman. jika project berhasil dibuat akan muncul seperti contoh dibawah ini :
![1  membuat folder baru](https://user-images.githubusercontent.com/62317026/79178161-adeff100-7e2e-11ea-9139-691c9e56563c.png)

3. Kemudian kita masuk ke folder /project yang kita buat dengan perintah cd buku-alamat, lalu setelah berhasil masuk kita masukkan perintah ng serve seperti gambar di bawah ini:
![2  cek ng server](https://user-images.githubusercontent.com/62317026/79178223-df68bc80-7e2e-11ea-8915-7918b5a93cba.png)
jika perintah berhasil dibuat seperti gambar diatas,kemudian kita buka browser dan arahkan ke alamat localhost:4200. yang Artinya dimana sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200. Seperti dibawah ini:
![3  tampilan hasil pembuatan folder](https://user-images.githubusercontent.com/62317026/79178348-35d5fb00-7e2f-11ea-99bf-e483f13d86c2.png)

4. Pada Project kali ini kita akan menggunakan Material Desain sebagai Framework UI, Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:
![4  ng add angular_material](https://user-images.githubusercontent.com/62317026/79178696-1095bc80-7e30-11ea-82c7-36281ded5d14.png)

5. Memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:

     * Memasukkan modul komponen Material Desain kedalam modul app.module.ts Buka file app.module.ts dan import modul material desain seperti pada kode program berikut: ![5  import material toolbar](https://user-images.githubusercontent.com/62317026/79180350-e940ee80-7e33-11ea-926a-cf6588c9ce42.png)

     * Modul Toolbar sudah dimasukkan pada tahap pertama. Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini: ![6  mengganti isi app component html](https://user-images.githubusercontent.com/62317026/79289093-9aa65980-7ef2-11ea-9ea0-4ff56656af58.png)

     * Tambahkan CSS pada file app.component.css dengan kode : ![file](https://user-images.githubusercontent.com/62317026/79296125-bf0b3180-7f04-11ea-965f-c2dec9e1f32b.png)

     * Tambahkan modul komponen Button, Card, List, dan Icon pada app.module.ts yang ditandai. Membuat List menu List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. Untuk lebih detail, lihat referensi pada https://material.angular.io/components/menu/examples. Pada tahap sebelumnya sudah memasukkan MatListModule kedalam app.module.ts. Maka untuk menambahkan menu pada list, kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Aadapun cara menambahkan matmenu adalah sebagai berikut : ![7  menambahkan button, card, list , menu, dan icon](https://user-images.githubusercontent.com/62317026/79296566-01813e00-7f06-11ea-9d29-cb601051ae7b.png)

     * Tambahkan button didalam Toolbar dan membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu kita perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat. Contohnya seperti gambar dibawah ini : ![7  edit html seperti ini](https://user-images.githubusercontent.com/62317026/79296852-c7fd0280-7f06-11ea-92b5-3666e7e0ed92.png)

     * Menambahkan CSS pada app.component.css, .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah. ![8  css](https://user-images.githubusercontent.com/62317026/79297120-70ab6200-7f07-11ea-9f62-57a6087b237b.png)

6. Membuat Dialog Penambahan Alamat, Untuk menambahkan dialog dapat dilakukan dengan cara berikut ini :

     * Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts. ![file](https://user-images.githubusercontent.com/62317026/79298081-3becda00-7f0a-11ea-9481-a846fab57bdb.png)

     * Membuat Component baru untuk membuat desain dialog dengan perintah. ![file](https://user-images.githubusercontent.com/62317026/79303355-e3710900-7f18-11ea-9f93-efdf9f3cc81b.png)  
secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut sepert kode yang saya tendai pada gambar berikut: ![10  component tmbah alamat](https://user-images.githubusercontent.com/62317026/79298689-0cd76800-7f0c-11ea-9402-7645fec28115.png)

     * Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut: ![10  component tmbah alamat](https://user-images.githubusercontent.com/62317026/79298979-e9f98380-7f0c-11ea-960d-394c1dde4e99.png)

     * Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts. ![file](https://user-images.githubusercontent.com/62317026/79299403-27aadc00-7f0e-11ea-8054-3629ce1e871f.png)

     * Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html. ![file](https://user-images.githubusercontent.com/62317026/79299776-16160400-7f0f-11ea-9793-7ed0459458e0.png)

7. Membuat Dialog Detail Alamat , untuk membuat dialog detail alamat dapat dibuat dengan cara berikut :

     * Pertama masuk ke terminal lalu memasukkan perintah. ![file](https://user-images.githubusercontent.com/62317026/79305720-1964bc00-7f1e-11ea-8af8-ac7b0feb3b74.png)

     * Kemudian tambahkan kode HTML berikut ini pada detail-alamat.component.html ![file](https://user-images.githubusercontent.com/62317026/79300652-8cb40100-7f11-11ea-8230-54c4563f1566.png)

     * Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts ![file](https://user-images.githubusercontent.com/62317026/79300826-106ded80-7f12-11ea-92c0-83693f2a8a48.png) 

     * Lalu tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog ![file](https://user-images.githubusercontent.com/62317026/79302052-6728f680-7f15-11ea-97e5-02b96561c977.png)

     * Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu yang ada pada app.component.html ![file](https://user-images.githubusercontent.com/62317026/79302452-9ee46e00-7f16-11ea-94d3-a5d433cbe886.png)

8. Membuat Dialog Konfirmasi Hapus Data, membuat dialog ini dapat dilakukan dengan cara berikut ini :

     * Pertama, membuat komponen dialog-konfirmasi menggunakan perintah. ![file](https://user-images.githubusercontent.com/62317026/79310142-a65f4380-7f25-11ea-8d3b-7f0d3397b17f.png)

     * Setelah itu, Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts ![file](https://user-images.githubusercontent.com/62317026/79303574-6abe7c80-7f19-11ea-9601-b88dbd3069c9.png)

     * Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog. ![file](https://user-images.githubusercontent.com/62317026/79304230-069cb800-7f1b-11ea-82d6-3f457eecea93.png)

     * Tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html ![file](https://user-images.githubusercontent.com/62317026/79305055-d229fb80-7f1c-11ea-9b62-8f491a38c45e.png)

     * Menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus! ![file](https://user-images.githubusercontent.com/62317026/79305326-65633100-7f1d-11ea-97f1-84ce68888c20.png)

9. Membuat API menggunakan Codeigniter, untuk membuat API menggunakan Condeigniter dapat dilakukan dengan beberapa cara berikut ini :

     * Pertama, seperti yang ada modul Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3 .

     * Kemudian, Ekstraks file aplikasi dan pindahkan pada folder htdocs pada XAMPP. lalu ubah nama folder menjadi rest-api. ![file](https://user-images.githubusercontent.com/62317026/79306003-9db73f00-7f1e-11ea-9f64-820bb17f3e08.png)
Lalu isi filenya seperti dibawah: ![file](https://user-images.githubusercontent.com/62317026/79306284-27670c80-7f1f-11ea-92be-5dc1e71ee0d8.png)

10. Mengatur Koneksi HTTP Angular, dapat dilakukan dengan cara berikut ini :

     * Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts ![file](https://user-images.githubusercontent.com/62317026/79306607-b7a55180-7f1f-11ea-8fc2-413c490f4592.png)

     * Berikutnya adalah membuat api.service.ts dengan menjalankan perintah ng g service api pada terminal.Perintah akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. ![file](https://user-images.githubusercontent.com/62317026/79307049-77929e80-7f20-11ea-948c-9d1dcb954ee8.png)

     * Kemudian update kode pada file dan membuat fungsi api.service.ts ![file](https://user-images.githubusercontent.com/62317026/79307765-9d6c7300-7f21-11ea-8aed-62677690e172.png)

     * Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan apakah sudah OK. ![file](https://user-images.githubusercontent.com/62317026/79309052-ddccf080-7f23-11ea-8dd0-7afd8a4208b3.png)

11. Menampilkan Data Server, Kali ini kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular. Namun sebelum itu kita harus meyediakan data pada API, hal itu dapat dilakukan dengan mengikuti langkah berikut : 

     * Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Lalu buatlah database baru dengan nama buku_alamat. ![file](https://user-images.githubusercontent.com/62317026/79309152-0ead2580-7f24-11ea-9865-80a47ab5343e.png)
Buatlah data sample dengan mengeksekusi kode sql berikut ini: INSERT INTO alamat (id, nama, hp, email, alamat, kota, propinsi,kodepos) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456'); ![file](https://user-images.githubusercontent.com/62317026/79309493-97c45c80-7f24-11ea-89d9-13582d06c8e4.png)

     * Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama. ![file](https://user-images.githubusercontent.com/62317026/79310652-7fedd800-7f26-11ea-8ce6-9849dfff2511.png)

     * Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter. ![file](https://user-images.githubusercontent.com/62317026/79311016-03a7c480-7f27-11ea-8081-e46426c738bb.png)

12. Menambah, menampilkan, memperbarui dan menghapus data. Pada sistem aplikasi buku-alamat :

     * Pertama, buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini: ![file](https://user-images.githubusercontent.com/62317026/79312384-04d9f100-7f29-11ea-80eb-3d2af7db75d7.png)

     * Edit app.compomponent.ts ![file](https://user-images.githubusercontent.com/62317026/79312962-de688580-7f29-11ea-9593-2847cc5aa378.png)

     * Lengkapi kode pada app.component.html seperti dibawah ini. ![file](https://user-images.githubusercontent.com/62317026/79313405-79f9f600-7f2a-11ea-8216-312dc108ab5e.png)

     * Buka file tambah-alamat.component.ts. Sesuaikan kode terhadap seperti gambar berikut: ![file](https://user-images.githubusercontent.com/62317026/79313637-d3622500-7f2a-11ea-85a0-8be354b58128.png)

     * Buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini: ![file](https://user-images.githubusercontent.com/62317026/79313773-0c01fe80-7f2b-11ea-8da6-0ea5e874940b.png)

     * Tambahkan modul Form pada app.module.ts. ![file](https://user-images.githubusercontent.com/62317026/79314547-fe994400-7f2b-11ea-82fd-d8553e149110.png)

     * Buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut: ![file](https://user-images.githubusercontent.com/62317026/79314736-48822a00-7f2c-11ea-82ca-e439cea6a808.png)

     * Buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini: ![file](https://user-images.githubusercontent.com/62317026/79315553-4b314f00-7f2d-11ea-8b3a-0fe0b8b6ace1.png)

13. Mendistribusikan Aplikasi ke Website Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah ng build --base-href ./, seperti pada gambar berikut ini: ![11  ng build](https://user-images.githubusercontent.com/62317026/79316248-46b96600-7f2e-11ea-8841-9f88a2b03a55.png)

14. Perintah tersebut akan menciptakan folder dist pada proyek Angular. Lalu pindahkan  folder buku-alamat yang ada di dalam folder dist ke dalam xammp/htdocs. ![s](https://user-images.githubusercontent.com/62317026/79316627-c6dfcb80-7f2e-11ea-8415-cf5f5305d5ce.png)

Maka hasilnya akan seperti dibawah ini: ![s](https://user-images.githubusercontent.com/62317026/79317017-5eddb500-7f2f-11ea-95ce-ebd724b448cd.png)

Lalu push ke github ![s](https://user-images.githubusercontent.com/62317026/79319435-83875c00-7f32-11ea-80dd-e33726fd6476.png)