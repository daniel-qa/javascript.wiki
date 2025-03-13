https://ithelp.ithome.com.tw/articles/10192739

## 定義函式的當下就呼叫執行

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
```

**範例**

```
(async () => {
  
})();
```

**(...)() 這個格式表示「立即調用函式」，也就是說，當 JavaScript 解析器讀到這段程式碼時,，它會立刻執行這個函式**

**簡單來說，(...)() 確保了函式在它被定義的那一刻就立刻執行，而不是在之後的某個時間點被呼叫。**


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