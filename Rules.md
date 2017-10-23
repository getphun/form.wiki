Modul ini datang dengan beberapa validator yang siap digunakan. Beberap form validation terbuild-in adalah:

1. [alnumdash](#alnumdash)
1. [callback](#callback)
1. [date](#date)
1. [email](#email)
1. [length](#length)
1. [numeric](#numeric)
1. [regex](#regex)
1. [required](#required)
1. [unique](#unique)
1. [url](#url)

## alnumdash

Validator yang memastikan data yang user submit hanya berisi karakter `a-z, A-Z, 0-9, -`. Validator ini hanya menerima nilai `true`.

```php
...
'rules' => [
    'alnumdash' => true
]
...
```

## callback

Validator yang menggunakan class/method lain untuk memvalidasi data yang user submit. Callback diharapkan menggunakan static method dan mengembalikan nilai true atau false.

```php
...
'rules' => [
    'callback' => 'Module\\Validator\\Test::action'
]
...
```

## date

Validator yang memvalidasi bahwa data yang user submit adalah date dengan format yang ditentukan

```php
...
'rules' => [
    'date' => 'Y-m-d'
]
...
```

## email

Validator yang memvalidasi bahwa data yang user submit adalah valid email address

```php
...
'rules' => [
    'email' => true
]
...
```

## length

Validator yang memastikan jumlah karakter yang user submit berada di range yang ditentukan. Hanya salah satu properti yang harus ada.

```php
...
'rules' => [
    'length' => [
        'min' => 2,
        'max' => 5
    ]
]
...
```

## numeric

Validator yang memastikan nilai yang user submit adalah integer. Jika rule ini bernilai `true` maka hanya type data integer yang di check. Validator ini juga menerima option `max` dan `min` yang juga mengecek nilai data.

```php
...
'rules' => [
    'numeric' => [
        'min' => 2,
        'max' => 5
    ]
]
...
'rules' => [
    'numerica' => true
]
...
```

## regex

Validator yang mengecek jika nilai yang user submit sesuai dengan regular expression yang disediakan. Pastikan mengikutkan delimiter.

```php
...
'rules' => [
    'regex' => '!^a.+z$!'
]
...
```

## required

Validator yang mengecek bahwa field tersebut tersubmit dan memiliki nilai yang bukan falsy.

```php
...
'rules' => [
    'required' => true
]
...
```

## unique

Memastikan bahwa data yang user submit belum terdaftar di tabel atau jika sudah ada, maka data tersebut harus adalah miliki baris yang sedang diedit.

```php
...
'rules' => [
    'unique' => [
        'model' => 'Core\\Model\\User',
        'field' => 'name'
    ]
]
...
'rules' => [
    'unique' => [
        'model' => 'Core\\Model\\User',
        'field' => 'name',
        'self'  => [
            'service' => 'user',
            'field'   => 'id',
            'comparer'=> 'id'
        ]
    ]
]
...
'rules' => [
    'unique' => [
        'model' => 'Core\\Model\\User',
        'field' => 'name',
        'self'  => [
            'uri'   => 'user',
            'field' => 'id'
        ]
    ]
]
```

Ada tiga bentuk untuk mendefinisikan rule ini.

Cara pertama memastikan data yang user submit tidak terdaftar di tabel `user` kolom `name`.

Cara kedua memastikan data yang user submit tidak terdaftar di table `user` kolom `name` kecuali nilai properti sesuai dengan `id(->$comparer)` baris yang ada di tabel tersebut sama dengan nilai service `$this->user->id(->$service->$field)`. Cara ini cocok untuk memastikan user yang sedang login masih bisa mengupdate data account nya.

Cara ketika memastikan data yang user submit tidak terdaftar di tabel `user` kolom `name` kecuali nilai `id` baris yang ada di tabel tersebut sama dengan nilai `$this->param->id`.

## url

Validator untuk memastikan data yang user submit ada valid URL.

```php
...
'rules' => [
    'url' => true
]
...
```