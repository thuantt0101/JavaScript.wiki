# initialize Object
* Link: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries
`var emptyObject={};

var personObject= {
	firstName : "Trần",
	lastName: "Thuận"	
}
`
# Function of object 
`Object.keys, values, entries
For plain objects, the following methods are available:

Object.keys(obj) – returns an array of keys.
Object.values(obj) – returns an array of values.
Object.entries(obj) – returns an array of [key, value] pairs.

`
# Converting an Object to a Map 
`
const obj = { foo: 'bar', baz: 42 }; 
const map = new Map(Object.entries(obj));
console.log(map); // Map { foo: "bar", baz: 42 }
`
* Example
`
//1.1 initialize object
const obj ={
		Ho:"Tran",
		Ten: "Thanh Thuan"
}
//1.2 Converting an Object to a Map
const map = new Map(Object.entries(obj));

//Log to console window
console.log(map);
`
# Example
`
/**
 *Context: Declare object
 *Insert data for object
 *loop through object and print the value of object 
 */

function Hello() {
	document.writeln("Hello JavaScript" + "<br>");
	
	document.writeln("==================================" + "<br>");

}

Hello()

//1.1 initialize object
var personObject= {
	firstName : "Tran",
	lastName: "Thuan"	
}

//1.2 Convert object to array
var personObjectArrayKey = Object.keys(personObject)
var personObjectArrayValue  = Object.values(personObject)
var personObjectEntire= Object.entries(personObject)

//1.3 loop over an array
for(var o in personObjectArrayKey){
	document.writeln(personObjectArrayKey[o] + "<br>");	
}

document.writeln("==================================" + "<br>");

for(var o in personObjectArrayValue){
	document.writeln(personObjectArrayValue[o] + "<br>");
}

document.writeln("==================================" + "<br>");

for(var o in personObjectEntire){
	document.writeln(personObjectEntire[o]+"<br>");
}
`