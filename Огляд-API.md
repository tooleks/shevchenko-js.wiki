## Функції відмінювання

```TypeScript
shevchenko.inNominative(input: shevchenko.DeclensionInput): Promise<shevchenko.DeclensionOutput>; // Провідміняти в називному відмінку
shevchenko.inGenitive(input: shevchenko.DeclensionInput): Promise<shevchenko.DeclensionOutput>;   // Провідміняти в родовому відмінку
shevchenko.inDative(input: shevchenko.DeclensionInput): Promise<shevchenko.DeclensionOutput>;     // Провідміняти в давальному відмінку
shevchenko.inAccusative(input: shevchenko.DeclensionInput): Promise<shevchenko.DeclensionOutput>; // Провідміняти в знахідному відмінку
shevchenko.inAblative(input: shevchenko.DeclensionInput): Promise<shevchenko.DeclensionOutput>;   // Провідміняти в орудному відмінку
shevchenko.inLocative(input: shevchenko.DeclensionInput): Promise<shevchenko.DeclensionOutput>;   // Провідміняти в місцевому відмінку
shevchenko.inVocative(input: shevchenko.DeclensionInput): Promise<shevchenko.DeclensionOutput>;   // Провідміняти в кличному відмінку
```