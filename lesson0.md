第0课，这里将真正开始node的学习。  

请先安装[git](https://git-scm.com/downloads)跟[node](https://npm.taobao.org/mirrors/node/v7.2.0/)，并设置好node的环境变量。  

先将项目克隆到本地，命令行进入项目并运行`node index.js`，打开浏览器查看[localhost:8090/static/index.html](http://localhost:8090/static/index.html)。  

可以看到浏览器上的内容如下：  
![浏览器截图](./asserts/view.jpg)  

已完成的项目文件结构如下：  
![目录截图](./asserts/files-last.jpg)  

这是本教程的终极目标，wtf,这么多的文件,是不是瞬间不想看了？别着急，我们一步步来，先
从简单的一两个文件开始。  

命令行或git bash下进入项目路径，执行`git checkout 0-create-server`进入我们第一节的
标签下，这时再看看项目文件：  
![目录截图](./asserts/files0.jpg)  
哦咩，就俩文件，现在心情总算可以美美哒。  

`package.json`是node项目包描述文件，请[点击链接](http://www.mujiang.info/translation/npmjs/files/package.json.html)查看相关说明。
打开`index.js`文件瞅瞅：  
![index.js截图](./asserts/index.js.jpg)  
空行注释什么都加上总共才10行，我称之为标准的hello world程序代码占用行数。  
第1行的#!/usr叭啦啦...是拿来凑数的，可以当作没看到，在整个项目中完全没有作用，不过这行并不
是乱写的哦，有兴趣的话可以去查找相关资料，绝对有彩弹。  

接下来的代码是不是让你怀疑它并不是js，其实它是，只不过鸟枪换炮，比你之前写的js版本稍微高一些，
这是es6代码，不太了解es6语法的话，可以[查看链接](http://es6.ruanyifeng.com/#README)学习
它的相关知识。  

再看看第3行跟4行：  
```js
const http = require( 'http' )
const PORT = 8090
```
简单定义了http跟PORT两个常量，http常量是使用node的require方法引进来的一个内置http模块。可以
查看[api文档](https://nodejs.org/dist/latest-v8.x/docs/api/http.html)了解它所具备的功能。
PORT常量是程序运行的端口。  

第6-8行：  
```js
http.createServer( ( req, res ) => {
    res.end( 'hello world!' )
}).listen( PORT )
```
使用http模块的createServer方法直接创建一个网络服务，该方法的回调函数就是我们处理用户请求的入口，
该回调函数有req与res两个参数，分别表示客户端请求对象与服务端响应对象。在函数内调用res.end方法
即返回客户一个'hello world'字符串。  

最后一行在控制台输出一条语句。一个网络服务器就这么创建完成了。现在再运行node index.js命令，刷新浏览器就能看到效果了。  
 ![浏览器截图](./asserts/view0.jpg)  
 
node实现服务器，简单、任性，有了它，一口气写十个都不怕~
