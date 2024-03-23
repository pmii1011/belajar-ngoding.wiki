# **Apa itu PHP?**

PHP, yang merupakan singkatan dari **Hypertext Preprocessor**, adalah bahasa pemrograman **open source** yang banyak digunakan untuk pengembangan web. Artinya, PHP gratis untuk diunduh dan digunakan oleh siapa saja, dan kodenya tersedia untuk umum untuk dilihat dan dimodifikasi.

PHP adalah bahasa **server-side scripting**, yang berarti kode PHP dijalankan di server web sebelum konten dikirim ke browser pengguna. Ini berbeda dengan bahasa seperti JavaScript, yang dijalankan di browser pengguna.

PHP digunakan untuk membuat berbagai macam aplikasi web, termasuk:

- **Situs web dinamis:** PHP dapat digunakan untuk membuat situs web yang menampilkan konten yang berbeda kepada pengguna yang berbeda, berdasarkan faktor-faktor seperti preferensi pengguna atau informasi login.
- **Aplikasi web interaktif:** PHP dapat digunakan untuk membuat aplikasi web yang memungkinkan pengguna untuk berinteraksi dengan data, seperti formulir pendaftaran, keranjang belanja, dan forum online.
- **Sistem manajemen konten (CMS):** Banyak CMS populer, seperti WordPress, dibangun menggunakan PHP.

## Dasar Pemrograman PHP

Berikut adalah beberapa dasar pemrograman PHP dan contohnya:

### **1. Variabel dan Tipe Data**

- Variabel digunakan untuk menyimpan data.
- Variabel diawali dengan tanda `$`.
- PHP memiliki beberapa tipe data, seperti `integer`, `string`, `boolean`, dan `array`.

**Contoh:**

```php
$nama = "Bard"; // Tipe data string
$umur = 1; // Tipe data integer
$isMale = true; // Tipe data boolean
$hobi = ["Membaca", "Menulis", "Coding"]; // Tipe data array
```

### **2. Operator**

- Operator digunakan untuk melakukan operasi matematika dan logika.
- Contoh operator: `+`, `-`, `*`, `/`, `==`, `!=`, `&&`, dan `||`.

**Contoh:**

```php
$hasil = 10 + 5; // Penjumlahan
$selisih = 10 - 5; // Pengurangan
$perkalian = 10 * 5; // Perkalian
$pembagian = 10 / 5; // Pembagian

$apakahSama = 10 == 5; // Perbandingan sama dengan
$apakahBerbeda = 10 != 5; // Perbandingan tidak sama dengan

$and = true && false; // Operator AND
$or = true || false; // Operator OR
```

### **3. Kontrol Percabangan**

- Kontrol percabangan digunakan untuk menentukan alur program.
- Pernyataan `if`, `else`, dan `switch` digunakan untuk kontrol percabangan.

**Contoh:**

```php
$nilai = 10;

if ($nilai >= 8) {
  echo "Nilai Anda A";
} elseif ($nilai >= 6) {
  echo "Nilai Anda B";
} else {
  echo "Nilai Anda C";
}
```

```php
$hari = "Senin";

switch ($hari) {
  case "Senin":
    echo "Hari ini Senin";
    break;
  case "Selasa":
    echo "Hari ini Selasa";
    break;
  default:
    echo "Hari ini bukan Senin atau Selasa";
}
```

### **4. Perulangan**

- Perulangan digunakan untuk mengulang kode beberapa kali.
- Pernyataan `for`, `while`, dan `do while` digunakan untuk perulangan.

**Contoh:**

```php
for ($i = 0; $i < 5; $i++) {
  echo "Hello World! ($i) <br>";
}
```

```php
$i = 0;

while ($i < 5) {
  echo "Hello World! ($i) <br>";
  $i++;
}
```

```php
$i = 0;

do {
  echo "Hello World! ($i) <br>";
  $i++;
} while ($i < 5);
```

### **5. Array**

- Array digunakan untuk menyimpan kumpulan data.
- Array dapat diakses dengan menggunakan indeks.

**Contoh:**

```php
$mahasiswa = ["Bard", "John Doe", "Jane Doe"];

echo $mahasiswa[0]; // Mencetak "Bard"
```

### **6. Database**

- PHP dapat digunakan untuk terhubung ke database.
- Database digunakan untuk menyimpan data secara permanen.

**Contoh:**

