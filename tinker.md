# tinker
## 삽입 
```
>>> DB::insert('INSERT INTO posts(title, body) VALUE(?, ?)', ['Ola Database', 'Saludos de tinker']);
=> true
```

## 프로퍼티 접근 
```
>>> $posts = DB::table('posts')->get();
=> Illuminate\Support\Collection {#645
     all: [
       {#654
         +"id": 1,
         +"title": "Hello Database",
         +"body": "Greeting from tinker",
       },
       {#659
         +"id": 2,
         +"title": "Ola Database",
         +"body": "Saludos de tinker",
       },
     ],
   }
>>> $posts[0]->title;
=> "Hello Database"
```

## 인스턴스 쿼리
```
>>> $post = DB::selectOne('SELECT * FROM posts WHERE id=?', [1]);
=> {#660
     +"id": 1,
     +"title": "Hello Database",
     +"body": "Greeting from tinker",
   }
>>> $post->title;
=> "Hello Database"
```

## 데이터조회
```
>>> DB::table('posts')->first();
=> {#675
     +"id": 1,
     +"title": "Hello Database",
     +"body": "Greeting from tinker",
   }
>>> DB::table('posts')->find(2);
=> {#674
     +"id": 2,
     +"title": "Ola Database",
     +"body": "Saludos de tinker",
   }
```

## 조건절
```
>>> DB::table('posts')->where('id', '=', 1)->get();
=> Illuminate\Support\Collection {#643
     all: [
       {#644
         +"id": 1,
         +"title": "Hello Database",
         +"body": "Greeting from tinker",
       },
     ],
   }
>>> DB::table('posts')->where('id', 1)->get();
=> Illuminate\Support\Collection {#651
     all: [
       {#671
         +"id": 1,
         +"title": "Hello Database",
         +"body": "Greeting from tinker",
       },
     ],
   }
>>> DB::table('posts')->whereId(1)->get();
=> Illuminate\Support\Collection {#662
     all: [
       {#642
         +"id": 1,
         +"title": "Hello Database",
         +"body": "Greeting from tinker",
       },
     ],
   }
>>> DB::table('posts')->where(function ($query){ $query->where('id', 1); })->get();
=> Illuminate\Support\Collection {#684
     all: [
       {#679
         +"id": 1,
         +"title": "Hello Database",
         +"body": "Greeting from tinker",
       },
     ],
   }
```