# Resource Controller
```bash
$ php artisan make:controller ArticlesController --resource
Controller created successfully.
```
routes/web.php
```php
Route::resource('/', 'ArticlesController');
```
```bash
$ php artisan route:list
+--------+-----------+----------+---------+-------------------------------------------------+--------------+
| Domain | Method    | URI      | Name    | Action                                          | Middleware   |
+--------+-----------+----------+---------+-------------------------------------------------+--------------+
|        | GET|HEAD  | /        | index   | App\Http\Controllers\ArticlesController@index   | web          |
|        | POST      | /        | store   | App\Http\Controllers\ArticlesController@store   | web          |
|        | GET|HEAD  | api/user |         | Closure                                         | api,auth:api |
|        | GET|HEAD  | create   | create  | App\Http\Controllers\ArticlesController@create  | web          |
|        | GET|HEAD  | {}       | show    | App\Http\Controllers\ArticlesController@show    | web          |
|        | PUT|PATCH | {}       | update  | App\Http\Controllers\ArticlesController@update  | web          |
|        | DELETE    | {}       | destroy | App\Http\Controllers\ArticlesController@destroy | web          |
|        | GET|HEAD  | {}/edit  | edit    | App\Http\Controllers\ArticlesController@edit    | web          |
+--------+-----------+----------+---------+-------------------------------------------------+--------------+
```