```bash
composer require queents/vilt
```
Now Install VILT

```bash
php artisan vilt:install
```

go to .env and add 

```env
THEME_MODULE=Ui
```

or 

```env
THEME_MODULE=Filamentui
```



as selected UI theme

than clear the cache

```bash
php artisan config:clear
```


run NPM or YARN to install and build assets

```bash
npm i & npm run build
```

OR

```bash
yarn & yarn build
```

if you select Filamentui please add


```bash
yarn add tippy.js firebase vue-spinner
```

```bash
yarn build
```

run migration 

```bash
php artisan migrate
```

Generate Username and Password for Dashboard

```bash
php artisan roles:install
```

when you try to access profile you may get an error because of `two_factor_confirmed_at` filed it's can fix by easy make a new migration and add it

```php
Schema::table('users', function (Blueprint $table) {
   $table->timestamp('two_factor_confirmed_at')
     ->after('two_factor_recovery_codes')
     ->nullable();
});
```

and run migrate

```bash
php artisan migrate
```