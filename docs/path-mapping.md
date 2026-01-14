# 路径映射与文件结构设计文档

## 文档版本

| 版本 | 日期 | 修改人 | 修改内容 |
|------|------|--------|----------|
| v1.0 | 2026-01-14 | 系统 | 初始版本，基于真实文件结构 |

## 概述

本文档描述 CineFlow 项目中**外部媒体库**与**strm 软链接库**的目录结构、路径映射关系，以及容器内的挂载方案。

## 外部文件系统结构

### 1. 实际媒体库（真实视频文件）

```
/mnt/media/
├── 电影/
│   ├── 外语电影/
│   │   ├── 007：择日而亡 (2002) {tmdbid=36669}/
│   │   │   └── 007：择日而亡.Die Another Day.2002.BluRay.1080p.x265 10bit.2Audio-FRDS.mkv
│   │   ├── 阿凡达 (2009) {tmdbid=19995}/
│   │   │   └── 阿凡达.Avatar.2009.BluRay.2160p.x265.mkv
│   │   └── ...
│   │
│   ├── 华语电影/
│   │   ├── 让子弹飞 (2010) {tmdbid=59859}/
│   │   │   └── 让子弹飞.2010.BluRay.1080p.mkv
│   │   └── ...
│   │
│   └── 动画电影/
│       └── ...
│
└── 剧集/
    ├── 国产剧/
    │   ├── 101次抢婚 (2023) {tmdbid=222531}/
    │   │   ├── Season 01/
    │   │   │   ├── 101次抢婚 S01E01.mp4
    │   │   │   ├── 101次抢婚 S01E02.mp4
    │   │   │   └── ...
    │   │   └── Season 02/
    │   │       └── ...
    │   └── ...
    │
    ├── 美剧/
    │   ├── 权力的游戏 (2011) {tmdbid=1399}/
    │   │   ├── Season 01/
    │   │   └── Season 02/
    │   └── ...
    │
    ├── 日剧/
    │   └── ...
    │
    └── 韩剧/
        └── ...
```

### 2. STRM 软链接库（映射给 CineFlow）

```
/media/软连接/
├── 电影/
│   ├── 外语电影/
│   │   ├── 007：择日而亡 (2002) {tmdbid=36669}/
│   │   │   └── 007：择日而亡.Die Another Day.2002.BluRay.1080p.x265 10bit.2Audio-FRDS.strm
│   │   ├── 阿凡达 (2009) {tmdbid=19995}/
│   │   │   └── 阿凡达.Avatar.2009.BluRay.2160p.x265.strm
│   │   └── ...
│   │
│   ├── 华语电影/
│   │   └── ...
│   │
│   └── 动画电影/
│       └── ...
│
└── 剧集/
    ├── 国产剧/
    │   ├── 101次抢婚 (2023) {tmdbid=222531}/
    │   │   └── Season 01/
    │   │       ├── 101次抢婚 S01E01.strm
    │   │       ├── 101次抢婚 S01E02.strm
    │   │       └── ...
    │   └── ...
    │
    ├── 美剧/
    │   └── ...
    │
    ├── 日剧/
    │   └── ...
    │
    └── 韩剧/
        └── ...
```

## Docker 容器挂载方案

### docker-compose.yml 挂载配置

```yaml
services:
  cineflow-media:
    image: cineflow-media:latest
    volumes:
      # 挂载 strm 软链接库（只读）
      - /media/软连接:/data/strm:ro

      # 可选：如果需要直接访问实际媒体文件（用于格式检测）
      # - /mnt/media:/data/media:ro
    environment:
      STRM_BASE_PATH: /data/strm
```

### 容器内路径

```
CineFlow Container:
/data/strm/                           # 映射自 /media/软连接
    ├── 电影/
    │   ├── 外语电影/
    │   ├── 华语电影/
    │   └── 动画电影/
    └── 剧集/
        ├── 国产剧/
        ├── 美剧/
        ├── 日剧/
        └── 韩剧/
```

## 文件命名规范与解析

### 1. 电影文件夹命名

**格式：** `{电影名称} ({年份}) {tmdbid={ID}}`

