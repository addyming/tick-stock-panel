# Tick Stock Panel 项目系统性深度分析报告

> 分析对象：当前工作区 `main`，提交 `5092e0b94e2b38bad11ba93936f996658395e3eb`，应用版本 `0.4.3`。
>
> 依据：实际代码、配置、测试、CI/CD、README、AGENTS.md、CONTRIBUTING.md、docs、Docker 与《操作说明书.md》。
>
> 方法：先读项目契约，再从启动入口、前端路由、API、服务层、存储层和测试反向交叉验证。文中“已确认”表示有直接代码或配置证据；“待确认”表示静态阅读无法证明实际影响。
>
> 验证边界：已执行 `python scripts/sync_versions.py --check`，版本标记一致。当前环境未发现 `uv`，且前后端依赖未安装，因此未运行完整 `pytest`、`vitest`、`pnpm build` 或 Docker 构建；测试数量与 CI 行为来自仓库静态核对，不代表本次运行通过。

---

## 0. 高层概览：先建立正确的项目心智模型

### 0.1 一句话定位

TSP 是一个**本地优先、单租户、单密码、可扩展的 A 股量化研究工作台**：它把行情接入、数据治理、自选与市场观察、因子和信号研究、策略运行、历史回测、盘中监控、模拟盘及 AI 辅助整合在同一个 FastAPI + React 应用中。

它不是一个完整的券商交易终端，也不是云端多用户投研平台，更不是“全自动选股荐股系统”。

### 0.2 十个最重要的结论

1. **部署形态是单体应用，不是微服务。** FastAPI 同时承载 API、认证、后台任务装配和前端 `dist` 静态托管；Docker 是单容器单进程。证据：`backend/app/main.py`、`Dockerfile`、`docker-compose.yml`。
2. **核心数据是文件，不是业务数据库。** 行情、Enriched、扩展数据主要落 Parquet；DuckDB 主要是内存查询引擎和 Parquet 视图层；JSON、SQLite、Python 源码分别承担配置、锁/索引、策略与扩展。证据：`backend/app/tickflow/repository.py` 的 `DataStore`。
3. **数据源已经插件化，但回退策略并不统一。** 日 K、除权等部分路径允许缺能力时回退 TickFlow；分钟、实时、五档等路径更强调 fail-closed，不能概括为“任何缺失都自动回退”。
4. **Enriched 不是把所有指标持久化。** Parquet 只存 14 列基础增强数据，MA、MACD、RSI、信号等大量列由服务即时计算或注入。证据：`backend/app/indicators/pipeline.py` 的 `ENRICHED_STORAGE_COLS`。
5. **官方业务页面也大量使用扩展机制。** 信号库、持仓提醒、监控中心、复盘、模拟盘、概念/行业/财务等页面位于 `frontend/src/custom/*`，通过前端扩展注册进入路由，而不是全部写在 `frontend/src/pages`。
6. **策略、信号、因子不是三个孤立模块。** 因子可生成排名策略，信号可作为策略触发器，策略可进入回测、监控和模拟盘，回测又可反算因子归因。
7. **普通回测与独立引擎研究是两条路径。** 普通回测走工作区行情和 `tivelo_backtest.legacy` 兼容撮合；独立研究走数据快照、策略归档、RunLock 和更严格的准入。不能把二者混为同一保证等级。
8. **“本地优先”不等于“完全离线”。** 页面和数据管理围绕本地文件，但行情、AI、通知仍依赖所配置的外部服务。
9. **项目有较强测试资产，但测试覆盖率并非可量化承诺。** 静态盘点约有 467 个后端测试文件、131 个前端测试文件、71 个 Tivelo 包测试文件；CI 未配置覆盖率阈值，且未直接运行全部 Tivelo 子包测试。
10. **主要风险不在功能数量，而在语义边界和生命周期。** 分钟数据日期回退、单位推断、缓存一致性、单进程约束、可信代码执行、文档与实现漂移，比“某个页面是否好看”更值得优先关注。

### 0.3 业务闭环

```mermaid
flowchart LR
    A[选择数据源与能力路由] --> B[同步维表/日K/分钟/财务/扩展数据]
    B --> C[标准化与完整性检查]
    C --> D[Parquet 本地仓库]
    D --> E[Enriched/指标/信号/因子计算]
    E --> F[看板/自选/市场与个股分析]
    E --> G[策略运行与候选结果]
    G --> H[历史回测/优化/Walk-Forward]
    H --> I[人工复核与发布策略]
    G --> J[盘中监控与通知]
    I --> J
    J --> K[模拟盘向前执行]
    E --> L[AI 复盘/个股/财务分析]
    D --> M[MCP/Open API/外部脚本]
```

这条闭环的关键不是“页面多”，而是**同一份标准化本地数据被研究、回测、监控和分析重复消费**。因此数据口径、缓存失效和来源能力判断会影响全系统。

---

## 1. 项目定位与整体边界

### 1.1 解决什么问题

项目面向的核心问题是：个人量化使用者通常把数据获取、指标计算、策略编写、回测、盘中提醒分散在不同脚本和工具中，导致数据口径不一致、结果难复现、策略难以从研究平滑过渡到监控。

TSP 的整合方式：

- 用统一 Provider 契约接日 K、分钟、实时、除权、五档和财务数据。
- 用本地 Parquet 仓库保存标准化数据，用 Enriched 提供统一研究视图。
- 用策略引擎连接信号、过滤、评分和候选结果。
- 用 Tivelo Backtest 连接信号与成交模拟。
- 用统一监控规则引擎连接行情、策略、板块、异动和通知。
- 用模拟盘提供“向前运行”的验证，而不是直接连接券商。

### 1.2 目标用户

| 用户类型 | 主要需求 | 项目匹配点 |
|---|---|---|
| 个人量化研究者 | 数据、策略、回测、监控一体化 | 核心闭环完整 |
| Python/TypeScript 二次开发者 | 可替换数据源、页面和业务扩展 | 多层扩展契约 |
| 自托管用户 | 数据留在本机、可备份迁移 | `DATA_DIR` + 文件存储 |
| 外部 AI/脚本使用者 | 用 MCP 或 REST 读取数据、提交回测 | Token 网关 + MCP 薄桥 |
| 量化学习者 | 理解信号、因子、成交和风险 | 页面、证据报告、测试齐全 |

### 1.3 核心能力、非核心能力与明确不负责的部分

| 分类 | 内容 | 代码证据 |
|---|---|---|
| 核心能力 | A 股/ETF/指数行情管理、Enriched、策略、回测、监控、模拟盘、AI 分析 | `backend/app/main.py` 路由注册；各 `api/*.py` |
| 核心能力 | 数据源插件、自定义 HTTP 源、扩展数据、前端/后端扩展 | `backend/app/data_providers/custom/`、`backend/app/extensions/` |
| 支撑能力 | 本地备份、资源导入导出、升级保护、任务取消与恢复 | `config_backup.py`、`resource_bundle.py`、`upgrade_guard.py` |
| 非核心但有实现 | OCR 导入自选、图表指标公式、页面插件、Tivelo 独立研究 | `watchlist_ocr/`、`chart_indicators.py`、`ext_pages.py`、`engine_jobs/` |
| 不负责 | 券商实盘下单、资金账户、交易柜台 | `backend/app/strategy/paper.py` 明确“不接券商不做实盘” |
| 不负责 | 多用户权限、组织协作、计费 | `backend/app/services/auth.py` 明确单用户单密码 |
| 不负责 | AI 荐股、涨停预测、收益保证 | README 项目范围声明；AI prompt 对交易建议类输入做客观化处理 |
| 不负责 | 完整交易所认证、全市场交易规则、港美股期货 | `packages/tivelo-market-cn/README.md` 明确边界 |
| 不负责 | 横向扩容、多 API worker 共用同一数据目录 | `docs/deployment.md` 明确当前为单进程共享模式 |

### 1.4 “零运维”应如何理解

README 使用“零运维”，但代码实际要求用户管理：

- 数据源 Key 与能力探测；
- 首次数据同步和 Enriched 重算；
- 分钟数据池、权限和刷新频率；
- 磁盘、备份、插件信任和升级；
- 公网密码、HTTPS、反向代理和 Token 网络门禁。

更准确的表述是：**部署形态简单、单机即可运行，但数据与外部服务仍需运营管理。**

---

## 2. 技术栈与仓库结构

### 2.1 技术栈

| 层 | 技术 | 说明 |
|---|---|---|
| 后端 | Python 3.11+、FastAPI、Pydantic v2、Uvicorn | API、认证、生命周期、SSE/NDJSON |
| 数据计算 | Polars 1.44、PyArrow、DuckDB、NumPy、可选 Numba | 列式计算、Parquet、SQL 视图、矩阵/JIT |
| 数据源 | TickFlow SDK、HTTPX、YAML、Fuyao、TdxQuant | 内置与插件化 Provider |
| 调度 | APScheduler、线程、`multiprocessing.spawn` | 盘后管道、行情轮询、回测/挖掘 worker |
| AI | OpenAI 兼容 API、Responses、Codex CLI、OpenAI SDK | 文本、流式输出、工具调用 |
| 前端 | React 18、TypeScript、Vite、React Router 6 | SPA 与动态路由 |
| 状态与请求 | TanStack Query、持久化 Query Cache | 服务端状态、缓存、失效、重连 |
| UI | Tailwind CSS、ECharts、lightweight-charts、Framer Motion | 表格、图表、动效 |
| 扩展 | Python Provider、Page Pack、前端注册表、后端 Registrar | 源码扩展与运行时扩展 |
| 独立组件 | `tivelo-contracts/data/backtest/market-cn/extensions` | 公共契约、数据、回测、市场规则、签名扩展 |
| 部署 | Docker、GHCR、PyInstaller、Inno Setup、DMG、tar.gz | 单容器与桌面安装包 |

