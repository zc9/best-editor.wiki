#
# 参数配置

配置对象在创建BestEditor对象时第二个参数给定。

#### 工具栏

参数名：toolbar

类型：Array

系统默认值：bold，italic，underline，strikethrough，link，image，video，unorderlist，orderlist，h1，h2，h3，h4，alignLeft，alignCenter，alignRight，undo，redo，full

示例：创建一个只包含bold，h1，h2，link，image，full命令的工具栏

```
var bestEdtitor = new BestEditor('#editor', {
toolbar: ['bold', 'h1', 'h2', 'link', 'image', 'full']
});
```

#### 图片上传

##### 本地图片上传

参数名：imageUpload 服务器图片上传接口地址。

###### 客户端

* 请求方式：post
* 数据类型：multipart/form-data

###### 服务器

* 文件接收参数：file
* 返回数据格式：json对象 {code: 0, data:图片链接} code:0 代表成功

##### 图片链接上传

参数名：imageUpload 服务器图片上传接口地址。

###### 客户端

* 请求方式：get
* 请求参数：imageUrl 图片链接

###### 服务器

* 文件接收参数：接受imageUrl参数
* 返回数据格式：json对象 {code: 0, data:图片链接} code:0 代表成功


