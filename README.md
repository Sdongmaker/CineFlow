# CineFlow - 高性能家庭媒体服务器

## 项目简介

CineFlow 是一个基于现代技术栈构建的家庭媒体服务器，旨在替代 Emby 并提供更强大的性能和更灵活的架构。

### 核心特性（MVP）

- 🚀 **高性能架构**：基于微服务架构，支持水平扩展
- 🎬 **智能媒体管理**：自动扫描 strm 文件，获取元数据并入库
- 📺 **流畅播放体验**：302 重定向至 CDN，支持 CDN 鉴权
- 👥 **多用户管理**：完善的用户权限系统
- 📱 **响应式设计**：完美适配 PC、平板、手机

### 后续特性（Phase 2+）

- 🔄 **自动转码**：支持未入库资源的格式转换
- 💬 **字幕管理**：多语言字幕上传与切换
- 📊 **推荐系统**：基于观看历史的智能推荐
- 🎯 **断点续播**：跨设备无缝续播

## 技术栈

### 前端
- **框架**：Vue 3 + TypeScript
- **构建工具**：Vite
- **UI 框架**：待定（Element Plus / Ant Design Vue / Naive UI）
- **状态管理**：Pinia
- **路由**：Vue Router
- **视频播放器**：待定（Video.js / Plyr / DPlayer）

### 后端（MVP）
- **语言**：Java 17+
- **框架**：Spring Boot 3.x
- **微服务**：Spring Cloud Alibaba
- **API 网关**：Spring Cloud Gateway
- **服务注册/配置**：Nacos
- **数据库**：PostgreSQL 14+
- **缓存**：Redis 7+
- **对象存储**：OSS（阿里云/腾讯云/MinIO）

### 后端（Phase 2+）
- **消息队列**：RabbitMQ / Kafka（用于转码任务）
- **转码引擎**：FFmpeg
- **任务调度**：XXL-Job / Quartz

### 基础设施
- **推流服务器**：Nginx
- **CDN**：支持主流 CDN（阿里云/腾讯云/七牛云）
- **容器化**：Docker + Docker Compose
- **反向代理**：Nginx

## 微服务拆分

### MVP 阶段服务（Phase 1）

| 服务名称 | 职责 | 端口 |
|---------|------|------|
| cineflow-gateway | API 网关，路由转发、统一鉴权、限流 | 8080 |
| cineflow-auth | 用户认证授权，JWT Token 管理 | 8081 |
| cineflow-media | strm 文件扫描、元数据获取、媒体入库 | 8082 |
| cineflow-playback | 播放服务，302 重定向、CDN 鉴权 | 8083 |
| cineflow-oss | 封面图上传到 OSS，图片处理 | 8084 |
| cineflow-admin | 管理后台，系统配置、任务管理 | 8085 |
| cineflow-common | 公共模块（工具类、实体类、常量） | - |

### Phase 2+ 服务

| 服务名称 | 职责 | 说明 |
|---------|------|------|
| cineflow-transcode | 视频转码服务，FFmpeg 调度 | 后续开发 |
| cineflow-subtitle | 字幕管理服务 | 后续开发 |
| cineflow-recommendation | 推荐系统 | 后续开发 |

## 架构设计

### MVP 微服务架构图（Phase 1）

```
┌─────────────────────────────────────────────────────────────┐
│                         前端 Vue 3                           │
│                  (Web 响应式 + PWA)                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    API Gateway (网关)                        │
│         Spring Cloud Gateway (路由、鉴权、限流)              │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  Auth Service│    │ Media Service│    │Playback Svc  │
│  JWT 认证     │    │  strm 扫描   │    │ 302 重定向   │
└──────────────┘    └──────────────┘    └──────────────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              │
                ┌─────────────┴─────────────┐
                ▼                           ▼
        ┌──────────────┐          ┌──────────────┐
        │   OSS Service│          │ Admin Service│
        │  图片上传     │          │  管理后台     │
        └──────────────┘          └──────────────┘
                │                           │
                └───────────┬───────────────┘
                            ▼
        ┌─────────────────────────────────────────┐
        │    PostgreSQL + Redis + Nacos           │
        └─────────────────────────────────────────┘
                            │
                            ▼
                ┌─────────────────────┐
                │   Nginx 推流服务器   │
                │   (CDN/视频源)      │
                └─────────────────────┘
```