后端依赖与本地包映射见 `backend/pyproject.toml`；前端依赖见 `frontend/package.json`。

### 2.2 顶层目录职责

| 目录 | 职责 | 与其他目录的关系 |
|---|---|---|
| `backend/` | FastAPI 应用、领域服务、数据仓库、任务、测试 | 依赖 `packages/*`；生产托管 `frontend/dist` |
| `frontend/` | React SPA、页面、组件、API 类型、扩展宿主 | Dev 通过 Vite 代理访问后端；构建产物进入 Docker/桌面包 |
| `packages/tivelo-contracts` | 应用无关的 v2 公共数据模型 | Data、Backtest、Market CN 共享 |
| `packages/tivelo-data` | 独立数据采集、校验、版本、快照、查询 | 工作台研究任务与独立 CLI 使用 |
| `packages/tivelo-backtest` | 兼容撮合、严格日线、账户、研究、归档 | 工作台普通回测与独立研究共用部分内核 |
| `packages/tivelo-market-cn` | A 股时间、价格限制、数量、费用、日历预设 | 严格回测提供市场规则 |
| `packages/tivelo-extensions` | 签名扩展安装、版本切换、授权 | 数据源/价格视图等专业扩展 |
| `mcp-server/` | 独立 stdio MCP 桥 | 不实现业务逻辑，调用工作台 Open API |
| `docs/` | 用户、开发、架构、引擎契约 | 与代码交叉验证，部分历史文档已滞后 |
| `scripts/` | 版本同步、发布验证、升级预检、基准脚本 | CI 与开发工具 |
| `packaging/` | PyInstaller、Windows 安装器、引擎 bundle、一致性样本 | 桌面发布 |
| `examples/` | 数据源、Open API、双端插件示例 | 扩展契约的可运行参考 |
| `assets/`、`brand/`、`screenshots/` | 文档图、品牌、界面截图 | 非运行时代码 |
| `data/` | 用户运行时数据 | 默认不提交 Git；Docker 必须持久化 |

### 2.3 关键入口、配置和锁文件

| 类型 | 文件 | 作用 |
|---|---|---|
| 后端入口 | `backend/app/main.py` | `FastAPI`、`lifespan`、认证、路由、静态托管 |
| 桌面入口 | `backend/app/desktop.py` | 单实例、端口选择、Uvicorn + pywebview |
| 前端入口 | `frontend/src/main.tsx` | 扩展初始化、Query Client、Router 引导 |
| 前端路由 | `frontend/src/router.tsx` | 核心路由与扩展路由合并 |
| 后端配置 | `backend/app/config.py` | 环境变量、数据目录、静态目录、线程与缓存参数 |
| 前端请求 | `frontend/src/lib/api.ts` | 统一请求、类型、超时、错误处理 |
| 查询键 | `frontend/src/lib/queryKeys.ts` | TanStack Query key 与 SSE 失效前缀 |
| Python 锁 | `backend/uv.lock` | 后端依赖锁定 |
| 前端锁 | `frontend/pnpm-lock.yaml` | 前端依赖锁定 |
| MCP 锁 | `mcp-server/uv.lock` | MCP 独立依赖锁定 |
| Docker | `Dockerfile`、`docker-compose.yml` | 单容器构建与运行 |
| CI | `.github/workflows/*.yml` | 测试、镜像、桌面发布、DCO |
| 版本权威 | `frontend/package.json` | 发布时同步 `VERSION`、后端 pyproject、fallback 版本 |

### 2.4 版本机制

`frontend/package.json` 是应用版本唯一权威。`scripts/sync_versions.py` 在 Docker/桌面发布前同步：

- `VERSION`
- `backend/pyproject.toml`
- `backend/app/__init__.py` 的 `_FALLBACK_VERSION`

`mcp-server` 是独立包，当前版本 `0.3.2`，不参与该同步脚本；这属于独立组件版本，不应直接与应用版本混同。

---

## 3. 系统架构

### 3.1 总体架构

```mermaid
flowchart TB
    subgraph Client[客户端]
        UI[React SPA]
        AIUI[浏览器 AI 助手]
        MCP[MCP stdio 客户端]
        EXT[外部脚本/Open API]
    end

    subgraph Host[TSP 单体宿主]
        AUTH[密码会话 + API Token 网关]
        API[FastAPI API/SSE/NDJSON]
        CORE[策略/回测/监控/分析服务]
        JOBS[调度器与 worker]
        EXTREG[扩展注册表]
        STATIC[前端静态托管]
    end

    subgraph Storage[本地数据目录]
        PARQUET[Parquet 行情/Enriched/扩展]
        JSON[JSON 配置/规则/密钥/会话]
        PY[策略/因子/扩展源码]
        SQLITE[SQLite 锁与索引]
    end

    subgraph External[外部服务]
        TF[TickFlow/Fuyao/TdxQuant/HTTP 源]
        LLM[AI 模型/Codex CLI]
        IM[飞书/企业微信/邮件/Webhook]
    end

    UI --> AUTH --> API
    AIUI --> API
    MCP --> AUTH
    EXT --> AUTH
    API --> CORE
    API --> JOBS
    API --> EXTREG
    CORE --> Storage
    JOBS --> Storage
    CORE --> TF
    CORE --> LLM
    CORE --> IM
    STATIC --> UI
```

### 3.2 后端分层

| 层 | 目录 | 允许承担的职责 |
|---|---|---|
| 路由层 | `backend/app/api/` | 参数校验、鉴权依赖、响应映射、任务触发 |
| 服务层 | `backend/app/services/` | 业务编排、同步、监控、通知、缓存、分析 |
| 领域层 | `strategy/`、`backtest/`、`factors/`、`indicators/` | 策略执行、撮合、公式、指标与信号 |
| 数据层 | `tickflow/`、`data_providers/` | 仓库、视图、Provider 路由、能力检测 |
| 扩展层 | `plugins/`、`extensions/`、`custom/` | 数据源、后端扩展、官方扩展模块 |
| 任务层 | `jobs/`、`services/*jobs*` | 调度、进程、取消、恢复、持久化状态 |

`CONTRIBUTING.md` 要求 API 层保持薄，重计算下沉服务层；实际代码总体遵循，但 `api/backtest.py`、`api/screener.py`、`api/settings.py` 等文件仍较大，属于需要持续关注的边界。

### 3.3 主要请求链路

#### 普通页面查询

```text
React 页面
  -> frontend/src/lib/api.ts
  -> Vite 代理或同源 FastAPI
  -> auth_middleware
  -> api/*.py
  -> service/domain
  -> KlineRepository / DataStore
  -> Parquet 或内存缓存
  -> JSON 响应
  -> TanStack Query 缓存
  -> 页面/组件
```

#### 浏览器实时更新

```text
QuoteService 轮询 Provider
  -> 实时快照标准化
  -> 当日日 K/Enriched 更新
  -> MonitorRuleEngine.evaluate
  -> alert_store 落盘
  -> /api/intraday/stream SSE
  -> useQuoteStream
  -> Toast、Query invalidate、局部 K 线合并
```

浏览器 SSE 使用登录会话，不等同于外部 Open API 的 SSE。

#### 外部 Open API SSE

```text
Bearer Token
  -> POST /api/events/ticket
  -> 一次性 60 秒票据
  -> GET /api/events?ticket=...
  -> 按 Token scope 过滤事件
```

证据：`backend/app/api/events.py`、`backend/app/services/event_tickets.py`。

### 3.4 核心数据流

#### 盘后数据流

```text
APScheduler 09:10/15:35 或手动 /api/pipeline/run
  -> 维表同步
  -> 解析标的池
  -> 日 K/除权/指数/ETF/可选分钟同步
  -> 完整性检查与修补
  -> Enriched 全量或增量计算
  -> 可选市场环境/主线计算
  -> 模拟盘结算
  -> DuckDB 视图与内存缓存刷新
  -> job_store 状态与 SSE data_updated
```

对应实现：`backend/app/jobs/daily_pipeline.py`、`backend/app/api/pipeline.py`。

#### 实时数据流

```text
QuoteService
  -> 生效 realtime Provider
  -> 全市场快照/自选补拉/指数补拉
  -> 当天 enriched_today
  -> 股票/ETF/指数规则评估
  -> SSE 广播 + 通知渠道
```

证据：`backend/app/services/quote_service.py` 的 `_evaluate_monitors`。

### 3.5 各组件在架构中的位置

| 组件 | 位置 | 关键边界 |
|---|---|---|
| 本地优先 | `DATA_DIR` 与文件仓库 | 数据本地，外部服务仅按需调用 |
| TickFlow | 内置默认 Provider + 能力策略 | 不是唯一数据源，但承担默认与部分专属能力 |
| 自定义 HTTP 源 | `data/data_sources/*.yaml` | 声明式字段映射，复用统一存储 |
| Python 数据源插件 | `app/plugins/` 或 `data/plugins/` | 实现复杂 SDK/鉴权/分页，仍需统一数据集契约 |
| Tivelo Data | 独立数据版本与快照 | 工作台研究任务和独立 CLI 使用 |
| Tivelo Backtest | 撮合、账户、统计、研究 | 普通回测使用 legacy 兼容入口 |
| Tivelo Market CN | 市场规则与日历 | 严格研究使用，不代表完整交易所认证 |
| Tivelo Extensions | 签名扩展安装与授权 | 专业数据源/价格视图 |
| MCP | 独立 stdio 桥 | 最终权限仍在工作台网关 |
| Open API | 工作台内 Token 网关 | 只开放规则表白名单端点 |
| 浏览器 AI 助手 | `app/custom/assistant` | 使用登录会话和宿主服务，不依赖 Open Token |

---

## 4. 启动、部署与配置

### 4.1 开发模式

#### Windows

