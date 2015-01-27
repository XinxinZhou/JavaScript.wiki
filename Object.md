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


***

* Serialization.
序列化指将对象的状态转换为字符串，也可以将字符串还原为对象。
JSON.stringify(), JSON.parse()可用来序列化和还原JavaScript对象.
JSON全称是"JavaScriptObjectNotation"---JavaScript对象表示法.
s = JSON.stringify(obj);
p = JSON.parse(s);

但有些对象无法用JSON.stringify和JSON.parse序列化和还原.


***

7.Array
`array.splice(index,**howmany**,item1,.....,itemX)`

javaScript, arguments可以灵活获取形参个数：
`	function arg() {`
		`var str =arguments.length;`
		`for(i = 0; i<str; i++)`
			`console.log(arguments[i]);`
	`};`
	`arg(1,2,3,4,'a,b,c');`



forEach.break
http://cwestblog.com/2011/06/30/javascript-foreach-with-breaking/