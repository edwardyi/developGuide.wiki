## Tools

* [Laragon](https://laragon.org/)
* [Sublime Bootstrap Snippets](https://packagecontrol.io/packages/Bootstrap%204%20Snippets)

## Lang

* [Laravel Lang](https://github.com/caouecs/Laravel-lang)
* composer require caouecs/laravel-lang:~3.0

## Services

* Auth
    * attempt(): to login and register session data. Verify email and unencrypted password
    * logout()

## Helpers

* [Laravel Ide Helper](https://github.com/barryvdh/laravel-ide-helper)

## Artisan Command

```bash
 php artisan make:controller IndexController
 php artisan make:controller UserController --resource
 php artisan route:list
 php artisan migrate
```

## Notice

* routes/web.php
1. use get to access controller function 
    * alias name for changing back to home page
2. use resource to create default CRUD method
    * no need to create additional view blade files
3. laravel 5.4 support emoji for MySQL 5.7.7
    * every time start the app
    * Providers\AppServiceProvider.php
    * config\app.php

```php
Route::get('/', 'IndexController@home')->name('home');
Route::resource('user', 'UserController');
```

```laravel
public function boot()
{
    Schema::defaultStringLength(191);
}
```