```powershell
Copy-Item .env.example .env
.\dev.ps1
```

默认：

- 后端：`http://localhost:3018`
- 前端：`http://localhost:3011`

`dev.ps1` 会检查依赖、防止重复实例、启动 Uvicorn reload 与 Vite，并把输出写入 `data/logs/`。长时间运行可加 `-NoReload`。

#### macOS/Linux

```bash
cp .env.example .env
./dev.sh
```

`dev.sh` 会同步依赖、清理所用端口上的旧进程并启动两端。脚本会主动结束占用端口的进程，在多项目共享端口时需要谨慎。

#### 手动启动

```bash
cd backend
uv sync --frozen
uv run uvicorn app.main:app --reload --port 3018

cd ../frontend
pnpm install
pnpm dev
```

### 4.2 Docker Compose

```bash
cp .env.example .env
docker compose up --build -d
docker compose logs -f
```

关键配置：

- `DATA_DIR=/app/data` 由 Compose 强制覆盖；
- `./data:/app/data` 持久化；
- `.env` 只读挂载到 `/app/.env`；
- `tiers.yaml` 只读挂载；
- Linux 通过 `host.docker.internal:host-gateway` 访问宿主机服务；
- 默认重启策略 `unless-stopped`。

注意：Compose 的 `env_file: .env` 是必需项，未创建 `.env` 时不能直接启动。

### 4.3 GHCR 镜像

```bash
docker run -d --name tsp \
  -p 3018:3018 \
  -e DATA_DIR=/app/data \
  -v "${PWD}/data:/app/data" \
  --env-file .env \
  ghcr.io/shy3130/tick-stock-panel:latest
```

镜像工作流在 `main` 推送和 `v*` 标签时构建 `linux/amd64`、`linux/arm64`，生成 `latest`、SHA 和 tag 标签。生产环境建议固定版本或 SHA，而不是长期使用 `latest`。

### 4.4 桌面版

- 入口：`backend/app/desktop.py`
- 打包：`packaging/tsp.spec`
- Windows：PyInstaller + Inno Setup
- macOS：PyInstaller + DMG，仅 Apple Silicon
- Linux：PyInstaller + tar.gz，依赖 GTK/WebKit

桌面版默认只监听 `127.0.0.1`，从 3018 起寻找可用端口；使用单实例锁，关闭窗口时停止 Uvicorn。

### 4.5 主要环境变量

| 变量 | 实际作用 | 备注 |
|---|---|---|
| `DATA_DIR` | 用户数据根目录 | Docker 推荐 `/app/data` |
| `HOST` / `PORT` | 服务监听与 Compose 主机映射 | 默认 `0.0.0.0:3018` |
| `TICKFLOW_API_KEY` | TickFlow 初始 Key | UI 保存后由 `secrets.json` 优先覆盖 |
| `AUTH_PASSWORD` | 首次初始化访问密码 | 至少 6 位，仅未设密码时生效 |
| `AI_PROVIDER` | AI 适配器 | 实际支持 `openai_compat`、`openai`、`codex_cli` |
| `AI_PROTOCOL` | `chat_completions` 或 `responses` | Codex CLI 不使用该协议 |
| `AI_BASE_URL` / `AI_API_KEY` / `AI_MODEL` | OpenAI 兼容服务配置 | UI 保存到 `secrets.json` |
| `AI_CODEX_COMMAND` | Codex CLI 可执行命令 | 桌面/Docker 可复用登录态 |
| `CORS_ALLOW_ORIGINS` | 跨域白名单 | 默认空，仅同源 |
| `API_TOKEN_LOCAL_ONLY` | Token 网络门禁 | 默认仅本机/内网 |
| `OPEN_API_RATE_LIMIT_PER_MIN` | 每 Token 每分钟限额 | 默认 120 |
| `BACKEND_EXTRAS` | `legacy-cpu` 等可选依赖 | Dev、Docker 构建读取 |
| `POLARS_COLLECT_PERMITS` | Polars collect 并发上限 | 默认 4 |
| `BACKTEST_MATRIX_CACHE_MAX_MB` | 回测矩阵磁盘缓存上限 | 默认 512 MiB |

**文档不一致提醒：** `.env.example` 仍写 `AI_PROVIDER=openai_compat | ollama` 和 `AI_DAILY_TOKEN_BUDGET`，但当前代码没有 Ollama 适配器，也没有读取该预算字段；`Settings.extra="ignore"` 会静默忽略未知配置。应以 `backend/app/services/ai_provider.py` 和设置为准。

### 4.6 数据目录与密钥

| 路径 | 内容 | 敏感性 |
|---|---|---|
| `data/user_data/secrets.json` | AI、数据源、Webhook、SMTP 密钥 | 明文，权限 0600 |
| `data/user_data/auth.json` | 密码哈希、会话 | 敏感，权限 0600 |
| `data/user_data/api_tokens.json` | Token 哈希、scope、吊销状态 | 敏感，权限 0600 |
| `data/user_data/preferences.json` | 用户偏好、能力路由、调度配置 | 非秘密但含个人信息 |
| `data/user_data/watchlist.parquet` | 自选与分组关系 | 用户数据 |
| `data/user_data/monitor_rules/*.json` | 监控规则 | 用户数据 |
| `data/user_data/custom_signals/*.json` | 自定义信号 | 用户定义 |
| `data/strategies/` | 自定义、AI、叠加策略 | 可执行 Python |
| `data/ext_data/` | 扩展表配置与 Parquet | 用户数据 |
| `data/ext_pages/` | 页面插件 | 可执行 JavaScript |
| `data/extensions/` | 外部后端扩展 | 可执行 Python |
| `data/plugins/` | 外部数据源插件 | 可执行 Python |
| `.env` | 启动配置与初始密钥 | 敏感，不提交 Git |

配置优先级通常是：**面板持久化值 > 环境变量/.env > 默认值**。访问密码是特例：`AUTH_PASSWORD` 只在首次设置时生效，之后修改需走 UI。

### 4.7 首次启动流程

1. `main.lifespan` 初始化认证、DataStore、KlineRepository。
2. 创建行情、Enriched、财务、扩展等目录。
3. 播种默认自定义信号；新装策略库保持为空，旧升级用户可补回原内置策略。
4. 加载自定义因子、挖掘/守护任务管理器。
5. 后台刷新 Enriched 缓存。
6. 加载自定义数据源并探测能力。
7. 启动扩展、行情服务、监控引擎、调度器。
8. 创建概念/行业扩展表预设；启用间隔制拉取时可由调度器立即执行一次。
9. 前端首次进入 `/onboarding`，完成声明、欢迎、TickFlow Key 和能力探测。

证据：`backend/app/main.py`、`backend/app/services/ext_presets.py`、`frontend/src/pages/Onboarding.tsx`。

### 4.8 首次数据同步

推荐顺序：

1. 同步个股维表；
2. 同步 A 股日 K；
3. 同步除权因子；
4. 全量计算 Enriched；
5. 按需同步指数、ETF、分钟和财务；
6. 确认 Enriched 覆盖足够暖机窗口；
7. 再运行策略和回测。

分钟同步默认关闭，市场环境自动计算默认关闭，财务自动调度未启动，需要用户按需开启或手动执行。证据：`preferences.get_minute_sync_enabled`、`daily_pipeline.run_now`、`main.py` 财务调度注释。

---

## 5. 核心业务模块分析

### 5.1 模块总览

| 模块 | 用户目标 | 页面/API | 核心逻辑与数据 | 主要关联 |
|---|---|---|---|---|
| 看板 | 快速理解市场状态 | `/`、`/api/overview/market` | 聚合指数、涨跌分布、连板、情绪、板块和监控通知 | 自选、连板、个股详情、监控 |
| 自选 | 管理关注标的并批量观察 | `/watchlist`、`/api/watchlist/*` | Parquet 自选 + 分组 JSON；批量准备行情、增强列和分钟数据 | Provider、Kline、SSE、OCR |
| 策略 | 运行策略、查看候选和评分 | `/screener`、`/api/strategies/*`、`/api/screener/*` | 策略注册表 + override + Enriched + 信号/因子物化 | 回测、监控、模拟盘、因子 |
| 回测 | 验证历史交易与参数稳定性 | `/backtest`、`/api/backtest/*` | 信号生成与成交模拟分离；worker 进程执行 | 策略、Tivelo、市场规则、证据报告 |
| 因子 | 研究因子有效性和组合 | `/factors`、`/api/factors/*` | DSL/Python 表达式、版本状态、IC/分层/多空、组合与挖掘 | 信号、策略、回测归因 |
| 信号库 | 管理可复用条件信号 | `/signals`、`/api/custom-signals/*` | JSON 定义编译为 `csg_*` 列，支持日线/盘中 | 策略触发器、监控、因子条件 |
| 个股分析 | 理解单只股票与关键价位 | `/stock-analysis`、`/api/stock-analysis/*` | K 线、财务、模拟持仓、点位与 AI 报告 | Kline、财务、监控、AI |
| 市场/板块分析 | 观察周期、主线与轮动 | `/regime`、`/concept-analysis`、`/industry-analysis`、`/api/regime/*`、`/api/sector-rotation` | 市场聚合、连板主线、RPS、板块矩阵、分钟轮动 | Enriched、扩展表、指数、AI 复盘 |
| 连板/异动 | 捕捉极端行情与竞价异动 | `/limit-ladder`、`/abnormal` | 连板递推、封单、五档修正、偏离和边缘触发 | 实时行情、DepthService、监控 |
| 财务分析 | 查看报表与历史股本 | `/financials`、`/api/financials/*` | 五张财务表、公告日门控、AI 财务报告 | Enriched 换手率、回测基本面因子 |
| 监控中心 | 管理规则并追踪触发 | `/monitor`、`/api/monitor-rules/*` | 统一规则引擎、冷却、策略池状态、通知 | QuoteService、SSE、Webhook、模拟盘 |
| AI 复盘 | 生成盘后市场总结 | `/review`、`/api/market-recap/*` | 聚合市场上下文，流式调用模型，归档和推送 | 数据源、通知、AI Provider |
| 数据管理 | 同步、修复、重算和清除 | `/data`、`/api/data/*`、`/api/pipeline/*` | 任务化管道、完整性自检、受控删除、缓存刷新 | 所有下游模块 |
| 设置与备份 | 配置系统并迁移用户数据 | `/settings` | 数据源、AI、监控、页面、Token、定义、导入备份 | 全系统 |
| 模拟盘 | 用真实行情向前验证策略 | `/paper`、`/api/paper/*` | 虚拟账户、T+1、费用、订单、持仓、每日结算 | 策略、监控、回测参数 |

