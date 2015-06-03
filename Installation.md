## 1. Composer

Add to the composer of your project

```console
composer require 'lrgt/laravel-form-ajax-validation:dev-master'
```

Or edit your composer.json

```json
"require": {
    "lrgt/laravel-form-ajax-validation": "dev-master"
},
```

## 2. Add the Provider

Open the file config/app.php

```php
"providers": {
    ...
    'Lrgt\LaravelFormAjaxValidation\LaravelFormAjaxValidationServiceProvider',
    ...
},
```

## 3. Publish vendor resources

You need to publish the necessary views for create the scripts of jQuery

```console
$ php artisan vendor:publish
```