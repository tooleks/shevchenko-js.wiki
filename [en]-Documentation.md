### Usage

```JavaScript
var anthroponym = {
    gender: "male", // or "female"
    firstName: "Тарас",
    middleName: "Григорович",
    lastName: "Шевченко"
};

var result = shevchenko.inVocative(anthroponym);

console.log(result); // {gender: "male", firstName: "Тарасе", middleName: "Григоровичу", lastName: "Шевченку"}
```

#### Available methods

- `shevchenko.inNominative(anthroponym)` - inflect in nominative case;
- `shevchenko.inGenitive(anthroponym)`- inflect in genitive case;
- `shevchenko.inDative(anthroponym)`- inflect in dative case;
- `shevchenko.inAccusative(anthroponym)`- inflect in accusative case;
- `shevchenko.inAblative(anthroponym)`- inflect in ablative case;
- `shevchenko.inLocative(anthroponym)`- inflect in locative case;
- `shevchenko.inVocative(anthroponym)`- inflect in vocative case.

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

{"anthroponym":{"gender":"male","lastName":"Шевченко","firstName":"Тарас","middleName":"Григорович"},"caseName":"vocative"}
```

cURL

```bash
curl -X POST \
  http://localhost:8000/ \
  -H 'content-type: application/json' \
  -d '{"person":{"gender":"male","lastName":"Шевченко","firstName":"Тарас","middleName":"Григорович"},"caseName":"vocative"}'
```
