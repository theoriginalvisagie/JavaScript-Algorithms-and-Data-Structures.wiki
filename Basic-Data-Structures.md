Data can be stored and accessed in many ways. You already know some common JavaScript data structures — arrays and objects.

# Arrays:

## Basic Arrays:
The below is an example of the simplest implementation of an array data structure. This is known as a one-dimensional array, meaning it only has one level, or that it does not have any other arrays nested within it. Notice it contains booleans, strings, and numbers, among other valid JavaScript data types:
```js
let simpleArray = ['one', 2, 'three', true, false, undefined, null];
console.log(simpleArray.length);
```

A multi-dimensional array, or an array that contains other arrays looks like the following:
```js
let complexArray = [
  [
    {
      one: 1,
      two: 2
    },
    {
      three: 3,
      four: 4
    }
  ],
  [
    {
      a: "a",
      b: "b"
    },
    {
      c: "c",
      d: "d"
    }
  ]
];
```

## Bracket Notation:
The fundamental feature of any data structure is, of course, the ability to not only store data, but to be able to retrieve that data on command. In an array, each array item has an index. This index doubles as the position of that item in the array, and how you reference it. However, it is important to note, that JavaScript arrays are _zero-indexed_, meaning that the first element of an array is actually at the zeroth position.

In order to retrieve an element from an array we can enclose an index in brackets and append it to the end of an array, this is known as bracket notation. 
```js
let ourArray = ["a", "b", "c"];
let ourVariable = ourArray[0];
// Output is "a".
```

## Adding to an array:

We have to ways of adding elements to an array. The one is the ```.push()``` method and the other is ```.unshift()```.
"Push" adds an item to the end of an array and "unshit" adds an item to the beginning of an array.
```js
let romanNumerals = ['XXI', 'XXII'];
romanNumerals.unshift('XIX', 'XX');
// Output ['XIX', 'XX','XXI', 'XXII'].
romanNumerals.push('XXX');
// Output ['XIX', 'XX','XXI', 'XXII','XXX'].
```

## Removing Items:

Just as we can add items to an array, we can also move them. ```.pop()``` removes the last item in an array and ```.shift()``` removes the first item in an array.
```js
let greetings = ['whats up?', 'hello', 'see ya!'];
greetings.pop();
// Output = ['whats up?', 'hello'].
greetings.shift();
// Output = ['hello'].
```

### Splice():
What if we want to remove an element from somewhere in the middle? Or remove more than one element at once? Well, that's where ```splice()``` comes in. ```splice()``` allows us to do just that: remove any number of consecutive elements from anywhere in an array.

splice() can take up to 3 parameters, but for now, we'll focus on just the first 2. The first two parameters of splice() are integers which represent indexes, or positions, of items in the array that splice() is being called upon. And remember, arrays are zero-indexed, so to indicate the first element of an array, we would use 0. splice()'s first parameter represents the index on the array from which to begin removing elements, while the second parameter indicates the number of elements to delete. For example:
```js
let array = ['today', 'was', 'not', 'so', 'great'];
array.splice(2, 2);
// Output = ['today', 'so', 'great'].
```

You can use the third parameter, comprised of one or more element(s), to add to the array. This can be incredibly useful for quickly switching out an element, or a set of elements, for another.
```js
const numbers = [10, 11, 12, 12, 15];
const startIndex = 3;
const amountToDelete = 1;

numbers.splice(startIndex, amountToDelete, 13, 14);
console.log(numbers);
// Output = [10, 11, 12, 13, 14, 15].
```
