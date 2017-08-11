Konfigurasi form disimpan di level aplikasi atau di modul. Pada bagian inti, ada dua konfigurasi untuk form, yang pertama adalah `form` yang berisi daftar semua form, form field, beserta rules, dan filters nya jika ada. Konfigurasi yang kedua adalah `form_validation` yang menyimpan informasi form validation yang dikenal oleh modul ini, konfigurasi ini juga menyimpan informasi semua filter yang dikenal. Pada konfigurasi `form_validation`-lah ditambahkan [custom validation](Custom-Rules) jika Anda ingin membuat form validation sendiri.

## Form

Konfigurasi form disimpan dengan nama `form` dan menyimpan informasi form beserta fields nya. Properti masing-masing field yang wajib adalah `type`, `label` dan `rules`. Dimana `type` menentukan view yang mana yang akan digunakan ketika akan menggenerasi view untuk field, label digunakan untuk html form field label dan placeholder ( jika ada ), dan `rules` digunakan untuk validasi field yang dikirim oleh user melalui `POST` request. Secara opsional, kolom filter juga bisa ditambahkan yang akan digunakan untuk proses data field sebelum menyerahkannya ke validator.

Contoh di bawah adalah konfigurasi form paling sederhana dengan nama form `search` dan dengan satu field dengan nama `query`:

```php
<?php
// ./etc/config.php

return [
    'name' => 'Phun',
    ....
    'form' => [
        'search' => [
            'query' => [
                'type' => 'search',
                'label' => 'Pencarian',
                'rules' => [
                    'required' => true,
                    'length' => [
                        'min' => 3,
                        'max' => 25
                    ]
                ],
                'filters' => [
                    'string' => true
                ]
            ]
        ]
    ]
];

```

Dengan ketentuan seperti di atas, maka form dengan nama `search` memiliki satu field dengan nama `query`. Field ini memiliki dua validator, yaitu `required` yang menentukan kalau kolom ini wajib, sementara rule yang kedua adalah `length` yang menentukan minimal dan maksimal karakter untuk field `query`. Field ini juga memiliki satu filter dengan nama `string` yang akan mengubah apapun input user menjadi string.

Daftar rules lainnya bisa dilihat di [Rules](Rules).

## Form Validation

Konfigurasi ini bernama `form_validation` dan menyimpan informasi semua validator dan filter yang dikenal modul `form`. Data yang tersimpan di konfigurasi ini adalah informasi pesan error, dan class handler yang bertugas memvalidasi input user.

Contoh sederhana isi konfigurasi ini adalah:

```php
<?php
// ./etc/config.php

return [
    'name' => 'Phun',
    ...
    'form_validation' => [
        'filter' => [
            'lowercase' => [
                'options' => [],
                'handler' => [
                    'class' => 'Form\\Library\\Filter',
                    'action'=> 'lowercase'
                ]
            ]
        ],
        'validator' => [
            'required' => [
                'message' => 'Field :field is required',
                'options' => [],
                'handler' => [
                    'class' => 'Form\\Library\\Validator',
                    'action'=> 'required'
                ]
            ]
        ]
    ]
];
```

Berdasarkan informasi di atas, maka kita mendaftarkan validator rules dengan nama `required` dan proses validasi akan ditangani oleh class `Form\Library\Validator` dengan static method `required`. Informasi yang dikirim ke hendler adalah nilai yang disubmit user melalui `POST` request dan nilai gabungan antara options `form_validation` dan nilai `required` dari konfigurasi `form`.

Di konfigurasi itu juga kita mendefinisikan satu filter dengan nama `lowercase`. Data yang user submit akan di proses oleh class `Form\Library\Filter` dengan static method `lowercase` sebelum data tersebut diserahkan kepada validator. Dan kemudian dikembalikan ke controller.

Untuk lebih jelasnya cara membuat custom rule, silahkan mengacu ke bagian [Custom Rules](Custom-Rules).