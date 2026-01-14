# STRM 文件扫描设计文档

## 文档版本

| 版本 | 日期 | 修改人 | 修改内容 |
|------|------|--------|----------|
| v1.0 | 2026-01-14 | 系统 | 初始版本 |

## 概述

CineFlow 通过扫描外部 strm 文件库来实现媒体资源的入库管理。本文档详细描述 strm 文件的扫描逻辑、解析方式和入库流程。

## 目录结构设计

### 外部目录结构（由外部工具维护）

```
/mnt/media/
├── strm-library/                # strm 文件库（映射给 CineFlow）
│   ├── Movies/
│   │   ├── 阿凡达 (2009)/
│   │   │   └── 阿凡达.2009.1080p.strm
│   │   ├── 盗梦空间 (2010)/
│   │   │   └── 盗梦空间.2010.2160p.strm
│   │   └── 肖申克的救赎 (1994)/
│   │       └── 肖申克的救赎.1994.1080p.strm
│   │
│   └── TVShows/
│       ├── 权力的游戏 (2011)/
│       │   ├── Season 01/
│       │   │   ├── S01E01.1080p.strm
│       │   │   ├── S01E02.1080p.strm
│       │   │   └── ...
│       │   └── Season 02/
│       │       └── ...
│       └── 绝命毒师 (2008)/
│           └── ...
│
└── actual-videos/               # 实际视频存储（CineFlow 不直接访问）
    ├── Movies/
    └── TVShows/
```

### CineFlow 容器内挂载路径

```
CineFlow Container:
/data/strm/                      # 映射自 /mnt/media/strm-library
    ├── Movies/
    └── TVShows/
```

## STRM 文件格式

### 文件内容示例

```
# 阿凡达.2009.1080p.strm
https://cdn.example.com/movies/avatar.2009.1080p.mp4
```

或包含元数据的格式：

```
# 阿凡达.2009.1080p.strm（扩展格式）
#URL
https://cdn.example.com/movies/avatar.2009.1080p.mp4
#MIMETYPE
video/mp4
#CODEC
h264
#RESOLUTION
1920x1080
```

**说明：**
- strm 文件本质是纯文本文件
- 第一行是视频的实际 URL 或文件路径
- 可选：后续行可包含额外元数据（扩展格式，待定）
- URL 可以是 HTTP/HTTPS 链接或本地文件路径

## 文件命名规范

### 电影命名规范

```
{电影名称} ({年份})/{电影名称}.{年份}.{分辨率}.strm

示例:
阿凡达 (2009)/阿凡达.2009.1080p.strm
The Matrix (1999)/The Matrix.1999.2160p.strm
```

### 电视剧命名规范

```
{剧集名称} ({年份})/Season {季号}/{剧集标识}.{分辨率}.strm

示例:
权力的游戏 (2011)/Season 01/S01E01.1080p.strm
Breaking Bad (2008)/Season 01/S01E01.1080p.strm
```

## 扫描逻辑

### 1. 扫描触发方式

#### 方式 A: 定时扫描（推荐用于 MVP）
```java
@Scheduled(cron = "0 0 2 * * ?") // 每天凌晨 2 点
public void scheduledScan() {
    mediaService.scanStrmLibrary();
}
```

#### 方式 B: 手动触发（管理员操作）
```
POST /api/admin/media/scan
Authorization: Bearer {admin_token}

Response:
{
    "taskId": "scan-20260114-001",
    "status": "started",
    "message": "扫描任务已启动"
}
```

#### 方式 C: 文件监听（高级功能，Phase 2）
- 使用 Java WatchService 监听目录变化
- 实时检测新增/修改/删除的 strm 文件
- 仅对变更部分进行增量处理

### 2. 扫描流程图

