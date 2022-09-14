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

Generate Username and Password for Dashboard

```bash
php artisan roles:install
```