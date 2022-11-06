# What is ES6?

ECMAScript, or ES, is a standardized version of JavaScript. Because all major browsers follow this specification, the terms ECMAScript and JavaScript are interchangeable.

ES6, released in 2015, added many powerful new features to the language.

# Let and Var:
When you declare a variable with the ```var``` keyword, it is declared globally, or locally if declared inside a function.

The ```let``` keyword behaves similarly, but with some extra features. When you declare a variable with the let keyword inside a block, statement, or expression, its scope is limited to that block, statement, or expression.

ex.
```js
var numArray = [];
for (var i = 0; i < 3; i++) {
  numArray.push(i);
}
console.log(numArray);
console.log(i);
```
Here the console will display the values [0, 1, 2] and 3.

With the var keyword, ```i``` is declared globally. So when ```i++``` is executed, it updates the global variable.

This behavior will cause problems if you were to create a function and store it for later use inside a for loop that uses the i variable. This is because the stored function will always refer to the value of the updated global i variable.

The ```let``` keyword does not follow this behavior:
```js
let printNumTwo;
for (let i = 0; i < 3; i++) {
  if (i === 2) {
    printNumTwo = function() {
      return i;
    };
  }
}
console.log(printNumTwo());
console.log(i);
```

Here the console will display the value 2, and an error that ```i``` is not defined.

```i``` is not defined because it was not declared in the global scope.

# Mutating arrays:
Some developers prefer to assign all their variables using const by default, unless they know they will need to reassign the value. Only in that case, they use let.

**NB** Object assigned with ```const``` are still mutable, including arrays and functions.
```js
const s = [5, 6, 7];
s = [1, 2, 3];
s[2] = 45;
console.log(s);
// s = ... will produce an error. 
// Comment out that line adn the output will be [5, 6, 45].
```

The above error will be displayed, because const was used. You cannot use the variable identifier ```s``` to point to a different array using the assignment operator.

## Preventing mutation.
As seen above even ```const``` cannot prevent mutation. So how do we prevent mutation from happening?

JavaScript has a function called ```Object.freeze``` that prevents it from being mutated.

```js
let obj = {
  name:"FreeCodeCamp",
  review:"Awesome"
};
Object.freeze(obj);
obj.review = "bad";
obj.newProp = "Test";
console.log(obj); 
```

You will receive an error if you try and run the script above, because it runs in strict mode.

# Inline Functions.
If we write a function and we do not plan on reusing it, then we can write inline functions. We do not need to name these functions, because of their one use nature.

In ES6 we are provided with syntactic sugar to write function with **arrow syntax**
```js
const myFunc = () => {
    const myVar = "value";
    return myVar;
}
```

When we only have a return value we can shorten it even more.
```js
const myFunc = () => "value";
```

## Adding parameters:
We can pass parameters to inline functions just as we can to normal ones.

```js
const doubler = (item) => item * 2;
doubler(4);
// Output will be 8.
```

If we have a single parameter we can get rid of the brackets.
```js
const doubles = item => item * 2;
doubler(4);
// Output will be 8.
```

We can pass more than one parameter, we just add the brackets back in and separate the parameter with a comma. 
```js
const doubles = (item, multi) => item * multi;
doubles(4,4);
// Output is 16.
```

We can even assign default paramaters to out inline functions as follows:
```js
const doubles = (item, multi = 2) => item * multi;
doubles(4);
// Output is 8.
doubles(5,5);
// Output is 25.
```

## Rest Parameter:
In order to help us create more flexible functions, ES6 introduces the rest parameter for function parameters. With the rest parameter, you can create functions that take a variable number of arguments. These arguments are stored in an array that can be accessed later from inside the function.

```js
function howMany(...args) {
  return "You have passed " + args.length + " arguments.";
}
console.log(howMany(0, 1, 2));
// Output is You have passed 3 arguments.
console.log(howMany("string", null, [1, 2, 3], { }));
// Output is You have passed 4 arguments.
```