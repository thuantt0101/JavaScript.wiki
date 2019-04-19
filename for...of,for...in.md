# for...of
> var employees= [ {name:'Thuan',age:20},{name:'thanh',age:21},{name:'tran',age:22}]
***
> for(var employee of employees){
***
> console.log(employee['name'],employee['age']);
}
***

* example
`
var employees= [
    {name:'Thuan',age:20},
    {name:'thanh',age:21},
    {name:'tran',age:22}
]

for(var employee of employees){
    console.log(employee['name'],employee['age']);
}

var content = '';
for(var employee of employees){
    content +='<li>'+employee.name + '</li>';
}

document.getElementById('contact-list').innerHTML=content;
`
# for...in : loop for key in object
`
var myDog={
    name:'Dan',
    age:1,
    weight:5
};

for(var key in myDog){
    console.log(key,myDog[key]);
}


`