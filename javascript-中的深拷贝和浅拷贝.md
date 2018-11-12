## 基本类型 和 引用类型

1. ECMAScript 中的变量类型分为两类：

- 基本类型：undefined,null,布尔值(Boolean),字符串(String),数值(Number)
- 引用类型: 统称为Object类型，细分的话，有：Object类型，Array类型，Date类型，Function类型等。

2. 不同类型的存储方式：

**基本数据类型** 保存在栈内存，形式如下：栈内存中分别存储着变量的标识符以及变量的值。

![1](https://user-images.githubusercontent.com/13563685/48336223-cc324a00-e69a-11e8-9359-5efdd8118dde.png)

**引用类型** 保存在堆内存中，栈内存存储的是变量的标识符以及对象在堆内存中的存储地址，当需要访问引用类型（如对象，数组等）的值时，首先从栈中获得该对象的地址指针，然后再从对应的堆内存中取得所需的数据。

![2](https://user-images.githubusercontent.com/13563685/48336235-d05e6780-e69a-11e8-9b77-66ff1c39e6d1.png)

3. 不同类型的复制方式
_基本类型的复制_：当你在复制基本类型的时候，相当于把值也一并复制给了新的变量。
_引用类型的复制_：当你在复制引用类型的时候，实际上只是复制了指向堆内存的地址，即原来的变量与复制的新变量指向了同一个东西。 

> 对于仅仅是复制了引用（地址），换句话说，复制了之后，原来的变量和新的变量指向同一个东西，彼此之间的操作会互相影响，为浅拷贝。
而如果是在堆中重新分配内存，拥有不同的地址，但是值是一样的，复制后的对象与原来的对象是完全隔离，互不影响，为 深拷贝。

_**深浅拷贝的主要区别就是：复制的是引用(地址)还是复制的是实例。**_

- Array 的 slice 和 concat 方法并不是真正的深拷贝。在var a = [[1,2,3],4,5];时不能深拷贝第二层。
 _**slice**_
```
var a = [1,2,3];
var b = a.slice(); //slice
console.log(b === a);
a[0] = 4;
console.log(a);
console.log(b);
```
![1](https://user-images.githubusercontent.com/13563685/48329512-1956f180-e684-11e8-9d9b-6292666643b0.png)
**_concat_**
```
var a = [1,2,3];
var b = a.concat();  //concat
console.log(b === a);
a[0] = 4;
console.log(a);
console.log(b);
```
![2](https://user-images.githubusercontent.com/13563685/48329520-2378f000-e684-11e8-9fba-1b51485aa7bb.png)
_**说明slice不是深拷贝的例子**_
```
var a = [[1,2,3],4,5];
var b = a.slice();
console.log(a === b);
a[0][0] = 6;
console.log(a);
console.log(b);
```
![3](https://user-images.githubusercontent.com/13563685/48329527-2a076780-e684-11e8-8743-b6e52f9fd852.png)
- jQuery中的 extend 复制方法。该方法可以用来扩展对象，这个方法可以传入一个参数:deep(true or false)，表示是否执行深复制(如果是深复制则会执行递归复制)。

> var obj_extend = $.extend(true,{}, obj); //extend方法，第一个参数为true，为深拷贝，为false，或者没有为浅拷贝。

_**深拷贝**_
```
var obj = {name:'xixi',age:20,company : { name : '腾讯', address : '深圳'} };
var obj_extend = $.extend(true,{}, obj); //extend方法，第一个参数为true，为深拷贝，为false，或者没有为浅拷贝。
console.log(obj === obj_extend);
obj.company.name = "ali";
obj.name = "hei";
console.log(obj);
console.log(obj_extend);
```
![8](https://user-images.githubusercontent.com/13563685/48329674-b44fcb80-e684-11e8-979d-db4722418956.png)
_**浅拷贝**_
```
var obj = {name:"xixi",age:20};
var obj_extend = $.extend(false,{}, obj); //extend方法，第一个参数为true，为深拷贝，为false，或者没有为浅拷贝。
console.log(obj === obj_extend);
obj.name = "heihei";
console.log(obj);
console.log(obj_extend);
```
![9](https://user-images.githubusercontent.com/13563685/48329681-bc0f7000-e684-11e8-8e63-55b9f31b00a7.png)
- JSON 对象的 parse 和 stringify。JOSN 对象中的 stringify 可以把一个 js 对象序列化为一个 JSON 字符串，parse 可以把 JSON 字符串反序列化为一个 js 对象，这两个方法实现的是深拷贝。
```
var obj = {name:'xixi',age:20,company : { name : '腾讯', address : '深圳'} };
var obj_json = JSON.parse(JSON.stringify(obj));
console.log(obj === obj_json);
obj.company.name = "ali";
obj.name = "hei";
console.log(obj);
console.log(obj_json);
```
![10](https://user-images.githubusercontent.com/13563685/48329686-c0d42400-e684-11e8-93c2-b5571408075a.png)