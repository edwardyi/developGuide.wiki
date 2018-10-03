## Tools

* [Laragon](https://laragon.org/)
* [Sublime Bootstrap Snippets](https://packagecontrol.io/packages/Bootstrap%204%20Snippets)

## Helpers

* [Laravel Ide Helper](https://github.com/barryvdh/laravel-ide-helper)

## Artisan Command

```bash
 php artisan make:controller IndexController
 php artisan make:controller UserController --resource
 php artisan route:list
```

## Notice

* routes/web.php
1. use get to access controller function 
    * alias name for changing back to home page
2. use resource to create default CRUD method
    * no need to create additional view blade files
```php
Route::get('/', 'IndexController@home')->name('home');
Route::resource('user', 'UserController');
```
