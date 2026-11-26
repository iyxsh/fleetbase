# Fleetbase 自托管部署指南

本仓库（Fleetbase 开源物流操作系统）自带官方 Docker 安装器。按下面步骤在**你自己的服务器 / VPS** 上即可一键拉起完整可用的系统。

> 本仓库是「多服务全栈系统」，必须用 Docker Compose 运行；无法用静态站点或单一 Node 服务托管。

---

## 1. 系统构成

| 服务 | 镜像 / 构建 | 端口 | 作用 |
|---|---|---|---|
| `application` | `fleetbase/fleetbase-api` | 8000 | 核心 REST API（Laravel + Octane/FrankenPHP） |
| `console` | `./console` 构建 | 4200 | Ember.js 管理后台 |
| `socket` | `./socket` 构建 | 38000 | SocketCluster 实时推送 |
| `database` | `mysql:8.0` | 3306 | 业务数据库 |
| `cache` | `redis:4-alpine` | — | 缓存 / 队列 |
| `queue` | `fleetbase/fleetbase-api` | — | 队列 worker |
| `scheduler` | `fleetbase/fleetbase-api` | — | 定时任务 |
| `httpd` | `docker/httpd` 构建 | 80(→8000) | 反向代理 |

---

## 2. 前置条件

- **Docker Engine 24+**，并带 **Docker Compose v2**（`docker compose version` 可用）
- **Git**、**OpenSSL**
- **Node.js 18+**（仅当使用官方 CLI 入口时需要）
- 至少 **4 GB RAM** 分配给 Docker
- 开放端口：`8000`（API）、`4200`（Console）、`38000`（Socket）；生产环境再交给 443/TLS 反代
- 服务器可访问 Docker Hub（首次会拉取 `fleetbase/fleetbase-api:latest` 等镜像）

检查环境：

```bash
docker --version
docker compose version
git --version
openssl version
```

---

## 3. 一键部署（二选一）

先进入仓库根目录：

```bash
cd /path/to/fleetbase
```

### 方式 A — 官方 CLI（推荐，交互最友好）

```bash
npm install -g @fleetbase/cli
flb install-fleetbase
```

### 方式 B — 仓库自带脚本（无需装 CLI）

```bash
# 交互式：会逐项询问主机、环境、数据库、邮件、存储等
bash scripts/docker-install.sh

# 或 CI / 全默认（localhost + development）
bash scripts/docker-install.sh --non-interactive
```

两种方式底层是同一个安装器，效果一致。

---

## 4. 安装器做了什么

安装器（`scripts/docker-install.sh`）会自动完成：

1. 预检 Docker / Compose / Git / OpenSSL 与端口占用；
2. 生成安全随机凭据（数据库密码、`APP_KEY`、Socket 认证密钥）——**无需手动填写**；
3. 写入 `docker-compose.override.yml`（连接串、域名、邮件、存储、CORS 等）；
4. 写入 console 配置 `console/fleetbase.config.json` 与 `console/environments/.env.*`；
5. 写入项目级 `.env` 中的 `SOCKETCLUSTER_*`（Socket 认证 / 发布 Origin）；
6. `docker compose up -d` 启动全部容器；
7. 等待 MySQL 健康、授予应用账号权限；
8. 在 `application` 容器内执行 `./deploy.sh`（建库 → 迁移 → 沙箱库迁移 → 种子数据 → 权限角色 → 重启队列），再 `docker compose up -d` 收尾。

安装完成后配置保存在：
- `docker-compose.override.yml`（主要配置）
- `.env`（Socket 认证相关）
- `console/fleetbase.config.json`

> 这些文件**包含密钥，切勿提交到 Git**。

---

## 5. 访问与初始化

安装完成后:

- **Console（管理后台）**：`http://<服务器IP或域名>:4200`
- **API**：`http://<服务器IP或域名>:8000`
- **Socket**：`ws://<服务器IP或域名>:38000`

打开 Console 后走**首次引导（onboarding）**：创建组织与管理员账号，即完成初始化。

---

## 6. 生产环境加固清单

安装时在交互向导里选择 `production`，并按下表逐项确认：

| 项 | 说明 |
|---|---|
| **TLS / 反向代理** | 在 4200/8000/38000 前加 Nginx / Caddy / Traefik，启用 HTTPS 与 WSS；不要把明文端口直接暴露公网 |
| **域名** | 在向导里填入真实域名（不要用 localhost），它决定 `APP_URL`、`CONSOLE_HOST`、`SESSION_DOMAIN`、Socket Origins |
| **邮件** | 配置 SMTP / Mailgun / Postmark / SendGrid / SES，否则密码重置、通知不可用（默认仅写日志） |
| **对象存储** | 生产建议用 S3 / GCS 代替本地磁盘（`FILESYSTEM_DRIVER=s3`） |
| **Socket 认证** | 所有客户端都改造完毕后，在项目 `.env` 设 `SOCKETCLUSTER_AUTH_ENABLED=true`（先 `SOCKETCLUSTER_AUTH_MODE=log` 观察再 `enforce`） |
| **Socket Origins** | 生产改为你的真实域名，如 `{"origins":"https://yourdomain.com:*,wss://yourdomain.com:*"}` |
| **数据库** | 生产可用外部 MySQL（RDS 等）；如用内置库，务必设置并妥善保管 root 密码，仅内网可达 |
| **备份** | 定期备份 MySQL 数据卷与 `api/storage/app`（上传附件） |

---

## 7. 常用运维命令

```bash
# 查看状态
docker compose ps

# 查看日志（application / queue / socket ...）
docker compose logs -f application
docker compose logs -f socket

# 停止 / 启动
docker compose down
docker compose up -d

# 升级到最新镜像
docker compose pull
docker compose up -d

# 进入 API 容器执行 artisan
docker compose exec application php artisan ...
```

---

## 8. 故障排查

- **Console 打不开 / 白屏**：检查 `docker compose ps` 中 `console`、`application` 是否 running；看 `docker compose logs console application`。
- **登录报 CORS / Socket 连不上**：检查 `docker-compose.override.yml` 里的域名、`SOCKETCLUSTER_ORIGIN` 与 `SOCKETCLUSTER_OPTIONS` origins 是否与访问地址一致（协议 + 主机 + 端口）。
- **数据库未就绪导致首次部署失败**：等待 MySQL 变 healthy 后重跑部署脚本：
  ```bash
  docker compose exec -T application bash -c "./deploy.sh"
  docker compose up -d
  ```
- **端口冲突**：`8000 / 4200 / 38000 / 3306` 被占用时，先释放或改端口映射。
- 更详细文档：仓库 `README.md` 的 "Getting Started" 与官方 running locally 指南。

---

## 9. 备注

本指南基于仓库内 `docker-compose.yml` 与 `scripts/docker-install.sh` 编写。若后续修改了服务或端口，请同步更新本文档。安装器可重复执行（会备份并覆盖 override），适合重新配置。
