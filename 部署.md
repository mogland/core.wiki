## ⚠️环境要求

- [X] Node.js ^16
- [X] MySQL
- [X] pnpm (use `npm i -g pnpm` to install pnpm)
- [X] pm2 (use `npm install -g pm2` to install pm2)

## 开始部署

1. 克隆或下载本项目到某一个目录（建议为`~`，方便操作）

2. `pnpm install` 安装依赖

3. 复制 `.env.example` 为 `.env` 并修改里面的变量配置

   - DB_HOST：数据库地址（一般为 127.0.0.1）
   - DB_PORT：数据库端口（一般 3306）
   - DB_USERNAME：数据库用户名（一般 root）
   - DB_PASS：数据库密码
   - DB_DATABASE：数据库表名
   - MAIL_SERVER：邮箱服务器
   - MAIL_PORT：邮箱端口号
   - MAIL_ADD：邮箱地址
   - MAIL_PASS：邮箱密码
   - CORS_SERVER：允许跨域的地址


4. 修改`config.ts`，以下是配置解析：

   - expiration: 授权密钥过期时间
   - jwtToken: 授权密钥加密字符段
   - port: 启动端口
   - cors: 跨域限制

   一般来讲，你只需要修改`jwtToken`即可，这是用来保护你的登陆操作的，因此我建议你自己重新设置多一个值

5. `pnpm build` 编译后端

5. `pnpm run prod:pm2` 启动程序

6. 接下来你只需要访问你的域名:端口（如果没有改的话就是3000）就能访问到了

## 开发

```bash
pnpm i
pnpm start:dev # 第一种（推荐）
pnpm start:debug # 第二种
```


