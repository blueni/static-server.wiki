先把服务器的事放一放，强势插入node的路径介绍，这节有了解的可以直接跳过去看下一节。  

路径处理是所有后台服务必须具备的功能，它是后端路由服务的基础，静态文件服务器的路由处理稍简单些，客户端的路径与服务端文件目录是一一对应的，处理起来相当方便。  

回归正题，还是老样子，先进入项目对应的标签，调用`git checkout 1-path-demo`，现在看到的即第一节的内容：  
![目录截图](./asserts/files1.jpg)  
与上节对比，只增加了一个`path-demo.js`文件，文件内容如下：  
```js
const path = require( 'path' )

function br(){
    console.log( '\r\n', '-'.repeat( 40 ), '\r\n' )
}

console.log( '\r\n' )
console.log( '路径名称:', __dirname )
br()

console.log( '文件名称:', __filename )
br()

console.log( '组合路径:', path.join( __dirname, 'index.js' ) )
```
没错，就这么几行代码，通篇都是console.log，让它先跟你混个眼熟吧，以后打招呼好认些。话说回来，path模块确实不需要多少功能，这里只示范了`path.join`方法，它能将多个分散的路径组合成一个完整路径。如path.join( '/a', 'b', 'c' )得到路径为a/b/c,path.join( 'a', '../b', 'c' )会得到路径b/c。根据这个功能，不难推测出客户端请求`url`时，取其`pathname`部分跟我们静态文件根目录一组合，就得到服务端真实文件路径，将这个文件返回给客户端就可以了。  

`path-demo.js`文件还有`__dirname`变量相信也与你混了个眼熟吧。这是个神奇的变量，它代表当前文件所在目录，只在**nodejs代码文件**中有效，在node的`REPL`环境下这个变量是不存在的。如下截图：  
![REPL截图](./asserts/repl1.jpg)  
进入`node`的`REPL`环境只需在控制台输入node命令就可以了，输入__dirname回车，然后你会看到控制台抛出`__dirname`变量没有被定义的错误。再试试运行我们`path-demo.js`的代码，进入项目路径执行`node path-demo.js`命令即可，如下截图：  
![REPL截图](./asserts/repl2.jpg)  
很顺利，`__dirname`变量没报错，是不是觉着很惊喜刺激？同理，文件中取了个相似名字的变量`__filename`，跟它兄弟`__dirname`差不多一个德行，它是当前文件完整路径跟文件名拼命成的字符串，也只在**nodejs代码文件**中有效，`REPL`环境下造成别去招惹它。  

path模块还有其它的功能，但我们教程用不上，有兴趣的童鞋可以自己去折腾，配合node的文件系统模块做一些批量处理文件的工作还是很顺手的。如统计项目代码总行数的[project-analysis](https://github.com/blueni/project-analysis)。  

路径漫漫其修远兮，path模块为您来求索！  
