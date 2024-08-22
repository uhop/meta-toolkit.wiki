# meta-toolkit

`meta-toolkit` is a toolkit to help with meta programming and OOP. It is a no-dependency,
no-nonsense collection of small bits my projects accumulated over the years. They deal with
helping to generate classes, objects, prototypes, iterators, and more.

## The cheat sheet

The list of files and their exports:

- [Names](./Names):
  - `toCamelCase()`, `fromCamelCase()`
  - `toPascalCase()`, `fromPascalCase()`
  - `toSnakeCase()`, `fromSnakeCase()`, `toAllCapsSnakeCase()`
  - `toKebabCase()`, `fromKebabCase()`
  - `capitalize()`
- [Descriptors](./Descriptors):
  - `makeGetter()`, `makeSetter()`, `makeAccessors()`
  - `addDescriptor()`, `addDescriptors()`
  - `addAccessor()`, `addGetters()`
  - `copyDescriptors()`
- [Aliases](./Aliases) (based on Descriptors above):
  - `addAlias()`, `addAliases()`
- [Iterators](./Iterators):
  - `augmentIterator()`, `normalizeIterator()`
  - `mapIterator()`, `filterIterator()`
- [Prototypes](./Prototypes):
  - `prototypes()`
  - `getPropertyDescriptor()`
- [Path](./Path):
  - `get()`, `set()`, `remove()`
  - `forceSet()`
- [Options](./Options):
  - `copyOptions()`
- [Comparators](./Comparators):
  - `compareFromLess()`, `lessFromCompare()`, `equalFromLess()`
  - `reverseCompare()`, `reverseLess()`
