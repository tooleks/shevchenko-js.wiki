
## Функції відмінювання

```TypeScript
shevchenko.inNominative(input: DeclensionInput): Promise<DeclensionOutput>; // Провідміняти в називному відмінку
shevchenko.inGenitive(input: DeclensionInput): Promise<DeclensionOutput>;   // Провідміняти в родовому відмінку
shevchenko.inDative(input: DeclensionInput): Promise<DeclensionOutput>;     // Провідміняти в давальному відмінку
shevchenko.inAccusative(input: DeclensionInput): Promise<DeclensionOutput>; // Провідміняти в знахідному відмінку
shevchenko.inAblative(input: DeclensionInput): Promise<DeclensionOutput>;   // Провідміняти в орудному відмінку
shevchenko.inLocative(input: DeclensionInput): Promise<DeclensionOutput>;   // Провідміняти в місцевому відмінку
shevchenko.inVocative(input: DeclensionInput): Promise<DeclensionOutput>;   // Провідміняти в кличному відмінку
```

## Додаткові константи

```TypeScript
shevchenko.GrammaticalGender.MASCULINE; // Чоловічий граматичний рід
shevchenko.GrammaticalGender.FEMININE;  // Жіночий граматичний рід
```

## Додаткові функції

```TypeScript
shevchenko.detectGender(anthroponym: Anthroponym): Promise<GrammaticalGender | null>; // Визначити граматичний рід антропоніма
```