```
开始扫描
    ↓
遍历 /data/strm/ 目录（递归）
    ↓
发现 .strm 文件
    ↓
计算文件 MD5/SHA256 指纹
    ↓
检查数据库是否已存在该指纹
    ↓
    ├─ 已存在且未修改 → 跳过
    │
    └─ 不存在或已修改 → 继续处理
        ↓
        读取 strm 文件内容（获取视频 URL）
        ↓
        解析文件路径和文件名
        ↓
        提取基本信息（类型、标题、年份、季集号）
        ↓
        调用元数据 API（TMDB/豆瓣）
        ↓
        下载封面图并上传到 OSS
        ↓
        检测视频格式兼容性
        ↓
        生成媒体记录并入库
        ↓
        设置状态（1:可直接入库 or 2:需转码）
        ↓
        状态1 → 自动转为 状态3（已入库可播放）
```

### 3. 核心代码逻辑（伪代码）

```java
public class StrmScanService {

    @Value("${cineflow.strm.base-path}")
    private String strmBasePath; // /data/strm

    public ScanResult scanStrmLibrary() {
        ScanResult result = new ScanResult();

        // 1. 递归遍历目录
        List<File> strmFiles = findAllStrmFiles(strmBasePath);

        for (File strmFile : strmFiles) {
            try {
                // 2. 计算文件指纹
                String fingerprint = calculateFileFingerprint(strmFile);

                // 3. 检查是否已入库且未修改
                if (mediaRepository.existsByFingerprint(fingerprint)) {
                    result.addSkipped(strmFile.getPath());
                    continue;
                }

                // 4. 解析 strm 文件
                StrmFileInfo strmInfo = parseStrmFile(strmFile);

                // 5. 提取媒体信息
                MediaInfo mediaInfo = extractMediaInfo(strmFile.getPath());

                // 6. 获取元数据
                Metadata metadata = fetchMetadata(mediaInfo);

                // 7. 下载并上传封面图
                String posterUrl = uploadPosterToOss(metadata.getPosterUrl());

                // 8. 检测视频兼容性
                VideoCompatibility compat = checkVideoCompatibility(strmInfo.getVideoUrl());

                // 9. 构建媒体实体
                Media media = Media.builder()
                    .title(metadata.getTitle())
                    .videoUrl(strmInfo.getVideoUrl())
                    .strmFilePath(strmFile.getPath())
                    .posterUrl(posterUrl)
                    .status(compat.isWebCompatible() ? MediaStatus.READY : MediaStatus.NEED_TRANSCODE)
                    .fingerprint(fingerprint)
                    .build();

                // 10. 保存到数据库
                mediaRepository.save(media);

                result.addSuccess(strmFile.getPath());

            } catch (Exception e) {
                log.error("Failed to process strm file: {}", strmFile.getPath(), e);
                result.addFailed(strmFile.getPath(), e.getMessage());
            }
        }

        return result;
    }

    // 递归查找所有 strm 文件
    private List<File> findAllStrmFiles(String basePath) {
        List<File> strmFiles = new ArrayList<>();
        Files.walk(Paths.get(basePath))
            .filter(path -> path.toString().endsWith(".strm"))
            .forEach(path -> strmFiles.add(path.toFile()));
        return strmFiles;
    }

    // 解析 strm 文件内容
    private StrmFileInfo parseStrmFile(File strmFile) throws IOException {
        List<String> lines = Files.readAllLines(strmFile.toPath());

        if (lines.isEmpty()) {
            throw new IllegalArgumentException("Empty strm file");
        }

        String videoUrl = lines.get(0).trim();

        // 扩展格式解析（可选）
        Map<String, String> metadata = new HashMap<>();
        for (int i = 1; i < lines.size(); i++) {
            String line = lines.get(i).trim();
            if (line.startsWith("#")) {
                // 解析元数据键值对
            }
        }

        return new StrmFileInfo(videoUrl, metadata);
    }

    // 从文件路径提取媒体信息
    private MediaInfo extractMediaInfo(String filePath) {
        String relativePath = filePath.replace(strmBasePath, "");
        String[] parts = relativePath.split("/");

        MediaType type = parts[1].equals("Movies") ? MediaType.MOVIE : MediaType.TV;

        if (type == MediaType.MOVIE) {
            // 解析电影信息
            // 示例: /Movies/阿凡达 (2009)/阿凡达.2009.1080p.strm
            Pattern pattern = Pattern.compile("(.+)\\s*\\((\\d{4})\\)");
            Matcher matcher = pattern.matcher(parts[2]);

            if (matcher.find()) {
                String title = matcher.group(1).trim();
                int year = Integer.parseInt(matcher.group(2));
                return new MediaInfo(type, title, year, null, null);
            }
        } else {
            // 解析电视剧信息
            // 示例: /TVShows/权力的游戏 (2011)/Season 01/S01E01.1080p.strm
            String seriesFolder = parts[2];
            String seasonFolder = parts[3];
            String fileName = parts[4];

            Pattern seriesPattern = Pattern.compile("(.+)\\s*\\((\\d{4})\\)");
            Matcher seriesMatcher = seriesPattern.matcher(seriesFolder);

            Pattern episodePattern = Pattern.compile("S(\\d+)E(\\d+)");
            Matcher episodeMatcher = episodePattern.matcher(fileName);

            if (seriesMatcher.find() && episodeMatcher.find()) {
                String title = seriesMatcher.group(1).trim();
                int year = Integer.parseInt(seriesMatcher.group(2));
                int season = Integer.parseInt(episodeMatcher.group(1));
                int episode = Integer.parseInt(episodeMatcher.group(2));
                return new MediaInfo(type, title, year, season, episode);
            }
        }

        throw new IllegalArgumentException("Unable to parse media info from path: " + filePath);
    }

    // 计算文件指纹（用于检测变更）
    private String calculateFileFingerprint(File file) throws Exception {
        MessageDigest md = MessageDigest.getInstance("SHA-256");

        // 组合文件路径、大小、修改时间生成指纹
        String input = file.getAbsolutePath() +
                      file.length() +
                      file.lastModified();

        byte[] hash = md.digest(input.getBytes());
        return Base64.getEncoder().encodeToString(hash);
    }
}
```

