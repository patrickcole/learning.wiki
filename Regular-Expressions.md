# Regular Expressions

## String Transformations

### Capitalize First Letter of String

Pattern: `/^\w/`

- `/`: begin RegEx
- `^`: the beginning of the string
- `\w`: matches any word character (alphanumeric & underscore)
- `/`: end RegEx

```js
let phrase = 'the quick green aligator...';
phrase.trim().replace(/^\w/, (char) => char.toUpperCase());
console.log(phrase);
// => "The quick green aligator..."
```

### Capitalize First Letter of Each Word

Pattern: `/\w\S*/g`

- `/`: begin RegEx
- `\w`: matches any word character (alphanumeric & underscore)
- `\S`: matches any character that is not a whitespace character (spaces, tabs or line breaks)
- `*`: quantifier, match 0 or more of the preceding token
- `/`: end RegEx
- `g`: global search, search entire string

```js
let phrase = 'the quick green alligator...';
phrase = 'the quick green alligator...';
phrase.replace(/\w\S*/g, (w) => (w.replace(/^\w/, (c) => c.toUpperCase())));
// => "The Quick Green Aligator..."
```

- Once again, can use `.trim()` to remove leading spaces
- Also can perform `.toLowerCase()` before capitalizing the first letter, if the text is mixed case (upper and lower)

-----

## Sources

- [Capitalizing Strings in JavaScript](https://www.digitalocean.com/community/tutorials/js-capitalizing-strings)
