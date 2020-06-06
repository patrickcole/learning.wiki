# Prototype

> A prototype-based language has the notion of a prototypical object, an object used as a template from which to get the initial properties for a new object.

- newly created objects not only have the properties and methods that are explicitly declared, but also have methods available implicitly via the object's **prototype**
- for example:

```js
let user = { first_name: "Patrick", last_name: "Cole" };
// this object has two properties:
// first_name
// last_name

// but it also has properties and methods via the __proto__ property
// methods such as hasOwnProperty, and we can use them
console.log( user.hasOwnProperty("age") ) // => false
```

## Object.create()

- method can be used to create a custom prototype to base an object off of (this is not the same as using Classes)

```js
let DoolittleDog = {
  speak: function() {
    return `I am a dog`
  }
};
function Dog(name, age) {
  let dog = Object.create(DoolittleDog);
  dog.name = name;
  dog.age = age;
  return dog;
}

let myDog = new Dog("Rocky", 13);
```

- the prototype of `Dog` would be `DoolittleDog` as it was used to create the `Dog` object via `Object.create()`

## Prototype Chaining

```js
function Dog(name, age) {
  this.name = name;
  this.age = age;
}
// chain this onto the prototype:
Dog.prototype.speak = function() {
  return `I am a dog`;
}
let john = new Dog("Rocky", 13);
```

-----

## Sources

- [Object Oriented Programming in JavaScript – Explained with Examples](https://www.freecodecamp.org/news/how-javascript-implements-oop/)