This module contains a collection of utilities used to transform names.

# `names.js`

Utilities are usually prefixed with `to` and `from`. `from` utilities take a name
in some format (defined by the utility name) and return an array of names. `to` utilities
take an array of names and return a name in some format (defined by the utility name).

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `name` &mdash; a name as a string.
  - `names` &mdash; an array of name components as strings

</details></p>

The following utilities are available:

| Function                    | Return value | Description                                                           |
| --------------------------- | ------------ | --------------------------------------------------------------------- |
| `toCamelCase(names)`        | name         | Converts an array of names to `camelCase`.                            |
| `fromCamelCase(name)`       | names        | Converts a `camelCase` name to an array of names.                     |
| `toPascalCase(names)`       | name         | Converts an array of names to `PascalCase`.                           |
| `fromPascalCase(name)`      | names        | Converts a `PascalCase` name to an array of names.                    |
| `toAllCapsSnakeCase(names)` | name         | Converts an array of names to `SNAKE_CASE`.                           |
| `toSnakeCase(names)`        | name         | Converts an array of names to `snake_case`.                           |
| `fromSnakeCase(name)`       | names        | Converts a `snake_case` name to an array of names.                    |
| `toKebabCase(names)`        | name         | Converts an array of names to `kebab-case`.                           |
| `fromKebabCase(name)`       | names        | Converts a `kebab-case` name to an array of names.                    |
| `toWords(names)`            | name         | Converts an array of names to lowercase space-separated words.        |
| `toTitleCase(names)`        | name         | Converts an array of names to space-separated capitalized words.      |
| `fromWords(name)`           | names        | Converts a whitespace-separated name to an array of names.            |
| `capitalize(name)`          | name         | Capitalizes a name: uppercases the first letter, lowercases the rest. |

A note on acronyms: `fromCamelCase()` and `fromPascalCase()` split before every capital letter,
so runs of capitals split into single letters (`'HTMLElement'` &rarr; `['H', 'T', 'M', 'L', 'Element']`),
and the `to*` functions normalize case, so acronyms do not survive a round trip
(`toCamelCase(['foo', 'HTML'])` &rarr; `'fooHtml'`).

## Examples

```js
import {toPascalCase, fromSnakeCase} from 'meta-toolkit/names.js';

const defaultColors = {RED: 0xff0000, DARK_RED: 0x800000, LIGHT_RED: 0xff8080};

class Color {
  constructor(hex = 0) {
    this.hex = hex;
  }
}

for (const [name, value] of Object.entries(defaultColors)) {
  Color.prototype['set' + toPascalCase(fromSnakeCase(name))] = function () {
    this.hex = value;
    return this;
  };
}

const color = new Color().setDarkRed();
```

# Exports

All functions are exported by names. There is no default export.
