you can add more translations to your app by using `langs(){}` method on the `Resource` class

## Using

```php
public function langs(){
    return [
        Lang::make('users.sidebar')->label(__('User'))
    ];
}
```

it will pass the `users.sidebar` to the vuejs inside `this.$attrs.data.trans` array

<hr>

## Use in provider

you can use the `Lang::class` direct on the provider by using `VILT::class` like

```php
VILT::registerTranslation(Lang::make('users.sidebar')->label(__('User')));
```