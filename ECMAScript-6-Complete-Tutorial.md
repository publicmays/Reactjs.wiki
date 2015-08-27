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