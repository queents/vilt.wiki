we are using rows on every resource we build to manage the form builder and we have a lot of methods and types for these rows

## Row Methods

all of the components accept some methods like

```php
->label(string), 
->placeholder(string), 
->hint(string), 
->tab(string),
->type(string), // Like password, color ..
->validation(array), // ["created"=> "", "update"=> ""]
->searchable(bool), 
->sortable(bool), 
->over(bool),
->required(bool), 
->disabled(bool),
->unique(bool)
->list(bool)
->create(bool)
->edit(bool)
```

## Text

you can use `Text::class` to build a text input like this, this class working with vue `ViltText.vue`

```php
Text::make('name');
```

## Number

you can use `Number::class` to build a text input like this, this class working with vue `ViltNumber.vue`

```php
Number::make('name');
```

it's accept more methods

```php
->min(int),
->max(int),
->step(int)
```


