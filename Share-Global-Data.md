you can share global data to show on any view inside inertia by using this helper

## Usage

just inside your module provider use this helper

```php
VILT::registerShareData(Share::make('name')->data(array));
```