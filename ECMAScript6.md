# ECMAScript 6
## let 和 const

```javascript
 "use strict";
       {
            let a = '123';
            var b = 'abc';
       }
      
        console.log(b); // 输出abc
        console.log(a); //报错 Uncaught ReferenceError: a is not defined
```
```javascript
var a = [];
for (var i = 0; i < 10; i++) {
  a[i] = function () {
    console.log(i);
  };
}
a[6](); // 10
```
```javascript
var a = [];
for (let i = 0; i < 10; i++) {
  a[i] = function () {
    console.log(i);
  };
}
a[6](); // 6
```