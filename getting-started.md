#
### 快速上手

#### 使用

##### 方式一（传统单页环境使用）

可以在 [https://github.com/zc9/best-editor/releases](https://github.com/zc9/best-editor/releases) 处，直接下载最新发布的版本。github 提供了 zip 和 tar.gz 两种格式的包，选择其中一种下载，解压后引用 dist/best-editor.css，dist/best-editor.js 文件即可。  

```
<link rel="stylesheet" href="dist/best-editor.css">
<style>
#editor {
height: 340px;
width: 860px;
margin: 0 auto;
border: 1px solid #ccc;
}
</style>
<div id="editor">
</div>
<script src="dist/best-editor.js"></script>
<script>
var bestEdtitor = new BestEditor('#editor');
</script>
```

##### 方式二（vue，react环境使用）

通过 `npm`进行下载，命令如下：`npm install --save best-editor` 。

```
import BestEditor from 'best-editor';
import 'best-editor/dist/best-editor.css';
//在vue mounted函数或react componentDidMount函数中创建
var bestEdtitor = new BestEditor('#editor');
```