### 5.2 看板

- 页面：`frontend/src/pages/Dashboard.tsx`。
- API：`GET /api/overview/market`。
- 核心实现：`backend/app/services/market_overview_builder.py::build_market_overview`。
- 数据：指数报价、市场快照、Enriched、连板、情绪、概念/行业扩展表、告警。
- 特点：不是单表查询，而是聚合读模型；实时行情更新后通过 SSE 失效对应 Query。
- 关联：点击股票进入公共 `StockPreviewHost`，点击板块进入成分股弹窗。

### 5.3 自选

- 页面：`frontend/src/pages/Watchlist.tsx`。
- API：`/api/watchlist`、`/batch`、`/prepare`、`/groups`、`/import-image`、`/import-csv`。
- 存储：`data/user_data/watchlist.parquet` 与 `watchlist_groups.json`。
- 核心：`backend/app/services/watchlist.py`；OCR 在 `services/watchlist_ocr/`。
- 数据：标的维表、日 K/分钟、实时报价、扩展字段、用户列配置。
- 性能：批量准备、共享 Query、分钟增量合并、SSE 节流，避免每股独立请求。

### 5.4 策略模块的完整生命周期

#### 阶段 1：定义与创建

策略来源：

- `data/strategies/custom/`
- `data/strategies/ai/`
- `data/strategies/composite/`
- `backend/app/strategy/research/` 中的研究模板

创建方式：

- 手工 Python；
- AI 两步生成：`POST /api/strategies/build` 或 `/build/stream`；
- 因子库生成矩阵策略；
- 叠加策略：`POST /api/strategies/composite/save`；
- 资源包导入。

保存核心在 `backend/app/api/strategy.py::_save_strategy_code`：执行 AST 安全校验、META 解析、文件写入、`StrategyEngine.reload()` 和加载结果核对，失败回滚。AI 新策略通常是 `research_only` 草稿，需显式发布。

#### 阶段 2：注册与参数

`backend/app/strategy/engine.py::StrategyEngine`：

- `_load_all` 扫描策略目录；
- `reload` 原子热重载；
- `resolve_params` 合并 META 默认值、override 和本次请求；
- `required_history_bars` 计算暖机窗口；
- `validate_context` 校验资产类型和周期；
- `run` 执行基础过滤、策略过滤、叠加条件、评分和排序。

策略参数覆盖保存在 `strategy_config` 对应文件；监控、回测、模拟盘都需消费同一有效参数来源。

#### 阶段 3：运行与候选

API：

- 单策略：`POST /api/strategies/run`
- 批量：`POST /api/strategies/run-all`
- 缓存摘要：`GET /api/screener/cached-summary`
- 缓存明细：`GET /api/screener/cached-result/{strategy_id}`

`ScreenerService.build_strategy_context` 装配当前 Enriched、历史窗口、市场数据和分钟数据；`StrategyEngine.run` 返回 `StrategyResult`。

#### 阶段 4：监控

策略监控已统一到 `MonitorRuleEngine`，旧的独立 start/stop 路由被移除。规则保存在 `data/user_data/monitor_rules/*.json`，支持：

- 策略结果进入/退出池；
- 买卖信号；
- 评分区间；
- 股票/ETF/全部范围；
- 规则持久化到 `monitor_rules/*.json`；冷却、策略池和信号去重状态主要在内存，重启后重新建立。

实时结果可由 `/api/screener/cached` 直接读取，避免页面重复计算。

#### 阶段 5：回测

`POST /api/backtest/strategy/run` 将配置编码为 worker 任务，`backend/app/backtest/worker.py::run_worker_task` 使用 `spawn` 子进程运行 `StrategyBacktestService.run_with_evidence`。

关键分离：

- 信号生成：策略与特征管线；
- 成交模拟：`tivelo_backtest.legacy.simulator.LegacySimulator`；
- 统计与证据：净值、回撤、交易、数据/策略指纹。

#### 阶段 6：优化与样本外

- 参数优化：`StrategyOptimizer`
- 稳健优化：`RobustOptimizeService`
- Walk-Forward：`WalkForwardService`
- 挖掘/守护：`MiningJobManager` + worker

它们共享矩阵和重任务额度，避免全市场任务并发占用双份内存。

#### 阶段 7：发布与模拟盘

- AI 草稿发布：`POST /api/strategies/{id}/publish`
- 模拟盘绑定：`/api/custom/paper-execution`
- 绑定即评估：`backend/app/strategy/paper_watch.py`
- 合成规则只喂模拟盘，不进入普通告警 SSE/Webhook。

### 5.5 因子、信号、策略、回测的联动

```mermaid
flowchart LR
    F[因子 DSL/Python/组合因子] -->|条件信号| S[csg_* 自定义信号]
    F -->|一键生成| ST[custom_factor_* 排名策略]
    S -->|触发器| ST
    ST -->|运行| R[候选与评分]
    R -->|历史重放| B[回测/优化/WFO]
    R -->|实时评估| M[监控]
    R -->|绑定| P[模拟盘]
    B -->|因子归因| F
```

具体桥接：

- 因子 → 信号：`AddFactorSignalDialog` 生成条件信号。
- 因子 → 策略：`GenerateFactorStrategyDialog` 生成 `matrix_native` 单因子排名策略。
- 信号 → 策略：`entry_signals` / `exit_signals` 引用 `signal_*` 或 `csg_*`。
- 策略 → 回测：统一策略定义和参数。
- 回测 → 因子：`_factor_attribution_summary` 对比盈利/亏损单入场日因子均值。

### 5.6 监控与通知

- 统一入口：`QuoteService._evaluate_monitors`。
- 规则引擎：`MonitorRuleEngine.evaluate`、`evaluate_sectors`、`evaluate_abnormal`、`evaluate_date_rules`。
- 告警落盘：`backend/app/services/alert_store.py`。
- 浏览器：`/api/intraday/stream`。
- 外部渠道：飞书、企业微信 Webhook、企业微信智能机器人、通用 Webhook、SMTP 邮件、系统通知、声效和语音。
- Webhook 使用独立线程池，避免阻塞行情轮询；冷却主要在规则引擎完成。

《操作说明书.md》未完整列出通用 Webhook 和 SMTP 邮件，代码中均已实现。

### 5.7 模拟盘

- 核心：`backend/app/strategy/paper.py`。
- 页面：`frontend/src/custom/paper/`。
- 策略执行扩展：`backend/app/custom/paper_execution/`。
- 数据：账户、订单、成交、持仓、净值、快照和绑定状态。
- 边界：不接券商；只模拟真实行情价格；日线策略通常收盘确认、次日开盘成交。
- 已知差异：最低佣金 5 元、实时快照无法模拟两次轮询之间的所有风控成交、历史回测期末强平逻辑不同。

---

## 6. 数据模型与数据流

### 6.1 核心数据实体

| 数据 | 存储 | 概念与用途 |
|---|---|---|
| 个股维表 | `data/instruments/instruments.parquet` | 代码、名称、交易所、股本、涨跌停等基础属性 |
| ETF/指数维表 | `instruments_etf/`、`instruments_index/` | 独立资产类型，避免按代码猜测 |
| 日 K | `kline_daily/date=YYYY-MM-DD/` | 原始未复权 OHLCV，按交易日分区 |
| ETF/指数日 K | `kline_etf_daily/`、`kline_index_daily/` | 物理分离，指数不复权，ETF 可复权 |
| 除权因子 | `adj_factor/all.parquet`、`adj_factor_etf/all.parquet` | 除权事件与累计复权计算 |
| 分钟 K | `kline_minute/date=.../`、`kline_etf_minute/` | 北京墙钟 naive datetime，按日分区 |
| Enriched | `kline_daily_enriched/date=.../` | 前复权基础窄表 + 递推状态 |
| 五档 | `depth5/` | 封单、盘口修正和深度服务 |
| 财务 | `financials/{metrics,income,balance_sheet,cash_flow,shares}/` | 报表、指标、历史股本 |
| 扩展数据 | `ext_data/<id>/config.json` + 日期 Parquet | 用户字段、Snapshot 或 timeseries |
| 策略结果 | `screener_results/` 与内存缓存 | 历史结果、摘要与实时回显 |
| 回测证据 | `backtest_runs/<run_id>.json` | 数据、策略、参数指纹与未来数据抽查 |
| 任务状态 | `job_store/`、挖掘 run store、`research/engine/` | 持久任务、取消、恢复和归档 |
| 用户配置 | `user_data/*.json` | 偏好、规则、信号、会话、Token |

### 6.2 Enriched 的精确定义

`backend/app/indicators/pipeline.py::ENRICHED_STORAGE_COLS` 共 14 列：

```text
symbol, date,
open, high, low, close,
volume, amount,
raw_close, raw_high, raw_low,
turnover_rate,
consecutive_limit_ups, consecutive_limit_downs,
quote_ts
```

其中：

