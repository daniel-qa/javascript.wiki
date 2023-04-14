* [DOM 操作](https://github.com/daniel-qa/javascript/wiki/DOM-%E6%93%8D%E4%BD%9C)

* [變數](https://github.com/daniel-qa/javascript/wiki/%E8%AE%8A%E6%95%B8)

* [function](https://github.com/daniel-qa/javascript/wiki/function)

* [callback function](https://github.com/daniel-qa/javascript/wiki/callback-function)

### URL.searchParams.get() 抓取網址中GET參數

* Example

>目的：想要取得網址中"id的值

http://localhost/test.html?id=21&name=Jason

* Step1 取得網址
利用location.href取得網址，並存入變數
```
var getUrlString = location.href;
```

* Step2 將網址 (字串轉成URL)
```
var url = new URL(getUrlString);
```

* Step3 使用URL.searchParams + get 函式  (括弧裡面帶入欲取得結果的KEY鍵值參數)

```
url.searchParams.get('id'); // 回傳 21
url.searchParams.get('name'); //回傳 jason
```

* 練習

https://www.w3schools.com/js/tryit.asp?filename=tryjs_comments1