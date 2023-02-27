
## Функції відмінювання

```TypeScript
// Провідміняти в називному відмінку
shevchenko.inNominative(
  input: shevchenko.DeclensionInput,
): Promise<shevchenko.DeclensionOutput>;

// Провідміняти в родовому відмінку
shevchenko.inGenitive(
  input: shevchenko.DeclensionInput,
): Promise<shevchenko.DeclensionOutput>;

// Провідміняти в давальному відмінку
shevchenko.inDative(
  input: shevchenko.DeclensionInput,
): Promise<shevchenko.DeclensionOutput>;

// Провідміняти в знахідному відмінку
shevchenko.inAccusative(
  input: shevchenko.DeclensionInput,
): Promise<shevchenko.DeclensionOutput>;

// Провідміняти в орудному відмінку
shevchenko.inAblative(
  input: shevchenko.DeclensionInput,
): Promise<shevchenko.DeclensionOutput>;

// Провідміняти в місцевому відмінку
shevchenko.inLocative(
  input: shevchenko.DeclensionInput,
): Promise<shevchenko.DeclensionOutput>;

// Провідміняти в кличному відмінку
shevchenko.inVocative(
  input: shevchenko.DeclensionInput,
): Promise<shevchenko.DeclensionOutput>;
```

## Додаткові константи

```TypeScript
shevchenko.GrammaticalGender.MASCULINE; // Чоловічий граматичний рід
shevchenko.GrammaticalGender.FEMININE;  // Жіночий граматичний рід
```

## Додаткові функції

```TypeScript
// Визначити граматичний рід антропоніма
shevchenko.detectGender(
  anthroponym: shevchenko.Anthroponym,
): Promise<shevchenko.GrammaticalGender | null>;
```