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

     * Pertama masuk ke terminal lalu memasukkan perintah. ![file](https://user-images.githubusercontent.com/62317026/79300315-84a79180-7f10-11ea-9812-d276079080a0.png)

     * Kemudian tambahkan kode HTML berikut ini pada detail-alamat.component.html ![file](https://user-images.githubusercontent.com/62317026/79300652-8cb40100-7f11-11ea-8230-54c4563f1566.png)

     * Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts ![file](https://user-images.githubusercontent.com/62317026/79300826-106ded80-7f12-11ea-92c0-83693f2a8a48.png) 

     * Lalu tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog ![file](https://user-images.githubusercontent.com/62317026/79302052-6728f680-7f15-11ea-97e5-02b96561c977.png)

     * Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu yang ada pada app.component.html ![file](https://user-images.githubusercontent.com/62317026/79302452-9ee46e00-7f16-11ea-94d3-a5d433cbe886.png)

8. Membuat Dialog Konfirmasi Hapus Data, membuat dialog ini dapat dilakukan dengan cara berikut ini :

     * Pertama, membuat komponen dialog-konfirmasi menggunakan perintah. ![file](https://user-images.githubusercontent.com/62317026/79303128-575ee180-7f18-11ea-84d0-480e9e92e440.png)

     * Setelah itu, Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts ![file](https://user-images.githubusercontent.com/62317026/79303574-6abe7c80-7f19-11ea-9601-b88dbd3069c9.png)

     * Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog. ![file](https://user-images.githubusercontent.com/62317026/79304230-069cb800-7f1b-11ea-82d6-3f457eecea93.png)