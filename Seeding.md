1. Create Seeder
2. Edit Seeder Class
3. Edit `DatabaseSedder.php`
4. Run Seeder

## Create Seeder
```bash
php artisan make:seeder UserTableSeeder
```

## Edit Seeder Class
```php
<?php

use Illuminate\Database\Seeder;

class UsersTableSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        DB::table('users')->insert([
            'name' => str_random(10),
            'email' => str_random(10).'@gmail.com',
            'password' => bcrypt('secret'),
        ]);
    }
}
```

## Edit `DatabaseSedder.php`
```php
<?php

use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        $this->call(UsersTableSeeder::class);
    }
}
```

## Run Seeder
```bash
php artisan db:seed
```