## 视频兼容性检测

### Web 播放兼容格式

| 格式 | 视频编码 | 音频编码 | 兼容性 |
|------|---------|---------|--------|
| MP4 | H.264 | AAC | ✅ 完全兼容 |
| MP4 | H.265 (HEVC) | AAC | ⚠️ 部分浏览器支持 |
| WebM | VP8/VP9 | Vorbis/Opus | ✅ 完全兼容 |
| MOV | H.264 | AAC | ⚠️ 需转封装为 MP4 |
| MKV | H.264 | AAC | ❌ 需转封装为 MP4 |
| AVI | 任意 | 任意 | ❌ 需转码 |
| RMVB | RealVideo | RealAudio | ❌ 需转码 |

### 检测逻辑

```java
public VideoCompatibility checkVideoCompatibility(String videoUrl) {
    // 方案 1: 通过文件扩展名初步判断（快速但不准确）
    String extension = getFileExtension(videoUrl).toLowerCase();

    if (extension.equals("mp4") || extension.equals("webm")) {
        return new VideoCompatibility(true, "Compatible format");
    }

    if (extension.equals("mkv") || extension.equals("avi") || extension.equals("rmvb")) {
        return new VideoCompatibility(false, "Needs transcoding");
    }

    // 方案 2: 使用 FFprobe 深度检测（准确但较慢，可异步处理）
    // 通过 FFprobe 获取实际编码信息
    VideoCodecInfo codecInfo = ffprobeService.probe(videoUrl);

    boolean compatible = isWebCompatibleCodec(codecInfo);

    return new VideoCompatibility(compatible,
        compatible ? "Compatible" : "Needs transcoding to H.264/AAC");
}
```

## 元数据获取

### TMDB API 集成

