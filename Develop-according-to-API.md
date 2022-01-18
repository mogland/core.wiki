## 基本链接 (Base URL)

「基本链接」的意思是：每一个接口前的前缀是咋样的，比如说`http://localhost:3000/api/v1/ping`的前缀即是`/api/v1`

在 GS-server 中，前缀尊崇`/api/${ServerVersion}`的原则，且`${ServerVersion}` 可以在`src/globals.ts`中找到，**API_VERSION**就是这个值了。

在下文，将会以`{{API}}`代替

## 授权登陆部分 Auth

授权登录使用的的是**Bearer Token`，你在其他请求中都需要在请求头中加入

示例代码：

```js
var axios = require('axios');

var config = {
  method: 'get', // POST.....etc
  url: url, // API url
  headers: { 
    'Authorization': 'Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE2NDIyMzA5MjYsImV4cCI6MTY0MjMxNzMyNn0.0agt-Kz6_HK4yQyXduhSxqGkhPXBzBveH8AOsKA1WbE'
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

### Login User

接口地址：`{{API}}/auth/login`

请求方式：`POST`

POST 请求体：

|KEY|VALUE|DESCRIPTION|
|:--|:--|:--|
|username|wibus|
|password|moonwibus|

这个接口将会返回一个`access_token`, 其格式受到server端jwtToken字段影响（位于configs.ts）. 你需要保存好此accessToken，在后续的操作中需要用到

