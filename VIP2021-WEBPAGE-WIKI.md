Our common guidelines for how we write code can be found here.

>**Note**: this will be updated continuously.
>**Also note**: if you find something you want to change, always email me!

## Table of Contents
1. [Naming](#naming)
1. [Objects](#objects)
1. [Arrays](#arrays)
1. [Strings](#strings)
1. [Variables](#variables)
1. [Comparison Operators & Equality](#comparison-operators--equality)
1. [Blocks](#blocks)
1. [Comments](#comments)
1. [Commas](#commas)
1. [Semicolons](#semicolons)
1. [Accessors](#accessors)
1. [jQuery](#jquery)

## Naming 
* Name functions and variables and so on with the camelCase way.
```javascript
// bad
let firstname = 'Erik';
let first_name = 'Erik';
let Firstname = 'Erik';
let FIRSTNAME = 'Erik';
let FIRST_NAME = 'Erik';

// good
let firstName = 'Erik';
```

* Put semicolons ´;´ after every instruction.
```javascript
// bad
let name = 'Erik'

// good
let name = 'Erik';
```

**[⬆ back to top](#table-of-contents)**

## Objects

**[⬆ back to top](#table-of-contents)**

## Arrays

**[⬆ back to top](#table-of-contents)**

## Strings
* Use single quotes `''` for strings.
```javascript
//bad
let name = "Ada Lovelace";

let name = `Ada Lovelace`;

//good
let name = 'Ada Lovelace';
```

* Strings that cause the line to go over 100 charachters should not be written across multiple lines using string concatenation.
```javascript
//bad
let message = 'This is a super long error that was thrown because ' +
  'of Batman. When you stop to think about how Batman had anything to do ' +
  'with this, you would get nowhere fast.'; 

//good
let message = 'This is a super long error that was thrown because of Batman. When you stop to think about how Batman had anything to do with this, you would get nowhere fast.';
``` 

**[⬆ back to top](#table-of-contents)**

## Variables

**[⬆ back to top](#table-of-contents)**

## Comparison Operators & Equality

**[⬆ back to top](#table-of-contents)**

## Blocks

**[⬆ back to top](#table-of-contents)**

## Comments
* Use `//** ... */ for multiline comments.`
```javascript
// bad
// make() returns a new element
// based on the passed-in parameter
function make(name) {
   ...
return element;
}

// good
/**
* this is a long comment
* make() returns a new element
* based on the passed-in parameter
*/
function make(name) {
   ...
return element;
}

```

**[⬆ back to top](#table-of-contents)**

## Commas

**[⬆ back to top](#table-of-contents)**

## Semicolons

**[⬆ back to top](#table-of-contents)**

## Accessors

**[⬆ back to top](#table-of-contents)**

## jQuery

**[⬆ back to top](#table-of-contents)**