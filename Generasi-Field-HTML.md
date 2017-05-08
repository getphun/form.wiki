Begitu view memanggil perintah `$this->form->field(['name'])`, maka secara interal modul `form` akan memanggail view dari `[gate]/form/[field-type].phtml` dan mengirimkan informasi field ke view tersebut. Begitu html digenerasi, nilai html tersebut akan dikembalikan kepemanggil method `->form->field`.

Developer harus memastikan semua type yang terdaftar di konfigurasi harus memiliki view. Contohnya, developer harus membuatkan file dengan nama `text.phtml` di folder `./theme/[gate]/form/` agar generasi HTMl bisa berhasil.

File field akan dicari di `./theme/site/form/` untuk semua request dari gate `site`, dan akan mencari di folder `./theme/admin/form/` untuk semua request dari gate `admin`.

Semua nilai properti field form akan dikirim ke view sehingga developer bisa menggenerasi form field html dengan bebas. Jika membutuhkan penambahan informasi yang akan dikirim ke view, sebaiknya tambahkan di [konfigurasi form](Konfigurasi#form).

Sebagai contoh, dengan konfigurasi seperti di bawah:

```php
return [
    'name' => 'Phun',
    ...
    'form' => [
        'login' => [
            'name' => [
                'type' => 'text',
                'label' => 'Username',
                'other_data' => 'Something',
                'rules' => [
                    'required' => true
                ]
            ],
            'password' => [
                'type' => 'password',
                'label' => 'Password',
                'rules' => [
                    'required' => true
                ]
            ]
        ]
    ]
];
```

Dan dengan bentuk kontroller site seperti di bawah:

```php
...
    public function editAction(){
        
        if(false === ($form = $this->form->validate('login')))
            return $this->respond('user/login');
    }
...
```

Dengan bentuk view file `user/login.phtml` seperti di bawah:

```phtml
<!-- ./theme/site/form/user/login.phtml -->
<?= $this->form->field('name'); ?>
<?= $this->form->field('password'); ?>
```

Maka kita akan membutuhkan 2 file template, yaitu template `text.phtml` untuk Username, dan `password.phtml` untuk kolom Password. Kedua file ini disimpan di `./theme/site/form/text.phtml` dan `./theme/site/form/password.phtml`.

Bentuk view untuk `text.phtml` adalah sebagai berikut:

```phtml
<!-- ./theme/site/form/text.phtml -->
<div>
    <input type="<?= $type ?>"
           placeholder="<?= $label ?>"
           name="<?= $name ?>"
           value="<?= $value ?>"
           data-other="<?= $other_data ?>">
</div>
```

Sementara view untuk `password.phtml` adalah sebagai berikut:

```phtml
<!-- ./theme/site/form/password.phtml -->
<div>
    <input type="password"
           placeholder="<?= $label ?>"
           name="<?= $name ?>">
</div>
```

Perhatikan bahwa view `text` memiliki tambahan properti `other_data`, dan data tersebut kemudian bisa diambil dari view. Sementara data tersebut tidak tersedia di view password.