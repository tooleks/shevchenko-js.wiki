### Usage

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

#### Available methods

- `shevchenko.inNominative(person)` - inflect in nominative case;
- `shevchenko.inGenitive(person)`- inflect in genitive case;
- `shevchenko.inDative(person)`- inflect in dative case;
- `shevchenko.inAccusative(person)`- inflect in accusative case;
- `shevchenko.inAblative(person)`- inflect in ablative case;
- `shevchenko.inLocative(person)`- inflect in locative case;
- `shevchenko.inVocative(person)`- inflect in vocative case.

### Installing

Run the following console command to install the library.

```bash
npm install --save shevchenko
```

### Connection

#### Node.js

```JavaScript
var shevchenko = require("shevchenko");
```

#### Browser

```HTML
<script type="text/javascript" src="/path/to/shevchenko/dist/shevchenko.umd.min.js"></script>
```

### Usage In Other Programming Languages

* Install the library on the web-server with the newest [Node.js](https://nodejs.org) version.

* Run microservice with the following command.
 
```bash
PORT=8080 node ./node_modules/shevchenko/examples/shevchenko-microservice.js
```

For a production environment, it's better to use process manager, for example, [PM2](http://pm2.keymetrics.io). 

* Send `HTTP` `POST` request `http://localhost:8080`, to inflect the person's first, middle and last names.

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
