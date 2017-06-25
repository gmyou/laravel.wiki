# tinker
```
>>> DB::insert('INSERT INTO posts(title, body) VALUE(?, ?)', ['Ola Database', 'Saludos de tinker']);
=> true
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
>>> $post = DB::selectOne('SELECT * FROM posts WHERE id=?', [1]);
=> {#660
     +"id": 1,
     +"title": "Hello Database",
     +"body": "Greeting from tinker",
   }
>>> $post->title;
=> "Hello Database"
```