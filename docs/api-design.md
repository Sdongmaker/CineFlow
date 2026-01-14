# API 设计文档

## 文档版本

| 版本 | 日期 | 修改人 | 修改内容 |
|------|------|--------|----------|
| v1.0 | 2026-01-14 | 系统 | 初始版本 - MVP Phase 1 API 设计 |

## 概述

本文档定义 CineFlow 项目 MVP 阶段所有微服务的 RESTful API 接口。

## 技术栈

- **前端技术**：Vue 3 + Element Plus + Video.js
- **元数据来源**：TMDB API
- **CDN 鉴权**：暂不鉴权（直接 302 重定向）

## 通用规范

### 基础 URL

```
开发环境：http://localhost:8080
生产环境：https://api.cineflow.com
```

所有请求通过 API Gateway 统一入口。

### 请求头

```http
Content-Type: application/json
Authorization: Bearer {JWT_TOKEN}  # 除登录/注册外均需携带
```

### 响应格式

#### 成功响应

```json
{
  "code": 200,
  "message": "success",
  "data": {
    // 业务数据
  },
  "timestamp": 1705228800000
}
```

#### 失败响应

```json
{
  "code": 40001,
  "message": "用户未登录",
  "data": null,
  "timestamp": 1705228800000
}
```

### 状态码规范

| HTTP 状态码 | 业务 code | 描述 |
|-------------|-----------|------|
| 200 | 200 | 成功 |
| 400 | 40000 | 请求参数错误 |
| 401 | 40001 | 未登录或 Token 过期 |
| 403 | 40003 | 无权限访问 |
| 404 | 40004 | 资源不存在 |
| 500 | 50000 | 服务器内部错误 |

### 分页参数

```
?page=1&pageSize=20&sortBy=created_at&order=desc
```

### 分页响应

```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [...],
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "total": 150,
      "totalPages": 8
    }
  }
}
```

---

## 1. 认证服务 API (cineflow-auth:8081)

### 1.1 用户注册

```http
POST /api/auth/register
```

**请求体：**
```json
{
  "username": "testuser",
  "email": "test@example.com",
  "password": "Password123!"
}
```

**响应：**
```json
{
  "code": 200,
  "message": "注册成功",
  "data": {
    "userId": 1,
    "username": "testuser",
    "email": "test@example.com"
  }
}
```

### 1.2 用户登录

```http
POST /api/auth/login
```

**请求体：**
```json
{
  "username": "testuser",
  "password": "Password123!"
}
```

**响应：**
```json
{
  "code": 200,
  "message": "登录成功",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiresIn": 7200,
    "user": {
      "id": 1,
      "username": "testuser",
      "email": "test@example.com",
      "role": "user",
      "avatarUrl": null
    }
  }
}
```

### 1.3 刷新 Token

```http
POST /api/auth/refresh
```

**请求体：**
```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**响应：**
```json
{
  "code": 200,
  "message": "刷新成功",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiresIn": 7200
  }
}
```

### 1.4 用户登出

```http
POST /api/auth/logout
Authorization: Bearer {token}
```

**响应：**
```json
{
  "code": 200,
  "message": "登出成功",
  "data": null
}
```

### 1.5 获取当前用户信息

```http
GET /api/auth/me
Authorization: Bearer {token}
```

**响应：**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "id": 1,
    "username": "testuser",
    "email": "test@example.com",
    "role": "user",
    "avatarUrl": "https://oss.example.com/avatars/user1.jpg",
    "createdAt": "2026-01-14T10:00:00Z",
    "lastLogin": "2026-01-14T15:30:00Z"
  }
}
```

### 1.6 修改密码

```http
PUT /api/auth/password
Authorization: Bearer {token}
```

**请求体：**
```json
{
  "oldPassword": "Password123!",
  "newPassword": "NewPassword456!"
}
```

**响应：**
```json
{
  "code": 200,
  "message": "密码修改成功",
  "data": null
}
```

---

## 2. 媒体管理服务 API (cineflow-media:8082)

### 2.1 获取电影列表

```http
GET /api/media/movies?page=1&pageSize=20&category=外语电影&sortBy=created_at&order=desc
Authorization: Bearer {token}
```