**示例：**
```
007：择日而亡 (2002) {tmdbid=36669}
阿凡达 (2009) {tmdbid=19995}
让子弹飞 (2010) {tmdbid=59859}
```

**解析规则：**
```java
Pattern folderPattern = Pattern.compile("^(.+?)\\s*\\((\\d{4})\\)\\s*\\{tmdbid=(\\d+)\\}$");

// 解析结果：
// group(1): 电影名称
// group(2): 年份
// group(3): TMDB ID
```

### 2. 电影文件命名

**格式：** `{电影名称}.{英文名}.{年份}.{来源}.{分辨率}.{编码}.{音频}.[后缀]`

**示例：**
```
007：择日而亡.Die Another Day.2002.BluRay.1080p.x265 10bit.2Audio-FRDS.mkv
阿凡达.Avatar.2009.BluRay.2160p.x265.mkv
```

**STRM 文件命名：** 与视频文件名一致，仅后缀改为 `.strm`

### 3. 剧集文件夹命名

**格式：** `{剧集名称} ({年份}) {tmdbid={ID}}/Season {季号}`

**示例：**
```
101次抢婚 (2023) {tmdbid=222531}/Season 01
权力的游戏 (2011) {tmdbid=1399}/Season 01
```

### 4. 剧集文件命名

**格式：** `{剧集名称} S{季号}E{集号}.[后缀]`

**示例：**
```
101次抢婚 S01E01.mp4
101次抢婚 S01E02.mp4
权力的游戏 S01E01.1080p.mkv
```

**STRM 文件命名：** 与视频文件名一致，仅后缀改为 `.strm`

## STRM 文件内容格式

### 基础格式（推荐）

```
http://192.168.1.100:8000/movies/007：择日而亡.Die Another Day.2002.BluRay.1080p.x265 10bit.2Audio-FRDS.mkv
```

**说明：**
- 第一行为视频的实际 URL 或路径
- 可以是 HTTP/HTTPS 链接
- 可以是本地绝对路径（如 `/mnt/media/电影/...`）
- MVP 阶段暂不支持相对路径

### 扩展格式（可选，Phase 2+）

```
#URL
http://192.168.1.100:8000/movies/007：择日而亡.Die Another Day.2002.BluRay.1080p.x265 10bit.2Audio-FRDS.mkv
#CODEC
x265
#RESOLUTION
1920x1080
#AUDIO
2Audio
```

## 路径解析逻辑

### 电影路径解析

```java
public MovieInfo parseMoviePath(String strmFilePath) {
    // 示例路径：/data/strm/电影/外语电影/007：择日而亡 (2002) {tmdbid=36669}/007：择日而亡.Die Another Day.2002.BluRay.1080p.x265 10bit.2Audio-FRDS.strm

    Path path = Paths.get(strmFilePath);

    // 1. 获取分类：外语电影
    String category = path.getName(path.getNameCount() - 3).toString(); // "外语电影"

    // 2. 获取文件夹名：007：择日而亡 (2002) {tmdbid=36669}
    String folderName = path.getName(path.getNameCount() - 2).toString();

    // 3. 解析文件夹名
    Pattern pattern = Pattern.compile("^(.+?)\\s*\\((\\d{4})\\)\\s*\\{tmdbid=(\\d+)\\}$");
    Matcher matcher = pattern.matcher(folderName);

    if (matcher.find()) {
        String title = matcher.group(1);      // "007：择日而亡"
        int year = Integer.parseInt(matcher.group(2));  // 2002
        int tmdbId = Integer.parseInt(matcher.group(3)); // 36669

        return MovieInfo.builder()
            .title(title)
            .year(year)
            .tmdbId(tmdbId)
            .category(category)
            .strmFilePath(strmFilePath)
            .build();
    }

    throw new IllegalArgumentException("Invalid movie folder name: " + folderName);
}
```

### 剧集路径解析

