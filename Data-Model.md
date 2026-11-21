![brand](https://img.shields.io/badge/brand-Agrolane-276B56) ![node](https://img.shields.io/badge/node-Node%20%3E%3D22.5-43853D) ![storage](https://img.shields.io/badge/storage-SQLite-003B57) ![recall](https://img.shields.io/badge/recall-Geo%20%2B%20RRF-4E9C80) ![rank](https://img.shields.io/badge/rank-Explainable-276B56) ![deps](https://img.shields.io/badge/deps-1%20runtime%20dep-brightgreen) ![license](https://img.shields.io/badge/license-MIT-276B56)

> **Data Model** · 表结构 · [← Home](Home)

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


---

← [API Reference](API-Reference) · [Home](Home) · [Data Sources and Risks](Data-Sources-and-Risks) →
