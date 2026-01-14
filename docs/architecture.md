# 架构设计文档

## 文档版本

| 版本 | 日期 | 修改人 | 修改内容 |
|------|------|--------|----------|
| v1.0 | 2026-01-14 | 系统 | 初始版本 - MVP Phase 1 架构设计 |

## 1. 概述

CineFlow 是一个基于微服务架构的高性能家庭媒体服务器，采用 **Vue 3 + Java Spring Boot + PostgreSQL** 技术栈，通过 Docker Compose 部署。

### 1.1 设计目标

- **高性能**：相比 Emby 提供更快的响应速度和更流畅的播放体验
- **可扩展**：微服务架构支持水平扩展
- **易部署**：Docker Compose 一键启动
- **易维护**：清晰的模块划分和文档

### 1.2 核心功能（MVP）

1. 自动扫描 strm 文件并获取元数据入库
2. 用户认证与多用户管理
3. 电影/剧集浏览与搜索
4. 视频播放（302 重定向到 CDN/Nginx）
5. 播放历史与进度记录
6. 管理后台（扫描任务管理、用户管理）

---

## 2. 架构图

### 2.1 系统架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                       用户浏览器/客户端                            │
│                    (Vue 3 + Element Plus + Video.js)            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ HTTPS
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                         Nginx 反向代理                            │
│                   (SSL 终止、静态资源、负载均衡)                   │
└─────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   Frontend   │    │  API Gateway │    │Nginx 推流服务器│
│   (静态文件)  │    │   (8080)     │    │  (视频源)     │
└──────────────┘    └──────────────┘    └──────────────┘
                              │
                              │ JWT 验证 + 路由转发
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│Auth Service  │    │Media Service │    │Playback Svc  │
│   (8081)     │    │   (8082)     │    │   (8083)     │
│  JWT 认证     │    │  strm 扫描   │    │ 302 重定向   │
└──────────────┘    └──────────────┘    └──────────────┘
        │                     │                     │
        │                     ▼                     │
        │            ┌──────────────┐               │
        │            │  OSS Service │               │
        │            │   (8084)     │               │
        │            │  图片上传     │               │
        │            └──────────────┘               │
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              │
                              ▼
        ┌─────────────────────────────────────────┐
        │         Nacos (服务注册 + 配置中心)       │
        └─────────────────────────────────────────┘
                              │
                              ▼
        ┌─────────────────────────────────────────┐
        │         PostgreSQL + Redis              │
        └─────────────────────────────────────────┘
                              │
                              ▼
        ┌─────────────────────────────────────────┐
        │        OSS (阿里云/MinIO)                │
        └─────────────────────────────────────────┘
```

### 2.2 部署架构图

```
Docker Host (单机部署)
├── nginx-proxy (80, 443)
├── cineflow-frontend (Vue 3)
├── cineflow-gateway (8080)
├── cineflow-auth (8081)
├── cineflow-media (8082)
├── cineflow-playback (8083)
├── cineflow-oss (8084)
├── cineflow-admin (8085)
├── nacos (8848)
├── postgres (5432)
├── redis (6379)
└── nginx-streaming (推流服务器)

Volume Mounts:
├── /media/软连接 → cineflow-media:/data/strm (ro)
├── /var/lib/postgresql/data → postgres:/var/lib/postgresql/data
└── /var/lib/redis → redis:/data
```

---

## 3. 微服务详细设计

### 3.1 API Gateway (cineflow-gateway:8080)

#### 职责
- 统一入口，路由转发
- JWT Token 验证
- 限流与熔断
- 跨域处理（CORS）
- 日志记录

#### 技术栈
- Spring Cloud Gateway
- Spring Security

#### 路由配置

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: auth-service
          uri: lb://cineflow-auth
          predicates:
            - Path=/api/auth/**

        - id: media-service
          uri: lb://cineflow-media
          predicates:
            - Path=/api/media/**

        - id: playback-service
          uri: lb://cineflow-playback
          predicates:
            - Path=/api/playback/**

        - id: oss-service
          uri: lb://cineflow-oss
          predicates:
            - Path=/api/oss/**

        - id: admin-service
          uri: lb://cineflow-admin
          predicates:
            - Path=/api/admin/**
```

