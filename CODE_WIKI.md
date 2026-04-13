# MediaCrawler 项目 Code Wiki

## 1. 仓库概览

MediaCrawler 是一个功能强大的多平台自媒体数据采集工具，支持小红书、抖音、快手、B站、微博、贴吧、知乎等主流平台的公开信息抓取。

- **无需JS逆向**：利用保留登录态的浏览器上下文环境，通过 JS 表达式获取签名参数
- **多平台支持**：覆盖主流自媒体平台，支持关键词搜索、指定帖子爬取、评论获取等功能
- **多种数据存储**：支持CSV、JSON、JSONL、Excel、SQLite、MySQL等多种数据存储方式
- **WebUI界面**：提供基于Web的可视化操作界面，无需命令行也能轻松使用
- **IP代理池**：支持使用代理IP，提高爬取稳定性
- **评论词云图**：支持生成评论词云图，便于分析用户反馈

## 2. 目录结构

MediaCrawler 采用模块化设计，清晰分离了不同功能组件。核心代码按照平台和功能进行组织，便于维护和扩展。

```text
├── api/                 # WebUI API服务
│   ├── routers/         # API路由
│   ├── schemas/         # 数据模型
│   ├── services/        # 业务逻辑
│   ├── webui/           # Web界面
│   └── main.py          # API入口
├── base/                # 基础抽象类
│   └── base_crawler.py  # 爬虫基类定义
├── cache/               # 缓存实现
├── cmd_arg/             # 命令行参数处理
├── config/              # 配置文件
├── constant/            # 常量定义
├── database/            # 数据库操作
├── docs/                # 文档
├── libs/                # 第三方库
├── media_platform/      # 各平台爬虫实现
│   ├── bilibili/        # B站爬虫
│   ├── douyin/          # 抖音爬虫
│   ├── kuaishou/        # 快手爬虫
│   ├── tieba/           # 贴吧爬虫
│   ├── weibo/           # 微博爬虫
│   ├── xhs/             # 小红书爬虫
│   └── zhihu/           # 知乎爬虫
├── model/               # 数据模型
├── proxy/               # 代理IP实现
├── store/               # 数据存储实现
├── test/                # 测试代码
├── tests/               # 更多测试代码
├── tools/               # 工具类
├── main.py              # 主入口
└── requirements.txt     # 依赖包
```

### 主要目录说明