### 完整微服务架构图（Phase 2+，包含转码）

```
┌─────────────────────────────────────────────────────────────┐
│                         前端 Vue 3                           │
│                  (Web 响应式 + PWA)                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    API Gateway (网关)                        │
│              (路由、鉴权、限流、跨域处理)                      │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  Auth Service│    │ Media Service│    │Playback Svc  │
│  用户认证授权 │    │  媒体管理服务 │    │  播放服务     │
└──────────────┘    └──────────────┘    └──────────────┘
        │                     │                     │
        ▼                     ▼                     ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│Transcode Svc │    │   OSS Service│    │ Admin Service│
│  转码服务     │    │ 对象存储服务  │    │  管理后台     │
│ (Phase 2)    │    └──────────────┘    └──────────────┘
└──────────────┘
        │
        ▼
┌──────────────┐
│  RabbitMQ    │
│  转码队列     │
└──────────────┘
        │
        └─────────────────────┴─────────────────────┘
                              │
                              ▼
        ┌─────────────────────────────────────────┐
        │    PostgreSQL + Redis + Nacos           │
        └─────────────────────────────────────────┘
```

### 数据流程

#### 1. 媒体入库流程
```
外部工具生成 strm 文件到 strm 文件库目录
    → CineFlow 挂载 strm 文件库目录（Docker volume/NFS/SMB）
    → Media Service 定期/手动扫描 strm 目录
    → 发现新增/修改的 strm 文件
    → 读取 strm 文件内容（实际视频 URL/路径）
    → 解析文件名提取影片基本信息（标题、年份、季集）
    → 调用元数据 API（TMDB/豆瓣）获取完整影片信息
    → OSS Service 下载封面图/海报并上传到 OSS
    → 元数据存入 PostgreSQL
    → 视频 URL（strm 文件内容）存入 PostgreSQL
    → strm 文件路径存入 PostgreSQL
    → 检测视频格式兼容性
    → 设置状态：状态1（可直接入库）或 状态2（需转码）
    → 状态1 的资源自动标记为"状态3-已入库可播放"
```

#### 2. 视频播放流程
```
用户点击播放
    → Playback Service 查询视频路径
    → 计算 CDN 鉴权 sign（如需要）
    → 拼接 CDN 推流域名
    → 302 重定向到实际视频地址
    → 用户从 CDN/Nginx 获取视频流
```

#### 3. 转码流程（Phase 2 后续开发）
```
检测到需要转码的视频
    → Transcode Service 创建转码任务
    → 任务进入消息队列
    → Worker 从队列获取任务
    → 调用 FFmpeg 进行转码
    → 转码完成后生成 strm 文件
    → 触发媒体入库流程

注意：MVP 阶段不包含此功能，仅支持 Web 兼容格式直接播放
```

## 视频资源状态模型

### MVP 阶段状态定义（简化版）

| 状态码 | 状态名称 | 描述 | 操作 |
|-------|---------|------|------|
| 1 | 已入库-可播放 | strm 文件格式兼容 Web 播放（MP4/WebM） | 提供播放服务 |
| 2 | 不兼容 | 视频格式不兼容 Web 播放 | 记录日志，不入库（Phase 2 支持转码） |

### MVP 状态流转

```
扫描 strm 文件
    ↓
检测视频格式
    ↓
    ├─ Web 兼容（MP4/WebM） → 状态1（已入库-可播放）
    │
    └─ 不兼容（AVI/MKV/RMVB） → 状态2（不兼容，记录日志，跳过）
```

### 完整版状态模型（Phase 2+）

