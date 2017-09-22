这节不偏题！！！  

控制台或git bash进入项目路径并执行命令`git checkout 3-return-file`，这时我们的项目目录如下：  
![目录截图](./asserts/files3.jpg)  
新增了static目录，里面包含一个index.html文件，同时index.js与read-file.js也做了变动。  

先看下新增的index.html文件：  
```html
<!doctype html>
<html>
    <head>
        <title>首页</title>

        <style>
            h3{color: #a00; }
        </style>
    </head>

    <body>
        <h3>
            Hello World
        </h3>
    </body>
</html>
```
呃，不小心让这个hello world文件占了16行，失误啊失误，咱将就着先看看。不懂html语法的到角落里画圈圈去，这个文件只有一个内容为“Hello World”的h3标签，并给它设置了文字颜色为#a00(红色)。再看一下index.js文件:  
```js
const { readFile } = require( './read-file.js' )

const PORT = 8090

http.createServer( ( req, res ) => {
    let filename = path.join( __dirname, 'static/index.html' )
    readFile( filename, ( err, content ) => {
        res.end( content )
    })
}).listen( PORT )
```  
同样使用res.end方法，不过是将之前直接返回字符串“hello world”的方式换成返回index.html的内容而已。方法`readFile`是之前read-file.js文件导出的，它只是将fs.readFile方法再做了一次封装，不用手动设置编码方式为'utf-8'，文件如下：  
```js
const fs = require( 'fs' )

exports.readFile = ( filename, cb = () => 0 ) => {
    fs.readFile( filename, 'utf-8', cb )
}
```  

可以启动项目看一下效果如何，控制台进入项目目录并执行`node index.js`命令，访问[localhost:8090](http://localhost:8090)将会看到如下效果：  
![浏览器截图](./asserts/view1.jpg)  
只看文字大小粗细与颜色就知道，项目很成功，确实是我们想要的效果。客户端能看到我们服务端的文件了，这代表我们已经成功了一大半，如果再改成客户请求不同路径返回不同文件，那岂不是就成功了！  

先别急着得意，小心乐极生悲哦~
