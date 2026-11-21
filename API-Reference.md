![brand](https://img.shields.io/badge/brand-Agrolane-276B56) ![node](https://img.shields.io/badge/node-Node%20%3E%3D22.5-43853D) ![storage](https://img.shields.io/badge/storage-SQLite-003B57) ![recall](https://img.shields.io/badge/recall-Geo%20%2B%20RRF-4E9C80) ![rank](https://img.shields.io/badge/rank-Explainable-276B56) ![deps](https://img.shields.io/badge/deps-1%20runtime%20dep-brightgreen) ![license](https://img.shields.io/badge/license-MIT-276B56)

> **API Reference** · 接口清单 · [← Home](Home)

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


---

← [Retrieval Method](Retrieval-Method) · [Home](Home) · [Data Model](Data-Model) →
