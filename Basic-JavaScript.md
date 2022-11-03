# What is JavaScript.

JavaScript is a scripting Language that enables you to make your web pages responsive/interactive. It is one of the core fundamental languages to understand on the route to becoming a web developer. 

# Comments:
Comments are lines of code that get ignored by JavaScript. We use them to comment on our code about how the code works or instructions to follow.

There are two ways to write comments in JavaScript:

1 - Using the ```//```. This is called a single line comment.
ex:
```js
//A Single Line Comment
```

2 - ```/**/``` A multiline comment.
ex:
```js
/*This is
a multiline
comment*/
```
It is good practice to write comments as you code to clarify what your code does.

# Data Types and Variables:
## Data Types:
JavaScript has 8 data types:

1. undifined
2. null
3. boolean
4. string
5. symbol
6. bigint
7. number 
8. object

## Variables:
Variables allows us to store and manipulate data. We use a "label" to point to the data rather than using the data itself. Any of the 8 datatypes can be stored within a variable. 

We create/declare a variable in the following way:
```js
var myName;
```

This creates a variable called "myName" Variable names can contain numbers,letters "$" or "_" but cannot contain spaces or start with a number.

You can store a value within the variable with the assignment operator (=).

```js
var myName;
myName = "Your Name";
```

If you have any calculations to the right of the assignment operator, it will be calculated first and the stored in the variable.

You can also declare a variable and assign a value to it in the same line.
```js
var myName = "Your Name";
```

You can also assign one variable to another.
```js
var myName = "Name";
var newVariable = myName;
```

As in the above examples we have been using the string variable in JavaScript. This is called a string literal. A string is a series of zero or more characters enclosed in single or double quotes. Numbers on the other hand do not contain the quotes, ex:
```js
var myNum = 5;
```

In JavaScript all variables and functions are case sensitive, meaning that ```myVar``` is not the same as ```MYVAR```.

Best practice is to write variable names using camelCasing. 

A big issue with declaring a variable using "var" is that one can easly overwrite a previosly declared valriable. 
```js
var name = "James";
var name = "Susan";
```

JavaScript one throw an error. To overcome this "let" was introduced in ES6.

```js
let name = "James";
let name = "Susan";
```

the above code will throw an error in your console:
```
SyntaxError: unknown: Identifier 'name' has already been declared.
```

You can also use "const" to declare a variable. const Has all the benefits of let and it is read-only.
```js
const FAV_PET = "Cats";
```
If you try and reassign a "const" your console will throw an error to you.

**NB!** It is common practice to use uppercase letter when using immutable(const) variables.

### Basic Math Operations:
JavaScript uses the following operators to do basic mathematical calculations, "+","-","*","/".
```js
var addNumbers = 10 + 10; // this equates to 20.
var subtractNumbers = 20 - 10; // this equates to 10.
var divedNumbers = 20 / 10; // this equates to 2.
var multiplyNumbers = 10 * 2; // this equates to 20.
```

In order to increment or decrement a number there are two ways:
```js
// Increment: 
var myNum = 10;
myNum = myNum + 1; // Result is 11.

// Decrement:
var myNum = 10;
myNum = myNum - 1; // Result is 9.
```

The better way to do it is:
```js
// Increment: 
var myNum = 10;
myNum++; // Result is 11.

// Decrement:
var myNum = 10;
myNum--; // Result is 9.
```

You can also store decimal numbers. Decimal numbers are sometimes referred to as _floating point_ numbers or _floats_.
```js
const OUR_DECIMAL = 5.7;
```

You can do the same basic math computations with floats as we did with normal numbers.

### Remainders:
The remainder operator % gives the remainder of the division of two numbers.
```js
5 % 2 = 1 because
Math.floor(5 / 2) = 2 (Quotient)
2 * 2 = 4
5 - 4 = 1 (Remainder)
```

One can check if a number is odd or even by checking the remainder of the division between a number and 2.
```js
17 % 2 = 1 (17 is Odd)
48 % 2 = 0 (48 is Even)
```
### Compound Assignment:
We often increase or decrease variables in programming. It has become such common practice that there are methods built into JavaScript to simplify the task for us. 

For example, if we wanted to add x value to a variable, rather then doing:
```js
myVar = myVar + 5;
```

We would use the following instead:
```js
myVar += 5;
```

