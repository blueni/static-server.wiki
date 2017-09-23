不废话，直接控制台或git bash执行命令`git checkout 4-parse-url`，这节项目目录如下：  
![目录截图](./asserts/files4.jpg)  

这一节也相当简单，只新增了一个parse-url.js文件，内容如下：  
```js
const url = require( 'url' )

class ParseURL{

    constructor( str = '' ){
        this.originUrl = str
        this.parsedUrl = url.parse( str )
    }

    getFileName(){
        return this.parsedUrl.pathname        
    }

}

module.exports = ParseURL

let uri = 'http://www.baidu.com/a/b/app.js'
let pUrl = new ParseURL( uri )

console.log( '测试链接：', uri )
console.log( '对应文件名是：',  pUrl.getFileName() )
```  
代码开始就引入了node内置`url`模块，该模块的功能就是用来处理url的，简单实用名儿也好记。文件中定义了一个名为`ParseURL`的类，它接收一个字符串(url)作为参数，提供一个getFileName方法获取字符串的文件名部分(其实是url的pathname部分)，最后四行代码对其进行了测试。光说不顶用，跑起来瞅着，控制台进入项目目录并执行`node parse-url.js`命令，结果如下：  
![截图](./asserts/repl4.jpg)  
如我们所料，'http://www.baidu.com/a/b/app.js'的文件名部分为'/a/b/app.js'。想象一下，如果这个路径就是我们项目静态文件的路径，把这个路径对应的文件返回给客户端，服务器是不是就成功了。貌似有理，下节就这样试试。直到目前，是不是感觉每节课程都相当简单，别着急，接下来这节课即使是很多前端老鸟看起来都会有些吃力哦。  

下节难度再次预警，要做好咬牙看下去的准备哦~
