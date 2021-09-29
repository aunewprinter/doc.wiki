Welcome to the doc wiki!

# NodeJS
## Hello world
* [Пример кода](https://www.internet-technologies.ru/articles/hello-world-s-pomoschyu-node-js-i-express.html)

``` bash
> mkdir myapp
> cd myapp
> npm init
  ? изменить (index.js) на: app.js
> npm install express --save

```

Содержание файла app.js
``` JavaScript
var express = require('express');
var app = express();
app.get('/', function (req, res) {
  res.send('Hello World!');
});
app.listen(3000, function () {
  console.log('Example app listening on port 3000!');
});
``` 


# Git
## .gitignore
* [Пример 01](https://ru.hexlet.io/courses/git_base/lessons/git_gitignore/theory_unit)
* [Пример 02 (много практических примеров)](https://tyapk.ru/blog/post/gitignore)