our resource class support import & export using `Laravel-Excel` package

## usage

first please install [laravel-excel](https://laravel-excel.com/)

```bash
composer require maatwebsite/excel -W
```

after that go to the `Modules\Base\Config` and do like this

```php
return [
    'excel_import' => true,
    'excel_export' => true
];
```