**查询参数：**
- `page`: 页码（默认 1）
- `pageSize`: 每页数量（默认 20）
- `category`: 分类筛选（外语电影/华语电影/动画电影）
- `sortBy`: 排序字段（created_at/rating/year）
- `order`: 排序方向（asc/desc）

**响应：**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "tmdbId": 36669,
        "title": "007：择日而亡",
        "originalTitle": "Die Another Day",
        "year": 2002,
        "category": "外语电影",
        "posterUrl": "https://oss.example.com/posters/36669.jpg",
        "backdropUrl": "https://oss.example.com/backdrops/36669.jpg",
        "rating": 6.1,
        "overview": "詹姆斯·邦德在朝鲜执行任务时被俘...",
        "genres": ["动作", "冒险", "惊悚"],
        "duration": 133,
        "createdAt": "2026-01-14T10:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "total": 150,
      "totalPages": 8
    }
  }
}
```

### 2.2 获取电影详情

```http
GET /api/media/movies/{id}
Authorization: Bearer {token}
```

**响应：**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "id": 1,
    "tmdbId": 36669,
    "title": "007：择日而亡",
    "originalTitle": "Die Another Day",
    "year": 2002,
    "category": "外语电影",
    "posterUrl": "https://oss.example.com/posters/36669.jpg",
    "backdropUrl": "https://oss.example.com/backdrops/36669.jpg",
    "rating": 6.1,
    "overview": "詹姆斯·邦德在朝鲜执行任务时被俘...",
    "genres": ["动作", "冒险", "惊悚"],
    "duration": 133,
    "releaseDate": "2002-11-20",
    "cast": [
      {
        "name": "皮尔斯·布鲁斯南",
        "character": "James Bond",
        "profileUrl": "https://oss.example.com/actors/123.jpg"
      }
    ],
    "director": "李·塔玛霍瑞",
    "imdbId": "tt0246460",
    "createdAt": "2026-01-14T10:00:00Z",
    "updatedAt": "2026-01-14T10:00:00Z"
  }
}
```

### 2.3 搜索电影

```http
GET /api/media/movies/search?q=007&page=1&pageSize=20
Authorization: Bearer {token}
```

**响应：** 与获取电影列表相同格式

### 2.4 获取剧集列表

```http
GET /api/media/tv-shows?page=1&pageSize=20&category=国产剧
Authorization: Bearer {token}
```

**响应：**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "tmdbId": 222531,
        "title": "101次抢婚",
        "year": 2023,
        "category": "国产剧",
        "posterUrl": "https://oss.example.com/posters/222531.jpg",
        "rating": 7.5,
        "overview": "一段关于爱情与婚姻的喜剧故事...",
        "genres": ["喜剧", "爱情"],
        "totalSeasons": 2,
        "totalEpisodes": 40,
        "createdAt": "2026-01-14T10:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "total": 80,
      "totalPages": 4
    }
  }
}
```

### 2.5 获取剧集详情

```http
GET /api/media/tv-shows/{id}
Authorization: Bearer {token}
```

**响应：**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "id": 1,
    "tmdbId": 222531,
    "title": "101次抢婚",
    "year": 2023,
    "category": "国产剧",
    "posterUrl": "https://oss.example.com/posters/222531.jpg",
    "backdropUrl": "https://oss.example.com/backdrops/222531.jpg",
    "rating": 7.5,
    "overview": "一段关于爱情与婚姻的喜剧故事...",
    "genres": ["喜剧", "爱情"],
    "totalSeasons": 2,
    "totalEpisodes": 40,
    "seasons": [
      {
        "season": 1,
        "episodeCount": 20,
        "posterUrl": "https://oss.example.com/seasons/222531-s1.jpg"
      },
      {
        "season": 2,
        "episodeCount": 20,
        "posterUrl": "https://oss.example.com/seasons/222531-s2.jpg"
      }
    ],
    "createdAt": "2026-01-14T10:00:00Z"
  }
}
```

### 2.6 获取剧集分集列表

```http
GET /api/media/tv-shows/{id}/seasons/{season}/episodes
Authorization: Bearer {token}
```

**示例：** `GET /api/media/tv-shows/1/seasons/1/episodes`

