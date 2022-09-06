our framework has a form class that can use to set the form type between `modal` or `tabs` so you can convert a form to multi-steps with just the backend method

## Tabs

to build a tabs form you need to use the `Tabs` class with `Form` class on the resource like

```php
public  function form()
{
    return Form::make('tabs')->tabs([
        Tab::make('basic')->label(__('Basic')),
        Tab::make('media')->label(__('Media')),
        Tab::make('amenities')->label(__('Amenities')),
        Tab::make('units')->edit(false)->label(__('Units')),
    ])->label(__('Create Property'))->get();
}
```

and to add the row on the selected tab it's easy to set `->tab()` to the name of the tab
