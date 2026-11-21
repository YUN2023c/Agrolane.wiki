# Quick Start

| 页面 | 内容 |
|---|---|
| [Home](Home) | 项目概览与导航 |
| [Why Agrolane](Why-Agrolane) | 定位与核心特性 |
| [Quick Start](Quick-Start) | 环境、启动、目录结构 |
| [User Guide](User-Guide) | 五步使用教程 |
| [Retrieval Method](Retrieval-Method) | Geo 召回、RRF、可解释排序 |
| [API Reference](API-Reference) | 接口清单 |
| [Data Model](Data-Model) | 表结构 |
| [Data Sources and Risks](Data-Sources-and-Risks) | 数据来源与风险提示 |
| [Deployment and Testing](Deployment-and-Testing) | 部署建议与测试 |
| [FAQ](FAQ) | 常见问题 |
| [Contributing](Contributing) | 贡献指南 |
| [Citation and License](Citation-and-License) | 引用、协议、第三方声明 |
| [Repository Metadata](Repository-Metadata) | 仓库描述、topics、GEO 配置 |

---

| 层 | 选型 | 说明 |
|---|---|---|
| 运行时 | Node.js ≥ 22.5 | `node:sqlite` 自 22.5 起内置，免原生编译 |
| Web 框架 | Express 5.3 | 唯一运行时依赖 |
| 存储 | SQLite（WAL） | 单文件、可备份、支持前缀区间索引扫描 |
| 前端 | 原生 JS / CSS | 无构建，静态资源由 Express 直出 |
| 测试 | Node 内置 `fetch` + 断言脚本 | `npm test` 起独立进程与临时库 |

---

### 环境要求

| 项 | 要求 |
|---|---|
| Node.js | ≥ 22.5（推荐 22 LTS / 24 / 25） |
| npm | ≥ 10 |
| 操作系统 | Windows / macOS / Linux |
| 端口 | 默认 3000，可用 `PORT` 覆盖 |

### 方式一：Windows 一键启动

双击 `start.bat`。脚本会检查 Node、按需 `npm install`、检测端口占用、最小化窗口起服务（日志写 `logs/server.log`）、
轮询 `/api/health` 就绪后自动打开浏览器。脚本为纯 ASCII + CRLF，不含中文，避免 cmd 代码页乱码。

关闭标题为 `Agrolane Server` 的窗口即停服。

### 方式二：命令行

```bash
git clone https://github.com/YUN2023c/Agrolane.git
cd agrolane
npm install     # 仅 express 一个依赖
npm start       # http://localhost:3000
```

### 常用命令

| 命令 | 作用 |
|---|---|
| `npm start` | 启动服务（端口 3000） |
| `npm run dev` | 监听文件变化自动重启 |
| `npm test` | 接口冒烟测试（独立端口 + 临时库，不影响开发数据） |
| `npm run seed` | 清空业务数据并重建基础字典（旧库改名备份，不删除） |
| `PORT=8080 npm start` | 换端口 |

首次启动只建表并灌入基础字典：**17 个区域点位 + 14 个品类**。供方、买方、采购单、撮合与检索记录全部为空。
数据库文件默认 `data/agrolane.db`，可用环境变量 `DB_FILE` 指定其他路径。
从旧版本（Locus）升级时，首次启动会自动把 `data/locus.db` 改名为 `data/agrolane.db`，已有新库则不覆盖。

---

```text
agrolane/
├─ start.bat                  Windows 一键启动（纯 ASCII）
├─ server/
│  ├─ index.js                HTTP 入口：中间件、路由挂载、静态资源、错误出口
│  ├─ db.js                   连接、建表、基础字典写入、设置读写
│  ├─ reference.js            基础字典：区域点位 + 品类（不含业务数据）
│  ├─ geo.js                  geohash 编解码、精度选择、覆盖格、haversine
│  ├─ match.js                三路召回 + RRF + 硬过滤 + 加权排序 + 解释
│  ├─ recommend.js            LBS 推荐流、概览聚合、行情、网格聚合
│  └─ routes/
│     ├─ catalog.js           品类 / 区域 / 枚举 / 算法参数
│     ├─ insights.js          概览、推荐流、行情、网格、埋点
│     ├─ entities.js          供方 / 买方 / 采购单 CRUD、收藏
│     └─ matching.js          执行检索、放宽建议、撮合与检索记录
├─ public/
│  ├─ index.html              应用外壳（侧栏 + 4 个页面 + 抽屉）
│  ├─ styles.css              设计 token 与桌面端布局
│  ├─ app.js                  启动、导航、原点输入
│  └─ js/
│     ├─ core.js              状态、接口层、通用组件
│     ├─ pages.js             四个主页面渲染
│     └─ forms.js             详情、编辑表单、参数面板
├─ scripts/
│  ├─ reset-db.js             重置数据库（旧库改名备份）
│  └─ smoke-test.js           接口冒烟测试（41 项）
├─ docs/
│  ├─ geo-retrieval-and-lbs.md  Geo 召回与 LBS 推荐设计说明
│  └─ github-repo-metadata.md   仓库 description / topics / SEO 清单
├─ data/                      SQLite 数据文件（gitignore）
├─ logs/                      启动日志（gitignore）
├─ Contributing            贡献指南
├─ Citation-and-License     第三方组件与许可证声明
├─ Citation-and-License               引用元数据
└─ Citation-and-License                    MIT
```

| 文件 | 说明 |
|---|---|
| `server/geo.js` | 全部空间计算集中在此，改精度策略只需改这一处 |
| `server/match.js` | 召回、过滤、打分、解释文本 |
| `server/recommend.js` | 推荐流与统计聚合 |
| `public/styles.css` | 设计 token 与基础组件在前，桌面端侧栏布局与响应式规则在末尾 |
| `Retrieval-Method` | 方法论细节与参考来源 |

---
