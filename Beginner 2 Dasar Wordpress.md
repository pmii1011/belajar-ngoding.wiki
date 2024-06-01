# Dasar Wordpress

## Pengenalan WordPress
![Logo Wordpress](https://s.w.org/style/images/about/WordPress-logotype-standard.png)
 - **Apa itu WordPress?**

   WordPress adalah platform CMS (Content Management System) yang memungkinkan pengguna untuk membuat dan mengelola situs web dengan mudah tanpa memerlukan pengetahuan pemrograman yang mendalam.

 - **Keuntungan menggunakan WordPress**
   
   WordPress sangat populer karena beberapa faktor, diantaranya:
   - mudah digunakan
   - fleksibel
   - memiliki berbagai tema dan plugin
   - memiliki komunitas yang besar dan berpengalaman
   - SEO friendly, memudahkan dalam pencarian
   - dapat digunakan pada skala besar
   - terjamin keamanannya
   - gratis dan open source
   - mendukung multibahasa
   - responsif dan mobile-friendly
   - integrasi layanan pihak ketiga

 - **Perbedaan antara WordPress.com dan WordPress.org**
   
   WordPress.com adalah platform hosting yang menyediakan layanan WordPress secara instan, sementara WordPress.org adalah situs di mana Anda bisa mengunduh perangkat lunak WordPress untuk diinstal di server web Anda sendiri.

   ![Wordpress.com vs Wordpress.org](https://verpex.com/assets/uploads/images/blog/WordPress.com-vs-WordPress.org.jpg?v=1665484236)

 - **Sejarah singkat WordPress**
   
   WordPress pertama kali dirilis pada tahun 2003 oleh Matt Mullenweg dan Mike Little sebagai platform untuk blogging. Sejak itu, WordPress telah berkembang menjadi salah satu CMS paling populer di dunia.

## Instalasi XAMPP
Untuk menginstal WordPress, Anda memerlukan web server (seperti Apache atau Nginx), PHP, MySQL, dan akses FTP untuk mengelola file di server. Untuk menjalankan WordPress di local dan secara offline, Anda bisa menginstall XAMPP yang sudah menyediakan Apache sebagai web server, PHP, MySQL dan FTP sekaligus dalam satu instalasi sehingga dapat memudahkan dalam proses pembuatan website.

Berikut beberapa langkah instalasi XAMPP :
### Download dan Install XAMPP
 - Download XAMPP versi 7.4.29 secara gratis melalui [link berikut](https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/7.4.29/xampp-windows-x64-7.4.29-0-VC15-installer.exe/download)
 - Setelah berhasil di download, lakukan instalasi menggunakan file yang telah di download
 - Jika terdapat error pada instalasi seperti gambar berikut ![Error Instalasi 1](https://webhostmu.com/media/image-19.png.webp) atau seperti ini ![Error Instalasi 2](https://webhostmu.com/media/image-20.png.webp) maka abaikan saja dan pilih Yes/Ok

### Proses Instalasi
 - Kemudian Anda akan melihat tampilan selamat datang pada instalasi, pilih Next ![Tampilan Instalasi XAMPP 1](https://webhostmu.com/media/image-21.png.webp)
 - Lalu Anda akan melihat daftar komponen yang akan diinstal, pilih semua lalu Next ![Tampilan Instalasi XAMPP 2](https://webhostmu.com/media/image-22.png.webp)
 - Kemudian pilih folder instalasi, pastikan folder yang akan digunakan memiliki ruang kosong yang cukup ![Tampilan Instalasi XAMPP 3](https://webhostmu.com/media/image-23.png.webp)
 - Lalu pilih bahasa yang akan digunakan ![Tampilan Instalasi XAMPP 4](https://webhostmu.com/media/image-24.png.webp)
 - Tunggu proses instalasi selanjutnya sampai dengan selesai ![Tampilan Instalasi XAMPP 5](https://webhostmu.com/media/image-26.png.webp)
 - Setelah selesai proses instalasi, buka aplikasi XAMPP ![Tampilan Aplikasi XAMPP](https://webhostmu.com/media/image-28.png.webp)

### Jalankan XAMPP
 - Jalankan Apache dan MySQL dengan mengeklik tombol Start, pastikan layanan berhasil berjalan ![Tamplian Menjalankan XAMPP](https://webhostmu.com/media/image-29.png)
 - Cek layanan localhost pada browser, pastikan layanan dapat menampilkan isi direktori ![Tampilan localhost](https://webhostmu.com/media/image-30.png)

## Instalasi WordPress
### Download dan Ekstrak Wordpress
 - Download WordPress secara gratis melalui [link berikut](https://id.wordpress.org/latest-id_ID.zip)
 - Setelah berhasil di download, ekstrak ke dalam folder instalasi dan subfolder \htdocs, misalkan `C:\xampp\htdocs`, ubah foldernya sesuai dengan nama website yang akan dibuat ![Tampilan folder htdocs](https://www.wpbeginner.com/wp-content/uploads/2020/07/renamewpfolder.png)

### Membuat Database Baru di phpMyAdmin
 - Buka control panel XAMPP, pastikan Apache dan MySQL sudah berjalan ![Tampilan Control Panel XAMPP](https://niagaspace.sgp1.digitaloceanspaces.com/blog/wp-content/uploads/2022/03/10085915/aktifkan-xampp.jpg)
 - Pilih Admin pada MySQL, lalu browser akan mengarahkan Anda ke halaman phpMyAdmin ![Tampilan phpMyAdmin](https://niagaspace.sgp1.digitaloceanspaces.com/blog/wp-content/uploads/2022/03/10090053/tampilan-phpmyadmin-1024x624.jpg)
 - Pada halaman utama, pilih menu Databases. Kemudian isikan nama database, sesuaikan dengan nama website untuk memudahkan, lalu klik Create ![Tampilan Create Database phpMyAdmin](https://niagaspace.sgp1.digitaloceanspaces.com/blog/wp-content/uploads/2022/03/10085920/buat-database-percobaan.jpg)

### Melakukan Setup Konfigurasi
 - Buka browser dan arahkan ke alamat `localhost/{nama folder dalam htdocs}`, misalkan `localhost/percobaan`. Browser akan menampilkan halaman pilihan bahasa, pilih bahasa yang sesuai ![Tampilan Konfigurasi WordPress 1](https://www.wpbeginner.com/wp-content/uploads/2020/07/wpselectlanguage.png)
 - Akan muncul peringatan untuk melengkapi informasi databse terlebih dahulu, pilih Let's go ![Tampilan Konfigurasi WordPress 2](https://niagaspace.sgp1.digitaloceanspaces.com/blog/wp-content/uploads/2022/03/10090010/lets-go-konfigurasi-wordpress.jpg)
 - Isikan Nama Database menggunakan database yang dibuat sebelumnya, isi Username dengan `root` dan biarkan Password kosong. Lalu isi Database Host dengan `localhost` ![Tampilan Konfigurasi WordPress 3](https://www.wpbeginner.com/wp-content/uploads/2020/07/wpinstall-dbsettings.png)
 - Lalu jalankan instalasi dengan mengeklik `Run the Installation` ![Tampilan Konfigurasi WordPress 4](https://niagaspace.sgp1.digitaloceanspaces.com/blog/wp-content/uploads/2022/03/10090037/run-installation-wordpress.jpg)
 - Isi beberapa informasi dasar dari website yang akan dibangun, lalu pilih `Install WordPress` ![Tampilan Konfigurasi WordPress 5](https://niagaspace.sgp1.digitaloceanspaces.com/blog/wp-content/uploads/2022/03/10090022/masukkan-informasi-website-wordpress.jpg)
 - Tunggu proses instalasinya, jika berhasil pilih Log In untuk masuk ke dashboard ![Tampilan Konfigurasi WordPress 6](https://niagaspace.sgp1.digitaloceanspaces.com/blog/wp-content/uploads/2022/03/10085956/instalasi-wordpress-berhasil.jpg)

### Masuk ke Dashboard
 - Buka halaman login dan isikan Username beserta password yang dibuat sebelumnya ![Tampilan Login Wordpress](https://niagaspace.sgp1.digitaloceanspaces.com/blog/wp-content/uploads/2022/03/10090017/login-wordpress.jpg)
 - Tampilan dashboard akan terlihat seperti berikut ![Tampilan Dashboard WordPress](https://niagaspace.sgp1.digitaloceanspaces.com/blog/wp-content/uploads/2022/03/10090045/tampilan-dashboard-wordpress-1024x672.jpg) Buka tampilan website Anda dengan memilih menu bagian atas lalu `Visit Site` ![Tampilan menu Visit Site](https://niagaspace.sgp1.digitaloceanspaces.com/blog/wp-content/uploads/2022/03/10085910/akses-website-wordpress.jpg)
 - Selamat, website Anda sudah bisa tampil! ![Tampilan depan website WordPress](https://i0.wp.com/themes.svn.wordpress.org/twentytwentyfour/1.0/screenshot.png)

## Pengaturan Dasar
### Mengubah Pengaturan Dasar Situs

Di dalam dasbor admin, Anda dapat mengubah pengaturan dasar situs seperti judul situs, deskripsi, zona waktu, dll. Anda dapat mengaksesnya melalui menu Settings > General

![Halaman Pengaturan Umum](https://wordpress.org/documentation/files/2018/11/760px-options-general.png)

### Mengatur Permalink

Permalink adalah struktur URL untuk posting dan halaman di situs WordPress. Biasanya berbentuk seperti `http://localhost/percobaan/?p=23`, namun tentu saja link tersebut perlu diubah agar lebih deskriptif sehingga pengguna dapat mengetahui isinya hanya berdasarkan linknya saja. Anda dapat mengubahnya dari menu Settings > Permalink dari dasbor WordPress.

![Halaman Pengaturan Permalink](https://i2.wp.com/panduanim.com/wp-content/uploads/2016/02/Pilihan-permalink.png?w=914&quality=100&strip=all)


## Kesimpulan
 - **Rekapitulasi Materi**

   Dalam modul ini, Anda telah mempelajari dasar-dasar WordPress mulai dari pengenalan, instalasi XAMPP, instalasi WordPress, hingga pengaturan dasar.

 - **Pentingnya WordPress dalam Pembuatan Situs Web**

   WordPress adalah platform yang sangat populer dan kuat untuk membuat berbagai jenis situs web, termasuk blog, situs bisnis, situs e-commerce, dan lainnya. Dengan fitur-fitur yang lengkap dan dukungan komunitas yang besar, WordPress menjadi pilihan yang sangat baik bagi banyak pengguna.

 - **Langkah Selanjutnya**

   Setelah menyelesaikan modul ini, Anda diharapkan memiliki pemahaman yang kuat tentang cara membuat dan mengelola situs web menggunakan WordPress. Anda dapat terus mengembangkan keterampilan Anda dengan eksperimen sendiri, membaca dokumentasi resmi WordPress, atau mengikuti tutorial tambahan.

 - **Saran dan Pertanyaan**

   Jika Anda memiliki pertanyaan atau butuh bantuan lebih lanjut, jangan ragu untuk mencari bantuan dari komunitas WordPress atau menghubungi instruktur Anda. Jangan ragu untuk terlibat aktif dan terus belajar!

Dengan menyelesaikan modul ini, Anda sekarang memiliki dasar yang kuat untuk memulai perjalanan Anda dalam membangun situs web menggunakan WordPress. Selamat belajar dan semoga sukses!
