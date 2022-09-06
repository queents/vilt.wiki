
every resource has a lot of actions, this action can be `url` or `route`, or `modal` that's mean you can send a direct request by just clicking an action button or opening a modal to send data to the backend on the selected route.

## Using

to create a new action inside your resource class you can use this command

```php
php artisan vilt:action
```

It will ask you to input action name and the resource class name and the module name and it will generate an action class for you like this

```php
class CustomModal extends Modals
{
    public function setup(): void
    {
        $this->name("custom");
        $this->label(__('Custom'));
        $this->rows([
           Text::make('name')
        ]);
        $this->buttons([
           Action::make('save')->label(__('Save'))->icon('bx bxs-save')->action('custom.save')
        ]);
    }
}
```

set your data and define the action class on `ResourceName/Components.php` trait like this

```php
public function components(): array {
  return [
     Component::make(CustomModal::class)->modal()
  ];
} 
```

you will get a modal inside your resource