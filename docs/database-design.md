# 数据库设计文档

## 文档版本

| 版本 | 日期 | 修改人 | 修改内容 |
|------|------|--------|----------|
| v1.0 | 2026-01-14 | 系统 | 初始版本 - MVP Phase 1 数据库设计 |

## 概述

CineFlow 使用 **PostgreSQL 14+** 作为主数据库，存储媒体元数据、用户信息、播放记录等核心数据。

## 数据库连接信息

```yaml
开发环境:
  host: localhost
  port: 5432
  database: cineflow_dev
  username: cineflow
  password: ${DB_PASSWORD}

生产环境:
  host: postgres
  port: 5432
  database: cineflow_prod
  username: cineflow
  password: ${DB_PASSWORD}
```

## 字符集与排序规则

```sql
CREATE DATABASE cineflow_prod
  WITH ENCODING='UTF8'
  LC_COLLATE='zh_CN.UTF-8'
  LC_CTYPE='zh_CN.UTF-8'
  TEMPLATE=template0;
```

---

## 表结构设计

### 1. 用户表 (users)

存储用户账号信息。

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) DEFAULT 'user' NOT NULL,  -- 'admin' or 'user'
    avatar_url VARCHAR(500),
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    last_login TIMESTAMP
);

-- 索引
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_created_at ON users(created_at DESC);

