# js 中的 callback

[#](https://blog.csdn.net/w_t_y_y/article/details/120202059)

**用 callback 的核心目的，最主要是為了將函式調用「往外調」，實現名稱的泛型，或者更準確地說，是實現行為的泛型。**

在大多数编程语言中，函数的形参总是从外向内传递参数，但在JS中，如果形参碰到“关键字” callback 则完全相反，它表示从内向外反向调用某个外部函数。

* **範例 1**

```
var fs = require("fs");
var c
 
function f(param) {
    console.log(param)
}
 
function writeFile() {
    fs.writeFile('input.txt', 'fs.writeFile 写入文件的内容', function (err) {
        if (!err) {
            console.log("文件写入完成")
            c = 1
        }
    });
}
 
c = 0
writeFile()
f(c)
```

**打印结果为0，因为程序运行到writeFile()这一行的时候，是一个比较耗时的IO操作，JS碰到这种操作并不会停在原地一直等待直到函数执行完毕，而是直接运行下一条代码（即f(c)），而此时 c = 1这一行代码其实并没有被执行到，所以打印出来的结果还是0 !，如果希望打印1，可以使用第二步的代码：**


* **範例 2**

```
var fs = require("fs");
var c
 
function f(param) {
    console.log(param)
}
 
function writeFile() { 
    fs.writeFile('input.txt', 'fs.writeFile 写入文件的内容', function (err) {
        if (!err) {
            console.log("文件写入完成")
            c = 1
            f(c)
        }
    });
}
 
c = 0
writeFile() 
```

**这样结果是对的，但是改成这样并不完美，因为这么做就相当于将f()写死在writeFile()里了**

如果此处我想根据不同的场景调用不同的函数还要写几个不同的writeFile()，而他们之间的区别仅仅是最后调用的那个函数不同，这里就体现callback的作用了
（**准确地说callback并不真的是Javascript里的关键字，只是大家都约定成俗把callback这个单词作为回调函数的默认选择**)。

看下使用回调函数后的代码：

* **範例 3** 

回调函数写法

```
var fs = require("fs");
 
function f(param) {
    console.log(param)
}
 
function writeFile(callback) { //callback，表示这个参数不是一个普通变量，而是一个函数
    fs.writeFile('input.txt', 'fs.writeFile 写入文件的内容', function (err) {
        if (!err) {
            console.log("文件写入完成")
            c = 1
            callback(c) // 因为我们传进来的函数名是f()，所以此行相当于调用一次f(c)
        }
    });
}
var c = 0
writeFile(f) // 函数f作为一个参数传进writeFile函数
```


* **範例 4** 

匿名回调函数

```
var fs = require("fs");
 
function writeFile(callback) { 
    fs.writeFile('input.txt', '我是通过fs.writeFile 写入文件的内容', function (err) {
        if (!err) {
            console.log("文件写入完毕!")
            c = 1
            callback(c) 
        }
    });
}
var c = 0
writeFile(function (param) {
    console.log(param)
})
```


**範例 3：具名回呼函式**

在範例 3 中，回呼函式 f 是預先定義的具名函式。

然後，將這個具名函式 f 作為參數傳遞給 writeFile 函式。

這種方式適合於當你需要在多個地方重複使用同一個回呼函式時。

**範例 4：匿名回呼函式**

在範例 4 中，回呼函式是在調用 writeFile 函式時直接定義的，它是一個匿名函式（沒有名稱的函式）。

這種方式適合於當回呼函式只在一個地方使用，或者回呼函式的邏輯相對簡單時。

使用匿名回调函数可以使代码更加的简洁，可读性提高。

* **總結**

它們的最終效果是相同的：在文件寫入完成後，都會執行一個函式，該函式會將 c 的值輸出到控制台。

它們的差異在於回呼函式的定義方式：

**使用具名函式可以提高程式碼的重用性，而使用匿名函式可以使程式碼更簡潔。**

**如果回呼函式需要在多個地方使用，或者邏輯較複雜，建議使用具名回呼函式。**

**如果回呼函式只在一個地方使用，或者邏輯很簡單，可以使用匿名回呼函式。**

實際上，在現今的javascript開發中，由於有許多工具，和框架，所以匿名函式的使用頻率遠高於具名函式。

***

## callback 函式可以傳遞的類型通常有：

* **1 錯誤物件（Error）：錯誤處理。**
* **2 結果物件（Result）：操作成功後返回的數據。**
* **3 Promise 物件：表示異步操作結果的承諾。**

通常，最常見的做法是錯誤優先回調模式，即錯誤是第一個參數，結果是第二個參數。

這些方式可以根據需求來選擇使用，