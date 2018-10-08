## Tools

* [Laragon](https://laragon.org/)
* [Sublime Bootstrap Snippets](https://packagecontrol.io/packages/Bootstrap%204%20Snippets)
* [composer require fzaninotto/faker](https://github.com/fzaninotto/Faker#installation)

## Lang

* [Laravel Lang](https://github.com/caouecs/Laravel-lang)
* composer require caouecs/laravel-lang:~3.0

## Services

* Auth
    * attempt(): to login and register session data. Verify email and unencrypted password
    * logout()

## Migration

```bash
   * php artisan make:migration UserTestTable
   * php artisan make:seeder UserTestSeeder
   * php artisan make:model UserTestSeeder
   * php artisan migrate:refresh --model=UserTestSeeder --seed
```

## FORM CRUD

* @csrf @method('DELETE'): filter request
* [csrf](https://laravel.com/docs/5.7/csrf)
* php artisan make:policy PostPolicy: to avoid not authorize user to delete
* using @can('delete', $user) to toggle delete button 
* @csrf @method('PUT'): fake update method using put instead
* [Method Field](https://laravel.tw/docs/5.2/helpers#method-method-field)

## Helpers

* [Laravel Ide Helper](https://github.com/barryvdh/laravel-ide-helper)

## Artisan Command

```bash
 php artisan make:controller IndexController
 php artisan make:controller UserController --resource
 php artisan route:list
 php artisan migrate
 php artisan make:policy --model=User UserPolicy
```

## Create App Key & Smtp Setting

[smtp gmail setting](https://support.google.com/mail/answer/7126229?hl=zh-Hant)

```bash
 php artisan key:generate
 php artisan make:mail RegMail
```
* env.php
    * MAIL_DRIVER=smtp
    * MAIL_HOST=smtp.gmail.com
    * MAIL_PORT=587
    * MAIL_USERNAME=your@gmail.com
    * MAIL_PASSWORD=yourgmailpassword
    * MAIL_ENCRYPTION=tls

### create factory data

```bash
// manually added records
 php artisan tinker
 factory(App\User::class, 20)->create();
```
```bash
// execute by db:seed
 php artisan make:seeder UsersSeeder
// rewrite the DatabaseSeeder.php run method by using factory
// factory(App\User::class, 20)->create();
 php artisan db:seed
 php artisan migrate:refresh --seed
```

## Using Policy

* create policy
    * php artisan make:policy --model=user UserPolicy
*  AuthServiceProvider add Policy 
    * 'App\User' => UserPolicy::class,
    * remember to add namespace before using this policy
* authorize controller destroy method to execute delete method
    * $this->authorize('delete', $user);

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
