# Welcome to the Javascript-higher-order-functions- wiki!

Higherorder functions in Javascript are known as [callback functions](https://developer.mozilla.org/en-US/docs/Glossary/Callback_function).
They are functions which are used as an argument in another function or return a function as a result.
An simple example could be as follows:

```javascript

function mainFunction(a, b, callback)
{
    var result = callback(a, b);
	
    return result; 
}

function callbackFunction(x, y)
{
   return x * y;
}

//Call
console.log(mainFunction(2, 2, callbackFunction));//Outputs 4

``` 
One thing which is important to understand is that _**callbackFunction**_ could be defined differently (e.g. `return x + y`) and it will still work fine. Following this insight, High-order functions gives the developer a certain flexibility to change or write callback functions as they need it whithin a specific frame.

Another way is to write a callback function as an anonymous function, like this:

```javascript

function mainFunction(a, b, callback)
{
    var result = callback(a, b);
	
    return result; 
}

//a = 2 and b = 2
var output = mainFunction
(
	2,
	2,
	function(x,y)
	{
		return x * y;
	}

)

console.log(output)//Outputs 4

```
The anonymous version could be often seen in [jQuery](https://www.w3schools.com/jquery/jquery_callback.asp).

Javascript offers already useful Higher-order functions. The following listed are used in this project:
1. [_**forEach()**_](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
2. [_**map()**_](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
3. [_**filter()**_](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
4. [_**reduce()**_](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce)
5. [_**reduceRight(**_)](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/ReduceRight)
6. [_**sort()**_](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)

Those six have some properties in comon, like: 


STILL IN WORK!
