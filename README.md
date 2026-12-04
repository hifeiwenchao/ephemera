# Ephemera

可本地运行的 Telegram 风格单聊原型。前端使用 React + TypeScript，后端使用 Python + Sanic + Tortoise ORM，通过 WebSocket 实时通信。MySQL 保存用户与会话设置，Redis 保存消息和已读状态。

## 功能

- 邮箱验证注册，支持密码和邮箱验证码登录。
- 按账号名或昵称搜索用户，发起文本单聊。
- 历史消息分页、断线重连、会话草稿和实时未读数。
- 单勾表示已发送，双勾表示对方已读；页面可见且聚焦时才自动标记已读。
- 支持 1 小时、1 天、7 天、30 天自动删除，设置仅影响之后发送的消息。
- 适配桌面和手机。目前仅支持文本单聊。

## Docker 启动

需要 Docker Compose v2，以及本机运行的 MySQL 8.0+（`3306`）和 Redis（`6379`）。默认使用外部数据服务。

1. 在 MySQL 中创建数据库：

   ```sql
   CREATE DATABASE IF NOT EXISTS single_chat CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

2. 复制配置：

   ```bash
   cp .env.example .env
   ```

   在 `.env` 中填写 `DATABASE_URL`、`REDIS_URL` 和至少 32 字符的随机 `AUTH_SECRET`。容器连接本机服务使用 `host.docker.internal`；连接密码中的特殊字符需 URL 编码，例如 `@` 写为 `%40`。

   本地体验请设置 `AUTH_TEST_MODE=true`，验证码固定为 `666666`，不发送邮件。使用真实邮件时设为 `false` 并配置 `SMTP_*`。私有 `.env` 不应提交到版本库。

3. 构建并启动：

   ```bash
   docker compose up --build -d api web
   ```

打开 http://127.0.0.1:5174，API 默认端口为 `8001`。后端启动时自动创建缺失表并初始化演示数据。

```bash
docker compose ps           # 查看服务状态
docker compose logs -f api  # 查看后端日志
docker compose stop         # 停止应用
```

体验双人聊天时，使用两个独立浏览器会话分别注册、登录，再搜索对方账号或昵称发起聊天。

### 可选：内置 MySQL

将根目录 `.env` 中的 `DATABASE_URL` 改为 `mysql://chat:chat_password@mysql:3306/single_chat`，保留外部 Redis 配置，然后运行：

```bash
docker compose --profile bundled-db up -d --wait mysql
docker compose up --build -d api web
```

内置 MySQL 映射本机 `3307` 端口。数据保存在命名卷中，`docker compose down -v` 会删除该卷。

## 本地开发

需要 Python 3.11+、Node.js 22.12+、MySQL 8.0+ 和 Redis，并按上文创建数据库。

复制后端配置，填写连接地址、密钥和邮件配置；本机数据服务地址使用 `127.0.0.1`：

```bash
cp backend/.env.example backend/.env
```

后端直接运行时读取 `backend/.env`（系统环境变量优先）；根目录 `.env` 仅用于 Docker Compose。完整配置项见 [.env.example](.env.example) 和 [backend/.env.example](backend/.env.example)。

在项目根目录启动后端：

```bash
python3.11 -m venv work/venv
source work/venv/bin/activate
python -m pip install -e './backend[dev]'
python -m backend.app.app
```

在另一终端启动前端：

```bash
cd frontend
npm ci
npm run dev -- --host 127.0.0.1 --port 5173
```

打开 http://127.0.0.1:5173。前端自动将 `/api` 和 `/ws` 代理到后端 `8001` 端口。

## 测试

在项目根目录运行：

```bash
work/venv/bin/python -m pytest backend/tests -q
cd frontend
npm test
npm run build
```

后端测试使用隔离 SQLite 和 fakeredis，覆盖认证、消息、未读计数、已读回执及 WebSocket；前端测试覆盖状态同步和异步响应保护。

## 数据说明

消息使用 Redis 的 `whisper:` 兼容前缀和原生 TTL，重启后的恢复取决于 Redis 的 AOF/RDB 持久化配置。自动删除时间从服务端接收消息时起算，关闭自动删除不会取消已有消息的到期时间。应用停止不会删除外部 MySQL 或 Redis 数据。