#### 鉴权白名单

```java
@Configuration
public class SecurityConfig {
    private static final String[] AUTH_WHITELIST = {
        "/api/auth/login",
        "/api/auth/register",
        "/api/auth/refresh"
    };
}
```

---

### 3.2 Auth Service (cineflow-auth:8081)

#### 职责
- 用户注册、登录、登出
- JWT Token 生成与验证
- Refresh Token 管理
- 密码加密（BCrypt）
- 用户信息管理

#### 技术栈
- Spring Boot
- Spring Security
- jjwt (JWT 库)
- BCrypt

#### JWT Token 结构

```json
{
  "sub": "1",
  "username": "testuser",
  "role": "user",
  "iat": 1705228800,
  "exp": 1705236000
}
```

#### 登录流程

```
用户提交用户名密码
    ↓
验证用户名密码
    ↓
生成 JWT Access Token (2小时)
    ↓
生成 Refresh Token (7天)
    ↓
Refresh Token 存入数据库
    ↓
返回 Token 给前端
```

---

### 3.3 Media Service (cineflow-media:8082)

#### 职责
- strm 文件扫描与解析
- TMDB API 调用获取元数据
- 媒体数据入库
- 电影/剧集列表查询
- 搜索功能
- 分类统计

#### 技术栈
- Spring Boot
- PostgreSQL (JPA)
- Feign Client (调用 TMDB API)
- Spring Scheduler (定时扫描)

#### 核心流程

```java
@Service
public class MediaScanService {

    @Scheduled(cron = "0 0 2 * * ?")  // 每天凌晨2点
    public void scheduledScan() {
        // 1. 扫描 /data/strm 目录
        List<File> strmFiles = findAllStrmFiles();

        // 2. 并发处理文件
        strmFiles.parallelStream().forEach(file -> {
            try {
                // 解析路径提取 tmdbId
                MovieInfo info = parseMoviePath(file);

                // 调用 TMDB API
                MovieDetail detail = tmdbService.getMovieDetails(info.getTmdbId());

                // 下载封面到 OSS
                String posterUrl = ossService.uploadPoster(detail.getPosterUrl());

                // 入库
                saveToDatabase(info, detail, posterUrl);

            } catch (Exception e) {
                log.error("Failed to process: {}", file, e);
            }
        });
    }
}
```

---

### 3.4 Playback Service (cineflow-playback:8083)

#### 职责
- 获取播放地址（302 重定向）
- 播放进度记录
- 播放历史查询

#### 技术栈
- Spring Boot
- PostgreSQL

#### 播放流程

```java
@GetMapping("/api/playback/movies/{id}/play")
public ResponseEntity<Void> playMovie(
    @PathVariable Long id,
    @RequestHeader("Authorization") String token
) {
    // 1. 验证 Token（由 Gateway 已完成）
    User user = getCurrentUser();

    // 2. 查询视频 URL
    Movie movie = movieRepository.findById(id)
        .orElseThrow(() -> new NotFoundException("电影不存在"));

    String videoUrl = movie.getVideoUrl();  // strm 文件内容

    // 3. 记录播放历史
    playbackHistoryService.record(user.getId(), "movie", id);

    // 4. 302 重定向
    return ResponseEntity
        .status(HttpStatus.FOUND)
        .location(URI.create(videoUrl))
        .build();
}
```

**MVP 阶段不做 CDN 鉴权**，直接返回 strm 文件中的 URL。

---

### 3.5 OSS Service (cineflow-oss:8084)

#### 职责
- 封面图下载与上传
- 图片压缩与格式转换
- 头像上传

#### 技术栈
- Spring Boot
- 阿里云 OSS SDK / MinIO Client
- Thumbnailator (图片处理)

