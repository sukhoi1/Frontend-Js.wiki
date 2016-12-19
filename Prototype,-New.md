### 1. Js basic terminology

* Prototype - every function has a prototype property, language syntax for inheritance;
     * Prototype is an object;

> Caution:
> It is said that all Javascript objects have a prototype property,
>  but I only see foo.prototype if foo is a function.

The **constructor function** is the **prototype** for Person objects:
> function Person(first, last, age, eyecolor) {

>     this.firstName = first;

>     this.lastName = last;

>     this.age = age;

> }
>
> var myFather = new Developer("John", "Doe", 50, "blue");
