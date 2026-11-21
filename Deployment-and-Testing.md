# Deployment and Testing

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

| 场景 | 建议 |
|---|---|
| 单机自用 | `npm start` 或 `start.bat`，数据在本地 `data/agrolane.db` |
| 内网多人 | 前置 Nginx 反代 + Basic Auth，定期备份 `.db` 文件 |
| 公网服务 | 先补鉴权与审计，再上 HTTPS；建议把 SQLite 换成 Postgres + PostGIS |
| 数据备份 | 停服后复制 `data/agrolane.db`（WAL 模式需一并复制 `-wal`/`-shm`，或执行 `PRAGMA wal_checkpoint`） |

---

```bash
npm test
```

测试会另起进程与临时数据库（空库起，接口现造数据），跑完自动清理，不影响开发库。当前 **41 项断言**：

| 分组 | 覆盖 |
|---|---|
| 空库与字典 | 健康检查、初始为空、14 品类 / 17 区域、无报价时均价为空 |
| 台账录入 | 供方（多品类）、买方、采购单、月份自动补全、均价与可供量实时汇总 |
| 召回与推荐 | 半径收敛、同品类最多 2 条、冷启动标记、行为后画像生效、geohash 聚合 |
| 检索引擎 | 结果结构、五维子分、召回通路、理由与风险、分数区间、漏斗统计 |
| 反向检索 | 为货源找采购单 |
| 零结果 | 放宽建议与累计参数 |
| 台账维护 | 更新、检索、删除级联、删除后均价重算、手工记撮合 |
| 其他 | 收藏、检索记录落库、参数写入 |

前端用无头 Chromium（1440×900）验证过：四页渲染、三类台账新建、检索出结果、记撮合落库、原点切换，控制台无报错。

---
