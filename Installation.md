To install this package you will need:

- Laravel 5
- PHP 5.4

You must then modify your `composer.json` file and run `composer update` to include the latest version of the package in your project.

```json
"require": {
    "sunel/laravel-layout": "dev-develop"
}
```

Or you can run the `composer require` command from your terminal.

```
composer require sunel/laravel-layout
```

> At this time the package is still in a developmental stage and as such does not have a **stable** release.

Once the package is installed you need to open `app/config/app.php` and register the required service provider.

```php
'providers' => [
    'Layout\Provider\LayoutServiceProvider'
]
```


Lastly you will need to publish the configuration of the package and modify it to suit your needs. This is explained in more detail in the next chapter.

```
$ php artisan vendor:publish --provider="Layout\Provider\LayoutServiceProvider" --tag=config
```

[Configuration →](https://github.com/sunel/laravel-layout/wiki/Configuration)
