## Migration v2 → v3

This section describes the breaking changes required to migrate to v3.

### Changes to declension functions

All declension functions are now asynchronous and return the inflected form as a `Promise`.

* [MDN: async function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
* [MDN: Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)


#### Before

```JavaScript
shevchenko.inVocative(input); // { gender: "male", firstName: "Тарасе", middleName: "Григоровичу", lastName: "Шевченку" }
```

#### After

```JavaScript
shevchenko.inVocative(input); // Promise<{ givenName: "Тарасе", patronymicName: "Григоровичу", familyName: "Шевченку" }>
```

### Changes to grammatical gender values

Grammatical gender values have been renamed according to grammatical categories.

* [Wikipedia: Grammatical gender](https://en.wikipedia.org/wiki/Grammatical_gender)

#### Before

```JavaScript
shevchenko.Gender.Male;   // 'male'
shevchenko.Gender.Female; // 'female'
```

#### After

```JavaScript
shevchenko.GrammaticalGender.MASCULINE; // 'masculine'
shevchenko.GrammaticalGender.FEMININE;  // 'feminine'
```

### Changes to anthroponym field names

Name fields have been renamed for better alignment with their Ukrainian counterparts.

* [Wikipedia: Given name](https://en.wikipedia.org/wiki/Given_name)
* [Wikipedia: Patronymic name](https://en.wikipedia.org/wiki/Patronymic)
* [Wikipedia: Family name](https://en.wikipedia.org/wiki/Surname)

#### Before

```JavaScript
const anthroponym = {
  firstName: 'Тарас',
  middleName: 'Григорович',
  lastName: 'Шевченко',
};
```

#### After

```JavaScript
const anthroponym = {
  givenName: 'Тарас',
  patronymicName: 'Григорович',
  familyName: 'Шевченко'
};
```