- `open/high/low/close`：前复权价；
- `raw_close/raw_high/raw_low`：未复权原价；
- `turnover_rate`：百分数值，例如 `5` 表示 5%；
- `consecutive_limit_*`：需要历史递推的连板/连跌状态；
- `quote_ts`：用于识别盘中快照、收盘定版和跨日完整性。

MA、EMA、MACD、KDJ、RSI、BOLL、动量、`change_pct`、`limit_up_price`、`signal_*`、`csg_*` 等通常在读取时计算或注入，不是全部持久化列。

### 6.3 数据同步、清洗、计算与展示

1. **同步**：Provider 返回厂商数据。
2. **标准化**：统一代码后缀、日期、价格、成交量单位、百分比单位、分钟时区。
3. **完整性检查**：检查分区缺失、盘中快照、空文件、字段和价格异常。
4. **持久化**：按交易日写入 Parquet，优先临时文件 + 原子替换。
5. **复权与指标**：应用除权因子，计算前复权价、换手率、连板和基础增强列。
6. **运行时计算**：策略、回测、页面按需计算指标、信号和因子。
7. **查询**：Polars/DuckDB 扫描 Parquet 或读取内存缓存。
8. **展示**：FastAPI JSON → TanStack Query → 图表/表格。
9. **失效**：写入后刷新视图、缓存、generation、SSE 和前端 Query。

### 6.4 单位、价格与时间契约

| 字段 | 契约 |
|---|---|
| 实时 `change_pct` | 小数制，`0.0366` = 3.66% |
| Enriched `turnover_rate` | 百分数值，`5` = 5% |
| 成交量 | 手，1 手 = 100 股 |
| 成交额 | 人民币元 |
| 日 K Provider 输出 | 未复权原价 |
| Enriched OHLC | 前复权 |
| 回测成交与涨跌停判断 | 原价口径 |
| 分钟 `datetime` | 北京墙钟 naive，不带 UTC |
| 业务日期 | 交易日，不使用自然日替代 |

财务因子还使用公告日门控：`backend/app/backtest/fundamentals.py` 保守地在**严格晚于公告日**的交易日生效；历史股本使用公告日不晚于目标交易日的记录，缺失时回退最新维表股本。

### 6.5 数据权限、能力检测与回退

能力矩阵的单一权威是：

- 注册表：`backend/app/data_providers/capabilities.py::CAPABILITY_REGISTRY`
- API：`GET /api/settings/capability-matrix`
- 路由偏好：`preferences.get_*_provider`
- Provider 声明：`config.datasets`

七项独立能力：

```text
daily / adj_factor / realtime / minute / depth5 / financial / full_minute
```

实际回退语义：

- 非法或已卸载的源偏好会回退 TickFlow 并告警；
- 日 K、除权等部分同步路径在能力缺失时可回退 TickFlow；
- 自定义分钟源失败或未声明 `minute` 时 fail-closed，不静默跨源；
- 五档独立路由，失败不跨源；
- 实时源未提供某标的时保留旧有效数据并显示过期状态，不把历史日 K 冒充实时；
- 指数实时是固定产品契约，不完全走通用路由矩阵。

因此“安装插件后自动接管一切”是错误的；安装、配置 Key、试拉、选择能力是分开的步骤。

### 6.6 数据缺失与一致性机制

- `DailyIntegrityError` → HTTP 409；
- `CapabilityDenied` → HTTP 403；
- `ProviderRequestError` → HTTP 502；
- 重任务繁忙 → HTTP 503 + `Retry-After`；
- Enriched 发布使用 generation 和原子发布，读后校验版本；
- 回测矩阵缓存键包含资产、generation、标的、日期和列；
- 前端 SSE 按数据种类精确失效 Query；
- 证据报告记录实际读取的数据内容，不把“当前配置的数据源”冒充历史来源。

---

## 7. 后端设计

### 7.1 启动入口与生命周期

`backend/app/main.py::_application_lifespan` 是整个后端的事实装配入口，主要阶段：

1. 认证初始化；
2. DataStore/KlineRepository；
3. 信号播种、因子注册；
4. 挖掘与守护管理器；
5. Enriched 后台预热；
6. 数据源加载和能力探测；
7. 扩展启动；
8. QuoteService、DepthService、监控引擎；
9. APScheduler；
10. 扩展数据拉取调度；
11. 财务调度器；
12. Watchdog；
13. StrategyEngine；
14. EngineJobManager；
15. shutdown 清理。

`app.state` 是事实上的服务定位器，核心对象包括 `repo`、`quote_service`、`monitor_engine`、`strategy_engine`、`scheduler`、`pull_scheduler`、`engine_job_manager`。

### 7.2 API 层

API 模块按业务域拆分，例如：

- `kline.py`：行情与图表数据；
- `screener.py`：策略运行与缓存；
- `strategy.py`：策略定义、源码、配置和发布；
- `backtest.py`：回测、优化、证据；
- `factors.py` / `signals.py`：研究定义；
- `monitor_rules.py`：监控；
- `data.py` / `pipeline.py`：数据治理；
- `settings.py`：配置、数据源、Token；
- `ext_data.py` / `ext_pages.py`：扩展数据与页面。

错误映射集中在 `main.py`，统一处理能力、完整性、Provider 和繁忙错误。

### 7.3 服务层与任务

| 服务 | 职责 |
|---|---|
| `ScreenerService` | 策略上下文、历史窗口、SQL 筛选 |
| `QuoteService` | 实时行情、当日落盘、监控评估、通知 |
| `DepthService` | 五档采集、封单和修正 |
| `kline_sync.py` | 日 K、除权、分钟同步 |
| `daily_pipeline.py` | 盘后编排 |
| `pipeline_jobs.py` | 任务状态、取消、超时、恢复 |
| `mining_manager.py` | 挖掘/守护任务编排 |
| `engine_jobs/manager.py` | 独立引擎研究任务 |
| `ext_pull.py` | 扩展数据定时拉取 |
| `market_recap.py` | AI 复盘上下文与生成 |
| `stock_analyzer.py` | 个股分析上下文 |
| `config_backup.py` / `resource_bundle.py` | 导入、导出、依赖闭包 |

### 7.4 Worker 与并发

- 回测、优化、Walk-Forward、挖掘、守护使用 `multiprocessing.spawn`。
- `backtest/worker.py` 在子进程内重新加载 DataStore、因子注册表和策略引擎。
- Worker 记录峰值 RSS、序列化大小和耗时；RSS 上限默认 6 GiB，可配置。
- `shared_heavy_job_limiter` 防止重任务并发。
- `strategy_run_queue` 控制策略批次的复用、排队和取消。
- Polars collect 并发独立限流，Watchdog 在僵死时退出交由 supervisor 重启。

### 7.5 持久化方式

| 方式 | 用途 | 特点 |
|---|---|---|
| Parquet | 行情、Enriched、扩展、自选 | 主要持久化格式，按日期/表分区 |
| DuckDB 内存库 | SQL 查询与 Parquet 视图 | 不创建核心业务 `.db` 文件 |
| JSON | 偏好、密钥、规则、定义、报告 | 原子写入、mtime 缓存、部分文件加锁 |
| Python 文件 | 策略、仓位策略、后端扩展 | 可执行，需要 AST 校验与信任边界 |
| SQLite | 锁、任务索引、扩展管理、桌面引擎组合 | 不是行情主存储 |
| 内存缓存 | Enriched、历史窗口、矩阵、实时快照 | 提升性能，也是一致性风险来源 |

### 7.6 后端扩展

- 源码扩展：`backend/app/custom/<module>.py`
- 加载：`app/extensions/loader.py`
- 注册：`BackendExtensionRegistrar`
- 契约：`app/extensions/contracts.py`
- 外部包：`app/extensions/packages.py`

可注册：

- FastAPI 路由；
- 启动钩子；
- `NotificationFormatter`；
- `ExtCollector`。

不支持替换核心引擎。注册表在启动后冻结，路由冲突或版本不匹配时整包拒绝。

---

## 8. 前端设计

### 8.1 启动与路由

`frontend/src/main.tsx::bootstrap` 的顺序很关键：

1. 回填界面偏好；
2. `initializeFrontendExtensions()` 加载 `src/custom/*/extension.tsx`；
3. 安装 `window.__TSP_EXT__` 能力桥；
4. `loadRuntimePageExtensions()` 加载运行时 Page Pack；
5. 动态导入 `router.tsx`；
6. 冻结扩展注册表并建立最终路由。

核心路由在 `router.tsx`，扩展路由通过 `getFrontendExtensionRoutes()` 合并。`finalizeFrontendExtensions` 检查核心路径冲突、静态路径和导航引用。

### 8.2 页面组织

| 类型 | 位置 | 示例 |
|---|---|---|
| 核心页面 | `frontend/src/pages/` | Dashboard、Watchlist、Screener、Backtest、Factors、Data、Settings |
| 官方源码扩展 | `frontend/src/custom/` | monitor、review、paper、signals、financials、concept-analysis |
| 页面子模块 | `pages/backtest/`、`pages/factors/`、`pages/settings/` | 优化器、因子编辑器、备份、数据源 |
| 共享组件 | `frontend/src/components/` | StockPreview、图表、表格、弹窗、扩展槽 |
| 运行时页面 | `data/ext_pages/` | 用户上传的 ES 模块 |

### 8.3 状态管理

项目没有引入 Redux/Zustand 作为全局主状态，主要使用：

- TanStack Query：服务端状态、缓存、失效、重试；
- React 组件状态：表单和交互；
- 模块级 store：SSE 状态、告警、复盘流、焦点股票；
- localStorage：主题、缩放、通知偏好等界面副本；
- 后端 `preferences.json`：跨设备和端口变化的权威偏好。

`main.tsx` 配置：

- 默认 `staleTime=5s`；
- 关闭窗口焦点自动重取；
- 根据 `Retry-After` 退避；
- Query Cache 持久化，最长 24 小时；
- 401 全局跳登录。