| 状态码 | 状态名称 | 描述 | 操作 |
|-------|---------|------|------|
| 1 | 已入库-可播放 | 已完成元数据获取和入库，可直接播放 | 提供播放服务 |
| 2 | 待转码 | 视频格式不兼容，等待转码 | 加入转码队列 |
| 3 | 转码中 | 正在进行格式转换 | 显示转码进度 |
| 4 | 转码失败 | 转码过程出错 | 记录错误，等待重试 |

### 完整版状态流转

```
扫描 strm 文件
    ↓
检测视频格式
    ↓
    ├─ Web 兼容 → 状态1（已入库-可播放）
    │
    └─ 不兼容 → 状态2（待转码）
                  ↓
              状态3（转码中）
                  ↓
         ├─ 成功 → 状态1（已入库-可播放）
         │
         └─ 失败 → 状态4（转码失败）
```

## MVP 功能规划

### Phase 1: 核心播放功能（当前目标）

#### 1.1 媒体管理服务
- [ ] strm 文件库目录挂载配置（Docker volume/NFS/SMB）
- [ ] 定时/手动扫描 strm 目录功能
- [ ] strm 文件解析器（读取文件内容获取视频 URL）
- [ ] 文件名解析器（提取标题、年份、季集信息）
- [ ] 元数据获取（TMDB/豆瓣 API 集成）
- [ ] 视频格式兼容性检测
- [ ] PostgreSQL 数据建模与入库逻辑
- [ ] 增量扫描与变更检测（避免重复入库）
- [ ] 扫描任务状态管理与日志

#### 1.2 对象存储服务
- [ ] OSS 客户端封装（支持多云）
- [ ] 封面图上传与 URL 生成
- [ ] 图片压缩与格式转换

#### 1.3 播放服务
- [ ] 视频路径查询
- [ ] CDN 鉴权 sign 生成（支持阿里云、腾讯云）
- [ ] 302 重定向逻辑
- [ ] 播放记录追踪

#### 1.4 用户认证服务
- [ ] JWT Token 生成与验证
- [ ] 用户注册、登录、登出
- [ ] 基础权限控制（管理员/普通用户）

#### 1.5 前端界面
- [ ] 媒体库浏览（网格/列表视图）
- [ ] 视频详情页
- [ ] 视频播放器集成
- [ ] 用户登录/注册页面
- [ ] 响应式布局（PC/Mobile）

#### 1.6 推流服务器
- [ ] Nginx 配置与部署
- [ ] 推流域名配置
- [ ] 访问日志记录

#### 1.7 部署与基础设施
- [ ] Docker Compose 配置文件编写
- [ ] PostgreSQL 容器配置
- [ ] Redis 容器配置
- [ ] Nacos 容器配置
- [ ] 网关路由配置
- [ ] 环境变量管理
- [ ] 日志收集配置

### Phase 2: 转码与自动化（后续）
- [ ] 转码服务开发
- [ ] FFmpeg 集成与任务调度
- [ ] 自动 strm 生成
- [ ] 视频状态自动流转

### Phase 3: 高级功能（后续）
- [ ] 字幕管理
- [ ] 多音轨支持
- [ ] 观看历史与断点续播
- [ ] 收藏夹与播放列表
- [ ] 搜索与过滤
- [ ] 推荐系统

## 数据库设计（初步）

### 核心表结构

