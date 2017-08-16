## 什么是 web worker？
web worker 是运行在后台的 JavaScript，独立于其他脚本，不会影响页面的性能。
### 终止 web worker
web worker被创建后，会一直监听消息，直到被终止。    
使用 terminate() 方法来终止 web worker，终止后 web workder 占用的浏览器和计算机资源会被释放。