### 8.4 API 交互

- 统一入口：`frontend/src/lib/api.ts`。
- Dev：Vite 将 `/api` 代理到后端。
- 生产：同源，FastAPI 托管前端。
- 默认请求超时 30 秒，计算请求可放宽到 300 秒。
- 请求支持调用方 `AbortSignal`、错误 Toast、`Retry-After`。
- API 类型集中在 `api.ts`，后端契约变化需要同步。

### 8.5 实时更新

`useQuoteStream` 在 Layout 顶层建立唯一 SSE：

- 处理 `quotes_updated`；
- 按页面开关精确失效；
- 自选 Enriched 5 秒节流；
- 策略结果 6 秒节流；
- 焦点股票只拉最新日 K 并合并尾部；
- 处理告警、深度、数据完整性和复盘事件；
- 页面隐藏时停止不必要的回拉；
- 断线指数退避，最高 60 秒。

### 8.6 前端扩展能力

- 9 个受控插槽；
- 静态路由与导航注册；
- 运行时 Page Pack；
- 公共个股详情 `openStockPreview`；
- 动态分析页面；
- 自定义图表指标；
- 扩展错误边界与确定性排序。

页面插件是任意 JavaScript，和登录会话同权；v1 明确不是沙箱。

---

## 9. 扩展与集成机制

### 9.1 扩展机制矩阵

| 机制 | 适用场景 | 生效方式 | 安全边界 |
|---|---|---|---|
| 自定义 HTTP YAML | 标准 REST 数据源 | 保存后重载 | 配置校验，无代码执行 |
| Python Provider | 复杂 SDK/鉴权/分页 | 安装/重载，外部版本重启 | 同进程可信代码 |
| 策略 Python | 自定义选股逻辑 | 保存后热重载 | AST 白名单，不是沙箱 |
| 信号 JSON | 条件信号 | 保存后重编译 | 声明式，受限字段/算子 |
| 因子 DSL/Python | 研究因子 | 保存、版本化、注册 | DSL 较强约束；Python 仍可信 |
| 图表指标 JSON | 日 K/分时绘图 | 保存后计算 | 公式解析，字段白名单 |
| 源码前端扩展 | 随宿主构建的页面/插槽 | 重新构建 | 宿主代码 |
| Page Pack | 免重建运行时页面 | 刷新生效 | 任意 JS，同会话权限 |
| 后端源码扩展 | 路由、通知、采集器 | 重启 | 可信 Python |
| 外部后端包 | 可分发的后端+页面 | 重启，失败保留旧版 | 同权限，非沙箱 |
| Tivelo 签名扩展 | 专业数据源/价格视图 | 安装、授权、启用 | 签名、版本、设备授权 |

### 9.2 自定义 HTTP 数据源

- 配置位置：`data/data_sources/*.yaml`。
- 支持七类数据集。
- 配置 URL、方法、鉴权、RPM、batch、timeout、response_path、field_map、transforms。
- 分钟支持 `iter_minute` 流式落盘。
- 实时百分比单位应显式声明 `pct_unit`。

核心实现：`backend/app/data_providers/custom/loader.py`、`provider.py`。

### 9.3 Python 数据源插件

- 内置：`backend/app/plugins/fuyao/`、`tdxquant/`。
- 外部：`data/plugins/<name>/versions/<version>/`。
- 清单：根目录 `plugin.yaml`。
- 契约：`get_daily`、`get_adj_factors`、`get_minute`、`get_realtime`、`get_depth_batch`、`get_financials` 等。
- 可选流式接口：`iter_daily`、`iter_minute`。
- Key 先探后存，保存到 `secrets.json`。
- 安装不会自动切换能力路由。

### 9.4 策略、信号、因子与图表指标

- 策略：Python + META，统一由 `StrategyEngine` 加载。
- 信号：JSON 条件定义，编译为 `csg_*` / `csgi_*`。
- 因子：DSL、Python 表达式或组合因子，支持版本和状态机。
- 图表指标：明文公式或 `tick-chart-indicators` v1 JSON，由服务计算绘图结果。
- 资源包：`resource_bundle.py` 统一收集策略、信号、因子依赖闭包。

### 9.5 页面与后端扩展

- Page Pack：单文件 ES 模块，`routes/navigation/slots`，刷新生效。
- 后端包：`extension.yaml` + Python 模块 + 可选前端页面，重启生效。
- 版本目录和状态分离，启动失败保留旧版。
- 更新、回退、卸载均需主程序重启。
- 管理操作只允许面板登录会话，不向 API Token 开放。

### 9.6 MCP Server

架构：

```text
AI 客户端 <-> MCP stdio JSON-RPC <-> tsp-mcp-server <-> HTTP Bearer <-> TSP 网关
```

实现：`mcp-server/src/tsp_mcp_server/server.py`。

- `TSP_BASE`：默认 `http://127.0.0.1:3018`
- `TSP_TOKEN`：工作台 API Token
- `TSP_SCOPES`：只控制暴露哪些工具，真正权限由网关裁决
- 工具包括标的搜索、日 K、指数、市场总览、市场环境、策略、告警、扩展表、写扩展表和回测
- MCP 回测固定使用普通回测默认前复权

### 9.7 Open API

鉴权与授权：

- Bearer Token，明文只在创建时显示一次；
- 服务端只存 SHA-256 哈希；
- scope 共六档：`read:market`、`read:ext`、`write:ext`、`read:analysis`、`run:backtest`、`paper:trade`；
- 管理端点不开放；
- 默认仅本机/内网；
- 默认每 Token 120 次/分钟；
- 401 无效/吊销，403 scope 或网络门禁，429 超限；
- Tier A 契约：`GET /api/openapi.json?tier=a`。

规则表在 `backend/app/services/api_gateway.py::_RULES`，是开放面的单一权威。

### 9.8 浏览器 AI 助手与外部 AI 的区别

| 维度 | 浏览器助手 | MCP/Open API |
|---|---|---|
| 入口 | Ctrl/Cmd+K 面板 | 外部客户端或脚本 |
| 认证 | 登录会话 | API Token |
| AI 配置 | 工作台统一配置 | 客户端自己的模型 |
| 工具执行 | 宿主直接调用服务 | 经开放网关白名单 |
| 写操作 | 动作确认卡，可配置自动批准 | Token scope 控制 |
| 业务范围 | 取数、策略、回测、同步、自选等 | 仅 Tier A 端点 |
| 会话 | 服务端持久化 | 客户端管理 |

助手动作确认在 `backend/app/custom/assistant/actions.py`；超时视为不执行，默认关闭自动批准。

### 9.9 Tivelo 组件的真实边界

- `tivelo-contracts`：v2 公共模型，alpha API。
- `tivelo-data`：独立采集、版本、快照、历史时点查询。
- `tivelo-backtest`：既有 legacy 兼容撮合 + 新严格日线/账户/研究。
- `tivelo-market-cn`：兼容规则 + 显式日历/费用/数量/价格预设。
- `tivelo-extensions`：签名扩展安装、版本和授权。

**普通工作台回测使用 legacy 兼容接口，不等于严格 v2 研究保证。** 严格研究需要匹配快照、策略归档、市场规则和运行环境。

---

## 10. 测试、CI/CD 与发布

### 10.1 测试资产盘点

| 范围 | 静态数量 | 覆盖重点 |
|---|---:|---|
| `backend/tests` | 467 个 `test_*.py` | 策略、回测、数据源、完整性、认证、扩展、缓存、并发 |
| `frontend/src` | 131 个 `*.test.ts/tsx` | 页面状态、图表、Query、扩展、导航、导入、实时逻辑 |
| `packages/*/tests` | 71 个 `test_*.py` | 契约、快照、历史修订、账户、市场规则、CLI |

覆盖较强的区域：

- 回测正确性、T+1、费用、滑点、分钟成交、证据报告；
- 数据完整性、原子写、Windows 文件锁；
- Provider 单位转换、缺能力、空数据、流式分钟；
- 策略安全校验、删除、发布、缓存失效；
- API 网关、Token scope、SSE 票据；
- 扩展包版本、回滚、失败隔离；
- 前端 Page Pack、导航、实时刷新、关键弹窗状态。

### 10.2 相对薄弱区域

- 没有仓库级覆盖率统计或阈值；
- 真实供应商端到端测试不能替代固定样本契约测试；
- 页面视觉、窄屏、无障碍主要依赖手工检查；
- 多用户、多 worker、分布式锁不是当前支持目标；
- 严格市场规则仍依赖真实历史数据和来源验收；
- 部分大型页面缺少完整浏览器 E2E。

### 10.3 CI 工作流

#### `ci.yml`

- Tivelo 包矩阵：Ubuntu Python 3.11/3.12、Windows 3.12、macOS 3.12；
- 构建 contracts/data/backtest；
- 独立验证 data 与 backtest wheel；
- 后端 Ubuntu 全量 `pytest tests -q`；
- 前端 `vitest run` + `pnpm build`；
- Windows 挖掘锁、桌面启动、数据目录与 Enriched 回归。

#### `docker.yml`

- `main`、`v*` 标签或手动触发；
- 从 `frontend/package.json` 同步版本；
- 构建 amd64/arm64 GHCR 镜像；
- 推送 `latest`、SHA、tag。

#### `release.yml`

- 手动触发；
- 校验版本与 `frontend/package.json` 一致；
- 构建五个 Tivelo wheel；
- 各平台构建前端、PyInstaller、安装包；
- 校验 Polars 兼容内核、策略提示词、引擎组合；
- 生成 `latest.json` 更新清单。

#### `dco.yml`

- PR 每个非 merge commit 检查 `Signed-off-by`。

### 10.4 CI 与规范之间的差距

