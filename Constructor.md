# Constructor

> A prototype-based language has the notion of a prototypical object, an object used as a template from which to get the initial properties for a new object.

- a function object used to create and initialize objects in JavaScript

```js
// setup or construct the Student:
function Student() {

}

// now invoke the Student:
let student = new Student();
```

- properties can be added to the object via the `this` context inside the constructor function or the prototype pattern

***Updated Example***
```js
function Student(name, age) {
  this.name = name;
  this.age = age;
}

let student = new Student("Patrick", 33);
```

-----

## Sources

- [Object Oriented Programming in JavaScript – Explained with Examples](https://www.freecodecamp.org/news/how-javascript-implements-oop/)
