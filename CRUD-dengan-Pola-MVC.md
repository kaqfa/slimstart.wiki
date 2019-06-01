Hasil akhir dari tutorial ini bisa dilihat pada branch [mvc_crud](https://github.com/kaqfa/slimstart/tree/mvc_crud)

Buat menu tambahan pada SBAdmin dengan menambahkan kode berikut pada file template `_nav.php`

```
<li class="nav-item">
  <a class="nav-link" href="<?=$baseUrl?>/city">
    <i class="fas fa-fw fa-building"></i>
    <span>Data Kota</span></a>
</li>
```

Selanjutnya tambahkan router untuk menampilkan list kota sebagaimana yang tercantum pada menu Data Kota

```
$app->get('/city', 'App\Controllers\CityController:index')->add($auth);
```

Pada router tersebut kita memanggil method `index` pada class Controller `CityController`, maka langkah selanjutnya adalah membuat class Controller tersebut pada file `app\src\CityController.php`. Adapun isi dari controller tersebut adalah sebagai berikut:

```
<?php

namespace App\Controllers;

final class CityController{
    private $tpl;

    public function __construct($tpl){
        $this->tpl = $tpl;
    }

    public function index($request, $response, $args){
        echo "<h3>List Data Kota<h3>";
    }
}
```

Class `CityController` yang telah kita buat tersebut harus ditambahkan dulu pada dependency pada bagian Factory Controller. Tambahkan kode berikut pada `dependencies.php`:

```
$container['App\Controllers\CityController'] = function ($c) {
    return new App\Controllers\CityController(
		$c->get('tpl')
    );
};
```

Setelah semua persiapan selesai, jalankan aplikasi pada web browser dan klik menu **Data Kota** yang telah dibuat. Alternatif lain kita juga bisa langsung memanggilnya melalui URL `http://localhost/slimstart/city`.

Langkah selanjutnya, untuk terkoneksi dengan basis data kita harus membuat model yang berinteraksi dengan tabel City dan tabel Country. Buat file baru pada `app/src/Models/City.php` dan tambahkan koding berikut:

```
<?php

namespace App\Models;
use App\Models\Model as Model;

class City extends Model{

    public function getCities($condition=null, $params=null){
        $sql = 'select * from city join country on (city.country_id = country.country_id)';
        if ($condition !== null){
            $sql .= ' where '.$condition;
        }

        return $this->getQuery($sql, $params);
    }
}
```

Model `City` yang telah kita buat harus ditambahkan pada konstruktor di class `CityController` untuk dapat digunakan di dalam class tersebut. Selanjutnya, ubah konstruktor `CityController` dan juga method `index` pada class tersebut menjadi seperti di bawah ini:

```
final class CityController{
    private $tpl;
    private $city;

    public function __construct($tpl, $cityModel){
        $this->tpl = $tpl;
        $this->city = $cityModel;
    }

    public function index($request, $response, $args){
        $data['cities'] = $this->city->getCities();
        return $this->tpl->render($response, 'city-list.php', $data);
    }
}
```

Karena kita telah mengubah class `CityController`, kita perlu menambahkan deklarasi Model dan mengubah deklarasi Kontroller di `dependecies.php` pada bagian Factory Model dan Factory Controller sebagaimana kode di bawah ini.

```
# -----------------------------------------------------------------------------
# Factories Models
# -----------------------------------------------------------------------------

// ...

$container['App\Models\City'] = function ($c) {
    return new App\Models\City(
        $c->get('pdo')
    );
};
```

Jangan lupa untuk mengubah deklarasi factory controller pada file yang sama:

```
$container['App\Controllers\CityController'] = function ($c) {
    return new App\Controllers\CityController(
		$c->get('tpl'), $c->get('App\Models\City')
    );
};
```

Langkah terakhir untuk menampilkan data kota dalam bentuk tabel adalah membuat tampilan yang sesuai. Buatlah file baru pada `templates/city-list.php` kemudian isikan dengan kode berikut:

```
<?php
include "_header.php";
include "_nav.php";
?>

<div class="container-fluid">
  <ol class="breadcrumb">
    <li class="breadcrumb-item">
      City
    </li>
  </ol>

  <h1>List Kota</h1>
  <hr>
  
  <a href="<?=$baseUrl?>/city/add" class="btn btn-primary">Tambah Data Kota</a>
  <br><br>

  <?php if (isset($_SESSION['msg'])) : ?>
  <div class="alert alert-success alert-dismissible fade show" role="success">
    <?=$_SESSION['msg']?>  
    <button type="button" class="close" data-dismiss="alert" aria-label="Close">
      <span aria-hidden="true">&times;</span>
    </button>
  </div>
  <?php unset($_SESSION['msg']); endif; ?>

  <table class="table table-bordered table-striped">
      <tr>
          <th>No.</th>
          <th>Kota</th>
          <th>Negara</th>
          <th>Aksi</th>
      </tr>
      <?php $no = 1; foreach($cities as $city): ?>
      <tr>
          <td><?=$no++?></td>
          <td><?=$city['city']?></td>
          <td><?=$city['country']?></td>
          <td>
            <a href="<?=$baseUrl?>/city/edit/<?=$city['city_id']?>">[Edit]</a>
            <a href="<?=$baseUrl?>/city/del/<?=$city['city_id']?>">[Del]</a>
          </td>
      </tr>
      <?php endforeach; ?>
  </table>

</div>

<?php
include "_footer.php";
```

Setelah selesai, jangan lupa untuk refresh browser dengan posisi URL pada `http://localhost/slimstart/city` untuk melihat perubahan tampilan list data kota.

Selanjutnya, kita akan langsung melengkapi operasi CRUD pada model, controller, router, dan view (template). Lengkapi kode pada class model `app/src/Models/City.php` menjadi seperti di bawah ini:

```
class City extends Model{

    public function getCities($condition=null, $params=null){
        $sql = 'select * from city join country on (city.country_id = country.country_id)';
        if ($condition !== null){
            $sql .= ' where '.$condition;
        }

        return $this->getQuery($sql, $params);
    }

    public function getCityById($id){
        $sql = 'select * from city join country on (city.country_id = country.country_id) 
                where city_id = ?';
        return $this->getSingleQuery($sql, array($id));
    }

    public function getCountries($condition=null, $params=null){
        $sql = 'select * from country';
        if($condition !== null){
            $sql .= ' where '.$condition;
        }

        return $this->getQuery($sql, $params);
    }

    public function insertCity($city, $country_id){
        $sql = 'insert into city values (null, ?, ?, now())';
        return $this->writeQuery($sql, array($city, $country_id));
    }

    public function updateCity($city_id, $data = array()){
        $sql = 'update city set city = ?, country_id = ? where city_id = ?';
        $params = array($data['city'], $data['country_id'], $city_id);
        return $this->writeQuery($sql, $params);
    }

    public function delCity($city_id){
        $sql = 'delete from city where city_id = ?';
        return $this->writeQuery($sql, array($city_id));
    }
}
```

Ubah juga kode pada file `app/src/Controllers/CityController.php` menjadi seperti di bawah ini:

```
final class CityController{
    private $tpl;
    private $city;

    public function __construct($tpl, $cityModel){
        $this->tpl = $tpl;
        $this->city = $cityModel;
    }

    public function index($request, $response, $args){
        $data['cities'] = $this->city->getCities();
        return $this->tpl->render($response, 'city-list.php', $data);
    }

    public function getAdd($request, $response, $args){
        $data['countries'] = $this->city->getCountries();
        return $this->tpl->render($response, 'city-form.php', $data);
    }

    public function postAdd($request, $response, $args){
        $post = $request->getParsedBody();
        $this->city->insertCity($post['city'], $post['country_id']);

        $_SESSION['msg'] = 'Kota '.$post['city'].' berhasil ditambahkan.';
        return $response->withRedirect($request->getUri()->getBasePath().'/city');
    }

    public function getEdit($request, $response, $args){
        $data['countries'] = $this->city->getCountries();
        $data['city'] = $this->city->getCityById($args['city_id']);
        return $this->tpl->render($response, 'city-form.php', $data);
    }

    public function postEdit($request, $response, $args){
        $post = $request->getParsedBody();
        $edit_data = array('city' => $post['city'], 'country_id' => $post['country_id']);
        $this->city->updateCity($args['city_id'], $edit_data);

        $_SESSION['msg'] = 'Kota '.$post['city'].' berhasil diedit.';
        return $response->withRedirect($request->getUri()->getBasePath().'/city');
    }

    public function getDel($request, $response, $args){
        $this->city->delCity($args['city_id']);
        $_SESSION['msg'] = 'Kota berhasil dihapus.';
        return $response->withRedirect($request->getUri()->getBasePath().'/city');
    }
}
```

Agar dapat berjalan dengan baik, kita perlu melengkapi kode pada `router.php` juga dengan menambahkan router pada semua operasi City dengan menambahkan kode di bawah ini:

```
$app->get('/city', 'App\Controllers\CityController:index')->add($auth);
$app->get('/city/add', 'App\Controllers\CityController:getAdd')->add($auth);
$app->post('/city/add', 'App\Controllers\CityController:postAdd')->add($auth);
$app->get('/city/edit/{city_id}', 'App\Controllers\CityController:getEdit')->add($auth);
$app->post('/city/edit/{city_id}', 'App\Controllers\CityController:postEdit')->add($auth);
$app->get('/city/del/{city_id}', 'App\Controllers\CityController:getDel')->add($auth);
```

Terakhir, kita sudah memiliki template untuk menampilkan list data kota, sehingga kita masih butuh satu lagi template untuk form data kota. Buat file template baru `templates/city-form.php` dan isikan kode di bawah ini:

```
<?php
include "_header.php";
include "_nav.php";
?>

<div class="container-fluid">
  <ol class="breadcrumb">
    <li class="breadcrumb-item">
        <a href="<?=$baseUrl?>/city">Kota</a> 
    </li>
    <li class="breadcrumb-item">
      <?php if(@$city): ?>
      Edit Kota
      <?php else: ?>
      Tambah Kota
      <?php endif; ?>
    </li>
  </ol>

  <form action="" method="post">
  <table style="width: 90%;">
    <tr>
        <th style="width: 200px;">Nama Kota</th>
        <td>
            <input type="text" name="city" value="<?=@$city['city']?>" class="form-control">
        </td>
    </tr>
    <tr>
        <th>Negara</th>
        <td>
            <select name="country_id" id="" class="form-control">
                <?php foreach ($countries as $data) :?>
                <option value="<?=$data['country_id']?>" 
                    <?php if ($data['country_id'] == @$city['country_id']){ echo "selected";} ?>>
                    <?=$data['country']?>
                </option>
                <?php endforeach; ?>
            </select>
        </td>
    </tr>
    <tr>
        <th>&nbsp;</th>
        <td>
            <input type="submit" value="Simpan Data" class="btn btn-primary">
        </td>
    </tr>
  </table>
  </form>
</div>

<?php
include "_footer.php";
```