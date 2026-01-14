# CineFlow 快速启动指南

## 前置条件

### 必需软件
- Docker 20.10+
- Docker Compose 2.0+
- Git

### 必需账号
- **TMDB API Key**：前往 https://www.themoviedb.org/settings/api 注册并获取
- **OSS 账号**（可选）：阿里云 OSS 或自建 MinIO

---

## 快速启动（5 分钟）

### 1. 克隆项目

```bash
git clone https://github.com/your-org/CineFlow.git
cd CineFlow
```

### 2. 配置环境变量

```bash
# 复制环境变量模板
cp .env.example .env

# 编辑环境变量
vim .env
```

**必须修改的配置：**

```env
# TMDB API Key（必需）
TMDB_API_KEY=your_tmdb_api_key_here

# JWT 密钥（生产环境务必修改）
JWT_SECRET=your-secret-key-change-in-production-at-least-32-chars

# OSS 配置（可选，用于存储封面图）
OSS_ENDPOINT=https://oss-cn-hangzhou.aliyuncs.com
OSS_ACCESS_KEY_ID=your_access_key_id
OSS_ACCESS_KEY_SECRET=your_access_key_secret
OSS_BUCKET_NAME=cineflow-media
```

### 3. 配置 strm 文件库路径

编辑 `docker-compose.yml`，修改 strm 挂载路径：

```yaml
services:
  media:
    volumes:
      # 将 /media/软连接 替换为你的实际 strm 目录路径
      - /your/actual/strm/path:/data/strm:ro
```

**示例：**
```yaml
volumes:
  - /mnt/media/strm-library:/data/strm:ro
```

### 4. 启动所有服务

```bash
# 构建并启动所有容器
docker-compose up -d

# 查看日志
docker-compose logs -f
```

### 5. 初始化数据库

```bash
# 等待 PostgreSQL 完全启动（约 30 秒）
docker-compose exec postgres pg_isready -U cineflow

# 执行数据库初始化脚本
docker-compose exec postgres psql -U cineflow -d cineflow_prod -f /docker-entrypoint-initdb.d/init.sql
```

### 6. 创建管理员账号

```bash
# 进入 auth 服务容器
docker-compose exec auth bash

# 使用 API 创建管理员（或通过 SQL 插入）
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "email": "admin@cineflow.com",
    "password": "Admin123!"
  }'

# 手动将用户设置为管理员
docker-compose exec postgres psql -U cineflow -d cineflow_prod -c \
  "UPDATE users SET role='admin' WHERE username='admin';"
```

### 7. 访问系统

- **前端**: http://localhost
- **API Gateway**: http://localhost:8080
- **Nacos 控制台**: http://localhost:8848/nacos (账号: nacos / nacos)

---

## 首次使用流程

### 1. 登录系统

访问 http://localhost，使用创建的管理员账号登录。

### 2. 触发媒体扫描

```bash
# 方式 1: 通过 API 触发
curl -X POST http://localhost:8080/api/admin/media/scan \
  -H "Authorization: Bearer YOUR_TOKEN"

# 方式 2: 等待定时任务（每天凌晨 2 点自动扫描）
```

### 3. 查看扫描进度

```bash
curl -X GET "http://localhost:8080/api/admin/media/scan/scan-20260114-001" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### 4. 浏览媒体库

扫描完成后，访问前端页面浏览电影和剧集。

---

## 目录结构

创建后的完整项目结构：

```
CineFlow/
├── .env                       # 环境变量（不提交到 Git）
├── .env.example               # 环境变量模板
├── .gitignore
├── docker-compose.yml         # Docker Compose 配置
├── README.md                  # 项目说明
│
├── docs/                      # 文档目录
│   ├── api-design.md          # API 设计文档
│   ├── architecture.md        # 架构设计文档
│   ├── database-design.md     # 数据库设计文档
│   ├── path-mapping.md        # 路径映射文档
│   ├── strm-scanning.md       # STRM 扫描设计
│   └── quick-start.md         # 快速启动指南
│
├── backend/                   # 后端项目（Java）
│   ├── cineflow-common/       # 公共模块
│   ├── cineflow-gateway/      # API 网关
│   ├── cineflow-auth/         # 认证服务
│   ├── cineflow-media/        # 媒体管理服务
│   ├── cineflow-playback/     # 播放服务
│   ├── cineflow-oss/          # OSS 服务
│   └── cineflow-admin/        # 管理后台
│
├── frontend/                  # 前端项目（Vue 3）
│   ├── src/
│   │   ├── api/               # API 请求
│   │   ├── components/        # 组件
│   │   ├── views/             # 页面
│   │   ├── router/            # 路由
│   │   ├── store/             # Pinia
│   │   └── assets/            # 静态资源
│   ├── package.json
│   └── Dockerfile
│
├── database/                  # 数据库脚本
│   └── init/
│       ├── 01_users.sql
│       ├── 02_media_movies.sql
│       ├── 03_media_tv_shows.sql
│       ├── 04_media_tv_episodes.sql
│       ├── 05_playback_history.sql
│       ├── 06_scan_tasks.sql
│       ├── 07_media_fingerprints.sql
│       └── 08_refresh_tokens.sql
│
└── nginx/                     # Nginx 配置
    ├── nginx.conf
    └── conf.d/
        └── default.conf
