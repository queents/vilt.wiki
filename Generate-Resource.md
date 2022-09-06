Our framework has a generator to generate complete resources with very easy commands you just build your schema and the command will create a complete CRUD operation and APIs for you.

## Create Migration

first, make a migration like

```bash
php artisan make:migration create_customer_table
```

after you fill migration with your schema run migration

```bash
php artisan migrate
```

## Generate Command

now it's time for building the resource just run this command with the table name

```bash
php artisan vilt:resource
```

it will ask you to input the table name and the module you like to put the resource on it, and this command will generate a model from the table and create a resource for you


## Files

the generator will generate 6 files for you

1- Model File will be generated inside your module folder `Entities`

2- Resource File will be generated inside your `Vilt/Resources` Folder

3- Resource Folder will be generated inside your `Vilt/Resources` Folder

4- Traits Folder will be generated inside your `Vilt/Resources/ResourceName` Folder

5- 2 Traits will be generated inside your `Traits` folder `Translations` and `Components`

## Use Import & Export

our resource class support import & export using `Laravel-Excel` package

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

to disable import or export on any resource just use

```php
 public ?bool $import = false;
```

```php
 public ?bool $export = false;
```
## Resource API

to active API for any resource just make 

```php
 public ?bool $api = true
```

and you will get a full API CRUD on /api path

## Resource Hooks

the resource class has a lot of hooks to handle the data on every method.

## Index Hooks

```php
public function beforeIndex(Request $request): Request
{
    return $request;
}
```

```php
public function beforeIndexQuery($query, Request $request, array $rows): void {}
```

```php
public function beforeIndexQueryAPI($query, Request $request,array $rows): void {}
```

```php
public function afterIndexQuery($query, Request $request, array $rows): void {}
```

```php
public function afterIndexQueryAPI($query, Request $request, array $rows): void {}
```

```php
public function beforeIndexAPI(Request $request): Request 
{
   return $request;
}
```

```php
public function afterIndex(LengthAwarePaginator $data,Request $request): void {}
```

```php
public function afterIndexAPI(LengthAwarePaginator $data,Request $request): void {}
```

## Store Hooks
```php
public function beforeStore(Request $request): Request
{
   return $request;
}
```

```php
public function beforeStoreAPI(Request $request): Request
{
   return $request;
}
```

```php
public function afterStore(Request $request, $record): void {}
```

```php
public function afterStoreAPI(Request $request, $record): void {}
```

## Show Hooks

```php
public function beforeShow(Request $request, $record)
{
   return $record;
}
```

```php
public function beforeShowQuery($query, Request $request, array $rows): void {}
```

```php
public function beforeShowQueryAPI($query, Request $request,array $rows): void {}
```

```php
public function afterShowQuery($record, Request $request, array $rows): void {}
```

```php
public function afterShowQueryAPI($record, Request $request, array $rows): void {}
```

```php
public function beforeShowAPI(Request $request, $record)
{
   return $record;
}
```

```php
public function afterShow(Request $request, $record): void {}
```

```php
public function afterShowAPI(Request $request, $record): void {}
```

## Update Hooks

```php
public function beforeUpdate(Request $request, $record): Request
{
   return $request;
}
```

```php
public function beforeUpdateAPI(Request $request, $record): Request
{
   return $request;
}
```

```php
public function afterUpdate(Request $request, $record): void {}
```

```php
public function afterUpdateAPI(Request $request, $record): void {}
```

## Destroy Hooks

```php
public function afterDestroy(Request $request, $id): void {}
```

```php
public function beforeDestroy(Request $request, $record): Request
{
   return $request;
}
```

## Bulk Hooks

```php
public function beforeBulk(Request $request): Request
{
   return $request;
}
```

```php
public function afterBulk(Request $request): void {}
```

## Export Hooks

```php
public function beforeExport(Request $request, $record): Request
{
   return $request;
}
```

```php
public function afterExport(Request $request, $record): void {}
```

## Import Hooks

```php
public function beforeImport(Request $request, $record): Request
{
   return $request;
}
```

```php
public function afterImport(Request $request, $record): void {}
```

