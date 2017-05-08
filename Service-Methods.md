Service form bisa diakses dengan perintah `$this->form` dari kontroler. Service ini memiliki beberapa method yang bisa digunakan seperti di bawah:

## errorExists()

```php
/**
 * Check jika ada error pada validasi
 * @return boolean true jika ada, false jika tidak
 */
```

## field($name[, $options=null])

```php
/**
 * Menggenerasi HTML form field dan mengembalikan field HTML
 * @param string $name Nama field seperti yang didaftarkan pada konfigurasi form
 * @param string|array $options Daftar option khusus untuk field type select dan sejenisnya
 * @return string HTML field
 */
```

## getError($name)

```php
/**
 * Mengambil pesan error pada field $name
 * @param string $name Nama field yang ingin dicheck
 * @return string pesan error atau false jika tidak ada.
 */
```

## getErrors()

```php
/**
 * Mengambil semua error yang ada dalam format array field-error pari
 * @return array semua error atau false
 */
```

## getForm()

```php
/**
 * Mengambil nama form yang sebelumnya di-set
 * @return string nama form
 */
```

## getObject()

```php
/**
 * Mengembalikan object yang sebelumnya di-set
 * @return object $object atau false
 */
```

## setError($name, $error)

```php
/**
 * Set form error secara manual
 * @param string $name Nama field
 * @param string $error Pesan error
 */
```

## setForm($name)

```php
/**
 * Menset nama form untuk form validator ini.
 *    Perintah ini juga akan menset daftar field form
 * @param string $name Nama form
 */
```

## setObject($object)

```php
/**
 * Set form object. Tujuan set object adalah untuk menyetel preset
 *    value pada masing-masing form field.
 * @param object $object Object yang ingin di set
 */
```

## validate([$form=null[, $object=null]])

```php
/**
 * Mulai validasi form.
 * @param string $form Nama form yang ingin divalidasi,
 *    jika arg ini di set, maka method setForm akan di
 *    pangggil lagi secara internal
 * @param object $object Object yang akan digunakan
 *    untuk prest form. Akan memanggil setObject secara
 *    internal
 * @return object field-value pair data yang terkirim user
 *    atau boolean false jika ada field yang tidak berhasil
 *    divalidas
 */
```