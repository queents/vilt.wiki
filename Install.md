```bash
composer require queents/vilt
```
Now Install VILT

```bash
php artisan vilt:install
```

go to .env and add 

```env
THEME_MODULE=UI
```

or 

```env
THEME_MODULE=FilamentUI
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

run migration 

```bash
php artisan migrate
```

Generate Username and Password for Dashboard

```bash
php artisan roles:install
```