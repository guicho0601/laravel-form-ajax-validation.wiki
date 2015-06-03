## 1. Composer

Agrega la librería desde la línea de comandos

```console
composer require 'lrgt/laravel-form-ajax-validation:dev-master'
```

O edita el composer.json

```json
"require": {
    "lrgt/laravel-form-ajax-validation": "dev-master"
},
```

## 2. Agregar el Provider

Abre el archivo de configuración config/app.php y agrega el provider

```php
"providers": {
    ...
    'Lrgt\LaravelFormAjaxValidation\LaravelFormAjaxValidationServiceProvider',
    ...
},
```

## 3. Publica los resources que trae la librería

You need to publish the necessary views for create the scripts of jQuery

```console
$ php artisan vendor:publish
```