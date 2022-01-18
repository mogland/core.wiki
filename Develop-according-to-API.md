此页面是介绍GS-server的各种接口&规范的，用于开发衍生项目

This page introduces various interfaces & specifications of GS-Server for developing derivative projects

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
|username|master|默认的用户名，可以在user表中进行修改|
|password|master|默认的密码，在user表中修改|

这个接口将会返回一个`access_token`, 其格式受到server端jwtToken字段影响（位于configs.ts）. 你需要保存好此accessToken，在后续的操作中需要用到

### 验证登录 Profile

通过获取profile接口，可以验证是否登录/密钥是否过期

接口地址：`{{API}}/profile`

请求方式：`GET`

请求参数：

|KEY|VALUE|DESCRIPTION|
|:--|:--|:--|
|user|master|根据user表中进行查看|

返回示例：

```json
{
    "id": 2,
    "name": "master",
    "lovename": "master",
    "description": "master",
    "email": "@example.com",
    "avatar": "https://gravatar.com/avatar/dba6bae8c566f9d4041fb9cd9ada7741?s=80&d=identicon&r=PG",
    "level": "master",
    "status": "active",
    "QQ": "123456789"
}
```

返回错误将会是 403 状态