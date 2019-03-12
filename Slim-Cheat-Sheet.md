## Dasar Aplikasi

### Most Simple Slim Hello World

```php
<?php
require './vendor/autoload.php';

$app = new \Slim\App();

$app->get('/', function ($request, $response, $args) {
    return $response->getBody()->write("<h1>Selamat datang, Slim</1>");
});
$app->run();
```

### Injecting Slim Config

Memasukkan setting konfigurasi (contoh konfigurasi untuk menampilkan error) pada Inisialisasi Slim

```php
<?php
// ...
$configuration = [
    'settings' => [
        'displayErrorDetails' => true,
    ],
];

$c = new \Slim\Container($configuration); // inisialisasi obyek konfigurasi

$app = new \Slim\App($c); // inisialisasi aplikasi slim
// ...
```

## Routing

Berbagai contoh koding untuk routing

### Most Simple Route

Contoh routing minimalis

```php
<?php
// tanpa PSR Request & Response
$app->get("", function ($request, $response, $args) {
    return $response->getBody()->write("");
});

// dengan mendefinisikan Request & Response yang digunakan
use \Psr\Http\Message\ServerRequestInterface as Request;
use \Psr\Http\Message\ResponseInterface as Response;

$app->get("", function (Request $request, Response $response, array $args) {
    return $response->getBody()->write("");
});
```

### Route dengan method lain

Contoh router dengan menggunakan method lainnya

```php
<?php
$app->post('/data', function ($request, $response, $args) {
    // Post new data using post method
});

$app->put('/data/{id}', function ($request, $response, $args) {
    // Update data identified by $args['id']
});

$app->delete('/data/{id}', function ($request, $response, $args) {
    // Delete data identified by $args['id']
});

$app->options('/data/{id}', function ($request, $response, $args) {
    // Return response headers
});

$app->patch('/data/{id}', function ($request, $response, $args) {
    // Apply changes to data identified by $args['id']
});
```
### Handling lebih dari satu Method

Membuat route yang dapat menerima beberapa variasi method yang dikirimkan request

```php
<?php
$app->any('/data', function ($request, $response, $args) {
    // Menerima semua method
    // Untuk mengecek method pengiriman request gunakan: $request->getMethod();
});

$app->map(['GET', 'POST'], '/data', function ($request, $response, $args) {
    // Menerima method POST dan GET
});
```

### Argumen pada Route

Berbagai cara untuk menambahkan argumen / parameter pada URL

```php
<?php
$app->get('/hello/{name}', function ($request, $response, $args) {
    echo "Hello, " . $args['name'];
});

// optional arguments
$app->get('/data[/{id}]', function ($request, $response, $args) {
    // menerima `/users` atau `/users/123`
});

// multiple optional arguments
$app->get('/news[/{year}[/{month}]]', function ($request, $response, $args) {
    // menerima `/news`, `/news/2016` atau `/news/2016/03`
});

// unlimited optional arguments
$app->get('/news[/{params:.*}]', function ($request, $response, $args) {
    // untuk mendapatkan semua parameter yang dikirimkan gunakan
    $params = explode('/', $args['params']);
});

// reqex argument
$app->get('/data/{id:[0-9]+}', function ($request, $response, $args) {
    // menentukan pola id dengan regular expression
});
```

### Route Naming

Untuk memudahkan ketika perlu menambahkan URL Route tertentu pada suatu bagian aplikasi

```php
<?php
$app->get('/hello/{name}', function ($request, $response, $args) {
    echo "Hello, " . $args['name'];
})->setName('hello');
```

## Arguments and Params Handling

### Arguments handling

Mendapatkan nilai yang dituliskan pada argumen URL dengan menggunakan parameter fungsi `$args` dan nama argumennya sebagaimana contoh di bawah ini

```php
<?php
$app->get('/hello/{name}', function ($request, $response, $args) {
    echo "Hello, " . $args['name'];
})->setName('hello');
```

Khusus untuk unlimited argument kita harus memisahkannya dulu dengan fungsi `explode()` kemudian mengaksesnya berdasarkan urutan argumen

```php
<?php
$app->get('/data[/{params:.*}]', function ($request, $response, $args) {
    $params = explode('/', $args['params']);

    // contoh request http://localhost/slimstart/data/fahri/3.9/01234567
    echo $params[1]; // akan mencetak 3.9
});
```

### URL Query Parameters

Parameter dengan query URL yang biasanya dapat diakses dengan variabel global `$_GET[]`

```php
<?php
$app->get('/params', function ($request, $response) {
    // get single parameter value
    $param = $request->getParam('key', 'default value if not found');

    // get all parameter values
    $params = $request->getQueryParams();
    var_dump($params);
});
```

### Post variable handling

```php
<?php
$app->get('/form-handling', function ($request, $response) {
    // get single post data
    $data = $request->getParam('key', 'default value if not found');
    var_dump($data);

    // get all post values
    $posts = $request->getParsedBody();
    var_dump($posts);
});
```













