Jika rules yang disediakan oleh modul ini tidak mencukupi, Anda bisa membuatkan form validation sendiri dan menambahkanya ke konfigurasi agar service form mengenali adanya custom validation dan tahu bagaimana cara menggunakannya.

Semua konfigurasi form validation ditambahkan ke konfigurasi dengan nama `form_validation->validator`.

Sebagai contoh, saya membutuhkan form validation yang menentukan jika data yang user input adalah salah satu dari data yang diperbolehkan.

Untuk tujuan ini, kita membutuhkan tambahan form valiation karena tidak ada konfigurasi yang cocok dengan kondisi seperti ini. Saya menyebut form validation ini dengan nama `inlist`, dan class yang menanganinya adalah `Core\Validation\Inlist` dengan method `test`.

Tambahkan informasi form validation ini ke file config.php, bisa konfigurasi aplikasi, atau bisa juga konfigurasi modul.

```php
// ./etc/config.php atau ./modules/[module]/config.php

return [
    'form_validation' => [
        'validator' => [
            'inlist' => [
                'message' => 'Field :field is not in acceptable list',
                'options' => [],
                'handler' => [
                    'class' => 'Core\\Validation\\Inlist',
                    'action'=> 'test'
                ]
            ]
        ]
    ]
];
```

Kemudian saya buatkan sebuah class baru dengan nama `Core\Validation\Inlist` di `modules/core/validation/Inlist.php` dengan isi seperti di bawah, pastikan class ini masuk ke dalam autoload class konfigurasi modul:

```php
<?php
/**
 */

namespace Core\Validation;

class Inlist {
    static function test($value, $args){
        return in_array($value, $args['acceptable']);
    }
}
```

Satu-satunya method yang dimiliki class ini hanya `test` yang bertugas mengecek jika data yang user input adalah salah satu dari data yang diperbolehkan.

Kemudian, pada form konfigurasi, kita bisa menggunakan konfigurasi seperti di bawah:

```php
<?php

return [
    'name' => 'Phun',
    ...
    'form' => [
        'form-name' => [
            'field-name' => [
                'type' => 'text',
                'label' => 'Field Name',
                'rules' => [
                    'inlinst' => [
                        'acceptable' => ['lorme', 'ipsum', 'sit', 'dolor']
                    ]
                ]
            ]
        ]
    ]
];
```

Begitu form di submit, dan data yang user masukan ke dolom kolom `field-name` bukan salah satu dari data yang diperbolehkan, maka `form->field('field-name')` akan menghasilkan pesan error `Field Field Name is not in acceptable list`.