#### 上传流程

```java
@Service
public class OssService {

    public String uploadPoster(String tmdbPosterUrl) {
        // 1. 从 TMDB 下载图片
        byte[] imageData = downloadImage(tmdbPosterUrl);

        // 2. 压缩图片（减少存储成本）
        byte[] compressed = compressImage(imageData, 800, 1200);

        // 3. 生成唯一文件名
        String fileName = "posters/" + UUID.randomUUID() + ".jpg";

        // 4. 上传到 OSS
        ossClient.putObject("cineflow-media", fileName, new ByteArrayInputStream(compressed));

        // 5. 返回公网 URL
        return "https://oss.example.com/" + fileName;
    }
}
```

---

### 3.6 Admin Service (cineflow-admin:8085)

#### 职责
- 手动触发扫描任务
- 扫描任务状态查询
- 用户管理（禁用/删除）
- 系统统计数据
- 元数据刷新

#### 技术栈
- Spring Boot
- PostgreSQL

#### 扫描任务管理

```java
@Service
public class ScanTaskService {

    public ScanTask createScanTask(String type, String category) {
        String taskId = "scan-" + LocalDate.now() + "-" + UUID.randomUUID().toString().substring(0, 3);

        ScanTask task = ScanTask.builder()
            .taskId(taskId)
            .status("PENDING")
            .scanType(type)
            .category(category)
            .build();

        scanTaskRepository.save(task);

        // 异步执行扫描
        CompletableFuture.runAsync(() -> mediaScanService.scan(task));

        return task;
    }
}
```

---

## 4. 数据流转

### 4.1 用户登录流程

```
前端输入用户名密码
    ↓
POST /api/auth/login (Gateway)
    ↓
Auth Service 验证
    ↓
生成 JWT Token
    ↓
返回 Token + 用户信息
    ↓
前端存储 Token 到 localStorage
    ↓
后续请求携带 Token: Authorization: Bearer {token}
```

### 4.2 媒体扫描流程

```
管理员触发扫描 / 定时任务
    ↓
Media Service 扫描 /data/strm
    ↓
解析 strm 文件路径（提取 tmdbId）
    ↓
调用 TMDB API 获取元数据
    ↓
OSS Service 下载封面图并上传到 OSS
    ↓
Media Service 将元数据 + OSS URL 存入 PostgreSQL
    ↓
更新扫描任务状态
```

### 4.3 视频播放流程

```
用户点击播放按钮
    ↓
前端发起: GET /api/playback/movies/1/play
    ↓
Gateway 验证 JWT Token
    ↓
Playback Service 查询视频 URL
    ↓
记录播放历史到 PostgreSQL
    ↓
302 重定向到实际视频地址
    ↓
用户浏览器直接从 Nginx/CDN 获取视频流
    ↓
Video.js 播放视频
    ↓
播放过程中定时上报进度
```

---

## 5. 服务间通信

### 5.1 通信方式

| 场景 | 通信方式 | 说明 |
|------|---------|------|
| Gateway → 微服务 | HTTP (Feign Client) | 通过 Nacos 服务发现 |
| Media → OSS | HTTP | 内部 REST API 调用 |
| Playback → Media | 数据库共享 | 直接查询 PostgreSQL |
| 前端 → Gateway | HTTPS | 统一入口 |

### 5.2 服务发现（Nacos）

```yaml
# application.yml
spring:
  cloud:
    nacos:
      discovery:
        server-addr: nacos:8848
        namespace: cineflow
        group: DEFAULT_GROUP
```

所有微服务启动时自动注册到 Nacos，Gateway 通过 `lb://service-name` 进行负载均衡调用。

---

## 6. 安全设计

### 6.1 认证与授权

- **认证方式**：JWT (JSON Web Token)
- **Token 有效期**：2 小时
- **Refresh Token 有效期**：7 天
- **密码加密**：BCrypt (rounds=10)

### 6.2 权限控制

