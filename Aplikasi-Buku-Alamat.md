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

     * Tambahkan CSS pada file app.component.css dengan kode : 