```java
public class TmdbMetadataService {

    @Value("${tmdb.api-key}")
    private String apiKey;

    private static final String BASE_URL = "https://api.themoviedb.org/3";

    // 搜索电影
    public TmdbMovie searchMovie(String title, int year) {
        String url = String.format("%s/search/movie?api_key=%s&query=%s&year=%d&language=zh-CN",
            BASE_URL, apiKey, URLEncoder.encode(title), year);

        TmdbSearchResponse response = restTemplate.getForObject(url, TmdbSearchResponse.class);

        if (response.getResults().isEmpty()) {
            // 降级：尝试英文搜索
            url = String.format("%s/search/movie?api_key=%s&query=%s&year=%d&language=en-US",
                BASE_URL, apiKey, URLEncoder.encode(title), year);
            response = restTemplate.getForObject(url, TmdbSearchResponse.class);
        }

        return response.getResults().get(0);
    }

    // 获取电影详情
    public MovieMetadata getMovieDetails(int tmdbId) {
        String url = String.format("%s/movie/%d?api_key=%s&language=zh-CN&append_to_response=credits,videos",
            BASE_URL, tmdbId, apiKey);

        TmdbMovieDetail detail = restTemplate.getForObject(url, TmdbMovieDetail.class);

        return MovieMetadata.builder()
            .tmdbId(detail.getId())
            .imdbId(detail.getImdbId())
            .title(detail.getTitle())
            .originalTitle(detail.getOriginalTitle())
            .overview(detail.getOverview())
            .releaseDate(detail.getReleaseDate())
            .runtime(detail.getRuntime())
            .rating(detail.getVoteAverage())
            .posterUrl("https://image.tmdb.org/t/p/original" + detail.getPosterPath())
            .backdropUrl("https://image.tmdb.org/t/p/original" + detail.getBackdropPath())
            .genres(detail.getGenres())
            .build();
    }
}
```

### 降级策略

1. **TMDB 优先**：首次尝试 TMDB API
2. **豆瓣降级**：TMDB 失败后尝试豆瓣 API
3. **手动补充**：API 都失败时，仅使用文件名提取的信息入库，状态标记为"元数据缺失"，等待管理员手动补充

## 增量扫描优化

### 问题
每次扫描都遍历整个目录树，效率低下

### 解决方案

#### 1. 文件指纹缓存
```sql
CREATE TABLE media_fingerprints (
    id BIGSERIAL PRIMARY KEY,
    file_path VARCHAR(500) UNIQUE NOT NULL,
    fingerprint VARCHAR(100) NOT NULL,
    last_scanned TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_fingerprint (fingerprint)
);
```

#### 2. 变更检测逻辑
```java
public List<File> findChangedFiles(List<File> allFiles) {
    List<File> changed = new ArrayList<>();

    for (File file : allFiles) {
        String currentFingerprint = calculateFileFingerprint(file);

        Optional<MediaFingerprint> existing =
            fingerprintRepository.findByFilePath(file.getPath());

        if (existing.isEmpty() || !existing.get().getFingerprint().equals(currentFingerprint)) {
            changed.add(file);
        }
    }

    return changed;
}
```

#### 3. 删除检测
定期检查数据库中的 strm 文件是否仍存在于文件系统

```java
@Scheduled(cron = "0 0 3 * * ?") // 每天凌晨 3 点
public void cleanupDeletedFiles() {
    List<Media> allMedia = mediaRepository.findAll();

    for (Media media : allMedia) {
        File strmFile = new File(media.getStrmFilePath());

        if (!strmFile.exists()) {
            // 文件已被删除，标记媒体为"已删除"状态
            media.setStatus(MediaStatus.DELETED);
            mediaRepository.save(media);
            log.info("Marked media as deleted: {}", media.getTitle());
        }
    }
}
```

## 扫描性能优化

### 并发扫描
```java
@Async
public CompletableFuture<ProcessResult> processStrmFile(File strmFile) {
    // 异步处理单个文件
    return CompletableFuture.completedFuture(process(strmFile));
}

public ScanResult scanWithParallel() {
    List<File> files = findAllStrmFiles(strmBasePath);

    // 使用线程池并发处理
    List<CompletableFuture<ProcessResult>> futures = files.stream()
        .map(this::processStrmFile)
        .collect(Collectors.toList());

    // 等待所有任务完成
    CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();

    // 汇总结果
    return aggregateResults(futures);
}
```

