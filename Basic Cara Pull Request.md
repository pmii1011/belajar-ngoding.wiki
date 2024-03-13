# Cara Pull Request

## Fork Repositori
Pertama, fork (gandakan) repositori asli ke akun GitHub Anda. Ini akan membuat salinan repositori dalam akun Anda sehingga Anda dapat bekerja di sana tanpa mempengaruhi repositori asli.

## Klon Repositori ke Komputer Lokal
Klon repositori yang sudah di-fork ke komputer lokal Anda menggunakan perintah `git clone`. Ini akan membuat salinan repositori ke komputer Anda sehingga Anda dapat melakukan perubahan pada kode.

## Buat Cabang Baru
Sebelum membuat perubahan, buatlah cabang baru dalam repositori Anda. Ini memastikan bahwa perubahan Anda tidak langsung mempengaruhi cabang utama. Anda dapat menggunakan perintah `git checkout -b namacabang` untuk membuat dan beralih ke cabang baru.

## Buat dan Lakukan Perubahan
Buat perubahan yang ingin Anda usulkan dalam cabang tersebut. Anda dapat mengedit, menambahkan, atau menghapus kode sesuai kebutuhan.

## Commit Perubahan
Lakukan commit perubahan Anda ke dalam cabang baru. Gunakan perintah git add untuk menambahkan file yang telah diubah, dan kemudian perintah `git commit -m "Pesan commit"` untuk melakukan commit.

## Push Cabang ke GitHub
Setelah Anda melakukan commit, push cabang Anda ke akun GitHub Anda menggunakan perintah `git push origin namacabang`.

## Buat Pull Request
Buka repositori asli di GitHub dan buka cabang yang baru Anda buat. Di sana Anda akan melihat opsi "Compare & pull request". Klik tombol ini untuk memulai pembuatan Pull Request.

## Isi Informasi PR
Isi informasi tentang Pull Request Anda. Berikan judul yang deskriptif dan jika diperlukan, jelaskan perubahan yang Anda lakukan. Anda juga dapat menambahkan komentar lebih lanjut atau petunjuk pengujian.

## Mengirim Pull Request
Setelah Anda mengisi informasi, klik tombol "Create Pull Request". Permintaan Anda akan diajukan ke pemilik repositori asli untuk ditinjau.