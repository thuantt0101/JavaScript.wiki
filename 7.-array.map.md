#  array.map :Tạo array mới với số phần tử như nhau và với các giá trị mới
* Map dịch ra tiếng việt là ánh xạ.
* map là việc biến đổi một cái gì đó thành cái gì đó.
* Link: https://www.youtube.com/watch?v=FTqnh2iLj9M&list=PLkY6Xj8Sg8-uPZnTdScfuH0xD-O6Kb-V-&index=18
* Syntax:
```
arr.map(function(item){
//transform
return newValue
);
```
* Example

```
var numbers = [1,2,4,6];
var squareNumbers = numbers.map(function(x){
return x*x;
});

for(var i of squareNumbers){
    console.log(i);
};

//==>
//1
//4
//16
//36
```