### Most Simple Slim Hello World

```php
<?php
require './vendor/autoload.php';

$app = new \Slim\App();

$app->get('/', function ($request, $response, $args) {
    return $response->getBody()->write("<H1>Selamat datang di pemrograman web dengan Slim</H1>");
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

### Most Simple Route

Contoh routing minimalis

```php
<?php
// tanpa PSR Request & Response
$app->get("", function ($request, $response, $args) {
    return $response->getBody()->write("");
});

// dengan PSR Request & Response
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