- `CONTRIBUTING.md` 要求 Ruff，但 `ci.yml` 未运行 Ruff；
- 未运行 mypy；
- 安装了 ESLint 脚本，但 CI 未运行前端 lint；
- 未直接运行 `tivelo-market-cn` 和 `tivelo-extensions` 的全部测试；
- `release.yml` 构建全部五个 wheel，但“构建成功”不等于全部包测试通过。

这些是已确认的流程缺口，而不是对代码质量的推断。

### 10.5 本次实际验证

- `python scripts/sync_versions.py --check`：通过，版本一致。
- 未执行测试与构建：当前 PATH 未找到 `uv`，仓库无前后端依赖安装。
- 未启动服务、未访问真实数据源、未执行 Docker。

---

## 11. 关键代码导览

### 11.1 推荐阅读顺序

| 顺序 | 文件 | 阅读目的 |
|---:|---|---|
| 1 | `README.md`、`AGENTS.md`、`CONTRIBUTING.md` | 建立产品范围与开发契约 |
| 2 | `docs/README.md`、`docs/secondary-development.md` | 找到当前文档与扩展边界 |
| 3 | `backend/app/main.py` | 理解所有服务如何装配 |
| 4 | `backend/app/config.py` | 理解路径、环境和运行参数 |
| 5 | `backend/app/tickflow/repository.py` | 理解数据存储、视图和缓存 |
| 6 | `backend/app/indicators/pipeline.py` | 理解 Enriched 和指标管线 |
| 7 | `backend/app/jobs/daily_pipeline.py` | 理解数据同步闭环 |
| 8 | `backend/app/services/kline_sync.py` | 理解 Provider 与落盘边界 |
| 9 | `backend/app/strategy/engine.py` | 理解策略注册、参数和执行 |
| 10 | `backend/app/services/screener.py` | 理解策略上下文与历史窗口 |
| 11 | `backend/app/backtest/strategy.py` | 理解回测特征计划与编排 |
| 12 | `backend/app/backtest/engine.py` | 理解数据加载与撮合适配 |
| 13 | `backend/app/backtest/worker.py` | 理解子进程、取消和资源限制 |
| 14 | `backend/app/services/quote_service.py` | 理解实时、监控和通知 |
| 15 | `backend/app/strategy/monitor.py` | 理解统一规则引擎 |
| 16 | `frontend/src/main.tsx`、`router.tsx` | 理解前端启动与扩展路由 |
| 17 | `frontend/src/lib/api.ts`、`queryKeys.ts` | 理解前后端契约与缓存 |
| 18 | `frontend/src/pages/Screener.tsx` | 理解策略页真实编排 |
| 19 | `frontend/src/custom/monitor/Page.tsx` | 理解官方扩展页面 |
| 20 | `backend/app/services/api_gateway.py`、`mcp-server/.../server.py` | 理解开放集成 |

### 11.2 模块定位表

| 模块 | 后端核心文件 | 前端核心文件 |
|---|---|---|
| 看板 | `services/market_overview_builder.py`、`api/overview.py` | `pages/Dashboard.tsx` |
| 自选 | `services/watchlist.py`、`api/watchlist.py` | `pages/Watchlist.tsx` |
| 策略 | `strategy/engine.py`、`api/strategy.py`、`api/screener.py` | `pages/Screener.tsx` |
| 回测 | `backtest/strategy.py`、`backtest/engine.py`、`backtest/worker.py` | `pages/backtest/StrategyBacktest.tsx` |
| 因子 | `factors/dsl.py`、`factors/store.py`、`api/factors.py` | `pages/factors/` |
| 信号 | `strategy/custom_signals.py`、`api/signals.py` | `custom/signals/` |
| 个股分析 | `services/stock_analyzer.py`、`api/stock_analysis.py` | `custom/stock-analysis/` |
| 市场环境 | `services/regime_builder.py`、`services/market_phase.py` | `custom/market-regime/` |
| 板块轮动 | `services/sector_rotation.py`、`api/sector_rotation.py` | `custom/concept-analysis/`、`industry-analysis/` |
| 监控 | `strategy/monitor.py`、`services/quote_service.py` | `custom/monitor/` |
| AI 复盘 | `services/market_recap.py`、`api/market_recap.py` | `custom/review/` |
| 数据管理 | `jobs/daily_pipeline.py`、`api/data.py`、`api/pipeline.py` | `pages/Data.tsx` |
| 设置备份 | `api/settings.py`、`services/config_backup.py` | `pages/Settings.tsx`、`pages/settings/` |
| 模拟盘 | `strategy/paper.py`、`custom/paper_execution/service.py` | `custom/paper/` |
| 扩展数据 | `services/ext_data.py`、`services/ext_pull.py` | `components/ext-data/` |
| 页面插件 | `services/ext_pages.py`、`extensions/packages.py` | `extensions/runtime.tsx` |

### 11.3 最值得先读的函数与类

- `main._application_lifespan`：系统装配。
- `DataStore._register_views`：DuckDB 与 Parquet 关系。
- `run_pipeline`：Enriched 生成。
- `daily_pipeline.run_now`：盘后业务编排。
- `StrategyEngine.run`：策略执行主链。
- `ScreenerService.build_strategy_context`：策略数据装配。
- `StrategyBacktestService.run_with_evidence`：正式回测与证据。
- `QuoteService._evaluate_monitors`：实时监控总入口。
- `MonitorRuleEngine.evaluate`：规则计算。
- `build_market_overview`：看板聚合。
- `loadRuntimePageExtensions`：运行时页面加载。
- `api_gateway.evaluate`：外部权限裁决。

---

## 12. 项目风险、技术债与改进建议

### 12.1 已确认的问题与偏差

| 级别 | 问题 | 证据 | 影响与建议 |
|---|---|---|---|
| 高 | 分钟策略缺指定日期分区时回退最新分区 | `services/screener.py::_load_minute_history`；`tests/test_minute_strategy.py::test_minute_context_falls_back_to_latest_partition` | 外部按历史 `as_of` 调用 `/api/strategies/run` 时可能读取更新日期数据。建议区分实时模式与历史模式；历史请求 fail-closed，正式回测继续使用覆盖校验 |
| 高 | README 推荐用 `git reset --hard` 解决更新冲突 | README“源码拉取更新冲突处理”；`docs/deployment.md` 又明确警告禁用 | 会丢弃未提交源码修改。建议统一为 stash/备份/merge，不推荐破坏性命令 |
| 中 | 单位推断与贡献规范冲突 | `CONTRIBUTING.md` 禁止启发式换算；`custom/provider.py::_normalize_pct_units` 未声明时按中位数/最大值判断是否 `/100`；`test_custom_pct_units.py` 固化该行为 | 规范与实现不一致。建议明确允许条件或改成强制 `pct_unit`，并补迁移提示 |
| 中 | 部分页面仍直接读取旧 TickFlow capabilities | `frontend/src/pages/settings/Monitoring.tsx` 使用 `useCapabilities()` 判断 `depth5`/`full_minute`；规范要求统一使用能力矩阵 `usable` | 插件路由可用时可能仍被旧能力视角误判。建议逐项审计并迁移到 `useCapabilityMatrix` |
| 中 | CI 未执行 Ruff/mypy/前端 lint | `.github/workflows/ci.yml`；`backend/pyproject.toml` 注释也承认 CI 不跑 Ruff | 静态检查门槛存在但无人值守。建议增加定向或全量 Ruff、前端 lint |
| 中 | 部分 Tivelo 包测试未进入 CI | CI 只独立验证 data/backtest；market-cn/extensions 测试未直接运行 | 市场规则与签名扩展回归依赖人工。建议增加包级测试矩阵 |
| 中 | 文档中的回退规则过度概括 | `docs/plugin-development.md` 称未声明数据集自动回退；`kline_sync._try_custom_minute` 等实际 fail-closed | 使用者可能误以为失败会自动换源。建议按能力列出回退矩阵 |
| 低 | AI 环境模板陈旧 | `.env.example` 保留 Ollama 和 `AI_DAILY_TOKEN_BUDGET`；代码无对应实现 | 配置看似生效实际被忽略。建议更新模板与 configuration 文档 |
| 低 | API Token 注释与实际 scope 数不一致 | `api_tokens.py` 注释“固定五档”，代码 `SCOPES` 为六档，含 `paper:trade` | 文档误导。建议更新注释与契约说明 |
| 低 | 插件文档仍提已删除的自选指数配置 | `docs/plugin-development.md` 的注释与 `CONTRIBUTING.md` 的固定四指数契约不一致 | 维护者可能误以为功能仍存在。建议清理陈旧注释 |
| 低 | AI 状态接口高估工具能力 | `custom/assistant/routes.py::status` 将 `supports_tools` 直接设为 `configured` | 已配置不代表模型/协议支持工具。建议调用 `supports_ai_tools()` 并保留探测失败语义 |

### 12.2 已确认的架构约束与安全边界

1. **单进程共享状态。** 缓存、队列、会话、扩展注册表和实时订阅主要在进程内，不能通过增加 Uvicorn worker 或多容器写同一数据目录扩容。
2. **可信代码不是沙箱。** 策略、Provider、页面插件、后端扩展均可在宿主权限下执行。AST 校验降低误用和常见逃逸风险，但不能证明任意 Python/JS 无副作用。
3. **本地密钥是明文文件。** `secrets.json` 依赖文件权限和磁盘安全；备份若勾选密钥会包含明文。
4. **缓存层多。** Parquet、DuckDB 视图、Enriched 内存缓存、矩阵缓存、策略缓存、前端 Query、SSE 同时存在，任何写路径都要完整失效。
5. **大文件热点明显。** `main.py` 860 行、`api/backtest.py` 1528 行、`api/screener.py` 1403 行、`api/settings.py` 2493 行、`frontend/src/lib/api.ts` 5846 行、`pages/Screener.tsx` 1507 行，后续演进成本高。
6. **普通回测与严格研究保证不同。** legacy 兼容路径保留旧数值和降级语义；严格 v2 路径需要快照、规则、归档和运行环境。
7. **测试多不等于覆盖可量化。** 没有覆盖率阈值，也没有完整 E2E 矩阵。