**响应：**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "tvShowId": 1,
    "season": 1,
    "episodes": [
      {
        "id": 101,
        "episode": 1,
        "title": "第1集",
        "overview": "男女主角初次相遇...",
        "airDate": "2023-01-01",
        "duration": 45,
        "posterUrl": "https://oss.example.com/episodes/222531-s1e1.jpg"
      },
      {
        "id": 102,
        "episode": 2,
        "title": "第2集",
        "overview": "误会产生...",
        "airDate": "2023-01-02",
        "duration": 45,
        "posterUrl": "https://oss.example.com/episodes/222531-s1e2.jpg"
      }
    ]
  }
}
```

### 2.7 获取分集详情

```http
GET /api/media/tv-shows/{id}/seasons/{season}/episodes/{episode}
Authorization: Bearer {token}
```

**响应：**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "id": 101,
    "tvShowId": 1,
    "season": 1,
    "episode": 1,
    "title": "第1集",
    "overview": "男女主角初次相遇...",
    "airDate": "2023-01-01",
    "duration": 45,
    "posterUrl": "https://oss.example.com/episodes/222531-s1e1.jpg"
  }
}
```

### 2.8 获取分类列表

```http
GET /api/media/categories
Authorization: Bearer {token}
```

**响应：**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "movies": [
      {
        "name": "外语电影",
        "count": 1234
      },
      {
        "name": "华语电影",
        "count": 567
      },
      {
        "name": "动画电影",
        "count": 89
      }
    ],
    "tvShows": [
      {
        "name": "国产剧",
        "count": 123
      },
      {
        "name": "美剧",
        "count": 456
      },
      {
        "name": "日剧",
        "count": 78
      },
      {
        "name": "韩剧",
        "count": 90
      }
    ]
  }
}
```

---

## 3. 播放服务 API (cineflow-playback:8083)

### 3.1 获取电影播放地址（302 重定向）

```http
GET /api/playback/movies/{id}/play
Authorization: Bearer {token}
```

**流程：**
1. 验证用户 Token
2. 查询电影的 `video_url`（strm 文件内容）
3. 记录播放历史
4. 302 重定向到实际视频 URL

**响应：**
```http
HTTP/1.1 302 Found
Location: http://192.168.1.100:8000/movies/007：择日而亡.Die Another Day.2002.BluRay.1080p.x265 10bit.2Audio-FRDS.mkv
```

### 3.2 获取剧集播放地址（302 重定向）

```http
GET /api/playback/tv-shows/{id}/seasons/{season}/episodes/{episode}/play
Authorization: Bearer {token}
```

**示例：** `GET /api/playback/tv-shows/1/seasons/1/episodes/1/play`

**响应：**
```http
HTTP/1.1 302 Found
Location: http://192.168.1.100:8000/tv-shows/101次抢婚.S01E01.mp4
```

### 3.3 记录播放进度

```http
POST /api/playback/progress
Authorization: Bearer {token}
```

**请求体（电影）：**
```json
{
  "mediaType": "movie",
  "mediaId": 1,
  "progress": 1800,  // 秒
  "duration": 7980   // 秒
}
```

**请求体（剧集）：**
```json
{
  "mediaType": "episode",
  "mediaId": 101,
  "progress": 2400,
  "duration": 2700
}
```

**响应：**
```json
{
  "code": 200,
  "message": "进度已保存",
  "data": null
}
```

### 3.4 获取播放历史

```http
GET /api/playback/history?page=1&pageSize=20
Authorization: Bearer {token}
```

**响应：**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "mediaType": "movie",
        "mediaId": 1,
        "mediaTitle": "007：择日而亡",
        "posterUrl": "https://oss.example.com/posters/36669.jpg",
        "progress": 1800,
        "duration": 7980,
        "percentage": 22.5,
        "lastPlayedAt": "2026-01-14T20:30:00Z"
      },
      {
        "id": 2,
        "mediaType": "episode",
        "mediaId": 101,
        "mediaTitle": "101次抢婚 S01E01",
        "posterUrl": "https://oss.example.com/posters/222531.jpg",
        "progress": 2400,
        "duration": 2700,
        "percentage": 88.8,
        "lastPlayedAt": "2026-01-14T19:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "total": 50,
      "totalPages": 3
    }
  }
}
```

### 3.5 清除播放历史