```php
$servername = "localhost";
$username = "root";
$password = "";
$dbname = "myDB";

// Create connection
$conn = new mysqli($servername, $username, $password, $dbname);

// Check connection
if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}

// SQL query
$sql = "SELECT * FROM users";

// Get result
$result = $conn->query($sql);

// Close connection
$conn->close();

// Iterate over results
while ($row = $result->fetch_assoc()) {
  echo $row["name"] . " - " . $row["email"] . "<br>";
}
```

### **7. Formulir**

- Formulir digunakan untuk mengumpulkan data dari pengguna.
- PHP dapat digunakan untuk memproses data formulir.

**Contoh:**

```html
<form action="process.php" method="post">
  <input type="text" name="nama" placeholder="Masukkan nama" />
  <input type="email" name="email" placeholder="Masukkan email" />
  <input type="submit" value="Kirim" />
</form>
```

**Contoh:**

```php
<?php

// Get data from form
$nama = $_POST["nama"];
$email = $_POST["email"];

// Process data
// ...

// Save data to database
// ...

// Redirect to success page
// ...

?>
```

## Cara Menjalankan File PHP di XAMPP

### **Persiapan:**

1. **Pastikan XAMPP Berjalan:** Pastikan XAMPP sudah terinstal dan berjalan di komputer Anda. Anda dapat memverifikasinya dengan membuka **XAMPP Control Panel**. Modul Apache dan MySQL harus dalam keadaan aktif (biasanya ditandai dengan tombol hijau).
2. **Temukan File PHP Anda:** Simpan file PHP Anda dengan ekstensi `.php` di dalam folder di direktori instalasi XAMPP Anda. Direktori root dokumen default untuk XAMPP adalah `C:\xampp\htdocs` pada sistem Windows.

### **Menjalankan Script:**

1. **Buka Peramban Web Anda:** Buka peramban web pilihan Anda.
2. **Akses File di Bilah Alamat:** Di bilah alamat, ketik `http://localhost/nama_file_anda.php` (ganti `nama_file_anda.php` dengan nama file PHP script Anda).

- **Contoh:** Jika file Anda bernama `tes.php` dan terletak di direktori root dokumen default (`C:\xampp\htdocs`), Anda akan memasukkan `http://localhost/tes.php` di bilah alamat.

3. **Tekan Enter:** Tekan Enter pada keyboard Anda.

### **Penjelasan:**

- Dengan memasukkan `http://localhost/` di bilah alamat, Anda memberitahu peramban untuk mengakses situs web default yang dihosting oleh server Apache XAMPP.
- Jalur tambahan (`/nama_file_anda.php`) menentukan file PHP spesifik yang ingin Anda jalankan.

### **Catatan Tambahan:**

- XAMPP secara otomatis menguraikan kode PHP saat Anda mengakses file dengan ekstensi `.php` melalui `localhost`.
- Anda dapat mengatur file proyek Anda di dalam subfolder di bawah direktori root. Sesuaikan saja jalurnya di bilah alamat sesuai dengan itu (contohnya, `http://localhost/proyek_saya/nama_file_anda.php`).
- Jika Anda menemukan kesalahan, periksa kembali sintaks kode Anda dan pastikan jalur file sudah benar. Anda juga dapat melihat pesan error di konsol developer peramban Anda untuk troubleshoot.

## Menghubungkan PHP dengan MySQL di XAMPP

### **1. Persiapan:**

- Pastikan XAMPP sudah terinstal di komputer Anda.
- Jalankan XAMPP dan pastikan Apache dan MySQL sudah aktif.
- Buat database MySQL baru di phpMyAdmin.
- Catat nama database, username, dan password yang Anda gunakan.

### **2. Membuat File Koneksi:**

- Buat file baru dengan nama `koneksi.php` di folder project Anda.
- Masukkan kode berikut:

```php
<?php

$servername = "localhost";
$username = "root";
$password = "";
$dbname = "nama_database_anda";

// Create connection
$conn = new mysqli($servername, $username, $password, $dbname);

// Check connection
if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}

?>
```

### **3. Contoh Penggunaan Koneksi:**

- Buat file baru dengan nama `contoh.php` di folder project Anda.
- Masukkan kode berikut:

```php
<?php

include "koneksi.php";

// Membangun query untuk select data
$sql = "SELECT * FROM tabel_anda";

// Mengambil hasil query
$result = $conn->query($sql);

// Mengecek hasil query
if ($result->num_rows > 0) {
  // Menampilkan data dalam bentuk tabel
  echo "<table> <tr><th>Nama</th><th>Email</th></tr>";
  while ($row = $result->fetch_assoc()) {
    echo "<tr> <td>" . $row["nama"] . "</td> <td>" . $row["email"] . "</td> </tr>";
  }
  echo "</table>";
} else {
  echo "Tidak ada data ditemukan";
}

$conn->close();

?>
```

