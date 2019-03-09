## Sekedar Perkenalan

Dalam skala paling sederhana Slim hanya berperan sebagai operator yang menerima request `ServerRequestInterface` dari Browser Client serta mengirimkan response `ResponseInterface` pada pengguna dengan menggunakan aturan eksekusi pada Middleware yang didaftarkan. Pada bagian ini kita akan belajar cara menggunakan template slimstart ini secara sederhana.

Pada tutorial resmi slim dijelaskan cara penggunaan slim menggunakan composer untuk mengunduh pustaka dan fungsi-fungsi yang diperlukan. Namun untuk tutorial ini untuk memudahkan pemula, pada tutorial ini fungsi tersebut semua telah tersedia di direktori vendor, sedangkan cara penggunaan composer nantinya akan dijelaskan pada bagian lain.

Langkah paling mudah untuk menggunakan slimstart ini adalah:

- Clone / download repository utama ini
- Letakkan hasil clone pada direktori htdocs dan rename direktori menjadi `slimstart`
- Panggil URL `localhost/slimstart` melalui browser

Hasilnya browser akan menampilkan halaman 404 (page not found) sebagaimana di bawah ini:

![404 page not found](https://raw.githubusercontent.com/kaqfa/slimstart/master/tutorial/images/page_404.png)

Halaman 404 (page not found) muncul karena kita belum membuat fungsi untuk menampilkan halaman tampilan awal. Ini merupakan salah satu perbedaan slim dengan PHP native, *by default* slim memastikan aplikasi aman dari eksplorasi hacker dengan membuat default halaman 404 ketika fungsi yang diperlukan tidak tersedia, sebaliknya PHP native akan menampilkan directory index by default jika kita tidak melakukan konfigurasi.

Penambahan fungsi untuk meng-handle alamat default agar aplikasi tidak menampilkan halaman 404 lagi dapat dilakukan pada file `index.php`. Buka file tersebut kemudian tambahkan koding berikut di antara `$app = new \Slim\App();` dan `$app->run();`:

```
// ...

$app->get('/', function (Request $request, Response $response, array $args) {
    $response->getBody()->write("<H1>Selamat datang di pemrograman web dengan Slim</H1>");
    return $response;
});

// ...
```

Kemudian gunakan kembali browser untuk membuka URL `localhost/slimstart`. Koding yang benar akan menghasilkan tampilan halaman selamat datang sebagaimana gambar di bawah ini.

![slim helloworld](https://raw.githubusercontent.com/kaqfa/slimstart/master/tutorial/images/helloworld.png)

### Struktur File dan Direktori

Struktur awal file dan direktori slimstart ini adalah sebagai berikut:

```
slimstart
|- composer.json
|- composer.lock
|- index.php
|- .htaccess
|- / tutorial
   |- intro.md
   |- / images
|- / vendor
   |- autoload.php
   |- / / / banyak folder lain
```

1. **composer.json** dan **composer.lock** merupakan file yang digunakan oleh composer untuk mendefinisikan pustaka yang diperlukan oleh aplikasi. Kita akan membahas lebih lanjut ini nantinya.
2. **index.php** file yang secara default dipanggil oleh server ketika kita tidak menspesifikkan nama file pada URL, oleh karena itu semua fungsi inisialisasi aplikasi kita letakkan di file ini.
3. **.htaccess** file ini hidden by default dan merupakan file konfigurasi untuk server apache. Pada seluruh tutorial ini kita tidak akan menyentuh file ini, biarkan saja apa adanya, tapi jangan sampai ketinggalan karena nanti aplikasi tidak akan berjalan sesuai yang kita inginkan.
4. **/ tutorial** ini merupakan folder / direktori pelengkap tutorial
5. **/ vendor** folder penting yang berisi pustaka dan file yang dibutuhkan oleh slim dan untuk keperluan tutorial kita. Isi dari folder ini akan di-generate secara otomatis dari composer.

### index.php

Sebelumnya kita telah mengubah file `index.php`, sehingga saat ini ketika file tersebut dibuka akan berisikan koding berikut:

```
<?php
require './vendor/autoload.php';

use \Psr\Http\Message\ServerRequestInterface as Request;
use \Psr\Http\Message\ResponseInterface as Response;

$app = new \Slim\App();

$app->get('/', function (Request $request, Response $response, array $args) {
    $response->getBody()->write("<H1>Selamat datang di pemrograman web dengan Slim</H1>");
    return $response;
});

$app->get('/', function (Request $request, Response $response, array $args) {
    $response->getBody()->write("<H1>Selamat datang di pemrograman web dengan Slim</H1>");
    return $response;
});

$app->get('/hello/{name}', function (Request $request, Response $response, array $args) {
    $name = $args['name'];
    $response->getBody()->write("<H1>Hello, $name</H1>");
    return $response;
});

$app->run();
```

Baris pertama pada file index.php digunakan untuk load load semua library yang ada pada vendor. Saat ini kita hanya perlu memahami bahwa baris tersebut wajib dipanggil, namun jika ingin mempelajari lebih lanjut tentang mekanisme autoloading kita dapat membacanya pada [artikel ini](https://medium.com/koding-kala-weekend/autoloading-di-php-dan-implementasinya-menggunakan-psr-4-3005dd7a09e6).

Baris selanjutnya adalah pemanggilan `ServerRequestInterface` dan `ResponseInterface` dengan menggunakan perintah `use`. Perintah ini semacam perintah `import` pada Java dan penggunaannya sedikit berbeda dari perintah `include` dan `require` pada PHP. Penjelasan lebih lanjut tentang perbedaan tersebut akan dibahas pada bab selanjutnya.

Kemudian untuk  menginisialisasi Slim\App dan menyimpannya pada variabel, kita menggunakan perintah `$app = new \Slim\App();`. Hasil dari inisialisasi ini nantinya akan digunakan pada seluruh aplikasi, sehingga ini merupakan langkah wajib sebelum menggunakan Slim.

Deklarasikan router dengan menggunakan perintah routing Slim.
Panggil fungsi run() dari Slim.
Semua router harus dipanggil setelah inisialisasi Slim\App dan sebelum pemanggilan fungsi run().

Pada tahap inisialisasi Slim\App kita juga dapat menambahkan konfigurasi tertentu seperti penampilan pesan kesalahan dan variabel konfigurasi yang akan digunakan pada seluruh aplikasi. Format penambahan konfigurasi adalah sebagai berikut:

```
// ... 
$configuration = [
    'settings' => [
        'displayErrorDetails' => true,
    ],
];

$c = new \Slim\Container($configuration);

$app = new \Slim\App($c);
// ...
```