```http
DELETE /api/playback/history/{id}
Authorization: Bearer {token}
```

**响应：**
```json
{
  "code": 200,
  "message": "已删除",
  "data": null
}
```

---

## 4. 管理后台服务 API (cineflow-admin:8085)

### 4.1 触发手动扫描

```http
POST /api/admin/media/scan
Authorization: Bearer {admin_token}
```

**请求体（可选）：**
```json
{
  "type": "movie",           // 可选：movie/tv，不传则扫描全部
  "category": "外语电影"      // 可选：指定分类
}
```

**响应：**
```json
{
  "code": 200,
  "message": "扫描任务已启动",
  "data": {
    "taskId": "scan-20260114-001",
    "status": "PENDING",
    "startedAt": "2026-01-14T22:00:00Z"
  }
}
```

### 4.2 查询扫描任务状态

```http
GET /api/admin/media/scan/{taskId}
Authorization: Bearer {admin_token}
```

**响应：**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "taskId": "scan-20260114-001",
    "status": "RUNNING",
    "progress": {
      "total": 1500,
      "processed": 450,
      "success": 440,
      "failed": 5,
      "skipped": 5,
      "percentage": 30.0
    },
    "startedAt": "2026-01-14T22:00:00Z",
    "estimatedCompletion": "2026-01-14T22:15:30Z",
    "errors": [
      {
        "file": "/data/strm/电影/外语电影/test.strm",
        "error": "文件格式不兼容"
      }
    ]
  }
}
```

### 4.3 获取扫描任务列表

```http
GET /api/admin/media/scan/tasks?page=1&pageSize=20
Authorization: Bearer {admin_token}
```

**响应：**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [
      {
        "taskId": "scan-20260114-001",
        "status": "COMPLETED",
        "totalFiles": 1500,
        "successCount": 1490,
        "failedCount": 5,
        "skippedCount": 5,
        "startedAt": "2026-01-14T22:00:00Z",
        "completedAt": "2026-01-14T22:15:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "total": 50,
      "totalPages": 3
    }
  }
}
```

### 4.4 获取系统统计

```http
GET /api/admin/stats
Authorization: Bearer {admin_token}
```

**响应：**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "movies": {
      "total": 1890,
      "byCategory": {
        "外语电影": 1234,
        "华语电影": 567,
        "动画电影": 89
      }
    },
    "tvShows": {
      "total": 747,
      "totalEpisodes": 15234,
      "byCategory": {
        "国产剧": 123,
        "美剧": 456,
        "日剧": 78,
        "韩剧": 90
      }
    },
    "users": {
      "total": 150,
      "activeToday": 45
    },
    "playback": {
      "totalViews": 12345,
      "viewsToday": 234
    }
  }
}
```

### 4.5 用户管理 - 获取用户列表

```http
GET /api/admin/users?page=1&pageSize=20
Authorization: Bearer {admin_token}
```

**响应：**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "username": "testuser",
        "email": "test@example.com",
        "role": "user",
        "isActive": true,
        "createdAt": "2026-01-10T10:00:00Z",
        "lastLogin": "2026-01-14T20:30:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "total": 150,
      "totalPages": 8
    }
  }
}
```

### 4.6 禁用/启用用户

```http
PUT /api/admin/users/{userId}/status
Authorization: Bearer {admin_token}
```

**请求体：**
```json
{
  "isActive": false
}
```

**响应：**
```json
{
  "code": 200,
  "message": "用户状态已更新",
  "data": null
}
```

### 4.7 删除用户

```http
DELETE /api/admin/users/{userId}
Authorization: Bearer {admin_token}
```

**响应：**
```json
{
  "code": 200,
  "message": "用户已删除",
  "data": null
}
```

### 4.8 刷新媒体元数据

```http
POST /api/admin/media/refresh/{mediaId}
Authorization: Bearer {admin_token}
```

**请求体：**
```json
{
  "type": "movie"  // movie 或 tv
}
```

**响应：**
```json
{
  "code": 200,
  "message": "元数据刷新任务已创建",
  "data": {
    "taskId": "refresh-20260114-001"
  }
}
```

---

## 5. 对象存储服务 API (cineflow-oss:8084)

### 5.1 上传图片

