## 1 Pages / Posts接口

此方面接口需要注意`Query Params`传输

此接口（`/list`）的GET请求要求：

*   type 参数
    *   all(全部显示，**默认**)
    *   num（仅返回长度）
    *   list（返回列表 不返回内容）
    *   limit（限制列表长度，需要配合query.page）
    *   query（使用数据库语法查询,需要返回query.query）
*   page 参数（当type为limit时）
*   query 参数（当type为query时）

示例代码：

```js
var axios = require('axios');

var config = {
  method: 'get',
  url: 'http://localhost:3000/api/v1/pages/list?type=limit',
  headers: { }
};

axios(config)
.then(function (response) {
  console.log(JSON.stringify(response.data));
})
.catch(function (error) {
  console.log(error);
});
```

## 2 请求接口时headers的设置

在请求接口的时候，请务必在headers添加`Authorization`字段，且其授权使用的Token Type为`Bearer`，虽然目前在后端处理当中没有全部使用到关于此token的检测处理，但是为了防止今后版本迁移问题，请书写规范的headers

示例代码：

```js
let axios = require('axios');

let config = {
  method: 'get',
  url: 'http://localhost:3000/api/v1/ping',
  headers: { 
    'Authorization': 'Bearer HereIsToken'
  }
};

axios(config)
.then(function (response) {
  console.log(JSON.stringify(response.data));
})
.catch(function (error) {
  console.log(error);
});
```

## 3 Comments 接口

在前端处理中，若非**主人驾到**，在POST请求中需要将isOwner字段设置为1。这是第一层防护冒充主人的评论；第二层将会出现在在先前*2 headers的设置*中，通过Token验证，再来防护主人评论

**第二点**：需要做第一层XSS防护，虽然在后端已经做了一层XSS防护，但是若要将安全性提高，请务必在前端也要进行XSS处理

**第三点**：发起请求前**建议获取**`ipAddress`, `userAgent`并将其填入POST表单 以提高后端响应速度，但此受限于访客方面问题。你也**可以选择不获取**，让后端来获取此次请求的IP与user agent，但是会增加后端响应速度，此速度受限于服务器方面（~~但我绝对不会告诉你是我后端写的烂~~）

示例代码：

```js
var axios = require('axios');
var qs = require('qs');
var data = qs.stringify({
  'type': 'post',
  'path': 'hello_well',
  'content': '快递淘宝 <script>alert(\'xss\')</script>',
  'author': 'wibusbot',
  'owner': 'wibusbot',
  'isOwner': 'xxxx',
  'email': 'wibus@qq.com',
  'url': 'xxxxx',
  'key': 'xxxxx',
  'hasChild': 'false',
  'ipAddress': 'xxxx',
  'userAgent': 'xxxx',
  'state': '0' 
});
var config = {
  method: 'post',
  url: 'http://localhost:3000/api/v1/comment/create',
  headers: { 
    'Content-Type': 'application/x-www-form-urlencoded'
  },
  data : data
};

axios(config)
.then(function (response) {
  console.log(JSON.stringify(response.data));
})
.catch(function (error) {
  console.log(error);
});
```

## 4 前端URL设计

为了不同端之间有一个良好的交互，前端部分需要(must)设计/支持以下的URL：

- `{{URL}}/post/:path` --> 访问某篇文章，`:path` 为文章的path
- `{{URL}}/page/:path` --> 访问某个页面，访问后可重定向至 `{{URL}}/:path`
- `{{URL}}/category/:slug` --> 查找某个分类