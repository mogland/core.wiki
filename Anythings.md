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

## 3 /ping 接口

通过 `/ping`，若服务有效，可返回**pong**