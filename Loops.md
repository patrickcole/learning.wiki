# Loops

# For Loop

- The traditional `for` loop.
- We start with a initial state (ex: `let i = 0`)
- Next, a conditional statement, that while still true will continue to execute the loop; if false, it will stop executing the loop
- Finally, what happens at the end of each step of the loop (ex: `i++` or "increase the value of `i` by `1`)

```js
const vaughnHello = ['hey','sup','greetings'];
for ( let i = 0; i < vaughnHello.length; i++ ) {
  console.log(vaughnHello[i]);
}

// => "hey"
// => "sup"
// => "greetings"

// "That guy always says hi three different ways"
```

