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

##### Python like Multiline Strings In JavaScript
* Method 1
```JS
var string = "This is first line \n\
This is second line \n\
This is third line \n\
";
console.log(string);
```
* Method 2
```JS
var name = "narayan";
var x = `
My Name is ${name}.
My Profession is web development.
`;
console.log(x);
```
> Many browsers don’t yet support ECMAScript 6 therefore the above example may not work.
ECMAScript 6 template string also support string substitution feature as shown in the above example.

##### ```class```
```JS
class Student
{
    //constructor of the class
    constructor(name, age)
    {
        //"this" points to the current object
        this.name = name;

        this._age = age;
    }

    //member function
    getName()
    {
        return this.name;
    }

    setName(name)
    {
        this.name = name;
    }

    //getters and setters make a function accessible like a variable. They are used as wrappers around other variables.
    set age(value)
    {
        this._age = value;
    }

    get age()
    {
        return this._age;
    }
}

//class person inherits student class
class Person extends Student
{
    constructor(name, age, citizen)
    {
        //this points to the person class
        this.citizen = citizen;

        //call constructor of super class. "super" is an pointer to the super class object
        super(name, age);
    }

    getCitizen()
    {
        return this.citizen;
    }

    //overriding
    getName()
    {
        //we are calling the super class getName function
        return super.getName();
    }
}

//instance of student class
var stud = new Student("Narayan", 21);

//instance of person class
var p = new Person("Narayan Prusty", 21, "India");

stud.age = 12; //executes setter
console.log(stud.age); //executes getter
```

##### ```=>``` Function
```JS
//sum is the function name
//x and y are function parameters
var sum = (x, y) => x + y;

console.log(sum(2, 900)); //902
```

```JS
var sum = (x, y) => {
    x = x + 10;
    y = y + 10;
    return x + y;
}

console.log(sum(10, 10)); //40
```

```JS
function sum(p, q)
{
    console.log(p() + q()); //87
}

sum(a => 20 + 10, b => 1 + 56); //here we are passing two function objects
```

```JS
window.age = 12;

function Person(){
  this.age = 34;

  setTimeout(() => {
    console.log(this.age); //34
  }, 1000);

  setTimeout(function(){
    console.log(this.age); //12
  }, 1000);  
}

var p = new Person();
```

##### ```for of```
```JS
var array = [1, 3, 5, 7, 9];

//'i' references to the values of the array indexes
for(var i of array)
{
    console.log(i); //1, 3, 5, 7, 9
}
```
* Iterating an Custom Collection Object using “for of”
 * We need to implement Symbol.iterator property on an custom collection. Symbol.iterator returns a Iterator object i.e., a object with next() property. next() is invoked by for of until next() returns {value: undefined, done: true}. To continue looping and return an collection element next() has to return {value: element_value, done: false}.

```JS
var custom_collection = {
    elements:  [1, 4, 6, 9],
    size : 3,
    pointer :0,
    [Symbol.iterator]:  function(){
        var e = this.elements;
        var s = this.size;
        var p = this.pointer;
        return{
            next: function() {
                if(p > s)
                {
                    return { value: undefined, done: true };
                }
                else
                {
                    p++;
                    return { value: e[p - 1], done: false };
                }
            },
        };
    }
}

for(var i of custom_collection)
{
    console.log(i); //1, 4, 6, 9
}
```

##### ```yield``` & ```function*()```
* make JS generators
* JavaScript generators provide a new way for functions to return a collection and also a new way of looping(or iterating) through the elements of the returned collection
* Internally JavaScript creates a object with Symbol.iterator property from the yielded values which is what for of construct needs for iterating a collection.
* Old
```JS
function collection_name()
{
    return [1, 3, 5, 7];
}

var collection = collection_name();

for(var iii = 0; iii < collection.length; iii++)
{
    console.log(collection[iii]);
}
```

* New
```JS
function* collection_name()
{
    yield 1;
    yield 3;
    yield 5;
    yield 7;
}

for(var iii  of collection_name())
{
    console.log(iii);
}
```

##### ```0o``` literal
* “0o” is a new way of creating a number using octal value in ES6. Earlier to ES6, JS developers had to use “0” in front of numbers to specify its a octal number.
* JavaScript internally converts hexadecimal and octal numbers to decimal and then stores them as binary.
```JS
//Before ES6
var a = 012;
console.log(a); //10

//ES6
var b = 0o12;
console.log(b); //10
```

##### ```0b``` literal
* “0b” lets you create a number using binary of the number directly
```JS
var a = 0b11011101;
console.log(a); //221
```

##### ```Set``` Object
* collection of unique keys
```JS
//create a set
var set = new Set();

//add three keys to the set
set.add({x: 12});
set.add(44);
set.add("text");

//check if a provided key is present
console.log(set.has("text"));

//delete a key
set.delete(44);

//loop through the keys in an set
for(var i of set)
{
    console.log(i);
}

//create a set from array values
var set_1 = new Set([1, 2, 3, 4, 5]);

//size of set
console.log(set_1.size); //5

//create a clone of another set
var set_2 = new Set(set.values());
```

