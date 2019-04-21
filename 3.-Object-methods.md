# Objects method
* When we call method in javascript
1. When function in an object as a propertity of object.
# Examples
*  Example 1
1. Declare an object
```
var myDog = {
    name:"my dog",
    age:1,
    bark: function(){
    console.log('Meo Meo');
    }
}
```
2. Call method in javascipt
myDog.bark();//Meo Meo

* Example 2
```
var bone = {
    weight : 0.5
}

var myDog = {
    name:"my dog",
    weight:5,
    age:1,
    bark: function(){
    console.log('Meo Meo');
    },
    eat : function(bone){
        this.weight=this.weight+bone.weight;
        return this;
    }
}


console.log('before eating',myDog.weight);
//eating
myDog.eat(bone);

console.log('after eating',myDog.weight);


```