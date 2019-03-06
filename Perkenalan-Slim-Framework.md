## Sekedar Perkenalan

Dalam skala paling sederhana Slim hanya berperan sebagai operator yang menerima request `ServerRequestInterface` dari Browser Client serta mengirimkan response `ResponseInterface` pada pengguna dengan menggunakan aturan eksekusi pada Middleware yang didaftarkan. Pada bagian ini kita akan belajar cara menggunakan template slimstart ini secara sederhana.

Pada tutorial resmi slim dijelaskan cara penggunaan slim menggunakan composer untuk mengunduh pustaka dan fungsi-fungsi yang diperlukan. Namun untuk tutorial ini untuk memudahkan pemula, pada tutorial ini fungsi tersebut semua telah tersedia di direktori vendor, sedangkan cara penggunaan composer nantinya akan dijelaskan pada bagian lain.

Langkah paling mudah untuk menggunakan slimstart ini adalah:

- Clone / download repository utama ini
- Letakkan hasil clone pada direktori htdocs dan rename direktori menjadi `slimstart`
- Panggil URL `localhost/slimstart` melalui browser

Hasilnya browser akan menampilkan halaman 404 (page not found) sebagaimana di bawah ini:

![404 page not found](https://i.stack.imgur.com/At3Vj.png)

Pertama kali adalah me-load semua library yang ada pada vendor.
Selanjutnya inisialisasi Slim\App dan disimpan pada variabel.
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