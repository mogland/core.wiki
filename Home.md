Welcome to the GS-server wiki!

## 关于`G·Space`

G·Space 是新一代的博客系统，采用前后端分离架构编写，前端主要由@沐云湘夕编写，后端主要由@wibus-wee编写

## 此项目 —— 后端

这是使用TypeScript编写的博客系统G·Space的后端，采用Nestjs框架构建，~~使用MySQL作为数据载体~~（正在重构为MongoDB）

此项目仍处在内部测试阶段，暂时不考虑编写详细接口文档。

项目支持Swagger，在启动后前往 `/api-docs` 即可查看所有公开接口，但无法调试(bug)


## 此项目使用的技术栈

- Nestjs -- 可扩展的 Node.js 服务器端应用程序的框架
- TypeScript -- 始于JavaScript，归于JavaScript
- Nodejs -- 基于 Chrome V8 引擎的 JavaScript 运行环境
- MongoDB -- 专为可扩展性，高性能和高可用性而设计的数据库
- ~~MySQL -- MySQL是一个完全托管的数据库服务~~

## Language Cloc

```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
YAML                             1            830              0           5572
JavaScript                      62              0             61           2096
TypeScript                     113            195            122           1359
Markdown                         2             47              0             68
JSON                             4              1              0             42
-------------------------------------------------------------------------------
SUM:                           182           1073            183           9137
-------------------------------------------------------------------------------
```

## 缺点 `v0.x`

使用的是mysql作为数据载体，原本想用的是mongodb，对比mysql与mongodb，个人认为mongodb会让整体数据结构和速度更快更好

Here is the issue: https://github.com/wibus-wee/GS-server/issues/5

## Goals

- [ ]  Mongodb
- [ ]  自动验证传入参数
- [ ]  自动转换传入参数
- [ ]  自动生成 API 文档
- [ ]  自动生成 API 接口调用
- [ ]  识别环境（prod 生产, dev 预发, local 本地开发, ..）
- [ ]  自动加载环境变量
- [ ]  热重载（HMR）
- [ ]  API 版本管理（URL 方式）
- [ ]  单元测试
- [ ]  E2E 测试