Welcome to the JS-UI5-Scholars-Training wiki!

# JavaScript

## 1. introduction
* JavaScript to program the behavior of web pages
* JavaScript is most commonly used as a client side scripting language. This means that JavaScript code is written into an HTML page. When a user requests an HTML page with JavaScript in it, the script is sent to the browser and it's up to the browser to do something with it.
* JavaScript can load content into the document if and when the user needs it, without reloading the entire page — this is commonly referred to as Ajax.

The fact that the script is in the HTML page means that your scripts can be seen and copied by whoever views your page. Nonetheless, to my mind this openness is a great advantage, because the flip side is that you can view, study and use any JavaScript you encounter on the WWW.
objects

## 2. Basic Syntax
* ### Data Types
**The ECMAScript standard defines six data types:**

_Six data types that are primitives:_
1. Boolean
2. Null
3. Undefined
4. Number
5. String
6. Objects

* ### Variables & Operators

```
var x, y;          // How to declare variables
x = 5; y = 6;      // How to assign values
z = x + y;         // How to compute values
````
JavaScript is a loosely typed or a dynamic language. Variables in JavaScript are not directly associated with any particular value type, and any variable can be assigned (and re-assigned) values of all types:
```
var foo;         // foo is undefined
var foo = 42;    // foo is now a number
var foo = 'bar'; // foo is now a string
var foo = true;  // foo is now a boolean

var foo = {firstName:"John", lastName:"Doe"};    // Object
````
**Operator**
<pre>+	Addition
-	Subtraction
*	Multiplication
/	Division
%	Modulus (Remainder)
++	Increment
--	Decrement</pre>

* ### Conditions
<pre>if( cond<sup>n</sup> ){
     //statements
}else  if ( cond<sup>n</sup>){
     //statements
}else { // stmt }</pre>
* ### Loops
<pre>
while( cond<sup>n</sup> ){
     //stmt
}</pre>
<pre>
do{
     //stmt
}while( cond<sup>n</sup> )
</pre>
</pre>

<pre>
for(initial<sup>n</sup> ; cond<sup>n</sup>; updat<sup>n</sup>; ){
    //execu<sup>n</sup>;
}
</pre>
<pre>

</pre>

* ### Arrays
````
//declaration
var arr = ["farhan","raju", "chatur", "rancho"];
````
**iterating through Array**
```
arr.forEach(printFun);
function printFun(arr){
console.log(arr);
}
````
**some functions**
* arr.toString()
* arr.join()
* arr.pop()
* arr.push()
* arr.splice(removefromindex,numberOfElements)
* arr.splice(insertionIndex,removalCount,elementsToInsert)
* arr.concat(arr2,arr3,...n)

```
<!DOCTYPE html>
<html>
<body>

<h1> Challenge Accepted?</h1>    
<button onclick="myVar=setInterval(typeWriter,50)">Yes</button>
<p id="demo"></p>

<script>
var i = 0;
var txt = 'Hey, Come on! Show me if you can type faster than me :-)';
var speed = 60;
var myVar;
function typeWriter(){
	if(i< txt.length){
	document.getElementById("demo").innerHTML += txt.charAt(i);
	i++	
	}
	else{
		clearInterval(myVar);
	}

}
</script>

</body>
</html>
````
```
Event and Event Handler:
      Define function simply
Add click event handler on any item dynamically.
element.addEventListener("click", myFunction);

Remove event handler:
element.removeEventListener("mousemove", myFunction);
````
```
<!DOCTYPE html>
<html>
<body>

<H3>Change the text of Button on double click!</H3>

<button id="demo">Double-click me.</button>

<script>
document.getElementById("demo").addEventListener("dblclick", function(){myFunction(10)});

function myFunction(x) {
    document.getElementById("demo").innerHTML = "I was double-clicked! with value of x= " + x;
}
</script>

</body>
</html>
````
```
function emp(fname,lname,gender,designation,salary){
       
        this.firstname = fname;
        this.lastname = lname;
        this.gender = gender;
        this.designation = designation;
        this.salary = salary;        
        this.promote=function(){
              this.salary += 10000
        }
}
````
