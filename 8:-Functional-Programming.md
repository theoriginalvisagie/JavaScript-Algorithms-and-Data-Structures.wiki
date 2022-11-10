Functional Programming is another popular approach to software development. In Functional Programming, code is organized into smaller, basic functions that can be combined to build complex programs.

Functional programming is a style of programming where solutions are simple, isolated functions, without any side effects outside of the function scope: ```INPUT -> PROCESS -> OUTPUT```.

# Introduction:
Functional programming is about:
 - Isolated functions - there is no dependence on the state of the program, which includes global variables that are subject to change.
 - Pure functions - the same input always gives the same output.
 - Functions with limited side effects - any changes, or mutations, to the state of the program outside the function are carefully controlled.

```js
// Function that returns a string representing a cup of green tea
const prepareTea = () => 'greenTea';

/*
Given a function (representing the tea type) and number of cups needed, the
following function returns an array of strings (each representing a cup of
a specific type of tea).
*/
const getTea = (numOfCups) => {
  const teaCups = [];

  for(let cups = 1; cups <= numOfCups; cups += 1) {
    const teaCup = prepareTea();
    teaCups.push(teaCup);
  }
  return teaCups;
};

// Only change code below this line
const tea4TeamFCC = getTea(40);
// Only change code above this line
```

# Terminology:
## Callbacks:
Callbacks are the functions that are slipped or passed into another function to decide the invocation of that function. You may have seen them passed to other methods, for example in filter, the callback function tells JavaScript the criteria for how to filter an array.

## First Class:
Functions that can be assigned to a variable, passed into another function, or returned from another function just like any other normal value, are called first class functions. In JavaScript, all functions are first class functions.

## Higher Order:
The functions that take a function as an argument, or return a function as a return value, are called higher order functions.

## Lambda:
When functions are passed in to or returned from another function, then those functions which were passed in or returned can be called a lambda.

# Imperative Vs Declarative:
In English (and many other languages), the imperative tense is used to give commands. Similarly, an imperative style in programming is one that gives the computer a set of statements to perform a task. Often the statements change the state of the program, like updating global variables. A classic example is writing a for loop that gives exact directions to iterate over the indices of an array.

In contrast, functional programming is a form of declarative programming. You tell the computer what you want done by calling a method or function.
JavaScript offers many predefined methods that handle common tasks so you don't need to write out how the computer should perform them. For example, instead of using the for loop mentioned above, you could call the map method which handles the details of iterating over an array. This helps to avoid semantic errors, like the "Off By One Errors" that were covered in the Debugging section.

```js
// Declarative:
const expression = input => input.toLowerCase();
const expression2 = function(input) {
  return input.toLowerCase();
};

// Imperative:
const statement = () => console.log('hello world');
const statement2 = function() {
  console.log('hello world');
};
```

# Avoid External Dependence:
Another principle of functional programming is to always declare your dependencies explicitly. This means if a function depends on a variable or object being present, then pass that variable or object directly into the function as an argument.
There are several good consequences from this principle. The function is easier to test, you know exactly what input it takes, and it won't depend on anything else in your program.
```js
// The global variable
let fixedValue = 4;

function incrementer(args) {
  return args = fixedValue + 1;
}
```