-- 注释
COMMENT ON TABLE users IS '用户表';
COMMENT ON COLUMN users.id IS '用户 ID';
COMMENT ON COLUMN users.username IS '用户名（唯一）';
COMMENT ON COLUMN users.email IS '邮箱（唯一）';
COMMENT ON COLUMN users.password_hash IS 'BCrypt 加密后的密码';
COMMENT ON COLUMN users.role IS '角色：admin-管理员 user-普通用户';
COMMENT ON COLUMN users.avatar_url IS '头像 URL（OSS 链接）';
COMMENT ON COLUMN users.is_active IS '是否启用';
COMMENT ON COLUMN users.last_login IS '最后登录时间';
```

---

### 2. 电影表 (media_movies)

存储电影元数据。

```sql
CREATE TABLE media_movies (
    id BIGSERIAL PRIMARY KEY,
    tmdb_id INTEGER UNIQUE NOT NULL,
    title VARCHAR(500) NOT NULL,
    original_title VARCHAR(500),
    year INTEGER,
    category VARCHAR(100),                    -- 分类：外语电影、华语电影、动画电影
    overview TEXT,
    poster_url VARCHAR(500),                  -- OSS 封面图链接
    backdrop_url VARCHAR(500),                -- OSS 背景图链接
    rating DECIMAL(3,1),                      -- 评分 0.0-10.0
    genres JSONB,                             -- 类型：["动作", "冒险"]
    duration INTEGER,                         -- 时长（分钟）
    release_date DATE,                        -- 上映日期
    director VARCHAR(200),                    -- 导演
    cast JSONB,                               -- 演员信息：[{"name": "...", "character": "..."}]
    imdb_id VARCHAR(20),
    strm_file_path TEXT NOT NULL,             -- strm 文件路径
    video_url TEXT NOT NULL,                  -- strm 文件内容（实际视频 URL）
    file_fingerprint VARCHAR(100),            -- 文件指纹（用于检测变更）
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- 索引
CREATE INDEX idx_movies_tmdb_id ON media_movies(tmdb_id);
CREATE INDEX idx_movies_category ON media_movies(category);
CREATE INDEX idx_movies_year ON media_movies(year DESC);
CREATE INDEX idx_movies_rating ON media_movies(rating DESC);
CREATE INDEX idx_movies_title ON media_movies USING gin(to_tsvector('simple', title));
CREATE INDEX idx_movies_created_at ON media_movies(created_at DESC);
CREATE INDEX idx_movies_genres ON media_movies USING gin(genres);

-- 注释
COMMENT ON TABLE media_movies IS '电影表';
COMMENT ON COLUMN media_movies.tmdb_id IS 'TMDB 影片 ID（唯一）';
COMMENT ON COLUMN media_movies.title IS '中文标题';
COMMENT ON COLUMN media_movies.original_title IS '原始标题（英文等）';
COMMENT ON COLUMN media_movies.category IS '分类：外语电影/华语电影/动画电影';
COMMENT ON COLUMN media_movies.genres IS 'JSONB 类型数组：["动作", "冒险"]';
COMMENT ON COLUMN media_movies.cast IS 'JSONB 演员信息';
COMMENT ON COLUMN media_movies.video_url IS 'strm 文件内容，实际视频 URL';
COMMENT ON COLUMN media_movies.file_fingerprint IS '文件指纹（SHA-256）';
```

---

### 3. 剧集表 (media_tv_shows)

存储剧集（电视剧）基本信息。

```sql
CREATE TABLE media_tv_shows (
    id BIGSERIAL PRIMARY KEY,
    tmdb_id INTEGER UNIQUE NOT NULL,
    title VARCHAR(500) NOT NULL,
    original_title VARCHAR(500),
    year INTEGER,
    category VARCHAR(100),                    -- 分类：国产剧、美剧、日剧、韩剧
    overview TEXT,
    poster_url VARCHAR(500),
    backdrop_url VARCHAR(500),
    rating DECIMAL(3,1),
    genres JSONB,
    total_seasons INTEGER DEFAULT 0,          -- 总季数
    total_episodes INTEGER DEFAULT 0,         -- 总集数
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- 索引
CREATE INDEX idx_tv_shows_tmdb_id ON media_tv_shows(tmdb_id);
CREATE INDEX idx_tv_shows_category ON media_tv_shows(category);
CREATE INDEX idx_tv_shows_year ON media_tv_shows(year DESC);
CREATE INDEX idx_tv_shows_rating ON media_tv_shows(rating DESC);
CREATE INDEX idx_tv_shows_title ON media_tv_shows USING gin(to_tsvector('simple', title));
CREATE INDEX idx_tv_shows_created_at ON media_tv_shows(created_at DESC);

-- 注释
COMMENT ON TABLE media_tv_shows IS '剧集（电视剧）表';
COMMENT ON COLUMN media_tv_shows.category IS '分类：国产剧/美剧/日剧/韩剧';
COMMENT ON COLUMN media_tv_shows.total_seasons IS '总季数';
COMMENT ON COLUMN media_tv_shows.total_episodes IS '总集数';
```

---

### 4. 剧集分集表 (media_tv_episodes)

存储每一集的详细信息。

```sql
CREATE TABLE media_tv_episodes (
    id BIGSERIAL PRIMARY KEY,
    tv_show_id BIGINT REFERENCES media_tv_shows(id) ON DELETE CASCADE,
    season INTEGER NOT NULL,
    episode INTEGER NOT NULL,
    title VARCHAR(500),
    overview TEXT,
    air_date DATE,
    duration INTEGER,                         -- 时长（分钟）
    poster_url VARCHAR(500),
    strm_file_path TEXT NOT NULL,
    video_url TEXT NOT NULL,
    file_fingerprint VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    UNIQUE(tv_show_id, season, episode)
);

-- 索引
CREATE INDEX idx_episodes_tv_show_id ON media_tv_episodes(tv_show_id);
CREATE INDEX idx_episodes_season_episode ON media_tv_episodes(tv_show_id, season, episode);
CREATE INDEX idx_episodes_created_at ON media_tv_episodes(created_at DESC);

-- 注释
COMMENT ON TABLE media_tv_episodes IS '剧集分集表';
COMMENT ON COLUMN media_tv_episodes.tv_show_id IS '关联 media_tv_shows.id';
COMMENT ON COLUMN media_tv_episodes.season IS '季号';
COMMENT ON COLUMN media_tv_episodes.episode IS '集号';
```

---

### 5. 播放历史表 (playback_history)

存储用户的播放记录和进度。

```sql
CREATE TABLE playback_history (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id) ON DELETE CASCADE,
    media_type VARCHAR(20) NOT NULL,          -- 'movie' or 'episode'
    media_id BIGINT NOT NULL,                 -- 关联 media_movies.id 或 media_tv_episodes.id
    progress INTEGER DEFAULT 0 NOT NULL,      -- 播放进度（秒）
    duration INTEGER NOT NULL,                -- 总时长（秒）
    percentage DECIMAL(5,2) GENERATED ALWAYS AS (
        CASE WHEN duration > 0
        THEN ROUND((progress::DECIMAL / duration::DECIMAL) * 100, 2)
        ELSE 0 END
    ) STORED,                                 -- 播放百分比（自动计算）
    last_played_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    UNIQUE(user_id, media_type, media_id)
);

-- 索引
CREATE INDEX idx_playback_user_id ON playback_history(user_id);
CREATE INDEX idx_playback_last_played ON playback_history(user_id, last_played_at DESC);
CREATE INDEX idx_playback_media ON playback_history(media_type, media_id);

-- 注释
COMMENT ON TABLE playback_history IS '播放历史表';
COMMENT ON COLUMN playback_history.media_type IS '媒体类型：movie-电影 episode-剧集';
COMMENT ON COLUMN playback_history.media_id IS '媒体 ID（根据 media_type 关联不同表）';
COMMENT ON COLUMN playback_history.progress IS '播放进度（秒）';
COMMENT ON COLUMN playback_history.percentage IS '播放百分比（自动计算）';
```

---

### 6. 扫描任务表 (scan_tasks)

存储 strm 文件扫描任务的状态和日志。

```sql
CREATE TABLE scan_tasks (
    id BIGSERIAL PRIMARY KEY,
    task_id VARCHAR(50) UNIQUE NOT NULL,
    status VARCHAR(20) DEFAULT 'PENDING' NOT NULL,  -- PENDING, RUNNING, COMPLETED, FAILED
    scan_type VARCHAR(20),                          -- 'movie', 'tv', 'all'
    category VARCHAR(100),                          -- 可选：指定分类扫描
    total_files INTEGER DEFAULT 0,
    processed_files INTEGER DEFAULT 0,
    success_count INTEGER DEFAULT 0,
    failed_count INTEGER DEFAULT 0,
    skipped_count INTEGER DEFAULT 0,
    error_message TEXT,
    errors JSONB,                                   -- 错误详情：[{"file": "...", "error": "..."}]
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- 索引
CREATE INDEX idx_scan_tasks_task_id ON scan_tasks(task_id);
CREATE INDEX idx_scan_tasks_status ON scan_tasks(status);
CREATE INDEX idx_scan_tasks_created_at ON scan_tasks(created_at DESC);

-- 注释
COMMENT ON TABLE scan_tasks IS '扫描任务表';
COMMENT ON COLUMN scan_tasks.task_id IS '任务 ID（格式：scan-20260114-001）';
COMMENT ON COLUMN scan_tasks.status IS '状态：PENDING-待执行 RUNNING-进行中 COMPLETED-已完成 FAILED-失败';
COMMENT ON COLUMN scan_tasks.errors IS 'JSONB 错误列表';
```

---

### 7. 文件指纹表 (media_fingerprints)

存储已扫描文件的指纹，用于增量扫描优化。

```sql
CREATE TABLE media_fingerprints (
    id BIGSERIAL PRIMARY KEY,
    file_path TEXT UNIQUE NOT NULL,
    fingerprint VARCHAR(100) NOT NULL,
    last_scanned TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- 索引
CREATE INDEX idx_fingerprints_file_path ON media_fingerprints(file_path);
CREATE INDEX idx_fingerprints_fingerprint ON media_fingerprints(fingerprint);
CREATE INDEX idx_fingerprints_last_scanned ON media_fingerprints(last_scanned DESC);

-- 注释
COMMENT ON TABLE media_fingerprints IS '文件指纹表（用于增量扫描）';
COMMENT ON COLUMN media_fingerprints.file_path IS 'strm 文件路径';
COMMENT ON COLUMN media_fingerprints.fingerprint IS '文件指纹（SHA-256）';
```

---

### 8. Refresh Token 表 (refresh_tokens)

存储刷新令牌，用于 JWT 续期。

```sql
CREATE TABLE refresh_tokens (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id) ON DELETE CASCADE,
    token VARCHAR(500) UNIQUE NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    revoked BOOLEAN DEFAULT FALSE
);

-- 索引
CREATE INDEX idx_refresh_tokens_user_id ON refresh_tokens(user_id);
CREATE INDEX idx_refresh_tokens_token ON refresh_tokens(token);
CREATE INDEX idx_refresh_tokens_expires_at ON refresh_tokens(expires_at);

-- 注释
COMMENT ON TABLE refresh_tokens IS 'Refresh Token 表';
COMMENT ON COLUMN refresh_tokens.token IS 'Refresh Token（UUID）';
COMMENT ON COLUMN refresh_tokens.expires_at IS '过期时间';
COMMENT ON COLUMN refresh_tokens.revoked IS '是否已撤销';
```

---

## ER 图（实体关系图）

```
users (用户)
  │
  ├─ 1:N ─ playback_history (播放历史)
  │
  └─ 1:N ─ refresh_tokens (刷新令牌)

media_movies (电影)
  │
  └─ 1:N ─ playback_history (media_type='movie')

media_tv_shows (剧集)
  │
  ├─ 1:N ─ media_tv_episodes (分集)
  │
  └─ 1:N ─ playback_history (media_type='episode', media_id=episode.id)

scan_tasks (扫描任务)
  └─ (独立表，无外键关联)

media_fingerprints (文件指纹)
  └─ (独立表，无外键关联)
```

---

## 初始化 SQL

### 创建数据库

```sql
CREATE DATABASE cineflow_prod
  WITH ENCODING='UTF8'
  LC_COLLATE='zh_CN.UTF-8'
  LC_CTYPE='zh_CN.UTF-8'
  TEMPLATE=template0;
```

### 创建所有表

```bash
# 执行顺序（考虑外键依赖）
psql -U cineflow -d cineflow_prod -f schema/01_users.sql
psql -U cineflow -d cineflow_prod -f schema/02_media_movies.sql
psql -U cineflow -d cineflow_prod -f schema/03_media_tv_shows.sql
psql -U cineflow -d cineflow_prod -f schema/04_media_tv_episodes.sql
psql -U cineflow -d cineflow_prod -f schema/05_playback_history.sql
psql -U cineflow -d cineflow_prod -f schema/06_scan_tasks.sql
psql -U cineflow -d cineflow_prod -f schema/07_media_fingerprints.sql
psql -U cineflow -d cineflow_prod -f schema/08_refresh_tokens.sql
```

### 初始化管理员账号

```sql
-- 密码: Admin123!
INSERT INTO users (username, email, password_hash, role)
VALUES (
  'admin',
  'admin@cineflow.com',
  '$2a$10$HASH_HERE',  -- BCrypt 加密后的密码
  'admin'
);
```

---

## 数据迁移脚本

### V1 → V2 示例

```sql
-- migration/V2__add_movie_language.sql
ALTER TABLE media_movies ADD COLUMN language VARCHAR(10);
CREATE INDEX idx_movies_language ON media_movies(language);

COMMENT ON COLUMN media_movies.language IS '语言代码（如 zh, en, ja）';
```

---

## 查询示例

### 1. 获取用户播放历史（最近 20 条）

```sql
SELECT
    ph.id,
    ph.media_type,
    ph.progress,
    ph.duration,
    ph.percentage,
    ph.last_played_at,
    CASE
        WHEN ph.media_type = 'movie' THEN m.title
        WHEN ph.media_type = 'episode' THEN ts.title || ' S' || LPAD(e.season::TEXT, 2, '0') || 'E' || LPAD(e.episode::TEXT, 2, '0')
    END AS media_title,
    CASE
        WHEN ph.media_type = 'movie' THEN m.poster_url
        WHEN ph.media_type = 'episode' THEN ts.poster_url
    END AS poster_url
FROM playback_history ph
LEFT JOIN media_movies m ON ph.media_type = 'movie' AND ph.media_id = m.id
LEFT JOIN media_tv_episodes e ON ph.media_type = 'episode' AND ph.media_id = e.id
LEFT JOIN media_tv_shows ts ON e.tv_show_id = ts.id
WHERE ph.user_id = 1
ORDER BY ph.last_played_at DESC
LIMIT 20;
```

### 2. 获取电影分类统计

```sql
SELECT
    category,
    COUNT(*) as count
FROM media_movies
GROUP BY category
ORDER BY count DESC;
```

### 3. 搜索电影（全文搜索）

```sql
SELECT
    id,
    title,
    original_title,
    year,
    poster_url,
    rating
FROM media_movies
WHERE to_tsvector('simple', title) @@ to_tsquery('simple', '007')
   OR to_tsvector('simple', original_title) @@ to_tsquery('simple', '007')
ORDER BY rating DESC
LIMIT 20;
```

### 4. 获取剧集所有分集

```sql
SELECT
    e.id,
    e.season,
    e.episode,
    e.title,
    e.overview,
    e.air_date,
    e.duration,
    e.poster_url
FROM media_tv_episodes e
WHERE e.tv_show_id = 1 AND e.season = 1
ORDER BY e.episode ASC;
```

### 5. 查询扫描任务进度

```sql
SELECT
    task_id,
    status,
    total_files,
    processed_files,
    ROUND((processed_files::DECIMAL / NULLIF(total_files, 0)::DECIMAL) * 100, 2) AS percentage,
    success_count,
    failed_count,
    skipped_count,
    started_at,
    completed_at,
    (completed_at - started_at) AS duration
FROM scan_tasks
WHERE task_id = 'scan-20260114-001';
```

---

## 性能优化

### 1. 定期清理过期 Refresh Token

```sql
-- 定时任务：每天凌晨清理
DELETE FROM refresh_tokens
WHERE expires_at < CURRENT_TIMESTAMP OR revoked = TRUE;
```

### 2. 定期清理旧的扫描任务记录

```sql
-- 保留最近 3 个月的记录
DELETE FROM scan_tasks
WHERE created_at < CURRENT_TIMESTAMP - INTERVAL '3 months';
```

### 3. VACUUM 与 ANALYZE

```sql
-- 定期执行
VACUUM ANALYZE media_movies;
VACUUM ANALYZE media_tv_episodes;
VACUUM ANALYZE playback_history;
```

### 4. 分区表（Phase 2+，数据量大时）

```sql
-- 按年份分区电影表
CREATE TABLE media_movies_2023 PARTITION OF media_movies
FOR VALUES FROM (2023) TO (2024);

CREATE TABLE media_movies_2024 PARTITION OF media_movies
FOR VALUES FROM (2024) TO (2025);
```

---

## 备份与恢复

### 备份

```bash
# 完整备份
pg_dump -U cineflow -d cineflow_prod -F c -b -v -f cineflow_backup_20260114.dump

# 仅备份数据（不含结构）
pg_dump -U cineflow -d cineflow_prod --data-only -f cineflow_data_20260114.sql
```

### 恢复

```bash
# 恢复
pg_restore -U cineflow -d cineflow_prod -v cineflow_backup_20260114.dump
```

---

## Redis 缓存设计

### Key 命名规范

```
cineflow:{service}:{type}:{id}
```

### 缓存项

| Key 格式 | TTL | 描述 |
|---------|-----|------|
| `cineflow:media:movie:{id}` | 1h | 电影详情 |
| `cineflow:media:tv:{id}` | 1h | 剧集详情 |
| `cineflow:media:categories` | 24h | 分类统计 |
| `cineflow:auth:token:{userId}` | 2h | JWT Token 黑名单 |
| `cineflow:playback:progress:{userId}:{mediaType}:{mediaId}` | 30m | 播放进度 |

### 缓存更新策略

```java
// 更新电影元数据时删除缓存
public void updateMovie(Long id, MovieDTO dto) {
    movieRepository.save(dto);
    redisTemplate.delete("cineflow:media:movie:" + id);
}
```

---

## 监控指标

### 数据库连接池

```yaml
监控项:
  - 活跃连接数
  - 空闲连接数
  - 等待连接数
  - 慢查询数量
  - 锁等待数量
```

### 慢查询日志

```sql
-- 开启慢查询日志
ALTER SYSTEM SET log_min_duration_statement = 1000;  -- 1 秒
SELECT pg_reload_conf();
```

---

## 常见问题

### Q1: 如何处理电影和剧集的搜索？

**A:** 使用 PostgreSQL 全文搜索（GIN 索引）：
```sql
CREATE INDEX idx_movies_title ON media_movies
USING gin(to_tsvector('simple', title));
```

### Q2: 播放历史表会不会无限增长？

**A:** 使用 UNIQUE 约束 `(user_id, media_type, media_id)` 确保每个用户对每个媒体只有一条记录，自动更新 `last_played_at`。

### Q3: 如何优化大数据量查询？

**A:**
1. 使用索引（已创建）
2. 分页查询（LIMIT + OFFSET）
3. 缓存热点数据到 Redis
4. 数据量超大时考虑分区表

### Q4: 数据库如何处理并发写入？

**A:**
- 使用事务（ACID 保证）
- 乐观锁（version 字段）
- 避免长事务

---

**文档维护说明：**
- 表结构变更需同步更新本文档
- 新增表需补充到"表结构设计"章节
- 索引变更需更新对应表的索引部分
- 迁移脚本需按版本号归档
