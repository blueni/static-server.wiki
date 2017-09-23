这是本教程最后一节的内容，学完本节一个简单的静态文件服务器就能实现了。  

`git checkout 6-set-response`并查看项目结构：  
![目录截图](./asserts/files-last.jpg)  
根目录下删除了之前的path-demo.js与read-file.js文件，新增了mime.js文件，对response.js文件进行了进一步的扩展。static目录下新增了app.js与logo.png文件，相应index.html也有所改动。  

先看一下static目录下的变更吧，index.html文件里面增加了两行代码：  
```html
<!-- 引入图片 -->
<img src="./logo.png" id="img" />

<!-- 引入外部js文件 -->
<script type="text/javascript" src="./app.js"></script>
```  
logo.png文件不用多说，一张图片而已，看下app.js文件：  
```js
'use strict'

var img = document.getElementById( 'img' )

img.addEventListener( 'click', function(){
    alert( 'click logo' )
})
```  
由于该文件在浏览器执行，所以我们写回了es5的js风格代码以保证兼容性，内容很简单，找到图片标签并给它绑定了一个click事件，点击图片时弹出'click logo'窗口。  

分析服务端文件变更之前，先讲下上节遗留的IE浏览器下“不兼容”的问题。除非相当智能的浏览器，它们能根据服务端返回的文件内容去猜测该文件是什么类型的，这时服务端不指明文件类型给客户端也可以。然而IE不行，它坚决按照标准行事，只有服务端指明了返回的文件类型，浏览器才会按照该类型文件对应的规则去解析，而返回文件类型本身就是http协议标准，IE并没做错，我们的服务端应该在响应回客户端的响应头上多加上点东西以做文件类型说明。  

http协议规定文档类型标注在响应头的`Content-Type`字段，规则为`类型/后缀[; 编码]`方括号部分内容可省略。明白这一条，自然就清楚了为什么IE上样式解析不出来而且还乱码了，我们在响应头上标上它就ok。看下从response.js上截取下来的相关代码：  
```js
const mime = require( './mime.js' )
class Response extends _OriginResponse{

   header( ...args ){
       return this.setHeader( ...args )
   }

   type( ext = '' ){
       if( ext.startsWith( '.') ){
           ext = ext.substr( 1 )
       }
       let fileType = mime[ext] || 'text/plain'
       if( fileType.startsWith( 'text' ) ){
           fileType += '; charset=utf-8'
       }
       this.header( 'Content-Type', fileType )
   }

   sendFile( filename = '' ){
       let ext = path.extname( filename )
       this.type( ext )
       if( filename.indexOf( '.' ) < 0 || !fs.existsSync( filename ) ){
           this.end( 'Sorry,file not found!' )
           return
       }
       fs.createReadStream( filename ).pipe( this )
   }

}
```  
服务端响应对象有setHeader方法，可以直接设置响应头，我们新增一个header方法做与它一样的事情。响应头的`Content-Type`是一定要传回客户端的，用header方法写稍显麻烦，我们新增type方法，可直接用它来设置响应头的`Content-Type`，该方法接收文件后缀名作为参数，根据扩展名设置不同的`Content-Type`，所有text类型的都加上了编码为utf-8的标注。各后缀名对应的type类型可以根据mime.js得到，只有部分常见文件类型做了标注，可根据需要自行添加更多类型：  
```js
module.exports = {
    html: 'text/html',
    css: 'text/css',
    js: 'application/javascript',
    json: 'application/json',
    png: 'image/png',
    jpg: 'image/jpeg',
    text: 'text/plain',
}
```  
最后sendFile方法也进行了改写，归功于node管道流的概念，fs模块的createReadStream与res对象都是管道流，可以使用pipe方法直接把一个流里面的内容全部输出到另一个流，所以我们再也不需要之前的read-file.js文件了。  

改变只有这些，控制台进入项目目录并运行`node index.js`命令，打开'localhost:8090/static/index.html'就能看到最终效果了：  
![浏览器截图](./asserts/view.jpg)  
点击图片果然不负众望，js代码也成功被执行到了：  
![浏览器截图](./asserts/view-last.jpg)  

我们的静态文件服务器教程到此全部完成，然而后端学习的路才刚刚开始，保持谦虚，继续学习，多逛逛大后端这片新天地。