### 分批处理
```java
// 每批处理 100 个文件
int batchSize = 100;
List<File> allFiles = findAllStrmFiles(strmBasePath);

for (int i = 0; i < allFiles.size(); i += batchSize) {
    List<File> batch = allFiles.subList(i, Math.min(i + batchSize, allFiles.size()));
    processBatch(batch);
}
```

## 扫描任务管理

### 任务状态表
```sql
CREATE TABLE scan_tasks (
    id BIGSERIAL PRIMARY KEY,
    task_id VARCHAR(50) UNIQUE NOT NULL,
    status VARCHAR(20) NOT NULL, -- PENDING, RUNNING, COMPLETED, FAILED
    total_files INTEGER DEFAULT 0,
    processed_files INTEGER DEFAULT 0,
    success_count INTEGER DEFAULT 0,
    failed_count INTEGER DEFAULT 0,
    skipped_count INTEGER DEFAULT 0,
    error_message TEXT,
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 任务进度查询
```
GET /api/admin/media/scan/{taskId}

Response:
{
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
    "startedAt": "2026-01-14T02:00:00Z",
    "estimatedCompletion": "2026-01-14T02:15:30Z"
}
```

## 错误处理

### 常见错误及处理

| 错误类型 | 处理策略 |
|---------|----------|
| strm 文件为空 | 记录错误，跳过该文件，通知管理员 |
| 视频 URL 无效 | 标记为"URL 错误"，记录日志，等待修复 |
| 元数据 API 限流 | 指数退避重试，最多 3 次 |
| 元数据未找到 | 使用文件名信息入库，标记"元数据缺失" |
| OSS 上传失败 | 重试 3 次，失败则使用占位图 |
| 数据库写入失败 | 事务回滚，记录错误日志 |

### 重试机制
```java
@Retryable(
    value = {ApiException.class},
    maxAttempts = 3,
    backoff = @Backoff(delay = 2000, multiplier = 2)
)
public Metadata fetchMetadataWithRetry(String title, int year) {
    return tmdbService.searchMovie(title, year);
}
```

## 监控指标

### 关键指标
- 扫描任务执行时间
- 文件处理成功率
- API 调用失败率
- OSS 上传成功率
- 数据库写入延迟

### 日志记录
```java
log.info("Scan started, taskId: {}", taskId);
log.info("Found {} strm files", totalFiles);
log.info("Processing file: {}", filePath);
log.error("Failed to process file: {}, error: {}", filePath, error);
log.info("Scan completed, success: {}, failed: {}, skipped: {}",
    successCount, failedCount, skippedCount);
```

## 配置项

### application.yml
```yaml
cineflow:
  strm:
    base-path: /data/strm
    scan:
      enabled: true
      cron: "0 0 2 * * ?"  # 每天凌晨 2 点
      parallel: true
      thread-pool-size: 10
      batch-size: 100
    metadata:
      provider: tmdb  # tmdb / douban / both
      timeout: 10000
      retry-attempts: 3
    oss:
      endpoint: https://oss-cn-hangzhou.aliyuncs.com
      bucket: cineflow-media

tmdb:
  api-key: ${TMDB_API_KEY}
  base-url: https://api.themoviedb.org/3
  language: zh-CN
```

## 未来优化方向

1. **文件系统监听**：使用 WatchService 实现实时监听，减少定时扫描开销
2. **智能识别**：集成 AI 模型识别文件名中的影片信息
3. **缓存优化**：Redis 缓存元数据查询结果
4. **分布式扫描**：支持多节点并行扫描大规模媒体库
5. **增量同步**：仅同步变更部分，减少网络和计算开销

---

**文档维护说明：**
- 任何扫描逻辑变更需同步更新本文档
- 新增配置项需补充到"配置项"章节
- 性能优化需记录到"扫描性能优化"章节
