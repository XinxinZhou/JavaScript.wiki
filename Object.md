JavaScript 有三种对象属性，prototype，class，extensible.
prototype相当于父类属性.
class是一个字符串，用于表示对象的类型信息.
extensible，可拓展性，表示是否可以给对象添加新属性.

var obj = {
  x:1,
  get r(){return this.x;},
  set r(newvalue){this.x = newvalue;}
}
obj.r = 2; //调用setter r();
console.log(obj.r); // 调用getter r(), 输出x.


