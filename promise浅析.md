# promise浅析

## 为什么说promise是一个前端开发中的概念，后端开发中不太用到
首先promise的使用场景，是应用在异步操作上，最典型的就是发一个http请求。如此常用的场景，在后端开发中也是同样常见，为何后端开发领域没有类似promise的实现？个人理解是，不需要，因为后端语言通常都支持多线程，而js是单线程，这是这个问题关键区别所在。



<img src="https://github.com/DavidHaoming/article/blob/master/img/js.png" width = "600" div/>
<img src="https://github.com/DavidHaoming/article/blob/master/img/java.png" width = "600" div/>

从上图来看，其实本质上是一样的，js引擎为其提供了多线程的机制。但不同的是，请求后的操作，js必须放回主线程去运行，所以这时就需要回调函数和事件监听来实现这个目的，而promise正式为了简化这个过程而被约定出来

## promise本质上只是一个语法糖
首先先来看一个基本的xhr请求
```js
//创建XHR对象 
var xhr = new XMLHttpRequest(); 
xhr.onreadystatechange =  function(){ 
    if(xhr.readyState == 4){ 
        if((xhr.status >=200 && xhr.status < 300 ) || xhr.status == 304 ){ 
            alert(xhr.responseText); 
        }else{ 
            alert("Request was unsuccessful : " + xhr.status); 
        } 
    } 
}   
//读取example文本 
xhr.open("get",url,true); 
xhr.send(null);
```
这样写有两个缺点，第一是关注点不分离，第二是会有回调地狱，这在代码量变大时会成为问题
，改造一下看看
```js
function NewXHR(asyncOperation) {
  var deferredSuc;
  var deferredRej;
  this.then = function(suc, rej) {
    deferredSuc = suc;
    deferredRej = rej;
  };
  function resolve(successData) {
    setTimeout(function() {
      deferredSuc(successData);
    });
  }
  function reject(rejectData) {
    setTimeout(function() {
      deferredRej(rejectData);
    });
  }
  asyncOperation(resolve, reject);
}

new NewXHR(function(resolv, reject) {
  var a = 1;
  var b = 2;
  setTimeout(function() {
    if (true) {
      resolv(1);
    } else {
      reject(2);
    }
  });
}).then(
  function(data) {
    console.log(data);
  },
  function(data) {
    console.log(data);
  }
);
```

## promise使用时需要记住的机制
* catch只是then的语法糖
* then和catch都会返回新的promise，这个新的promise的状态，取决于前一个promise的处理情况
* return可以打断promise的状态，返回新的promise对象或者其他
* return promise对象和return其他时候的区别需要注意
* return主要是为了链式调用
关于promise的具体api简易查阅官方文档

[promise api文档](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Promise/then)