we are using rows on every resource we build to manage the form builder and we have a lot of methods and types for these rows

## Text

you can use `Text::class` to build a text input like this

```php
Text::make('name');
```

it will accept some methods like

```php
->label(string), 
->placeholder(string), 
->hint(string), 
->tab(string),
->validation(array), // ["created"=> "", "update"=> ""]
->searchable(bool), 
->sortable(bool), 
->over(bool),
->required(bool), 
->unique(bool)
->list(bool)
->create(bool)
->edit(bool)
```