#### 媒体表（media）
```sql
CREATE TABLE media (
    id BIGSERIAL PRIMARY KEY,
    title VARCHAR(500) NOT NULL,
    original_title VARCHAR(500),
    media_type VARCHAR(20) NOT NULL, -- movie/tv
    year INTEGER,
    duration INTEGER, -- 分钟
    overview TEXT,
    poster_url VARCHAR(500), -- OSS 链接
    backdrop_url VARCHAR(500), -- OSS 链接
    tmdb_id INTEGER,
    imdb_id VARCHAR(20),
    rating DECIMAL(3,1),
    genres JSONB, -- ["Action", "Sci-Fi"]
    status SMALLINT NOT NULL DEFAULT 1, -- 1:待入库可直接入库 2:待入库需转码 3:已入库可播放
    video_path TEXT, -- strm 文件中的实际视频路径
    strm_file_path VARCHAR(500), -- strm 文件路径
    file_size BIGINT, -- 文件大小（字节）
    video_codec VARCHAR(50),
    audio_codec VARCHAR(50),
    resolution VARCHAR(20), -- 1080p/4K
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### 用户表（users）
```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) DEFAULT 'user', -- admin/user
    avatar_url VARCHAR(500),
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP
);
```

#### 播放记录表（playback_history）
```sql
CREATE TABLE playback_history (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id),
    media_id BIGINT REFERENCES media(id),
    progress INTEGER DEFAULT 0, -- 播放进度（秒）
    duration INTEGER, -- 总时长（秒）
    last_played_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 项目结构

```
CineFlow/
├── frontend/                    # 前端项目
│   ├── src/
│   │   ├── api/                # API 请求封装
│   │   ├── components/         # 组件
│   │   ├── views/              # 页面
│   │   ├── router/             # 路由
│   │   ├── store/              # Pinia 状态管理
│   │   └── assets/             # 静态资源
│   └── package.json
│
├── backend/                     # 后端项目（Java）
│   ├── cineflow-gateway/       # API 网关
│   ├── cineflow-auth/          # 认证服务
│   ├── cineflow-media/         # 媒体管理服务
│   ├── cineflow-playback/      # 播放服务
│   ├── cineflow-transcode/     # 转码服务
│   ├── cineflow-oss/           # OSS 服务
│   ├── cineflow-admin/         # 管理后台
│   └── cineflow-common/        # 公共模块
│
├── nginx/                       # Nginx 配置
│   ├── nginx.conf
│   └── conf.d/
│
├── docker/                      # Docker 配置
│   ├── docker-compose.yml
│   └── Dockerfile.*
│
└── docs/                        # 项目文档
    ├── architecture.md         # 架构设计文档
    ├── api.md                  # API 文档
    ├── database.md             # 数据库设计文档
    └── deployment.md           # 部署文档
```

## 开发计划

### 第一周：基础架构搭建
- [ ] 创建 Git 仓库并初始化项目结构
- [ ] 搭建 Spring Boot 微服务基础框架
- [ ] 配置 Nacos 服务注册与配置中心
- [ ] 初始化 Vue 3 前端项目
- [ ] 配置 PostgreSQL 数据库
- [ ] 编写核心数据库表结构

### 第二周：媒体管理核心功能
- [ ] 开发 strm 文件扫描逻辑
- [ ] 集成 TMDB API 获取元数据
- [ ] 实现 OSS 图片上传
- [ ] 完成媒体入库流程

### 第三周：播放与用户系统
- [ ] 实现播放服务与 302 重定向
- [ ] 开发 CDN 鉴权 sign 计算
- [ ] 实现用户认证与 JWT
- [ ] 开发基础权限控制

### 第四周：前端界面开发
- [ ] 媒体库列表页面
- [ ] 视频详情页面
- [ ] 播放器集成
- [ ] 用户登录/注册页面
- [ ] 响应式适配

## 待讨论问题

1. **元数据来源**：使用 TMDB 还是豆瓣 API？或两者结合？
2. **视频播放器**：Video.js、Plyr 还是 DPlayer？
3. **UI 框架**：Element Plus、Ant Design Vue 还是 Naive UI？
4. **CDN 厂商**：阿里云、腾讯云还是其他？需要支持多厂商吗？
5. **转码优先级**：Phase 1 是否需要包含基础转码功能？
6. **部署方式**：Docker Compose 还是 Kubernetes？

## 文档管理规范

所有文档需遵循以下规范：
- 每个功能模块需要有对应的设计文档
- API 变更需同步更新 `docs/api.md`
- 数据库变更需同步更新 `docs/database.md`
- 重大架构变更需在 `docs/architecture.md` 中记录
- 使用 Git commit 清晰记录变更原因

## 许可证

待定
