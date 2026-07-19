# meta-toolkit

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/meta-toolkit.svg
[npm-url]: https://npmjs.org/package/meta-toolkit
[node-ci-img]: https://github.com/uhop/meta-toolkit/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/meta-toolkit/actions/workflows/tests.yml

`meta-toolkit` is a toolkit to help with meta programming and OOP. It is a no-dependency,
no-nonsense collection of small bits my projects accumulated over the years. They deal with
helping to generate classes, objects, prototypes, iterators, and more.

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/meta-toolkit)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Fmeta-toolkit&type=wikis).

# Documentation

The list of modules and their exports:

- [Names](./Names) &mdash; name-casing conversions:
  - `toCamelCase()`, `fromCamelCase()`
  - `toPascalCase()`, `fromPascalCase()`
  - `toSnakeCase()`, `fromSnakeCase()`, `toAllCapsSnakeCase()`
  - `toKebabCase()`, `fromKebabCase()`
  - `toWords()`, `toTitleCase()`, `fromWords()`
  - `capitalize()`
- [Descriptors](./Descriptors) &mdash; property descriptor factories and installers:
  - `makeGetter()`, `makeSetter()`, `makeAccessors()`
  - `addDescriptor()`, `addDescriptors()`
  - `addAccessor()`, `addAccessors()`
  - `addGetter()`, `addGetters()`, `addSetter()`, `addSetters()`
  - `addProtoDescriptor()`, `addProtoDescriptors()`, `addProtoAccessor()`, `addProtoAccessors()`
  - `addProtoGetter()`, `addProtoGetters()`, `addProtoSetter()`, `addProtoSetters()`
  - `copyDescriptors()`, `defaultDescriptor`
- [Aliases](./Aliases) (based on Descriptors above):
  - `addAlias()`, `addAliases()`
  - `addProtoAlias()`, `addProtoAliases()`
- [Iterators](./Iterators):
  - `augmentIterator()`, `normalizeIterator()`
  - `mapIterator()`, `filterIterator()`
- [Prototypes](./Prototypes):
  - `prototypes()`
  - `getPropertyDescriptor()`
- [Path](./Path):
  - `get()`, `has()`, `set()`, `remove()`
  - `forceSet()`
- [Options](./Options):
  - `copyOptions()`
- [Comparators](./Comparators):
  - `compareFromLess()`, `lessFromCompare()`
  - `equalFromLess()`, `equalFromCompare()`
  - `reverseCompare()`, `reverseLess()`

# Reference

- [Release notes](./Release-notes) &mdash; the changelog.
