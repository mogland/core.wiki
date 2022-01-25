**此页面已停用，目前正在使用Swagger作为接口文档**

**你可以使用Swagger UI，载入远程json文件获取全部接口**

json：https://gs-server.vercel.app/api-docs-json

~~此页面是介绍GS-server的各种接口&规范的，用于开发衍生项目~~

~~This page introduces various interfaces & specifications of GS-Server for developing derivative projects~~

---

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

### Login 登录

接口地址：`{{API}}/auth/login`

请求方式：`POST`

POST 请求体：

|KEY|VALUE|DESCRIPTION|
|:--|:--|:--|
|username|master|默认的用户名，可以在user表中进行修改|
|password|master|默认的密码，在user表中修改|

这个接口将会返回一个`access_token`, 其格式受到server端jwtToken字段影响（位于configs.ts）. 你需要保存好此accessToken，在后续的操作中需要用到

### Profile 获取用户信息

~~可以验证是否登录/密钥是否过期~~ (已不支持此功能)

通过获取profile接口，可以获取用户的基本信息

接口地址：`{{API}}/profile`

请求方式：`GET`

请求参数：none

返回示例：

```json
{
    "uuid": '16a7c316-294a-450f-96cc-c01315adcfef',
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

> Profile 的返回 id 字段从 dada8c2 后开始变化为 uuid

由于profile获取的范围是被写死的，也就是在数据库中第一个用户（目前gSpace没有设计多用户功能）所以无论create多少行，始终获取的都是第一个用户

### Profile 修改用户信息

接口地址：`{{API}}/profile`

请求方式：`POST`

请求参数：

| KEY         | VALUE        | DESCRIPTION            |
| :---------- | :----------- | :--------------------- |
| name        | wibus-wee    | 用户名，登录时用的名字 |
| lovename    | Wibus        | 昵称，前端显示的名字   |
| description | i'm....wibus | 个人描述               |
| email       | wibus@qq.com | 邮箱                   |
| avatar      | xxx.jpg      | 头像                   |
| QQ          | 123123123    | QQ号                   |


### 检测密钥可用性

接口地址：`{{API}}/super/ping`

请求方式：`GET`

请求参数：请求头中加入`Authorization`参数（在上面有写）

请求成功：

```json
{
  "status": 200,
  "message": "The key effective",
  "url": "/api/v1/super/ping"
}
```

请求失败将会返回 403

## 获取数目信息

这是用来获取：总评论数、未审阅评论数、总朋友、未通过的朋友、总页面、总文章、总分类的

接口地址：`{{API}}/stats`