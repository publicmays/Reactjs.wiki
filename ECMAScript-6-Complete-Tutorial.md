#### [Resource](http://qnimate.com/post-series/ecmascript-6-complete-tutorial/)
> JavaScript is a superset of ECMAScript scripting language. ECMAScript forms the language base for JavaScript, JScript and ActionScript. In this tutorial series we will look at ECMAScript 6, a new version of ECMAScript providing a new set features and fixes to JavaScript. ECMAScript6 is also called as “ES6″, “Harmony” and “ES.next”.

##### ```let```
* ```let``` keyword limits the variables accessibility upto a block, statement or expression.
```JS
if(true)
{
    let x = 12;
    alert(x); //alert's 12
}

alert(x); //x is undefined here
```
##### ```const```
*  define read only variables
```JS
const x = 12;

//an constant 'x' is already available in this scope therefore the below line throws an error when you are try to create a new x variable.
const x = 13;

if(true)
{
    //an constant 'x' is available in this scope but not defined in this scope therefore the below line will not throw error instead define a new "x" inside this scope.
    const x = 13;
   
    //here 'y' is available inside this scope not outside this scope
    const y = 11;
}

//here creating a new 'y' will not throw an error because no other 'y' is available in this scope(i.e., global scope)
const y = 12;
```
##### JavaScript Function Return Multiple Values
```JS
function function_name()
{
    return [1, 6, 7, 4, 8, 0]; //here we are storing variables in an array and returning the array
}

var q, w, e, r, t, y;

//Here we are using ES6's array destructuring feature to assign the returned values to variables.
//Here we are ignoring 2 and 4 array indexes
[q, w, , r, , y] = function_name();

alert(y);//y is 0
```
##### Default Function Arguments Values in JavaScript
```JS
var object = {x: 12, y: 67};

//Here object's property names are matched with the global variables names for assigning.
var {y, x, z} = object;

alert(x); //x is 12

x = 34;
alert(x); //x is 34

alert(object.x); //object.x is 12

alert(z); //z is undefined
```
```JS
//The default object will have equal sign instead of colon. Inside object will be as usual
function function_name({x = 12, y = 13} = {})
{
    alert(x); //x is 12
    alert(y); //y is 19
}

function_name({y: 19});
```
##### JavaScript "..." Operator
* AKA "spread" operator
* applied on an array it expands the array into multiple variables in syntax wise. And when its applied to an function argument it makes the function argument behave like array of arguments
* spread operator to take indefinite number of arguments
```JS
//args variable is an array holding the passed function arguments
function function_one(...args)
{  
    console.log(args);
    console.log(args.length);
}

function_one(1, 4);
function_one(1, 4, 7);
function_one(1, 4, 7, 0);


function function_two(a, b, ...args)
{
    console.log(args);
    console.log(args.length);
}

//"args" holds only 7 and 9
function_two(1, 5, 7, 9);
```

> Further Resources [Github ECMAScript 6 Learning](https://github.com/ericdouglas/ES6-Learning)