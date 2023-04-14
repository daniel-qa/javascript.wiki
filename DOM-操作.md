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