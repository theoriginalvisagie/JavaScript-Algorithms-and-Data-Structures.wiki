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
JavaScript has 8 data types:

1. undifined
2. null
3. boolean
4. string
5. symbol
6. bigint
7. number 
8. object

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