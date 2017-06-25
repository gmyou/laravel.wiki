# Controller
[#3958e85b959566504213d3e5c71f47af4a6bc907](https://github.com/gmyou/laravel/commit/3958e85b959566504213d3e5c71f47af4a6bc907)
## 생성
```bash
Youui-MacBook-Air:dev-develop gmyou$ php artisan make:controller WelcomController
Controller created successfully.
```

routes/web.php
```php
Route::get('/', 'WelcomController@index');
```

app/Http/Controllers/WelcomController.php
```php
<?php

namespace App\Http\Controllers;

class WelcomController extends Controller
{
    public function index() {
        return view('welcome');
    }
}

```