```java
public TvShowEpisodeInfo parseTvShowPath(String strmFilePath) {
    // 示例路径：/data/strm/剧集/国产剧/101次抢婚 (2023) {tmdbid=222531}/Season 01/101次抢婚 S01E01.strm

    Path path = Paths.get(strmFilePath);

    // 1. 获取分类：国产剧
    String category = path.getName(path.getNameCount() - 4).toString(); // "国产剧"

    // 2. 获取剧集文件夹名：101次抢婚 (2023) {tmdbid=222531}
    String showFolderName = path.getName(path.getNameCount() - 3).toString();

    // 3. 解析剧集文件夹名
    Pattern showPattern = Pattern.compile("^(.+?)\\s*\\((\\d{4})\\)\\s*\\{tmdbid=(\\d+)\\}$");
    Matcher showMatcher = showPattern.matcher(showFolderName);

    // 4. 获取季文件夹名：Season 01
    String seasonFolder = path.getName(path.getNameCount() - 2).toString();
    Pattern seasonPattern = Pattern.compile("Season\\s+(\\d+)");
    Matcher seasonMatcher = seasonPattern.matcher(seasonFolder);

    // 5. 获取文件名：101次抢婚 S01E01.strm
    String fileName = path.getFileName().toString();
    Pattern episodePattern = Pattern.compile("S(\\d+)E(\\d+)");
    Matcher episodeMatcher = episodePattern.matcher(fileName);

    if (showMatcher.find() && seasonMatcher.find() && episodeMatcher.find()) {
        String title = showMatcher.group(1);           // "101次抢婚"
        int year = Integer.parseInt(showMatcher.group(2));  // 2023
        int tmdbId = Integer.parseInt(showMatcher.group(3)); // 222531
        int season = Integer.parseInt(seasonMatcher.group(1)); // 1
        int episode = Integer.parseInt(episodeMatcher.group(1)); // 1

        return TvShowEpisodeInfo.builder()
            .title(title)
            .year(year)
            .tmdbId(tmdbId)
            .season(season)
            .episode(episode)
            .category(category)
            .strmFilePath(strmFilePath)
            .build();
    }

    throw new IllegalArgumentException("Invalid TV show path: " + strmFilePath);
}
```

## 关键优势

### 1. 文件夹已包含 TMDB ID

**优势：**
- ✅ 无需调用搜索 API，直接使用 TMDB ID 获取详情
- ✅ 避免标题匹配错误（如多个同名影片）
- ✅ 大幅减少 API 调用次数
- ✅ 提升扫描速度

**实现：**
```java
// 不需要搜索
// TmdbSearchResult result = tmdbService.searchMovie(title, year);

// 直接获取详情
MovieDetail detail = tmdbService.getMovieDetails(tmdbId);
```

### 2. 目录结构清晰

**优势：**
- ✅ 分类明确（外语电影、华语电影、国产剧、美剧等）
- ✅ 便于前端展示分类浏览
- ✅ 便于统计各分类数量

### 3. 实际媒体与 strm 分离

**优势：**
- ✅ CineFlow 只需挂载 strm 目录，权限更安全
- ✅ 实际媒体文件由外部工具（Alist/Rclone）管理
- ✅ strm 文件轻量，扫描速度快

## 扫描优化策略

### 1. 利用 TMDB ID 跳过搜索

```java
public void scanStrmFile(File strmFile) {
    // 解析路径
    MovieInfo movieInfo = parseMoviePath(strmFile.getAbsolutePath());

    // 直接使用 TMDB ID 获取详情（无需搜索）
    MovieDetail detail = tmdbService.getMovieDetails(movieInfo.getTmdbId());

    // 入库
    saveToDatabase(movieInfo, detail);
}
```

### 2. 批量获取详情

```java
// 收集所有 TMDB ID
List<Integer> tmdbIds = strmFiles.stream()
    .map(this::parseMoviePath)
    .map(MovieInfo::getTmdbId)
    .collect(Collectors.toList());

// 批量调用 API（减少网络开销）
Map<Integer, MovieDetail> detailsMap = tmdbService.batchGetMovieDetails(tmdbIds);
```

### 3. 分类扫描

```java
public ScanResult scanByCategory(String category) {
    // 仅扫描指定分类
    Path categoryPath = Paths.get(strmBasePath, "电影", category);

    List<File> strmFiles = findAllStrmFiles(categoryPath.toString());

    return processBatch(strmFiles);
}
```