```http
POST /api/oss/upload
Authorization: Bearer {token}
Content-Type: multipart/form-data
```

**请求体：**
```
file: <binary>
type: avatar / poster / backdrop
```

**响应：**
```json
{
  "code": 200,
  "message": "上传成功",
  "data": {
    "url": "https://oss.example.com/uploads/avatar-20260114-001.jpg",
    "size": 102400,
    "contentType": "image/jpeg"
  }
}
```

---

## 6. Gateway 路由配置

### 路由映射表

| 路径前缀 | 目标服务 | 说明 |
|---------|---------|------|
| `/api/auth/**` | cineflow-auth:8081 | 认证服务 |
| `/api/media/**` | cineflow-media:8082 | 媒体管理 |
| `/api/playback/**` | cineflow-playback:8083 | 播放服务 |
| `/api/oss/**` | cineflow-oss:8084 | 对象存储 |
| `/api/admin/**` | cineflow-admin:8085 | 管理后台 |

### 鉴权白名单

```yaml
# 不需要 Token 的接口
whitelist:
  - /api/auth/login
  - /api/auth/register
  - /api/auth/refresh
```

---

## 7. 前端集成示例

### 7.1 登录并获取 Token

```javascript
// src/api/auth.js
import axios from 'axios'

export const login = async (username, password) => {
  const response = await axios.post('/api/auth/login', {
    username,
    password
  })

  // 保存 Token
  localStorage.setItem('token', response.data.data.token)
  localStorage.setItem('refreshToken', response.data.data.refreshToken)

  return response.data.data.user
}
```

### 7.2 获取电影列表

```javascript
// src/api/media.js
import axios from 'axios'

export const getMovies = async (params) => {
  const response = await axios.get('/api/media/movies', {
    params,
    headers: {
      Authorization: `Bearer ${localStorage.getItem('token')}`
    }
  })

  return response.data.data
}
```

### 7.3 播放电影

```vue
<template>
  <video-player :src="videoUrl" />
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const videoUrl = ref('')

onMounted(async () => {
  // 获取播放地址（会 302 重定向）
  const playbackUrl = `/api/playback/movies/${movieId}/play`

  videoUrl.value = playbackUrl  // Video.js 会自动处理 302
})
</script>
```

---

## 8. 错误码清单

| 错误码 | 描述 | 解决方案 |
|--------|------|----------|
| 40001 | 未登录或 Token 过期 | 重新登录 |
| 40002 | Token 无效 | 重新登录 |
| 40003 | 无权限访问 | 联系管理员 |
| 40004 | 资源不存在 | 检查资源 ID |
| 40010 | 用户名或密码错误 | 重新输入 |
| 40011 | 用户名已存在 | 更换用户名 |
| 40012 | 邮箱已存在 | 更换邮箱 |
| 50001 | 数据库错误 | 联系管理员 |
| 50002 | OSS 上传失败 | 稍后重试 |
| 50003 | TMDB API 调用失败 | 稍后重试 |

---

## 9. API 测试用例（Postman）

### 测试流程

1. **注册用户**
   ```
   POST http://localhost:8080/api/auth/register
   ```

2. **登录获取 Token**
   ```
   POST http://localhost:8080/api/auth/login
   ```

3. **获取电影列表**
   ```
   GET http://localhost:8080/api/media/movies
   Headers: Authorization: Bearer {token}
   ```

4. **播放电影**
   ```
   GET http://localhost:8080/api/playback/movies/1/play
   Headers: Authorization: Bearer {token}
   ```

5. **管理员触发扫描（需管理员 Token）**
   ```
   POST http://localhost:8080/api/admin/media/scan
   Headers: Authorization: Bearer {admin_token}
   ```

---

## 10. WebSocket 接口（Phase 2+）

### 扫描进度推送

```
ws://localhost:8080/ws/scan-progress?token={token}
```

**消息格式：**
```json
{
  "taskId": "scan-20260114-001",
  "progress": {
    "total": 1500,
    "processed": 450,
    "percentage": 30.0
  }
}
```

---

**文档维护说明：**
- API 变更需同步更新本文档！
- 新增接口需补充到对应服务章节
- 错误码变更需更新"错误码清单"
- 前端集成示例需保持与实际代码一致
