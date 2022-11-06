# What Are Regular Expressions?

Regular expressions, often shortened to "regex" or "regexp", are patterns that help programmers match, search, and replace text. Regular expressions are very powerful, but can be hard to read because they use special characters to make more complex, flexible matches.

JavaScript has multiple ways to use regexes. One way to test a regex is using the .test() method. The .test() method takes the regex, applies it to a string (which is placed inside the parentheses), and returns true or false if your pattern finds something or not.

# Literal Matching:
If you want to find the word the in the string The dog chased the cat, you could use the following regular expression: /the/. Notice that quote marks are not required within the regular expression.

```js
let testStr = "freeCodeCamp";
let testRegex = /Code/;
testRegex.test(testStr);
```

We you search for a word using ```.test()```, it will look for strings that match the reges exactly. In other words, if we searched for "code" or "CODE" we would not get a match.

We can search for multiple patens at once by separating our regex with a pipe ```|```.
```js
let petString = "James has a pet cat.";
let petRegex = /dog|cat|bird|fish/; 
let result = petRegex.test(petString);
```

# Flags:
## Ignoring Case:
We can ignore case by using what we call _flags_. This is the ```i``` flag. We append it to the regex after the last forward slash as
follows:
```js
let petString = "James has a pet cat.";
let petRegex = /james/i; 
let result = petRegex.test(petString);
```

## Return more than one match:
To find multiple matches in a string we use the flag ```g```. We use it just as if we where ignoring the case of a string:
```js
let testStr = "Repeat, Repeat, Repeat";
let ourRegex = /Repeat/g;
testStr.match(ourRegex);
```

We can combine multiple flags together.
```js
let testStr = "Repeat, repeat, repeat";
let ourRegex = /Repeat/gi;
testStr.match(ourRegex);
```
The above block of code will search for all matches and ignore case.
# Extracting Matches:

We can extract the match by using the ```.match()``` method.
```js
let ourStr = "Regular expressions";
let ourRegex = /expressions/;
ourStr.match(ourRegex);
```

# Wildcards:
Sometimes you won't (or don't need to) know the exact characters in your patterns. Thinking of all words that match, say, a misspelling would take a long time. Luckily, you can save time using the wildcard character: ```.```.

We append the ```.``` character to start/end of our regex string, before the last forward slash.

```js
let humStr = "I'll hum a song";
let hugStr = "Bear hug";
// Words that start with "hu".
let huRegex = /hu./;
huRegex.test(humStr);
huRegex.test(hugStr);

let exampleStr = "Let's have fun with regular expressions!";
// Words that end with "un".
let unRegex = /.un/;
let result = unRegex.test(exampleStr);
```

# Multiple Possibilities:
You can search for a literal pattern with some flexibility with character classes. Character classes allow you to define a group of characters you wish to match by placing them inside square (```[``` and ```]```) brackets.
```js
let bigStr = "big";
let bagStr = "bag";
let bugStr = "bug";
let bogStr = "bog";
// Here we are looking for words that start with "b" and end with "g", but contain one of the following, a,i,u.
let bgRegex = /b[aiu]g/;
bigStr.match(bgRegex);
bagStr.match(bgRegex);
bugStr.match(bgRegex);
bogStr.match(bgRegex);
```

If we are looking for multiple characters that follow one another within the alphabet, we can shorten our regex as follows:
```js
let catStr = "cat";
let batStr = "bat";
let matStr = "mat";
// The below line looks for all characters from "a" to "e".
let bgRegex = /[a-e]at/;
catStr.match(bgRegex);
batStr.match(bgRegex);
matStr.match(bgRegex);
```

We can expand our regex further to include numbers:

```js
let jennyStr = "Jenny8675309";
let myRegex = /[a-z0-9]/ig;
jennyStr.match(myRegex);
```
The above looks for characters from "a" to "z" and 0 to 9 ignoring case and looking for more than one matches.

# Characters: 

Match Single Characters Not Specified
Match Characters that Occur One or More Times
Match Characters that Occur Zero or More Times
Find Characters with Lazy Matching

# Patterns:
Match Beginning String Patterns
Match Ending String Patterns

# Letters And Numbers:
Match All Letters and Numbers
Match Everything But Letters and Numbers
Match All Numbers
Match All Non-Numbers

# Restriction:
Restrict Possible Usernames

# Whitespace:
Match Whitespace
Match Non-Whitespace Characters