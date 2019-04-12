
### Installation

Run the following console command to install the library.

```bash
npm install --save shevchenko
```

#### Node.js

```JavaScript
const shevchenko = require('shevchenko');
```

#### Browser

```HTML
<script type="text/javascript" src="/path/to/shevchenko/dist/shevchenko.bundle.min.js"></script>
```

### Usage

```JavaScript
const anthroponym = {
    gender: 'male', // or 'female'
    firstName: 'Тарас',
    middleName: 'Григорович',
    lastName: 'Шевченко'
};

const result = shevchenko.inVocative(anthroponym);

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

### Usage In Other Programming Languages

You can use the library in other programming languages by using prebuilt microservice that will be available via HTTP protocol. See the microservice implementation [here](https://github.com/tooleks/shevchenko-js/tree/master/examples/microservice).
