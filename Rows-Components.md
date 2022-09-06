we are using rows on every resource we build to manage the form builder and we have a lot of methods and types for these rows

## Rows Methods

let's know more about methods first

1. `label(string)` is the label of the row on the view you can use `__('string')` as a label for translations
2. `placeholder(string)` is the label for the placeholder of input
3. `sortable(bool)` the set if the row is sorting or not
4. `list(bool)` active the row on the table
5. `view(bool)` active the row on the view modal
6. `create(bool)` active the row on the create form
7. `edit(bool)` active the row on the edit form
8. `disabled(string)` make the filed not editable taks `create`, `edit`
9. `placeholder(string)` to add a placeholder to supported inputs
10. `default(static)` to set default data for any row
11. `over(bool)` use to inject a row into schema without save it direct to database
12. `validation(array)` use to set the validation for the row can be direct for store, update or array `["create" => "", "update" =>""]`
13. `searchable(bool)` use to set the row as a searchable row
14. `unique(bool)` use to set unique validation to the create and edit with auto skip
15. `url(bool)` use to convert the view and table row to be clickable URL
16. `required(bool)` use to make the current row required

that's the main method but we have some custom methods with a selected type of the row so let's speak about types

## Main Types

`text`, `number`, `password`, `color`, `money`

## Select

there is 5 types of select `select-value`, `select`, `hasOne`, `relation`

we use [multiselect vue3](https://github.com/SuadeLabs/vue3-multiselect) component for this it's returns an object for selected value and we use 4 methods for its `options(array)` it takes array of vars like `["first", "last"]` or

```php
[
    [
        "name" => "first"
        "id" => 1
    ],
    [
        "name" => "last"
        "id" => 2
    ]
]
```

EX:

```php
Row::make('options')->type('select')->options([
    [
        "name" => "first"
        "id" => 1
    ],
    [
        "name" => "last"
        "id" => 2
    ]
])->track_by_name('name')->track_by_id('id')->multi(true)
```


In this case, you must use 2 methods other `track_by_name(string)` and `track_by_id(string)` takes the name of the name prop and the id prop

and the last for this type you can use the method `multi(bool)` to select if it's multi-select or not

we are using this type as 2 more types `relation` & `hasOne` to build relations on the database

for `relation` and `hasOne` you must set a `model()` to the class of the model and `relation()` to the name of the relation to get the relation from API not load it on the same view

```php
    Row::make('customer_group_id')
        ->relation('customersGroup')
        ->validation("required|array")
        ->label(__('Customer Group'))
        ->type('hasOne')
        ->model(CustomersGroup::class)
        ->get(),
```

## Date

we are using [flatpacker](https://github.com/ankurk91/vue-flatpickr-component) as a date picker

EX:

```php
Row::make('start_date')->type('datetime')
```

```php
Row::make('start_date')->type('time')
```

```php
Row::make('start_date')->type('date')
```

## Toggle

we use [toggle](https://github.com/vueform/toggle) as a switch and bool and we add a `reactive(bool)` method to make the fields hide and show when the switch value change and you select the field reactive with by method `row(string)`

EX:

```php
Row::make('activated')->type('switch')
```

```php
Row::make('password')->type('password')->reactive(true)->row('activated')
```
## Repeater

now you can create a repeater in a very easy way just use the type of `repeater` like this

```php
Row::make('repeater')->type('repeater')->label('Repeater.php')->options([
    Row::make('title')->type('text')->get()
    Row::make('activated')->type('switch')->get()
])->get()
```

and you will get a read to add and remove repeater

## Schema

if you have a schema of inputs and you went to return it as a JSON you can use the `schema` type like this

```php
Row::make('schema')->type('schema')->label('Schema')->options([
    Row::make('title')->type('text')->get()
    Row::make('activated')->type('switch')->get()
])->get()
```

i will build a schema of inputs for you


## Media

thanks for [Laravel-medialibrary](https://spatie.be/docs/laravel-medialibrary/v10/introduction) because we use it to handle media upload and multi-upload you can easily use the type `image` to select and preview and upload an image or multi-image with the auto process and add the row and let the lib do everything for you, you can use it like

```php
Row::make('avatar')->label('Avatar')->type('image')->preview(true)->multi(true)->list(false)->get(),
```

you can add multimedia to the same input and we will handle it auto by media library you need to just add a new method for row `->multi(true)`

and to preview images when you upload it's very easy just use `->preview(true)` and it will handle the action auto