### 12.3 待进一步验证的疑点

| 疑点 | 代码线索 | 需要验证的方式 |
|---|---|---|
| `secrets_store.save` 的并发读改写可能丢配置 | 不同于 `preferences.save`，`secrets_store.py` 未使用锁 | 并发保存 AI/数据源 Key 的压力测试 |
| 自然日暖机窗口在超长假期可能不足 | `ScreenerService._compute_enriched_full` 使用 `target_date - 150 days`，`_load_enriched_history` 使用自然日估算 | 春节/国庆边界固定样本，核对所需指标是否完整 |
| 统一 DuckDB 视图的来源字段可能误导 | `repository._register_unified_views` 硬编码 `'tickflow' AS source`；当前未发现仓内消费者 | 搜索所有外部 SQL/插件使用，确认是否暴露错误来源 |
| 大型前端页面与 `api.ts` 的类型漂移 | 手工维护大量接口类型 | 增加 OpenAPI 生成或契约一致性测试 |
| 自动概念/行业拉取的启动资源占用 | 首次启用间隔制预设会立即执行，全量约 710 次成分请求 | 无 Key、弱网、首次启动资源与失败恢复测试 |
| Watchdog 误杀与恢复窗口 | 连续失败阈值默认 2，间隔 30 秒 | 高负载、慢盘、Polars 闸竞争场景验证 |
| 动态复权与 legacy 路径的数值一致性 | `BackwardAdjustment`、`dynamic_daily`、Tivelo Pro 扩展 | 同一固定样本对比 qfq/hfq/dynamic 信号与成交 |

### 12.4 改进优先级建议

#### P0：先保证金融语义

1. 修复分钟策略历史日期回退，增加“历史请求不得读取 `as_of` 之后数据”的测试。
2. 统一单位契约：取消隐式推断或明确其合法范围。
3. 建立能力回退矩阵测试，确保每个能力的失败语义可查。

#### P1：降低生命周期风险

1. 将 `main.py` 的服务装配拆成可测试的 bootstrap 模块。
2. 将巨型 API/前端文件按业务域拆分，但不要无意义重构。
3. 给所有写路径列出“持久化 → 缓存 → generation → SSE → Query”失效清单。
4. 增加 secrets 并发写测试与锁保护。
5. 将 Ruff、前端 lint、全部 Tivelo 包测试纳入 CI。

#### P2：提升可维护性与可观测性

1. 用 OpenAPI 生成前端类型或增加契约快照测试。
2. 增加关键路径覆盖率与浏览器 E2E。
3. 完善数据来源、任务阶段、缓存命中和资源指标。
4. 清理 README、`.env.example` 和插件文档中的陈旧描述。

---

## 13. 新手学习路线

### 阶段 0：能启动

目标：独立启动一种形态，理解数据在哪里。

阅读：

1. README 快速开始；
2. `docs/deployment.md`；
3. `.env.example`；
4. `backend/app/config.py`；
5. `docker-compose.yml` 或 `dev.ps1/dev.sh`。

练习：

- 用临时 `DATA_DIR` 启动后端；
- 找到 `/health`、`/docs`、前端页面；
- 找到 `data/user_data/secrets.json`、`preferences.json`、`auth.json`；
- 设置密码并验证登录。

验收：能解释源码、Docker、桌面版分别使用什么数据目录。

### 阶段 1：理解数据闭环

目标：知道页面数字从哪里来。

阅读：

1. `DataStore` 与 `KlineRepository`；
2. `daily_pipeline.run_now`；
3. `kline_sync` 的日 K/除权/分钟入口；
4. `indicators/pipeline.py` 的 `ENRICHED_STORAGE_COLS`；
5. `Data.tsx` 与 `/api/data/status`。

练习：

- 同步少量标的日 K；
- 对比原始日 K 与 Enriched；
- 手动触发一次 Enriched 重算；
- 查看任务状态和日志；
- 故意选择无数据日期，观察页面降级。

验收：能画出“Provider → Parquet → Enriched → API → 页面”的完整链路。

### 阶段 2：读懂策略与回测

目标：理解策略如何从定义变成候选和交易。

阅读：

1. `StrategyEngine`；
2. `ScreenerService.build_strategy_context`；
3. `StrategyBacktestService`；
4. `BacktestEngine`；
5. `backtest/worker.py`；
6. `backtest/evidence.py`。

练习：

- 导入一个最小自定义策略；
- 修改参数并运行；
- 对同一策略做小范围回测；
- 对比策略候选与回测成交；
- 查看 evidence 报告。

验收：能解释信号日、成交日、T+1、费用、涨跌停不可成交和数据暖机。

### 阶段 3：理解实时与扩展

目标：知道监控、通知、插件如何接入。

阅读：

1. `QuoteService._evaluate_monitors`；
2. `MonitorRuleEngine`；
3. `data_providers/capabilities.py`；
4. `custom/provider.py` 与 `custom/loader.py`；
5. `extensions/loader.py`、`extensions/packages.py`；
6. `frontend/src/extensions/runtime.tsx`。

练习：

- 创建一条价格监控规则；
- 配置一个测试 Webhook；
- 用 mock HTTP 源接入一个数据集；
- 安装最小 Page Pack；
- 编写一个只注册路由的后端扩展。

验收：能说明数据源安装、能力路由、页面刷新和后台重启的区别。

### 阶段 4：能开发一个小功能

推荐从小处开始：

1. **新增一个展示字段**：复用扩展数据与自选列，不改核心存储。
2. **新增一个条件信号**：JSON 定义 + 策略触发器 + 测试。
3. **新增一个因子**：DSL 公式 → 试算 → 保存草稿 → 检验 → 生成策略。
4. **新增一个页面插件**：Page Pack + `ctx.api` + 公共个股详情。
5. **新增一个只读 API**：薄路由 + 服务层 + 契约测试。

每个练习都按以下完成标准：

- 先写失败测试；
- 实现最小改动；
- 检查缓存与失效；
- 运行对应后端测试和前端构建；
- 记录未验证的真实供应商或浏览器行为。

### 最终自检问题

能回答以下问题，说明已经真正理解项目：

- 为什么 Enriched 只存 14 列？
- 为什么实时涨跌幅和 Enriched 换手率单位不同？
- 为什么分钟数据不能直接替代实时权限？
- 为什么策略候选与回测成交数量不同？
- 为什么普通回测不等于严格时点研究？
- 为什么页面插件刷新即可，后端扩展却要重启？
- 为什么 MCP 的 `TSP_SCOPES` 不是最终权限？
- 为什么不能通过增加 API worker 来扩容？
- 为什么修改一条数据要考虑多层缓存？
- 哪些代码是可信执行边界，哪些只是声明式配置？

---

## 附录 A：主要 API 前缀速查

| 前缀 | 业务 |
|---|---|
| `/api/watchlist` | 自选、分组、导入 |
| `/api/screener` | 策略运行、缓存、市场快照、连板 |
| `/api/strategies` | 策略定义、源码、配置、发布 |
| `/api/backtest` | 回测、优化、证据 |
| `/api/factors` | 因子管理 |
| `/api/custom-signals` | 信号管理 |
| `/api/monitor-rules` | 监控规则 |
| `/api/overview` | 看板聚合 |
| `/api/regime` | 市场环境与主线 |
| `/api/sector-rotation` | 板块轮动 |
| `/api/stock-analysis` | 个股分析 |
| `/api/financials` | 财务 |
| `/api/market-recap` | AI 复盘 |
| `/api/kline` | 日 K、分钟、标的搜索 |
| `/api/intraday` | 实时状态、订阅、SSE |
| `/api/data` / `/api/pipeline` | 数据治理与任务 |
| `/api/ext-data` / `/api/ext-pages` | 扩展数据与页面 |
| `/api/settings` | 系统配置与能力矩阵 |
| `/api/paper` | 模拟盘 |
| `/api/events` | Open API SSE |
| `/api/engine-jobs` | 独立引擎研究 |

## 附录 B：建议掌握的术语

- **Provider**：把外部数据转换为项目标准数据集的适配器。
- **Capability**：可独立路由的数据能力，如 `minute`、`depth5`。
- **Enriched**：原始行情经过复权、股本和递推状态处理后的基础增强表。
- **Signal**：可复用布尔条件，不包含资金和成交逻辑。
- **Factor**：用于截面比较、评分或研究的数值/表达式。
- **Strategy**：过滤、信号、评分、参数和风控的组合。
- **Backtest**：用历史数据重放信号并模拟成交。
- **Evidence**：回测的数据、策略、参数指纹和时间检查报告。
- **Snapshot**：不可变数据版本引用，用于复现研究。
- **RunLock**：绑定请求、快照、定义、市场和运行环境的归档契约。
- **Page Pack**：运行时可加载的前端页面产物。
- **Tier A**：Open API 稳定开放面，由网关规则表定义。

---

## 结语

这个项目最有价值的设计不是“功能很多”，而是它试图用一套统一的数据与策略契约，把研究、回测、监控和分析连接起来。理解它时应始终抓住三条主线：

1. **数据语义主线**：单位、复权、交易日、公告日、来源能力和缺失处理。
2. **策略生命周期主线**：定义 → 参数 → 运行 → 回测 → 监控 → 模拟盘。
3. **状态一致性主线**：持久化 → 内存缓存 → generation → SSE → 前端 Query。

只要沿这三条主线阅读代码，就能从“会操作页面”进入“能判断一个改动是否正确”的阶段。
