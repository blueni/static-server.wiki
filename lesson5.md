本节切换代码到相应课程之前，先讲下关于js原型链的问题，若早就把它弄明白了，我之前讲的这节会很难之类的话就当是我不经意间放出的pi  

原型链继承其实并没有类的继承抽象程度那么高，讲道理它应该比类继承更容易被理解才对，然而它确一直是jser们进阶时难以跨过的一道坎，实在另人百思不得其解...  

扯回正题，先看如下代码：  
```js
class A{}
class B extends A{}
class C extends B{}

let obj = new C
obj instanceof C        // true
obj instanceof B        // true
obj instanceof A        // true
```
这种继承确实是一目了然，真真没什么难度可言。先别得意，这是es6的实现，之前一直困扰诸多前端的继承可不是这样的，让我们换回es5版本来实现上述代码:  
```js
function A(){}
function B(){
    A.apply( this, arguments )
}
B.prototype = new A
B.prototype.constructor = B
function C(){
    B.apply( this, arguments )
}
C.prototype = new B
C.prototype.constructor = C

var obj = new C
obj instanceof C        // true
obj instanceof B        // true
obj instanceof A        // true
```
是不是整个人瞬间就不太好了，简单的一个继承而已，弄那么多乱七八糟的东西，婶婶都不能忍。但代码都贴出来了，还是忍忍看下去吧。es6之前，js是没有类的概念的，只能通过构造函数来实例化出新的对象。构造函数即上面的A B C这三个函数，实例的属性可以直接在构造函数里定义，实例的方法(以及公共属性)都在构造函数的prototype属性上定义。对于没有继承关系的单独一个构造函数来说，这并不比类的概念复杂。  

再看看难度高点的继承关系吧，上面代码只看A跟B的部分，es5需要3个步骤来写成B继承A。  
1. 在B构造函数里加上`A.apply( this, arguments )`，这里涉及到的js函数参数与对象冒充本文不作解析，不明白的只能自己再去百科了，简单来讲，它就是在B构造函数里面调用一次A方法，把A构造函数里实现的内容再重新在B的构造函数里面实现一遍，相当于class继承方式里的在constructor方法里面调用super方法，它继承了构造函数里面定义的属性部分。  
2. 加上`B.prototype = new A`，这样定义在A.prototype上的方法(以及公共属性)也在B.prototype上有了相应的值与引用。  
3. 最后别忘了加上`B.prototype.constructor = B`，它存在的目的就是上一句把B.prototype.constructor一不小心赋值为A了，我们把它改回来就是，so,构造函数的继承就此完成。  

是不是又纳闷了，明明上面的实现只是让子类拥有了父类的属性与方法而已，怎么它们之间就存在继承关系了？仔细想想确实是这么回事，继承关系是怎么来的，那条所谓的原型链用代码也解释不了在哪里。呃，收回上一句话，让我们用代码来解释这根链条在哪里:  
```js
// 每一个实例都有__proto__属性指向它构造函数的原型对象
obj.__proto__ == C.prototype            // true

// 因为上文定义C.prototype = new B，即(new B).__proto__ == B.prototype
C.prototype.__proto__ == B.prototype    // true

// 同理
B.prototype.__proto__ == A.prototype    // true
```  
soga，原来`__proto__`与`prototype`组合起来就是那根看不到的链条，就是这根链条维护着构造函数之间的继承关系。怎样，理解之后是不是觉得这种思想反而不如类的继承那样抽象。  

---

废话了太多，现在`git checkout 5-extends-response`查看第5节的代码：  
![目录截图](./asserts/files5.jpg)  
这节新增了static/style.css文件与response.js文件，同时static/index.html,index.js,parse-url.js这3个文件也有更新。先看看static/index.html文件变更的部分:  
```html
<!-- 引入外部css文件 -->
<link type="text/css" rel="stylesheet" href="./style.css" />
```  
之前写在页面内的样式被放到了外部的style.css文件中，打开style.css文件：  
```css
h3{
    color: #a00;
    text-align: center;
}
```  
只比之前多了一行样式，即设置h3文字居中显示，静态文件就这些变动，so easy。  

再看看属于服务端部分的代码变动吧，parse-url.js文件打开看就知道，只是删掉了上节用来测试的代码，不值一提。然后我们要卯足气，争取看懂response.js文件：  
```js
const { readFile } = require( './read-file.js' )

module.exports = function extendsResponse( res ){

    let _OriginResponse = res.constructor


    class Response extends _OriginResponse{

        sendFile( filename = '' ){
            let res = this
            readFile( filename, ( err, content ) => {
                if( err ){
                    console.log( err )
                    res.end( JSON.stringify( err ) )
                    return
                }
                res.end( content )
            })
        }

    }

    res.__proto__ = Response.prototype

    return res

}
```  
文件导出extendsResponse方法，该方法接收的res参数来自index.js里面创建服务时回调函数里面的服务端响应对象，返回的是扩展了功能的这个参数。先撇开多余代码，看看这里的核心部分：  
```js
let _OriginResponse = res.constructor
class Response extends _OriginResponse{}
res.__proto__ = Response.prototype
```  
1. `let _OriginResponse = res.constructor`这句很好理解，即获取res的构造函数，在es6语法里面与class是一个概念。  
2. `class Response extends _OriginResponse{}`，即定义Response类继承自_OriginResponse类。这两行代码只是扩展了_OriginResponse类再加上新功能而已，平淡无奇，而且也达不到我们扩展res对象的目的。  
3. 扩展对象的关键就着落在这最后一行代码了，分析它之前我们先回顾一下之前的内容，不难知道`res.__proto__ == _OriginResponse.prototype`，就是这种关系导致res对象是_OriginResponse类的实例，所以最后一行代码的目的昭然若揭了。`res.__proto__ = Response.prototype`就是打破了之前的链条，让res变成Response类的实例，这样一来Response类里定义的方法在res对象上都能访问到了。  

so,中间这一段即给Response类加上sendFile方法，该方法读取文件内容并调用res.end方法将其返回给客户端。  

最后看看index.js文件，调用extendsResponse方法扩展res对象，并调用res.sendFile方法替代之前写的那一坨。现在index.js文件看起来要干净多了，index.js文件是我们的门面，一定要注意仪容。  

辛苦写了这么多，让我们看看实际效果吧，控制台进入项目目录并执行`node index.js`命令，浏览器访问[localhost:8090/static/index.html](http://localhost:8090/static/index.html)，可看到如下效果:  
![浏览器截图](./asserts/view2.jpg)  
'Hello World'字符串居中显示了，说明我们的样式文件也被浏览器请求到了，为什么地址栏只写了index.html的链接，服务端还把style.css文件也一并发给了浏览器？这些知识可以自行去理解。  

到这里，貌似静态文件服务器差不多可以用了啊，毕竟练手而已，又不是用于生产环境。别急，让我们换成IE浏览器打开试试：  
![浏览器截图](./asserts/view3.jpg)  
样式文件没有被引用到，而且居然还乱码了，什么破IE嘛。呃，碰到问题先甩锅给IE，这一向是前端的优良传统，我们要坚决坚定这个想法，一百年不要变。不过这里IE确实背错锅了，到底问题出在哪，且听下回分解。  

你已经翻过了这座山头，接下来到终点的路将会一马平川。
