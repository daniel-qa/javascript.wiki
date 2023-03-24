https://ithelp.ithome.com.tw/articles/10192739

那麼，假設我們希望在定義函式的當下就呼叫它：

先加個小括號 () 把這個函式包起來：
```
(function doSomething ( i ){
  // 做某事...

})
```
因為要呼叫它，所以在後面再加個小括號 ()
```
(function doSomething ( i ){
  // 做某事...

})(123)
看出來了嗎？
```

* 一般的呼叫方式：
```
doSomething(123);
```
函式宣告當下即呼叫：
```
(function doSomething ( i ){
  // 做某事...

})(123);

```

* 範例

```

for( var i = 0; i < 5; i++ ) {

  (function(x){
    // 將原本的 1000 改成 1000 * x
    window.setTimeout(function() {
      console.log(x);
    }, 1000 * x);
  })(i);

}
```