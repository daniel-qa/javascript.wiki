# js 中的 callback

[#](https://blog.csdn.net/w_t_y_y/article/details/120202059)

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
