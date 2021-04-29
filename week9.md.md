# 第九周筆記
```
// 第一種寫法，直接宣告函數
function sub(a,b) {         
  return a-b;
}

// 第二種寫法，將匿名函數指定給變數。(可多個變數指向同一個，當參數)
var add = function(a,b) {     
  return a+b;
}
console.log("add(3,5)=", add(3,5), " sub(7,2)=", sub(7,2));

+會連在一起
,會有空格

微分
function df(f, x) {
  var dx = 0.001;
  var dy = f(x+dx) - f(x);
  return dy/dx;

each
function each(a, f) {
  for (var i in a) {
    f(a[i]);
  }
}
}

```