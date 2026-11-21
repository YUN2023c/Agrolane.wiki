# API Reference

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

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/health` | 健康检查与各表条数 |
| GET | `/api/bootstrap` | 品类（含实时均价）、区域、枚举、参数、统计 |
| PATCH | `/api/settings` | 改阈值 / 权重 / 衰减系数 |
| GET | `/api/home` | 概览：指标、预警、品类结构、周边流 |
| GET | `/api/feed` | LBS 推荐流（`kind=demand/supplier/all`） |
| GET | `/api/market/:catId` | 行情：供需缺口、报价区间、分位 |
| GET | `/api/clusters` | geohash 网格聚合 |
| POST | `/api/events` | 行为埋点（view / favorite / detail / match_run / contact） |
| POST | `/api/match` | 执行检索 |
| POST | `/api/match/suggestions` | 累计放宽建议 |
| GET/POST | `/api/matches` | 撮合台账（`state=confirmed` 过滤） |
| GET | `/api/sessions` | 检索记录 |
| GET/POST/PATCH/DELETE | `/api/suppliers` | 供方台账 |
| GET/POST/PATCH/DELETE | `/api/buyers` | 买方台账 |
| GET/POST/PATCH/DELETE | `/api/demands` | 采购单 |
| GET/POST/DELETE | `/api/favorites` | 收藏 |

错误统一返回 `{ "error": "中文说明" }` 与 4xx/5xx 状态码。

---
