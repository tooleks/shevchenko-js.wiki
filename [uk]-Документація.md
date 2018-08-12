
### Встановлення

Запустіть наступну команду для встановлення бібліотеки.

```bash
npm install --save shevchenko
```

#### Node.js

```JavaScript
const shevchenko = require("shevchenko");
```

#### Браузер

```HTML
<script type="text/javascript" src="/path/to/shevchenko/dist/shevchenko.umd.min.js"></script>
```

### Використання

```JavaScript
const anthroponym = {
    gender: "male", // or "female"
    firstName: "Тарас",
    middleName: "Григорович",
    lastName: "Шевченко"
};

const result = shevchenko.inVocative(anthroponym);

console.log(result); // {gender: "male", firstName: "Тарасе", middleName: "Григоровичу", lastName: "Шевченку"}
```

#### Доступні методи

- `shevchenko.inNominative(anthroponym)` - провідміняти в називному відмінку;
- `shevchenko.inGenitive(anthroponym)`- провідміняти в родовому відмінку;
- `shevchenko.inDative(anthroponym)`- провідміняти в давальному відмінку;
- `shevchenko.inAccusative(anthroponym)`- провідміняти в знахідному відмінку;
- `shevchenko.inAblative(anthroponym)`- провідміняти в орудному відмінку;
- `shevchenko.inLocative(anthroponym)`- провідміняти в місцевому відмінку;
- `shevchenko.inVocative(anthroponym)`- провідміняти в кличному відмінку.

### Використання в інших мовах програмування

Для використання бібліотеки в інших мовах програмування можна скористатися підготовленим мікросервісом, який буде доступним через HTTP протокол. Див. приклад реалізованого мікросервісу [тут](https://github.com/tooleks/shevchenko-js/tree/master/examples/microservice).