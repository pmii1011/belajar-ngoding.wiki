# **Apa itu PHP**

PHP, yang merupakan singkatan dari **Hypertext Preprocessor**, adalah bahasa pemrograman **open source** yang banyak digunakan untuk pengembangan web. Artinya, PHP gratis untuk diunduh dan digunakan oleh siapa saja, dan kodenya tersedia untuk umum untuk dilihat dan dimodifikasi.

PHP adalah bahasa **server-side scripting**, yang berarti kode PHP dijalankan di server web sebelum konten dikirim ke browser pengguna. Ini berbeda dengan bahasa seperti JavaScript, yang dijalankan di browser pengguna.

PHP digunakan untuk membuat berbagai macam aplikasi web, termasuk:

- **Situs web dinamis:** PHP dapat digunakan untuk membuat situs web yang menampilkan konten yang berbeda kepada pengguna yang berbeda, berdasarkan faktor-faktor seperti preferensi pengguna atau informasi login.
- **Aplikasi web interaktif:** PHP dapat digunakan untuk membuat aplikasi web yang memungkinkan pengguna untuk berinteraksi dengan data, seperti formulir pendaftaran, keranjang belanja, dan forum online.
- **Sistem manajemen konten (CMS):** Banyak CMS populer, seperti WordPress, dibangun menggunakan PHP.

#

## **Dasar Pemrograman PHP**

Berikut adalah beberapa dasar pemrograman PHP dan contohnya:

**1. Variabel dan Tipe Data**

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

**2. Operator**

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

**3. Kontrol Percabangan**

- Kontrol percabangan digunakan untuk menentukan alur program.
- Pernyataan `if`, `else`, dan `switch` digunakan untuk kontrol percabangan.

**Contoh:**

```php
$nilai = 10;

if ($nilai >= 8) {
  echo "Nilai Anda A";
} else {
  echo "Nilai Anda B";
}
```

**4. Perulangan**

- Perulangan digunakan untuk mengulang kode beberapa kali.
- Pernyataan `for`, `while`, dan `do while` digunakan untuk perulangan.

**Contoh:**

```php
for ($i = 0; $i < 5; $i++) {
  echo "Hello World! ($i) <br>";
}
```

**5. Array**

- Array digunakan untuk menyimpan kumpulan data.
- Array dapat diakses dengan menggunakan indeks.

**Contoh:**

```php
$mahasiswa = ["Bard", "John Doe", "Jane Doe"];

echo $mahasiswa[0]; // Mencetak "Bard"
```

**6. Database**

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

**7. Formulir**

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

## Contoh CRUD PHP

**CRUD** adalah singkatan dari **Create, Read, Update, Delete** yang merupakan operasi dasar untuk pengelolaan data dalam aplikasi web. Berikut contoh implementasi CRUD menggunakan PHP dan database MySQL:

**1. Koneksi Database:**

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

**2. Create (Membuat Data Baru):**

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

**3. Read (Menampilkan Data):**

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

**4. Update (Mengubah Data):**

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

**5. Delete (Menghapus Data):**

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
