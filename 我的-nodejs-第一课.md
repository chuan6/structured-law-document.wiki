> 久闻 nodejs 大名，却未曾尝试过。

我的一个程序需要实现 .txt 文件与由其生成的 .html 文件在文字内容上的校对，以作为端到端的程序正确性验证手段。技术上一个主要的前提就是，要能解析 HTML 文档并允许我在其中游走。正苦于 clojure 似乎没有维护得比较好的相关库呢。我琢磨着 javascript 肯定能胜任，毕竟平时的前端代码都包含了 HTML 文档的 DOM 操作啊。但现在我需要的是一个命令行脚本……哦，nodejs！ 

这个项目我主要在 windows 上开发，便下载了 nodejs 新版（6）的 windows 安装包。双击安装好，就有了两个 nodejs 入口，一个是有 node 环境变量的命令行，另一个是 node 的解释器。在解释器里试了一个简单的 js 表达式，一切就如在浏览器调试窗口一样 :)

看了起步文档，就是创建一个 test.js 文件，在里面写个
```javascript
console.log('hello, world');
```
然后在命令行下输入`node test.js`，跑。便会在命令行输出 "hello, world"。这样就可以安心在编辑器里照旧写 js 了吧！

咦，怎么载入文件呢？之前没在 js 里干过这事儿。搜索一下，找到了 nodejs 自带的文件系统库 [fs](https://nodejs.org/api/fs.html)。载入也挺简单，在代码里引入一个全局常引用：
```javascript
const fs = require('fs');
```
第一次在 js 里见到 const，了解了一下，算是新功能，声明并初始化一个不能被更改的引用。这里的作用就是确保 fs 在全局里总是代表 fs 库。

怎么用这个 fs 库呢？官方参考文档里罗列了很多函数。最开始的[一段](https://nodejs.org/api/fs.html#fs_file_system)必读，其中一个重要的点是所有的函数有异步（funcName）和同步（funcNameSync）两个版本。nodejs 异步处理的名声在外，哪有不用的异步道理！即使我暂时还没打算用 promise，callback hell 应该在可控范围内 ;~)

另一个重要的点则是 fs 库所有异步函数的末尾参数都是 callback，而 callback 函数的第一个参数用来传递可能发生的异常，方便及时处理。搜索“readfile”，我找到了我要的[函数](https://nodejs.org/api/fs.html#fs_fs_readfile_file_options_callback)。要实现读入文本文件并照样输出到命令行，只需要再指定文本的编码即可。比如：
```javascript
fs.readFile('tmp.txt', 'utf8', function (err, data) {
    if (err) throw err;
    console.log(data);
});
```

读文本文件成功！那么接下来，如果读的是 HTML 文档，会不会自动生成 DOM 呢？Nope :(
```
ReferenceError: document is not defined
```
> 我无知地认为 nodejs 会自带网页解析功能的@~@ 于是犹豫最初选择 nodejs 是否有必要了。没有网页解析，javascript 哪能跟 clojure 比 -_-!

搜索了一下怎么在 nodejs 上解析网页生成 DOM。我失望的劲儿慢慢缓过去了，开始意识到其实 nodejs 在解析网页方面依然有优势。技术上我还没本事做客观评价，但我相信一个社区的组成对其技术发展方向会有很大影响。nodejs 社区的开发者多来自前端，在 DOM 里游走是必备技能，同时前端开发者也是对 HTML 新标准跟进最及时的群体。那么他们用得最多的库应该不错！我选定了搜索结果第一条：[jsdom](https://github.com/tmpvar/jsdom)。

jsdom 不是 nodejs 自带的，需要安装。说来惭愧，这也是我接触 js 以来第一次通过 npm 安装函数库。很简单，在已经配置好环境变量的 nodejs 命令行里，输入`npm install jsdom`，就会从网上下载 jsdom。像我是第一次安装非自带库的，npm 默认在当前位置创建了 node_modules/，并把下载下来的包存里面。

在代码里载入 jsdom 的方法和载入 fs 的一样：
```javascript
const dom = require('jsdom');
```
jsdom 有一个万能的函数 env，可以针对提供的任何配置生成 DOM。比如从本地 index.html 读入，并将其所有文字内容输出到命令行，就可以这么写：
```javascript
dom.env({
    file: 'index.html',
    done: function (err, window) {
        if (err) throw err;
        console.log(window.document.body.textContent);
    }
});
```
上面的代码里，通过配置 done 属性，来指定在 jsdom 完成解析后需要调用的函数。函数的第一个参数用来传递解析异常，而第二个就是我期待的 [window](https://developer.mozilla.org/en-US/docs/Web/API/Window) 对象！哈哈哈~

剩下的东西就和平常 js 编程没什么不同了 :)

过程中，我还畅快地使用了把 ES6 新功能。特别是 `for...of`和`Array.from` 在 String 上对多节字符的支持，让我想起了 golang 的 [for...range](https://blog.golang.org/strings#TOC_6.)。

> 嗯，终于在 nodejs 平台上起航了 :+1: 。