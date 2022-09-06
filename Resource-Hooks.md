the resource class has a lot of hooks to handle the data on every method.

## Index Hooks

```php
    public function beforeIndex(Request $request): Request
    {
        return $request;
    }
```

```php
    public function beforeIndexQuery($query, Request $request, array $rows): void
    {
        //
    }
```

```php
    public function beforeIndexQueryAPI($query, Request $request,array $rows): void
    {
        //
    }
```

```php
public function afterIndexQuery($query, Request $request, array $rows): void
    {
        //
    }
```

```php
public function afterIndexQueryAPI($query, Request $request, array $rows): void
    {
        //
    }
```

```php
    public function beforeIndexAPI(Request $request): Request
    {
        return $request;
    }
```

```php
public function afterIndex(LengthAwarePaginator $data,Request $request): void
    {
        //
    }
```

```php
public function afterIndexAPI(LengthAwarePaginator $data,Request $request): void
    {
        //
    }
```
## Store Hooks


## Show Hooks

## Update Hooks

## Destroy Hooks

## Bulk Hooks

## Export Hooks

## Import Hooks