```

---

## 常用命令

### Docker Compose 操作

```bash
# 启动所有服务
docker-compose up -d

# 停止所有服务
docker-compose down

# 重启某个服务
docker-compose restart media

# 查看日志
docker-compose logs -f media

# 查看服务状态
docker-compose ps

# 进入容器
docker-compose exec media bash

# 重新构建镜像
docker-compose build media

# 完全清理（包括数据卷）
docker-compose down -v
```

### 数据库操作

```bash
# 连接 PostgreSQL
docker-compose exec postgres psql -U cineflow -d cineflow_prod

# 备份数据库
docker-compose exec postgres pg_dump -U cineflow cineflow_prod > backup.sql

# 恢复数据库
docker-compose exec -T postgres psql -U cineflow cineflow_prod < backup.sql

# 查看表结构
docker-compose exec postgres psql -U cineflow -d cineflow_prod -c "\dt"
```

### Redis 操作

```bash
# 连接 Redis
docker-compose exec redis redis-cli -a redis123

# 查看所有 Key
docker-compose exec redis redis-cli -a redis123 KEYS "cineflow:*"

# 清空缓存
docker-compose exec redis redis-cli -a redis123 FLUSHDB
```

---

## 故障排查

### 1. 服务无法启动

```bash
# 查看详细日志
docker-compose logs -f service-name

# 常见问题：
# - 端口被占用：修改 docker-compose.yml 中的端口映射
# - 环境变量未配置：检查 .env 文件
# - 数据库未就绪：等待 PostgreSQL 完全启动
```

### 2. 数据库连接失败

```bash
# 检查 PostgreSQL 是否启动
docker-compose ps postgres

# 测试连接
docker-compose exec postgres pg_isready -U cineflow

# 查看数据库日志
docker-compose logs postgres
```

### 3. Nacos 无法访问

```bash
# 检查 Nacos 状态
docker-compose ps nacos

# 访问 Nacos 控制台
open http://localhost:8848/nacos

# 查看已注册的服务
curl http://localhost:8848/nacos/v1/ns/instance/list?serviceName=cineflow-media
```

### 4. 媒体扫描失败

```bash
# 检查 strm 目录挂载是否正确
docker-compose exec media ls -la /data/strm

# 查看扫描日志
docker-compose logs -f media | grep SCAN

# 手动触发扫描
curl -X POST http://localhost:8080/api/admin/media/scan \
  -H "Authorization: Bearer TOKEN"
```

### 5. 视频无法播放

**检查项：**
- strm 文件内容是否正确（应为视频 URL）
- Nginx 推流服务器是否正常运行
- 视频格式是否兼容（MVP 仅支持 MP4/WebM）
- 浏览器控制台是否有错误

```bash
# 读取 strm 文件内容
docker-compose exec media cat /data/strm/电影/xxx/xxx.strm

# 测试视频 URL 可访问性
curl -I "strm文件中的URL"
```

---

## 性能优化建议

### 1. 数据库优化

```sql
-- 定期执行 VACUUM
VACUUM ANALYZE media_movies;
VACUUM ANALYZE media_tv_episodes;

-- 查看慢查询
SELECT * FROM pg_stat_statements
WHERE mean_exec_time > 1000
ORDER BY mean_exec_time DESC
LIMIT 10;
```

### 2. Redis 缓存优化

```bash
# 查看缓存命中率
docker-compose exec redis redis-cli -a redis123 INFO stats
```

### 3. 资源限制

编辑 `docker-compose.yml` 添加资源限制：

```yaml
services:
  media:
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 2G
        reservations:
          cpus: '1'
          memory: 1G
```

---

## 升级指南

### 更新代码

```bash
# 拉取最新代码
git pull origin main

# 重新构建镜像
docker-compose build

# 重启服务
docker-compose up -d
```

### 数据库迁移

```bash
# 执行迁移脚本
docker-compose exec postgres psql -U cineflow -d cineflow_prod -f /migrations/V2__your_migration.sql
```

---

## 安全建议

### 生产环境部署

1. **修改所有默认密码**
   ```env
   DB_PASSWORD=strong_password_here
   REDIS_PASSWORD=strong_password_here
   JWT_SECRET=at_least_32_characters_random_string
   ```

2. **启用 HTTPS**
   - 配置 SSL 证书
   - 强制 HTTPS 访问

3. **防火墙配置**
   ```bash
   # 仅开放必要端口
   ufw allow 80/tcp
   ufw allow 443/tcp
   ufw enable
   ```

4. **定期备份**
   ```bash
   # 设置 cron 任务
   0 2 * * * cd /path/to/CineFlow && ./scripts/backup.sh
   ```

---

## 获取帮助

- **文档**：查看 `docs/` 目录
- **问题**：提交 GitHub Issue
- **讨论**：加入社区讨论组

---

## 下一步

- [ ] 阅读 [API 设计文档](./api-design.md)
- [ ] 阅读 [数据库设计文档](./database-design.md)
- [ ] 阅读 [架构设计文档](./architecture.md)
- [ ] 开始开发后端服务
- [ ] 开发前端页面
- [ ] 编写测试用例

祝你使用愉快！🎬
