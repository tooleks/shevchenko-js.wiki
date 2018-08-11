### Використання

```JavaScript
var person = {
    gender: "male", // or "female"
    firstName: "Тарас",
    middleName: "Григорович",
    lastName: "Шевченко"
};

var result = shevchenko.inVocative(person);

console.log(result); // {gender: "male", firstName: "Тарасе", middleName: "Григоровичу", lastName: "Шевченку"}
```

#### Доступні методи

- `shevchenko.inNominative(person)` - провідміняти в називному відмінку;
- `shevchenko.inGenitive(person)`- провідміняти в родовому відмінку;
- `shevchenko.inDative(person)`- провідміняти в давальному відмінку;
- `shevchenko.inAccusative(person)`- провідміняти в знахідному відмінку;
- `shevchenko.inAblative(person)`- провідміняти в орудному відмінку;
- `shevchenko.inLocative(person)`- провідміняти в місцевому відмінку;
- `shevchenko.inVocative(person)`- провідміняти в кличному відмінку.

### Встановлення

Запустіть наступну команду для встановлення бібліотеки.

```bash
npm install --save shevchenko
```

### Підключення

#### Node.js

```JavaScript
var shevchenko = require("shevchenko");
```

#### Браузер

```HTML
<script type="text/javascript" src="/path/to/shevchenko/dist/shevchenko.umd.min.js"></script>
```

### Використання в інших мовах програмування

* Встановіть бібліотеку описаним вище способом на веб-сервері з найновішою стабільною версією [Node.js](https://nodejs.org).

* Запустіть мікросервіс, виконавши наступну команду.
 
```bash
PORT=8080 node ./node_modules/shevchenko/examples/shevchenko-microservice.js
```

Для виробничого середовища краще скористатися менеджером процесів, наприклад [PM2](http://pm2.keymetrics.io). 

* Надішліть `HTTP` `POST` запит за адресою `http://localhost:8080`, щоб провідміняти прізвище, ім'я та по батькові особи.

HTTP

```HTTP
POST  HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{"person":{"gender":"male","lastName":"Шевченко","firstName":"Тарас","middleName":"Григорович"},"caseName":"vocative"}
```

cURL

```bash
curl -X POST \
  http://localhost:8000/ \
  -H 'content-type: application/json' \
  -d '{"person":{"gender":"male","lastName":"Шевченко","firstName":"Тарас","middleName":"Григорович"},"caseName":"vocative"}'
```