| 角色 | 权限 |
|------|------|
| admin | 所有接口 + 管理后台 |
| user | 浏览、搜索、播放（不含管理功能） |

### 6.3 数据安全

- **敏感数据加密**：密码使用 BCrypt，不可逆
- **HTTPS**：生产环境强制 HTTPS
- **SQL 注入防护**：使用 JPA 参数化查询
- **XSS 防护**：前端对用户输入进行转义

---

## 7. 性能优化

### 7.1 缓存策略

| 数据类型 | 缓存位置 | TTL |
|---------|---------|-----|
| 电影详情 | Redis | 1h |
| 剧集详情 | Redis | 1h |
| 分类统计 | Redis | 24h |
| 用户信息 | Redis | 30m |

### 7.2 数据库优化

- **索引**：所有查询字段已建立索引
- **连接池**：HikariCP (maximum-pool-size=20)
- **慢查询监控**：log_min_duration_statement=1000ms

### 7.3 并发处理

- **扫描任务**：线程池并发处理（10 线程）
- **API 调用**：异步非阻塞（WebClient）

---

## 8. 监控与日志

### 8.1 日志规范

```java
log.info("[SCAN] Started scan task: {}", taskId);
log.error("[MEDIA] Failed to fetch metadata for tmdbId={}", tmdbId, e);
log.warn("[AUTH] Invalid token from IP: {}", ip);
```

### 8.2 监控指标

- **服务健康检查**：Spring Boot Actuator (`/actuator/health`)
- **JVM 监控**：堆内存、GC 次数、线程数
- **API 响应时间**：P50, P95, P99
- **数据库连接数**：活跃/空闲连接

---

## 9. 扩展性设计

### 9.1 水平扩展

```yaml
# 单机部署
cineflow-media: 1 实例

# 扩展后
cineflow-media:
  replicas: 3
  load-balancer: round-robin (Nacos)
```

### 9.2 Phase 2 扩展

- **转码服务**：独立微服务 + RabbitMQ 队列
- **字幕服务**：独立微服务
- **推荐系统**：基于协同过滤
- **WebSocket**：实时推送扫描进度

---

## 10. 故障恢复

### 10.1 服务降级

```java
@FeignClient(name = "tmdb-service", fallback = TmdbFallback.class)
public interface TmdbClient {
    @GetMapping("/movie/{id}")
    MovieDetail getMovieDetails(@PathVariable int id);
}

@Component
public class TmdbFallback implements TmdbClient {
    @Override
    public MovieDetail getMovieDetails(int id) {
        log.warn("TMDB API unavailable, using fallback");
        return MovieDetail.empty();  // 返回空对象，不中断业务
    }
}
```

### 10.2 数据备份

- **PostgreSQL**：每日自动备份（cron + pg_dump）
- **Redis**：AOF 持久化
- **OSS**：云端自动冗余

---

## 11. 部署清单

### 11.1 Docker 镜像

| 服务 | 基础镜像 | 大小 |
|------|---------|------|
| cineflow-gateway | openjdk:17-slim | ~500MB |
| cineflow-auth | openjdk:17-slim | ~450MB |
| cineflow-media | openjdk:17-slim | ~480MB |
| cineflow-playback | openjdk:17-slim | ~450MB |
| cineflow-oss | openjdk:17-slim | ~460MB |
| cineflow-admin | openjdk:17-slim | ~470MB |
| cineflow-frontend | nginx:alpine | ~50MB |

### 11.2 资源需求

**最低配置（单机）：**
- CPU: 4核
- 内存: 8GB
- 存储: 50GB（系统 + 数据库）
- 网络: 100Mbps

**推荐配置：**
- CPU: 8核
- 内存: 16GB
- 存储: 100GB SSD
- 网络: 1Gbps

---

**文档维护说明：**
- 架构变更需同步更新本文档
- 新增微服务需补充到"微服务详细设计"章节
- 性能优化需记录到"性能优化"章节
- 部署方案变更需更新"部署清单"