- **api/**: 提供WebUI界面和API服务，方便用户通过浏览器操作爬虫
- **base/**: 定义爬虫的基础抽象类，统一接口规范
- **media_platform/**: 包含各个平台的具体爬虫实现
- **config/**: 包含项目配置，可根据需要调整参数
- **store/**: 实现不同数据存储方式的逻辑
- **proxy/**: 实现代理IP池功能，提高爬取稳定性
- **tools/**: 提供各种工具函数，如浏览器操作、文件处理等

## 3. 系统架构与主流程

MediaCrawler 采用模块化、分层架构设计，以实现高扩展性和可维护性。系统由多个核心组件组成，包括爬虫引擎、数据存储、代理管理和WebUI界面。

### 系统架构图

```mermaid
flowchart TD
    A[用户] -->|命令行| B[main.py]
    A -->|Web界面| C[api/main.py]
    B --> D[CrawlerFactory]
    C --> D
    D --> E[AbstractCrawler]
    E --> F1[XiaoHongShuCrawler]
    E --> F2[DouYinCrawler]
    E --> F3[KuaishouCrawler]
    E --> F4[BilibiliCrawler]
    E --> F5[WeiboCrawler]
    E --> F6[TieBaCrawler]
    E --> F7[ZhihuCrawler]
    F1 --> G[数据存储]
    F2 --> G
    F3 --> G
    F4 --> G
    F5 --> G
    F6 --> G
    F7 --> G
    G --> H1[JSON/JSONL]
    G --> H2[CSV]
    G --> H3[Excel]
    G --> H4[SQLite]
    G --> H5[MySQL]
    G --> H6[MongoDB]
    F1 --> I[代理IP池]
    F2 --> I
    F3 --> I
    F4 --> I
    F5 --> I
    F6 --> I
    F7 --> I
```

### 主流程

1. **初始化阶段**：
   - 解析命令行参数或WebAPI请求
   - 根据平台类型创建对应的爬虫实例
   - 配置爬虫参数，如登录方式、爬取类型等

2. **登录阶段**：
   - 支持二维码登录、手机号登录和Cookie登录
   - 保存登录状态，避免重复登录

3. **爬取阶段**：
   - 支持关键词搜索、指定帖子爬取、创作者主页爬取
   - 可配置并发数、爬取数量等参数
   - 支持代理IP，提高爬取稳定性

4. **数据处理阶段**：
   - 解析爬取到的数据
   - 支持获取评论及二级评论
   - 生成评论词云图（可选）

5. **存储阶段**：
   - 根据配置将数据存储到指定格式或数据库
   - 支持多种存储方式，满足不同需求

## 4. 核心功能模块

### 4.1 爬虫引擎

爬虫引擎是项目的核心，负责各个平台的数据采集。基于 `AbstractCrawler` 抽象类，每个平台都有自己的实现。

**主要功能**：
- 平台登录（二维码、手机号、Cookie）
- 关键词搜索
- 帖子详情获取
- 创作者信息获取
- 评论及二级评论获取

**实现方式**：
- 使用 Playwright 进行浏览器自动化
- 支持 CDP 模式，利用用户现有浏览器
- 利用浏览器上下文获取签名参数，避免复杂的 JS 逆向

### 4.2 数据存储

数据存储模块负责将爬取的数据保存到不同的存储介质中，支持多种存储格式。

**支持的存储方式**：
- JSON/JSONL 文件
- CSV 文件
- Excel 文件
- SQLite 数据库
- MySQL 数据库
- MongoDB 数据库

**主要功能**：
- 数据序列化
- 去重处理
- 批量写入
- 支持媒体文件存储（图片、视频）

### 4.3 代理IP管理

代理IP管理模块提供代理IP池功能，提高爬取稳定性和成功率。

**支持的代理提供商**：
- 快代理
- 豌豆HTTP
- 极速HTTP

**主要功能**：
- 代理IP池管理
- 自动切换代理
- 代理有效性检测

### 4.4 WebUI界面

WebUI界面提供可视化操作界面，无需命令行也能轻松使用爬虫功能。

**主要功能**：
- 可视化配置爬虫参数
- 实时查看爬虫运行状态和日志
- 数据预览和导出
- 环境检测和配置

### 4.5 工具模块

工具模块提供各种辅助功能，支持爬虫的正常运行。

**主要工具**：
- 浏览器操作工具
- 文件处理工具
- HTTP请求工具
- 时间处理工具
- 滑块验证工具

## 5. 核心 API/类/函数

### 5.1 爬虫相关

#### `CrawlerFactory` 类

**功能**：创建不同平台的爬虫实例

**主要方法**：
- `create_crawler(platform: str) -> AbstractCrawler`：根据平台名称创建对应的爬虫实例

**使用场景**：在主入口根据用户指定的平台创建爬虫实例

#### `AbstractCrawler` 类

**功能**：定义爬虫的抽象接口

**主要方法**：
- `start()`：启动爬虫
- `search()`：执行搜索操作
- `launch_browser()`：启动浏览器
- `launch_browser_with_cdp()`：使用CDP模式启动浏览器

**使用场景**：作为所有平台爬虫的基类，统一接口规范

#### `XiaoHongShuCrawler` 类

**功能**：小红书平台爬虫实现

**主要方法**：
- `start()`：启动爬虫
- `search()`：搜索相关内容
- `get_note_by_id()`：根据ID获取帖子详情
- `get_creator_info()`：获取创作者信息

**使用场景**：爬取小红书平台的内容和评论

### 5.2 存储相关

#### `AbstractStore` 类

**功能**：定义数据存储的抽象接口

**主要方法**：
- `store_content(content_item: Dict)`：存储内容
- `store_comment(comment_item: Dict)`：存储评论
- `store_creator(creator: Dict)`：存储创作者信息

**使用场景**：作为所有存储实现的基类，统一存储接口

#### `ExcelStoreBase` 类

**功能**：Excel文件存储实现

**主要方法**：
- `store_content()`：存储内容到Excel
- `store_comment()`：存储评论到Excel
- `flush_all()`：将数据刷新到文件

**使用场景**：将爬取的数据存储到Excel文件

### 5.3 代理相关

#### `ProxyIpPool` 类

**功能**：代理IP池管理

**主要方法**：
- `get_proxy()`：获取代理IP
- `refresh_proxy()`：刷新代理IP
- `check_proxy()`：检查代理有效性

**使用场景**：为爬虫提供代理IP，提高爬取稳定性

### 5.4 API相关

#### `app` 变量 (FastAPI实例)

**功能**：WebUI的API服务

**主要路由**：
- `/api/crawler`：爬虫相关API
- `/api/data`：数据相关API
- `/api/ws`：WebSocket实时通信

**使用场景**：提供WebUI界面的后端API服务

### 5.5 工具相关

#### `AsyncFileWriter` 类

**功能**：异步文件写入

**主要方法**：
- `write_content()`：写入内容
- `write_comment()`：写入评论
- `generate_wordcloud_from_comments()`：生成评论词云图

**使用场景**：将爬取的数据写入文件并生成词云图

## 6. 技术栈与依赖

| 技术/依赖 | 用途 | 版本要求 |
|-----------|------|----------|
| Python | 核心开发语言 | >= 3.11 |
| Playwright | 浏览器自动化 | 最新版 |
| FastAPI | WebAPI框架 | 最新版 |
| Uvicorn | ASGI服务器 | 最新版 |
| Node.js | 抖音、知乎签名支持 | >= 16.0.0 |
| Pandas | 数据处理 | 最新版 |
| SQLAlchemy | 数据库ORM | 最新版 |
| Redis | 缓存（可选） | 最新版 |
| MongoDB | 数据存储（可选） | 最新版 |
| uv | Python包管理（推荐） | 最新版 |

## 7. 关键模块与典型用例

### 7.1 命令行使用

**功能说明**：通过命令行参数控制爬虫行为

**配置与依赖**：
- 配置文件：`config/base_config.py`
- 依赖：Python 3.11+, Playwright

**使用示例**：

```bash
# 从配置文件中读取关键词搜索相关的帖子并爬取帖子信息与评论
uv run main.py --platform xhs --lt qrcode --type search

# 从配置文件中读取指定的帖子ID列表获取指定帖子的信息与评论信息
uv run main.py --platform xhs --lt qrcode --type detail

# 爬取指定创作者的主页内容
uv run main.py --platform xhs --lt qrcode --type creator
```

### 7.2 WebUI使用

**功能说明**：通过Web界面控制爬虫行为

**配置与依赖**：
- 启动命令：`uv run uvicorn api.main:app --port 8080 --reload`
- 访问地址：`http://localhost:8080`

**使用流程**：
1. 启动Web服务
2. 打开浏览器访问WebUI界面
3. 选择平台、登录方式、爬取类型
4. 配置爬取参数
5. 点击开始爬取
6. 查看爬取状态和结果

### 7.3 数据存储配置

**功能说明**：配置数据存储方式和路径

**配置与依赖**：
- 配置项：`SAVE_DATA_OPTION` 和 `SAVE_DATA_PATH`
- 支持的存储方式：jsonl, json, csv, excel, sqlite, db, mongodb

**使用示例**：

```python
# 在 config/base_config.py 中配置
SAVE_DATA_OPTION = "jsonl"  # 选择存储方式
SAVE_DATA_PATH = ""  # 存储路径，默认存储到data文件夹
```

### 7.4 代理IP配置

**功能说明**：配置代理IP，提高爬取稳定性

**配置与依赖**：
- 配置项：`ENABLE_IP_PROXY`, `IP_PROXY_POOL_COUNT`, `IP_PROXY_PROVIDER_NAME`
- 支持的代理提供商：kuaidaili, wandouhttp

**使用示例**：

```python
# 在 config/base_config.py 中配置
ENABLE_IP_PROXY = True  # 启用代理
IP_PROXY_POOL_COUNT = 2  # 代理池数量
IP_PROXY_PROVIDER_NAME = "kuaidaili"  # 代理提供商
```

## 8. 配置、部署与开发

### 8.1 环境配置

**前置依赖**：
- Python 3.11+
- Node.js >= 16.0.0
- uv（推荐的Python包管理工具）

**安装步骤**：

1. 安装 uv：
   ```bash
   # 参考 uv 官方安装指南
   # https://docs.astral.sh/uv/getting-started/installation
   ```

2. 安装项目依赖：
   ```bash
   cd MediaCrawler
   uv sync
   ```

3. 安装 Playwright 浏览器驱动：
   ```bash
   uv run playwright install
   ```

### 8.2 配置文件

主要配置文件位于 `config/base_config.py`，包含以下核心配置：

- `PLATFORM`：目标平台
- `KEYWORDS`：搜索关键词
- `LOGIN_TYPE`：登录方式
- `CRAWLER_TYPE`：爬取类型
- `ENABLE_IP_PROXY`：是否启用代理
- `SAVE_DATA_OPTION`：数据存储方式
- `HEADLESS`：是否使用无头浏览器
- `ENABLE_CDP_MODE`：是否启用CDP模式

### 8.3 部署方式

**本地部署**：
1. 按照环境配置步骤安装依赖
2. 配置 `config/base_config.py` 中的参数
3. 运行爬虫命令或启动Web服务

**服务器部署**：
1. 安装必要的依赖
2. 配置环境变量
3. 使用进程管理工具（如 PM2）管理Web服务
4. 配置防火墙，开放必要的端口

## 9. 监控与维护

### 9.1 日志管理

- 命令行运行时，日志直接输出到控制台
- WebUI模式下，日志通过WebSocket实时传输到前端
- 可通过配置调整日志级别

### 9.2 常见问题与解决方案

| 问题 | 可能原因 | 解决方案 |
|------|---------|----------|
| 登录失败 | 网络问题或平台风控 | 尝试使用CDP模式或更换网络环境 |
| 爬取速度慢 | 并发数设置过低 | 调整 `MAX_CONCURRENCY_NUM` 参数 |
| 数据存储失败 | 权限问题或存储空间不足 | 检查存储路径权限和可用空间 |
| 被平台限制 | 爬取频率过高 | 调整 `CRAWLER_MAX_SLEEP_SEC` 参数，增加爬取间隔 |
| 代理IP失效 | 代理提供商问题 | 更换代理提供商或增加代理池数量 |

### 9.3 性能优化

- 使用CDP模式，利用真实浏览器环境，减少被检测风险
- 合理配置并发数，避免对目标平台造成过大压力
- 使用代理IP池，提高爬取稳定性
- 启用登录状态保存，避免重复登录

## 10. 总结与亮点回顾

MediaCrawler 是一个功能强大、设计合理的多平台自媒体数据采集工具，具有以下核心优势：

- **技术创新**：利用浏览器上下文获取签名参数，无需复杂的JS逆向，降低了技术门槛
- **多平台支持**：覆盖主流自媒体平台，满足不同场景的需求
- **模块化设计**：清晰的代码结构和模块化设计，便于维护和扩展
- **多种存储方式**：支持多种数据存储格式，满足不同的数据处理需求
- **WebUI界面**：提供可视化操作界面，降低使用门槛
- **代理IP支持**：内置代理IP池，提高爬取稳定性和成功率
- **评论词云图**：支持生成评论词云图，便于分析用户反馈

MediaCrawler 不仅是一个实用的爬虫工具，也是学习Python异步编程、浏览器自动化和多平台数据采集技术的优秀案例。项目的架构设计和代码实现都值得深入学习和参考。

通过合理配置和使用，MediaCrawler 可以帮助研究者、分析师和开发者更高效地获取和分析自媒体平台的数据，为决策提供有力支持。

---

**免责声明**：本项目仅供学习和研究目的使用，请勿用于商业用途或违反目标平台使用条款的行为。使用本项目即表示您同意遵守相关法律法规和项目的免责声明。