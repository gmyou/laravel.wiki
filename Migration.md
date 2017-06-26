# Migration
## 실행
```bash
$ php artisan migrate
Migration table created successfully.
Migrated: 2014_10_12_000000_create_users_table
Migrated: 2014_10_12_100000_create_password_resets_table
```

## 사용자 만들기
```tinker
>>> $user = App\User::create([
'name'=>'John Doe',
'email'=>'john@example.com',
'password'=>bcrypt('password')
]);
=> App\User {#676
     name: "John Doe",
     email: "john@example.com",
     updated_at: "2017-06-26 14:34:47",
     created_at: "2017-06-26 14:34:47",
     id: 1,
   }
```