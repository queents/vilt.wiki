we build a plugins system to make the framework scalable so you can build any new plugin in very easy way by using [Laravel Modules](https://nwidart.com/laravel-modules/v6/introduction)

## Create New Module

you create a new module just run this command

```bash
php artisan module:make Blog
```

it will generate a module for you inside `Modules` folder, you can now put your logic and full plugin options to it using our framework commands.

## Publish Package

to publish the package to the GitHub please change the composer.json inside your module and set the data to it to be like this

```json
{
    "name": "queents/generator-module",
    "description": "Generator Commands to Generate Resources, Pages, Actions, Widgets, Modals to VILT Framework",
    "type": "laravel-module",
    "license": "MIT",
    "keywords": [
        "laravel",
        "VILT",
        "generator",
        "resource",
        "page",
        "widget",
        "pages",
        "modal",
        "admin one",
        "vuejs",
        "ineriajs",
        "tailwind.css"
    ],
    "homepage": "https://www.queentechsolutions.net",
    "authors": [
        {
            "name": "Fady Mondy",
            "email": "info@3x1.io",
            "role": "Senior Fullstack Developer"
        }
    ],
    "require": {
        "joshbrw/laravel-module-installer": "^2.0",
        "nwidart/laravel-modules": "^9.0",
        "krlove/eloquent-model-generator": "^2.0",
        "doctrine/dbal": "^3.4"
    },
    "extra": {
        "laravel": {
            "providers": [],
            "aliases": {

            }
        }
    },
    "autoload": {
        "psr-4": {
            "Modules\\CustomGenerator\\": ""
        }
    }
}
```

after that upload your package to your GitHub, please make the end of the name to be `-module`

now go to the GitHub and create a release for the package and publish it on the packagist.com

