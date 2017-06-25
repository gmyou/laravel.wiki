## Make
```bash
$ php artisan make:controller ArticlesController --resource
Controller created successfully.
```
routes/web.php
```php
Route::resource('articles', 'ArticlesController');
```
## 라우트 목록 확인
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
## 테스트
app/Http/Controllers/ArticlesController.php
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class ArticlesController extends Controller
{
    public function index()
    {
        return __METHOD__ . ' Article 컬렉션 조회';
    }

    public function create()
    {
        return __METHOD__ . ' Article 컬렉션 생성폼';
    }

    public function store(Request $request)
    {
        return __METHOD__ . ' Article 컬렉션 생성';
    }

    public function show($id)
    {
        return __METHOD__ . ' Article 컬렉션 조회'.$id;
    }

    public function edit($id)
    {
        return __METHOD__ . ' Article 컬렉션 수정폼';
    }

    public function update(Request $request, $id)
    {
        return __METHOD__ . ' Article 컬렉션 수정';
    }

    public function destroy($id)
    {
        return __METHOD__ . ' Article 컬렉션 삭제'.$id;
    }
}
```
* [GET /articles](http://127.0.0.1:8000/articles/)
* [GET /articles/1](http://127.0.0.1:8000/articles/1)

## 메서드 오버라이드 (PUT)
* HTTP 브라우저는 PUT, DELETE 메서드 없음
* 마찬가지로 **DELETE** 사용
![2017-06-26 5 06 57](https://user-images.githubusercontent.com/4516967/27519377-9d32d328-5a2d-11e7-9ed3-67e11f02719a.png)