### **4. Menjalankan Script:**

- Buka browser web Anda dan akses file `contoh.php`.

**Catatan:**

- Ganti `nama_database_anda`, `username`, dan `password` dengan konfigurasi database Anda.
- Anda dapat memodifikasi kode contoh untuk melakukan operasi CRUD (Create, Read, Update, Delete) pada database.

**Permasalahan Umum:**

- Pastikan Anda telah mengaktifkan ekstensi mysqli di PHP.ini.
- Periksa kembali konfigurasi database Anda (nama database, username, dan password).
- Pastikan file `koneksi.php` dan `contoh.php` berada di folder yang sama.

**Solusi:**

- Buka file php.ini dan cari baris `extension=mysqli.dll`. Pastikan baris tersebut tidak dikomentari.
- Periksa kembali konfigurasi database Anda di phpMyAdmin.
- Pindahkan file `koneksi.php` dan `contoh.php` ke folder yang sama.

## Contoh CRUD PHP

**CRUD** adalah singkatan dari **Create, Read, Update, Delete** yang merupakan operasi dasar untuk pengelolaan data dalam aplikasi web. Berikut contoh implementasi CRUD menggunakan PHP dan database MySQL:

### **1. Koneksi Database:**

```php
<?php

$servername = "localhost";
$username = "root";
$password = "";
$dbname = "my_database";

// Create connection
$conn = new mysqli($servername, $username, $password, $dbname);

// Check connection
if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}

?>
```

### **2. Create (Membuat Data Baru):**

```php
<?php

// Mendapatkan data dari formulir
$nama = $_POST['nama'];
$email = $_POST['email'];

// Membangun query untuk insert data
$sql = "INSERT INTO users (nama, email) VALUES ('$nama', '$email')";

// Mengeksekusi query
if ($conn->query($sql) === TRUE) {
  echo "Data berhasil dibuat!";
} else {
  echo "Error: " . $sql . "<br>" . $conn->error;
}

$conn->close();

?>
```

### **3. Read (Menampilkan Data):**

```php
<?php

// Membangun query untuk select data
$sql = "SELECT * FROM users";

// Mengambil hasil query
$result = $conn->query($sql);

// Mengecek hasil query
if ($result->num_rows > 0) {
  // Menampilkan data dalam bentuk tabel
  echo "<table> <tr><th>Nama</th><th>Email</th></tr>";
  while ($row = $result->fetch_assoc()) {
    echo "<tr> <td>" . $row["nama"] . "</td> <td>" . $row["email"] . "</td> </tr>";
  }
  echo "</table>";
} else {
  echo "Tidak ada data ditemukan";
}

$conn->close();

?>
```

### **4. Update (Mengubah Data):**

```php
<?php

// Mendapatkan data dari formulir edit
$id = $_POST['id'];
$nama = $_POST['nama'];
$email = $_POST['email'];

// Membangun query untuk update data
$sql = "UPDATE users SET nama='$nama', email='$email' WHERE id=$id";

// Mengeksekusi query
if ($conn->query($sql) === TRUE) {
  echo "Data berhasil diubah!";
} else {
  echo "Error: " . $sql . "<br>" . $conn->error;
}

$conn->close();

?>
```

### **5. Delete (Menghapus Data):**

```php
<?php

// Mendapatkan ID data yang akan dihapus
$id = $_GET['id'];

// Membangun query untuk delete data
$sql = "DELETE FROM users WHERE id=$id";

// Mengeksekusi query
if ($conn->query($sql) === TRUE) {
  echo "Data berhasil dihapus!";
} else {
  echo "Error: " . $sql . "<br>" . $conn->error;
}

$conn->close();

?>
```

**Link belajar PHP: https://www.w3schools.com/php/**

## **Sumber belajar:**

- [https://www.petanikode.com/tutorial-php-mysql/](https://www.petanikode.com/tutorial-php-mysql/)
- [https://www.codepolitan.com/tutorial-membuat-crud-php-dengan-mysql-59897c72d8470/](https://www.codepolitan.com/tutorial-membuat-crud-php-dengan-mysql-59897c72d8470/)
- [https://www.malasngoding.com/membuat-crud-dengan-php-dan-mysqli-input-data/](https://www.malasngoding.com/membuat-crud-dengan-php-dan-mysqli-input-data/)
