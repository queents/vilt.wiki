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

you can use `Text::class` to build a text input like this

```php
Text::make('name');
```

this class working with vue `ViltText.vue`

## Number

you can use `Number::class` to build a number input like this

```php
Number::make('name');
```

this class working with vue `ViltNumber.vue`

it's accept more methods

```php
->min(int),
->max(int),
->step(int)
```

## Tel

you can use `Tel::class` to build a phone input like this

```php
Number::make('name');
```

this class working with vue `ViltNumber.vue`

## Toggle

you can use `Toggle::class` to build a bool input like this

```php
Toggle::make('name');
```

this class working with vue `ViltSwitch.vue`

## Color

you can use `Color::class` to build a bool input like this

```php
Color::make('name');
```

this class working with vue `ViltColor.vue`

## Date

you can use `Date::class` to build a bool input like this

```php
Date::make('name');
```

this class working with vue `ViltDate.vue`


## DateTime

you can use `DateTime::class` to build a bool input like this

```php
DateTime::make('name');
```

this class working with vue `ViltDateTime.vue`


## Time

you can use `Time::class` to build a bool input like this

```php
Time::make('name');
```

this class working with vue `ViltTime.vue`
