# Object Oriented Programming (OOP)

- JavaScript added more OOP-friendly patterns and syntaxes in ES6
- Being that JavaScript is a prototypal language, the object-oriented approach is no more than syntactic sugar (or an more familiar OOP approach) to building objects in JS
- Built on-top of the constructor and prototype nature of JS using `this` context for properties

```js
// a more traditional approach using functions:
let Meal = function(food) {
  this.food = food;
}

Meal.prototype.eat = function() {
  return 'eating...';
}

// now with classes, all properties and methods can
// be encapsulated inside a Class:
class Meal {
  constructor(food) {
    this.food = food;
  }
  eat() {
    return 'eating...';
  }
  static description() {
    return 'The Meal object brought to you by Patrick';
  }
}
```

- The `constructor()` method represents the function that is executed on each new instantiation of the object
- The `eat()` method represents a prototype method that has been added to the object `Meal`
- The `description()` method is implemented as a `static` method. That means it can be called without instantiating a new object

```js
Meal.description(); 
// => 'The Meal object brought to you by Patrick'
```

## Instantiation / Invoking a New Object

```js
let breakfast = new Meal('cereal');
breakfast.eat();
// => 'eating...'
breakfast.description();
// => TypeError!
```

- Static methods cannot be called on an invoked or created object, they can only be called from the Class object `Meal`

> Note: we are using the `this` context inside our classes. This is important to note as arrow functions use the context they are declared in. This can be difficult to manage or debug when something goes wrong. Also, declaring objects with an arrow function means they are not able to use the `new` keyword as well.

## Static Fields

- Fields that are able to be called directly on the class rather than on an invocation of the class object
- They cannot be called when an object is invoked

```js
class Computer {
  constructor(type) {
    this.type = type;
  }

  static about() {
    return 'I am a computer, beep boop'
  }
}

let mac = new Computer('Mac');
mac.about(); // TypeError!

Computer.about(); // "I am a computer, beep boop"
```

## Private Fields

- fields that are only available to the class itself
- they are not available outside the class or even in subclasses (which would be protected fields)
- private fields can be marked using the hashtag `#` symbol

```js
class Machine {
  #firmware_version = "3.49.0098"
  constructor(brand) {
    this.brand = brand;
  }
}

let mac = new Machine("Apple");
console.log(mac.firmware_version); // Error!
```

- this rather simple example just shows that you cannot access the private field `firmware_version` from outside the Class itself.
- however, from within the class, the `firmware_version` is available

```js
class Machine {
  #firmware_version = "3.49.0098"
  constructor(brand) {
    this.brand = brand;
  }
  startup(firmware_check) {
    if ( firmware_check === this.#firmware_version ) {
      return "Check matched!";
    }
  }
}

let mac = new Machine('Apple');
mac.startup("3.49.0098"); // => "Check matched!"
// but we still can access the field firmware_version:
let fw = mac.firmware_version; // => Error!, undefined
```

## Using Extends and Super

Given the example below of student:

```js
class Student{
  constructor(name,age){
    this.name = name;
    this.age = age;
  }
  getAge(){
    return this.age;
  }
}
```

A new subclass can be created extending off of the base class of `Student`:

```js
class MedStudent extends Student {
  constructor(name, age, course) {
    super(name, age);
    this.course = course;
  }
  getCourse() {
    return this.course;
  }
}

// and then invoked:
let medStudent = new MedStudent('Larry', 27, 'Anatomy');
```

By using `extends` to establish the base class and then running `super()` inside the constructor. The extended class of `MedStudent` gets all the values and methods from the `Student` class.

Being that the `MedStudent` extended the `Student` class the prototype of `MedStudent` will be the `Student` class. Nothing changes to the `Student` class, it just has been used as a base for another class.

-----

## Sources

- [Classes in JavaScript - Dev.to](https://dev.to/samanthaming/classes-in-javascript-30n8)
- [How Classes work in JavaScript](https://codeburst.io/how-classes-work-in-javascript-b12d1889048f)
- [Object Oriented Programming in JavaScript – Explained with Examples](https://www.freecodecamp.org/news/how-javascript-implements-oop/)