This means every time this action is performed, ```myVar``` will increase by 5, the reverse is also true, i.e.
```js
myVar -= 5;
```

This also works with multiplication and division:
```js
myVar *= 5;
myVar /= 5;
```

### String Operations:
We know know that a string starts and ends with a single or double quote. What would we need to do if we need to assign the following to a string variable: ```Alan said, "Peter is learning JavaScript."```. 

We can _escape_ a string in JavaScript:
```js
const sampleStr = "Alan said, \"Peter is learning JavaScript\".";
```

We use ```\"\"``` to escape a string. This means that JavaScript will encapsulate everything between the \"\" in quotes for us.

You  can start and end a string in either single or double quotes, so long as the start quote and the end quote match. We might want to include quotes within a string or save a ```<a>``` with various attributes. The issue arises when you need to use the outermost quotes within the string. We arok around this by using the back slash(\).

```js
const goodStr = 'Jake asks Finn, "Hey, let\'s go on an adventure?"'; 
```

Quotes are not always the only things we need to escape. The main reason why we escape strings are:
1. To allow you to use characters you may not otherwise be able to type out, such as a newline.
2. To allow you to represent multiple quotes in a string without JavaScript misinterpreting what you mean.

Below is a table of escaped examples:
|Code|Output|
|---|---|
|```\'```|Single Quote|
|```\"```|Double Quote|
|```\\```|Backslash|
|```\n```|Newline|
|```\t```|Tab|
|```\r```|Carrige Return|
|```\b```|Word Boundary|
|```\f```|Form Feed|

If you wnat to out put the follwoing:
```
FirstLine
    \SecondLine
ThirdLine
```

You would do it as follows:
```js
const myStr = "FirstLine\n\t\\SecondLine\nThirdLine";
```

In JavaScript there is a concept called **Concatenation**. This is when we combine two or more strings into one single string. We use the ```+``` operator to do so.
```js
const combinedString = "The first string " + "the second string.";
```

We can also use the ```+=``` to combine strings:
```js
let string = "First part. ";
string += "Second part.";
```

You can insert one or more variables into a string by using the concatenation operator(+).
```js
const myStr = "My name is ";
const newStr = myStr + "James";
```

### More String Operations:

We can find the length of a string by adding ```.length``` to the end of a string.
```js
console.log("My Name is".length);
// output would be 10.
```

We can aslo do the follwoing:
```js
let myStr = "My Name is";
console.log(myStr.length);
// output would be 10.
```

We can find the first character in a string by using bracket notation.

**NB** Most programming languages do not start counting at 1, but at 0. This is called **Zero-based** indexing.

```js
const firstName = "Charles";
const firstLetter = firstName[0];
// Output will be "C".
```

We can use bracket notation to find the Nth charachter in a string aswell.
```js
const firstName = "Ada";
const secondLetterOfFirstName = firstName[1];
// Output will be "d".
```

To find the last character in a string we have to think about counting from the back. i.e.
```js
const firstName = "Ada";
const lastLetter = firstName[firstName.length - 1];
// Output will be "a".
```

We can use the same principle to find the _ Nth-to-last character_. If we want to find the third to last character in ```Augusta```, we would do the following:
```js
const firstName = "Augusta";
const thirdToLastLetter = firstName[firstName.length - 3];
// Output will be "s".
```

we use the ```.length``` function, because we might not always know how long a string is.

Strings in JavaScript are immutable, meaning you cannot change the first character in a string to something else. This does not mean you cannot reassign a string to something else.

# Arrays:

An array is a collection of similar data elements stored at contiguous memory locations. It is the simplest data structure where each data element can be accessed directly by only using its index number.

We declare arrays in JavaScript the following way:
```js
const FOOD = ["Apple","Burger","Fries"];
```

The beauty about arrays is we can nest the. this is called _multidimentional_ arrays.
```js
const TEAMS = [
    ["Bulls",23],
    ["White Sox", 45]    
];
```

As we saw with the characters of strings, arrays are also **zero-indexed**, meaning the first item in an array has a key of 0;
If we have an array containing the following numbers, ```50,60,70``` and we would like to access the number "50", we would do it as follows:
```js
const MY_NUMBERS = [50,60,70];
console.log(MY_NUMBERS[0]);
// Output will be "50".
```