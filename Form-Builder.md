our framework has a form class that can use to set the form type between `modal` or `tabs`, `page` so you can convert a form to multi-steps with just the backend method


## Page

you can use the form on views when you make it a `page` like

```php
public function form(): FormComponent
{
   return FormComponent::make('page');
}
```

after that use this command to generate your views

```bash
php artisan vilt:views
```

it will generate 3 views for use on the `Resources/views`, you can custom it as you like.

## Tabs

to build a tabs form you need to use the `Tabs` class with `Form` class on the resource like

```php
public  function form(): FormComponent
{
    return FormComponent::make('tabs')->tabs([
        Tab::make('basic')->label(__('Basic')),
        Tab::make('media')->label(__('Media')),
        Tab::make('amenities')->label(__('Amenities')),
        Tab::make('units')->edit(false)->label(__('Units')),
    ])->label(__('Create Property'))->get();
}
```

and to add the row on the selected tab it's easy to set `->tab()` to the name of the tab

## From Components

we are using rows on every resource we build to manage the form builder and we have a lot of methods and types for these rows

## Row Methods

all of the components accept some methods like

```php
->label(string), 
->placeholder(string), 
->hint(string), 
->tab(string),
->default(static),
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

this class works with vue `ViltText.vue`

## Textarea

you can use `Textarea::class` to build a Textarea input like this

```php
Textarea::make('name');
```

this class works with vue `ViltTextArea.vue`

## Rich

you can use `Rich::class` to build a rich text input like this

```php
Rich::make('name');
```

this class works with vue `ViltRich.vue`


## Number

you can use `Number::class` to build a number input like this

```php
Number::make('name');
```

this class works with vue `ViltNumber.vue`

it's accepted more methods

```php
->min(int),
->max(int),
->step(int)
```

## Tel

you can use `Tel::class` to build a phone input like this

```php
Tel::make('name');
```

this class works with vue `ViltTel.vue`

## Email

you can use `Email::class` to build an email input like this

```php
Email::make('name');
```

this class works with vue `ViltEmail.vue`

## Toggle

you can use `Toggle::class` to build a bool input like this

```php
Toggle::make('name');
```

this class works with vue `ViltSwitch.vue`

## Color

you can use `Color::class` to build a color input like this

```php
Color::make('name');
```

this class works with vue `ViltColor.vue`

## Date

you can use `Date::class` to build a date input like this

```php
Date::make('name');
```

this class works with vue `ViltDate.vue`


## DateTime

you can use `DateTime::class` to build a DateTime input like this

```php
DateTime::make('name');
```

this class works with vue `ViltDateTime.vue`


## Time

you can use `Time::class` to build a time input like this

```php
Time::make('name');
```

this class works with vue `ViltTime.vue`

## Select

you can use `Select::class` to build a select input like this

```php
Select::make('name');
```

this class works with vue `ViltSelect.vue`

it has some more methods for setting options

```php
->options(array) //you can use Options::class to add new options or array ["name"=>"", "id"=>""]
->trackByName(string)
->trackById(string)
->multi(bool)
```

## HasOne

you can use `HasOne::class` to build a select input like this

```php
HasOne::make('name');
```

this class works with vue `ViltHasOne.vue`

it has some more methods for setting options

```php
->options(array) //you can use Options::class to add new options or array ["name"=>"", "id"=>""]
->trackByName(string)
->trackById(string)
->relation(string)
->model(Model::class)
```

you can use `->add()` to make a simple CRUD with a button after the input and when you add new one it will appended to the select input.


## Relation

you can use `Relation::class` to build a select input like this

```php
Relation::make('name');
```

this class works with vue `ViltRelation.vue`

it has some more methods for setting options

```php
->options(array) //you can use Options::class to add new options or array ["name"=>"", "id"=>""]
->trackByName(string)
->trackById(string)
->relation(string)
->model(Model::class)
```

## Repeater

you can use `Repeater::class` to build a repeater input like this

```php
Repeater::make('name');
```

this class works with vue `ViltRepeater.vue`

it has some more methods for setting options

```php
->options(array) // it must has row like Text::make(), Select::make()
```

## Schema

you can use `Schema::class` to build a JSON input like this

```php
Schema::make('name');
```

this class works with vue `ViltSchema.vue`

it has some more methods for setting options

```php
->options(array) // it must has row like Text::make(), Select::make()
```

## Media

you can use `Media::class` to build a file input like this

```php
Media::make('name');
```

this class works with vue `ViltMedia.vue`

it has some more methods for setting options

```php
->max(int)
->multi(bool)
->type(string) // 'image', 'file'
```

you can use a media lib on update "1.0.14" by use this method

```php
->type('lib')
```

I will gave you access to media lib and you can select any image [working on single image only for now], or get image for URL as option



