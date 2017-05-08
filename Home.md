Adalah service yang bertugas menyediakan layanan validasi form dan generasi form field html. Modul ini membutuhkan konfigurasi dengan nama `form` yang menyimpan informasi semua form aplikasi dan daftar field form beserta rules validator nya. Konfigurasi tersebut bisa disimpan di konfigurasi aplikasi atau di konfigurasi module.

1. [Konfigurasi](Konfigurasi])
1. [Generasi Field HTML] [.](Generasi-Field-HTML)
1. [Rules] [.](Rules)
   1. [Custom Rules] [.](Custom Rules)
1. [Service Methods](Service-Methods)

Contoh sederhana konfigurasi sebuah form adalah sebagai berikut:

```php
<?php

return [
    'form' => [

        'user-login' => [
            'name'      => [
                'type'      => 'text',
                'label'     => 'Username',
                'rules'     => [
                    'required'  => true,
                    'length'    => [
                        'min'       => 5,
                        'max'       => 25
                    ]
                ]
            ],

            'password' => [
                'type'      => 'password',
                'label'     => 'Password',
                'rules'     => [
                    'required'  => true
                ]
            ]
        ]

    ]
];
```

Pada contoh di atas, kita mendefinisikan satu form dengan nama `user-login`, form tersebut memiliki dua field yaitu `name` dan `password`. Field `name` miliki label `Username` dengan rule `required` untuk menentukan kalao kolom ini wajib terisi, dan `length` yang menentukan panjang maksimal, minimal kolom ini. Sementara field `password` hanya memiliki satu rule yaitu `required`.

Begitu form didefinisikan di konfigurasi aplikasi, form tersebut kemudian bisa digunakan di kontroler dengan memanggil service `form`.

```php
    public function loginAction(){
        
        $params = [];

        if( false === ( $form = $this->form->validate('user-login') ) )
            return $this->respond('user/login', $params);
        deb( $form );
    }
```

Ketika fungsi `validate` menghasilkan `false`, maka form tersebut memiliki error, atau data tidak ter-POST. Untuk itu tampilkan view `user/login`. Tapi jika method `validate` mengembalikan object, itu artinya semua data yang diPOST user valid, dan siap diproses.

Pada view, kita bisa memanggil perintah `$this->form->field('name')` untuk menggenerasi form field `name`.

```php
<form method="POST">
    <div>
        <?= $this->form->field('name'); ?>
    </div>
    <div>
        <?= $this->form->field('password'); ?>
    </div>
    <div><button>Login</button></div>
</form>
```