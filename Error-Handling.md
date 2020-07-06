# Error Handling

## Optional Catch Binding

- With `ESNext`, the exception is no longer required to be stated, if it is not being used:

```js
try {
  throwExampleError();
} catch {
  console.log(`Whoops! Something happened, we are on it!`);
}
```

-----

## Source

- [Optional catch binding · V8](https://v8.dev/features/optional-catch-binding)