## 数据库存储字段

基于路径解析结果，数据库需存储以下字段：

### 电影表（media_movies）

```sql
CREATE TABLE media_movies (
    id BIGSERIAL PRIMARY KEY,
    tmdb_id INTEGER UNIQUE NOT NULL,  -- 从文件夹名提取
    title VARCHAR(500) NOT NULL,       -- "007：择日而亡"
    year INTEGER,                      -- 2002
    category VARCHAR(100),             -- "外语电影"
    strm_file_path TEXT NOT NULL,      -- "/data/strm/电影/外语电影/..."
    video_url TEXT NOT NULL,           -- strm 文件内容（实际视频 URL）
    poster_url VARCHAR(500),           -- 从 TMDB 获取后上传到 OSS
    backdrop_url VARCHAR(500),
    overview TEXT,
    rating DECIMAL(3,1),
    genres JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 剧集表（media_tv_shows）

```sql
CREATE TABLE media_tv_shows (
    id BIGSERIAL PRIMARY KEY,
    tmdb_id INTEGER UNIQUE NOT NULL,
    title VARCHAR(500) NOT NULL,
    year INTEGER,
    category VARCHAR(100),           -- "国产剧"
    poster_url VARCHAR(500),
    overview TEXT,
    rating DECIMAL(3,1),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE media_tv_episodes (
    id BIGSERIAL PRIMARY KEY,
    tv_show_id BIGINT REFERENCES media_tv_shows(id),
    season INTEGER NOT NULL,
    episode INTEGER NOT NULL,
    title VARCHAR(500),
    strm_file_path TEXT NOT NULL,
    video_url TEXT NOT NULL,
    overview TEXT,
    air_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(tv_show_id, season, episode)
);
```

## 配置项

### application.yml

```yaml
cineflow:
  strm:
    # 容器内 strm 挂载路径
    base-path: /data/strm

    # 扫描配置
    scan:
      # 电影分类（用于前端展示）
      movie-categories:
        - 外语电影
        - 华语电影
        - 动画电影

      # 剧集分类
      tv-categories:
        - 国产剧
        - 美剧
        - 日剧
        - 韩剧

      # 文件夹命名规则
      folder-name-pattern: "^(.+?)\\s*\\((\\d{4})\\)\\s*\\{tmdbid=(\\d+)\\}$"

      # 剧集文件命名规则
      episode-name-pattern: "S(\\d+)E(\\d+)"
```

## 前端分类展示

基于目录结构，前端可实现分类浏览：

```
电影
├── 外语电影 (1234 部)
├── 华语电影 (567 部)
└── 动画电影 (89 部)

剧集
├── 国产剧 (123 部)
├── 美剧 (456 部)
├── 日剧 (78 部)
└── 韩剧 (90 部)
```

## 常见问题

### Q1: strm 文件内容是什么？

**A:** strm 文件第一行是实际视频的 URL 或路径，例如：
```
http://192.168.1.100:8000/movies/007：择日而亡.Die Another Day.2002.BluRay.1080p.x265 10bit.2Audio-FRDS.mkv
```

或本地路径：
```
/mnt/media/电影/外语电影/007：择日而亡 (2002) {tmdbid=36669}/007：择日而亡.Die Another Day.2002.BluRay.1080p.x265 10bit.2Audio-FRDS.mkv
```

### Q2: 如果文件夹名没有 tmdbid 怎么办？

**A:** MVP 阶段要求所有文件夹必须包含 `{tmdbid=xxx}`，否则跳过该文件。Phase 2 可实现自动搜索匹配。

### Q3: 文件名可以不规范吗？

**A:** 文件名不影响元数据获取（因为有 tmdbid），但建议规范命名以便管理。

### Q4: 如何更新已入库的资源？

**A:**
- 方案 1：修改 strm 文件触发重新扫描（通过文件指纹检测）
- 方案 2：管理后台提供"刷新元数据"功能

---

**文档维护说明：**
- 路径规则变更需同步更新本文档
- 新增分类需同步更新"配置项"章节
- 解析逻辑变更需同步更新代码示例
