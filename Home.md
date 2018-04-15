# Welcome to the Javascript-higher-order-functions- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>


[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-a-little-bit-about-this-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-an-own-high-order-function-/wiki)
***

Higher-order functions are functions which take as arguments another functions or return functions as their result.
The functions given as arguments are known as [callback functions](https://developer.mozilla.org/en-US/docs/Glossary/Callback_function).
A simple example could be as follows:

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

//Call - "callbackFunction" is not executed in the parameter 
//and will be called later within "mainFunction"
console.log(mainFunction(2, 2, callbackFunction));//Outputs 4

``` 
One thing which is important to understand is that _**callbackFunction**_ could be defined differently (e.g. `return x + y`) and it will still work fine. Following this insight, High-order functions give the developer a certain flexibility to change or write callback functions as they need it whithin a specific frame.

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

Javascript offers already useful Higher-order functions. The following functions listed are used in this project:
1. [_**forEach()**_](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
2. [_**map()**_](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
3. [_**filter()**_](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
4. [_**reduce()**_](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce)
5. [_**reduceRight(**_)](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/ReduceRight)
6. [_**sort()**_](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)

The first five ( _**sort()**_ excluded ) have some parameters in common which could be used in a callback function:
* _**currentValue**_ : Gives access to the current value in an array
* _**index**_ : Gives access to the index for the current value in an array
* _**array**_ : The array which is processed by the High-order function
 

# Content
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-higher-order-functions-/blob/master/wiki_images/Figure1.JPG)

The user input seen in the picture above is the one which is used for all examples.

* 🅱️ utton "_FOREACH_": Shows all elements and the specific index of user input
* 🅱️ utton "_MAP_": Calculates the square of the unicode values which is extracted by separating characters
* 🅱️ utton "_FILTER_": Filters all chracters which unicode values difference is smaller than zero - the calculation is done with the next right neighbour character 
* 🅱️ utton "_REDUCE_": Calculates the product of all unicode values of user input
* 🅱️ utton "_REDUCE RIGHT_": Reverse the user input
* 🅱️ utton "_SORT_": Sorts the user inputs characters from lowest to highest value


The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.
