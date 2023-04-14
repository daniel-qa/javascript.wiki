> DOM 操作

https://www.lambdatest.com/blog/how-to-find-hidden-elements-in-selenium-webdriver-with-java/

https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementsByClassName
* 獲取所有具有“測試”類的元素：
```
document.getElementsByClassName("test");
```

* 獲取同時具有“紅色”和“測試”類的所有元素：
```
document.getElementsByClassName("red test");
```

* 獲取 ID 為“main”的元素內具有“test”類的所有元素：
```
document.getElementById("main").getElementsByClassName("test");
```
* 獲取類為“test”的第一個元素，或者undefined如果沒有匹配的元素：
```
document.getElementsByClassName("test")[0];
```

* 設定 display
```
element.style.display ='block';
element.style.display ='none';

document.getElementById("main").getElementsByClassName("test").style.display ='block';
```
