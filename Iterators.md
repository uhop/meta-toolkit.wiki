JavaScript provides a notion of iterators and helpers to deal with them:

- [Iterators and generators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_generators)
- [Iteration protocols](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols)
- [Iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator)

The `Iterator` is the most interesting one for us, but it is mostly an experimental feature. This module
doesn't try to reimplement it, but it provides a set of helpers to simplify some common tasks with
iterators. Over time when various vendors implement their own iterators, we will switch to use `Iterator`.

# `iterators.js`

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `iterator` &mdash; an iterator object. See the [iterator protocol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterator_protocol).
  - `callbackFn` &mdash; a function used by [Iterator.prototype.map()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator/map) or the other corresponding methods.

</details></p>

The following utilities are available:

| Function                               | Return value | Description                                                                                                                          |
| -------------------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `augmentIterator(iterator)`            | iterator     | Augment iterator with an iterable interface if it is not defined.                                                                    |
| `normalizeIterator(iterator)`          | iterator     | Similar to `augmentIterator()`, but can use `Iterator.from()` if it is defined.                                                      |
| `mapIterator(iterator, callbackFn)`    | iterator     | Creates an iterator that calls the callback function for each element and returns the result as a value.                             |
| `filterIterator(iterator, callbackFn)` | iterator     | Creates an iterator that calls the callback function for each element and returns its value if the callback function returns truthy. |

`augmentIterator()` and `normalizeIterator()` are here to bridge the gap between the iterable protocol
and the iterator protocol to connect to all JavaScript iteration mechanisms.

The [iterator protocol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterator_protocol) defines a set of methods that can be used to iterate over
a collection of elements. The [iterable protocol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol) defines a special method `Symbol.iterator` that
returns an iterator. [for...of](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...of) and other JavaScript facilities expect iterables. The way to make an iterable
out of an iterator is to define `Symbol.iterator` on the iterator returning `this`. That is what
`augmentIterator()` does.

`normalizeIterator()` tries to use [Iterator.from()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator/from) if it is available and falls back to `augmentIterator()`.

In most cases, `augmentIterator()` and `normalizeIterator()` are used by library implementors.
In the future, we can rely solely on `Iterator.from()`, but for now `normalizeIterator()` can be used
instead.

`mapIterator()` and `filterIterator()` are helpers modelled on
[Iterator.prototype.map()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator/map) and [Iterator.prototype.filter()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator/filter) respectively.

# Examples

```js
import {normalizeIterator, filterIterator, mapIterator} from 'meta-toolkit/iterators.js';

class Range {
  constructor(from, to) {
    this.from = from;
    this.to = to;
  }

  [Symbol.iterator]() {
    let index = this.from;
    return normalizeIterator({
      next: () => {
        if (index >= this.to) return {done: true};
        return {value: index++, done: false};
      }
    });
  }

  static from(from, to) {
    return new Range(from, to);
  }
}

for (const x of Range.from(1, 5)) {
  console.log(x); // 1, 2, 3, 4
}

const range = new Range(1, 5),
  odds = filterIterator(range, x => x % 2),
  squared = mapIterator(odds, x => x * x);

for (const x of squared) {
  console.log(x); // 1, 9
}
```

# Exports

All functions are exported by their names. There is no default export.