##### ```Set``` vs. ```WeakSet```
* behave differently when a object referenced by their keys gets deleted
```JS
var set = new Set();
var weakset = new WeakSet();

(function(){
    var a = {x: 12};
    var b = {y: 12};

    set.add(a);
    weakset.add(b);
})()
```
* One the above self invoked function is executed there is no way we can reference {x: 12} and {y: 12} anymore. Garbage collector goes ahead and deletes the key b pointer from “WeakSet” and also removes {y: 12} from memory. But in case of “Set”, the garbage collector doesn’t remove a pointer from “Set” and also doesn’t remove {x: 12} from memory.

* So “Set” can cause more garbages in memory. We can say that “Set” references are strong pointer whereas “WeakSet” references are weak pointers.
“WeakSet” keys cannot be primitive types. Nor they can be created by an array or another set.

```JS
var set = new Set([1,2,3,4]);

//cannot be created from array or another set
var weakset = new WeakSet();
weakset.add({a: 1}); //object reference must
```

* “WeakSet” doesn’t provide any methods or functions to work with the whole set of keys. For example: size, looping etc.

```JS
var set = new Set([1,2,3,4]);

//cannot be created from array
var weakset = new WeakSet();
weakset.add({a: 1}); //object reference must

console.log(set.size);//4
console.log(weakset.size);//undefined

for(var i of set)
{
    console.log(i); //1,2.3.4
}

//doesn't execute throws error
for(var i of weakset)
{
    console.log(i);
}

set.clear();
weakset.clear(); //This works
```

##### ```Map```
* collection of unique keys and corresponding values. Keys and Values can be object references or primitive types.
* 2D Arrays can store duplicate values but Maps don’t store duplicate keys, this is what makes it different from 2D arrays.
* A JavaScript “Set” object can store only keys but “Map” can store key and value pairs

```JS
//create a map
var map = new Map();

//add three keys & values to the map
map.set({x: 12}, 12);

//same key is overwritten
map.set(44, 13);
map.set(44, 12);

//check if a provided key is present
console.log(map.has(44)); //true

//retrieve key
console.log(map.get(44)); //12

//delete a key
map.delete(44);

//loop through the keys in an map
for(var i of map)
{
    console.log(i);
}

//delete all keys
map.clear();

//create a map from arrays
var map_1 = new Map([[1, 2], [4, 5]]);

//size of map
console.log(map_1.size); //2
```

##### ```Map``` vs. ```WeakMap```
```JS
var map = new Map();
var weakmap = new WeakMap();

(function(){
    var a = {x: 12};
    var b = {y: 12};

    map.set(a, 1);
    weakmap.set(b, 2);
})()
```
* One the above self invoked function is executed there is no way we can reference {x: 12} and {y: 12} anymore. Garbage collector goes ahead and deletes the key b pointer from “WeakMap” and also removes {y: 12} from memory. But in case of “Map”, the garbage collector doesn’t remove a pointer from “Map” and also doesn’t remove {x: 12} from memory.
* So “Map” can cause more garbages in memory. We can say that “Map” references are strong pointer whereas “WeakMap” references are weak pointers.

```JS
map.set(44, 12);

//throws invalid type error
weakmap.set(44, 13);

//doesn't work. throws errors
var map_1 = new WeakMap([[1, 2], [4, 5]]);
```

```JS
console.log(weakmap.size); //undefined


//loop through the keys in an map
for(var i of map)
{
    console.log(i);
}

//loop through the keys in an weakmap doesn't work
for(var i of weakmap)
{
    console.log(i);
}

//delete all keys
map.clear();

weakmap.clear(); //but this works
```

##### ```then```
* property of JavaScript “Promise” object. JavaScript “Promise” object lets you execute/call a function asynchronously. Promises were introduced in ECMAScript 6.
* There are many ways to call a JavaScript function asynchronously. But there was no predefined way of doing it. Many use setTimeout() to execute a function asynchronously. Here is code example on how to execute a function asynchronously using setTimeout()

* Old
```JS
function y1()
{
    console.log("Callback fired");
}

setTimeout(y1, 0);
```

* New
```JS
function y1(resolve, reject)
{
  console.log("Callback fired");
  resolve();
}  

//y1 is referenced by "then" property and is executed asynchronously.
var promise = new Promise(y1);

function success()
{
    console.log("Successful");
}
 
function error(e)
{
    console.log(e);
}

promise.then(success, error);
```

##### ```catch```
```JS
/*
Output:

Exception  
*/
 
var promise = new Promise(function(resolve, reject){
    throw "Exception";
    resolve();
});

function success()
{
    console.log("Successful");
}
 
function error(e)
{
    console.log(e);
}

function catched(e)
{
    console.log(e);
}

promise.then(success, error).catch(catched);
```
> Further Resources [Github ECMAScript 6 Learning](https://github.com/ericdouglas/ES6-Learning)