Service form bisa diakses dengan perintah `$this->form` dari kontroler. Service ini memiliki beberapa method yang bisa digunakan seperti di bawah:

1. [errorExists](#errorexists)
1. [field](#fieldname-optionsnull)
1. [getError](#geterrorname)
1. [getErrors](#geterrors)
1. [getForm](#getform)
1. [getObject](#getobject)
1. [setError](#seterrorname-error)
1. [setForm](#setformname)
1. [setObject](#setobjectobject)
1. [validate](#validateformnull-objectnull-methodpost)

## errorExists()

Check jika ada error pada validasi

```php
/**
 * @return boolean true jika ada, false jika tidak
 */
```

## field($name[, $options=null])

Menggenerasi HTML form field dan mengembalikan field HTML

```php
/**
 * @param string $name Nama field seperti yang didaftarkan pada konfigurasi form
 * @param string|array $options Daftar option khusus untuk field type select dan sejenisnya
 * @return string HTML field
 */
```

## getError($name)

Mengambil pesan error pada field $name

```php
/**
 * @param string $name Nama field yang ingin dicheck
 * @return string pesan error atau false jika tidak ada.
 */
```

## getErrors()

Mengambil semua error yang ada dalam format array field-error pari

```php
/**
 * @return array semua error atau false
 */
```

## getForm()

Mengambil nama form yang sebelumnya di-set

```php
/**
 * @return string nama form
 */
```

## getObject()

Mengembalikan object yang sebelumnya di-set

```php
/**
 * @return object $object atau false
 */
```

## setError($name, $error)

Set form error secara manual

```php
/**
 * @param string $name Nama field
 * @param string $error Pesan error
 */
```

## setForm($name)

Menset nama form untuk form validator ini. Perintah ini juga akan menset daftar field form

```php
/**
 * @param string $name Nama form
 */
```

## setObject($object)

Set form object. Tujuan set object adalah untuk menyetel preset value pada masing-masing form field.

```php
/**
 * @param object $object Object yang ingin di set
 */
```

## validate([$form=null[, $object=null[, $method='POST']]])

Mulai validasi form.

```php
/**
 * @param string $form Nama form yang ingin divalidasi,
 *    jika arg ini di set, maka method setForm akan di
 *    pangggil lagi secara internal
 * @param object $object Object yang akan digunakan
 *    untuk prest form. Akan memanggil setObject secara
 *    internal
 * @param string $method Type request method yang di
 *    proses.
 * @return object field-value pair data yang terkirim user
 *    atau boolean false jika ada field yang tidak berhasil
 *    divalidas
 */
```