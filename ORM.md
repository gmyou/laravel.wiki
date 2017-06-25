# 엘로퀀트 ORM
[#358a1584f5d2c48bb14127aec60a9ef52c47571d](https://github.com/gmyou/laravel/commit/358a1584f5d2c48bb14127aec60a9ef52c47571d)
## Model 생성
```bash
Youui-MacBook-Air:dev-develop gmyou$ php artisan make:model Post
Model created successfully.
Youui-MacBook-Air:dev-develop gmyou$ php artisan make:model Author
Model created successfully.
```

**수정시 다시 tinker 재접속**

```tinker
>>> $author = new App\Author;
=> App\Author {#650}
>>> $author->email = 'foo@bar.com';
=> "foo@bar.com"
>>> $author->password = 'password';
=> "password"
>>> $author->save();
Illuminate\Database\QueryException with message 'SQLSTATE[42S22]: Column not found: 1054 Unknown column 'updated_at' in 'field list' (SQL: insert into `authors` (`email`, `password`, `updated_at`, `created_at`) values (foo@bar.com, password, 2
017-06-25 15:28:25, 2017-06-25 15:28:25))'
>>> ^C
```

## Model 수정
```php
class Post extends Model
{
    public $timestamps = false;
    protected $fillable = ['titile', 'body'];
}
```

```bash
Youui-MacBook-Air:dev-develop gmyou$ php artisan tinker
Psy Shell v0.8.1 (PHP 7.1.1 — cli) by Justin Hileman
New version is available (current: v0.8.1, latest: v0.8.8)
```
```tinker
>>> $author = new App\Author;
=> App\Author {#645}
>>> $author->email = 'foo@bar.com';
=> "foo@bar.com"
>>> $author->password = 'password';
=> "password"
>>> $author->save();
=> true
```