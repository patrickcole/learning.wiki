# String

## String.prototype.matchAll

- The regular expression used inside the `.matchAll` method **must** have a global flag set
- Returns: `RegExpStringInterator` Object

```js
const regex = /\b(apple)+\b/g;
const fruits = "pear, apple, banana, apple";
let matches = [...fruits.matchAll(regex)];
matches.forEach( result => console.dir(result) );

/*
// [
//   'apple',
//   'apple',
//   index: 6,
//   input: 'pear, apple, banana, apple, orange, apple',
//   groups: undefined
// ],
// [
//   'apple',
//   'apple',
//   index: 21,
//   input: 'pear, apple, banana, apple, orange, apple',
//   groups: undefined
// ]
*/
```
