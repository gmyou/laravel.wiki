# 엘로퀀트 ORM
[#358a1584f5d2c48bb14127aec60a9ef52c47571d](https://github.com/gmyou/laravel/commit/358a1584f5d2c48bb14127aec60a9ef52c47571d)
## Model 생성
```bash
$ php artisan make:model Post
Model created successfully.
$ php artisan make:model Author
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

## Relation
```bash
$ php artisan make:migration create_articles_table --create=articles
Created Migration: 2017_06_27_133756_create_articles_table
```
database/migrations/2017_06_27_133756_create_articles_table.php
```php
    public function up()
    {
        Schema::create('articles', function (Blueprint $table) {
            $table->increments('id');
            /* add */
            $table->integer('user_id')->unsigned()->index();
            $table->string('title');
            $table->text('content');
            /* add */
            $table->timestamps();

            $table->foreign('user_id')->references('id')->on('users')
                  ->onUpdate('cascade')->onDelete('cascade');
        });
    }
```
```sql
mysql> desc articles;
+------------+------------------+------+-----+---------+----------------+
| Field      | Type             | Null | Key | Default | Extra          |
+------------+------------------+------+-----+---------+----------------+
| id         | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
| user_id    | int(10) unsigned | NO   | MUL | NULL    |                |
| title      | varchar(255)     | NO   |     | NULL    |                |
| content    | text             | NO   |     | NULL    |                |
| created_at | timestamp        | YES  |     | NULL    |                |
| updated_at | timestamp        | YES  |     | NULL    |                |
+------------+------------------+------+-----+---------+----------------+
6 rows in set (0.00 sec)
mysql> show create table articles;
CREATE TABLE `articles` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `user_id` int(10) unsigned NOT NULL,
  `title` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `content` text COLLATE utf8mb4_unicode_ci NOT NULL,
  `created_at` timestamp NULL DEFAULT NULL,
  `updated_at` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `articles_user_id_index` (`user_id`),
  CONSTRAINT `articles_user_id_foreign` FOREIGN KEY (`user_id`) REFERENCES `users` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
```