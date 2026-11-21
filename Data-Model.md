# Data Model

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

| 表 | 作用 | 关键字段 |
|---|---|---|
| `regions` | 区域点位 | `lat`, `lng`, `geohash(7)`, `parent_id` |
| `categories` | 品类字典 | `base_price`, `months`, `varieties`；均价实时汇总 |
| `suppliers` | 供方 | `credit`, `fulfillment`, `private_sales`, `certs`, `geohash` |
| `supplier_cats` | 供方 × 品类 | `supply`, `months`, `grade_a`, `price` |
| `buyers` | 买方 | `type`, `credit`, `pay_days`, `geohash` |
| `buyer_cats` | 买方在采品类 | `(buyer_id, cat_id)` |
| `demands` | 采购单 | `qty`, `price_low/high`, `from/to_date`, `radius`, `status` |
| `matches` | 撮合台账 | `score`, `subs`, `channels`, `state` |
| `search_sessions` | 检索记录 | `criteria`, `result_count`, `top_score` |
| `favorites` | 收藏 | `(entity_type, entity_id)` 唯一 |
| `interactions` | 行为埋点 | `action`, `cat_id`, `created_at` |
| `settings` | 阈值与权重 | `thresholds.*`, `weights.*`, `feed.*` |

索引：`suppliers.geohash`、`buyers.geohash`、`supplier_cats.cat_id`、`supplier_cats.supplier_id`、`demands.cat_id`、`demands.status`、`matches.created_at`。

---
