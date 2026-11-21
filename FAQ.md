# FAQ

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

<details>
<summary><b>为什么不用 PostGIS？</b></summary>

县域级数据量（万级主体）用 SQLite 的 B-tree 前缀扫描完全够，且免去部署空间数据库的成本。迁移路径写在[算法设计](Retrieval-Method)第 6 节。
</details>

<details>
<summary><b>geohash 会不会漏掉边界上的点？</b></summary>

不会。检索枚举的是**覆盖半径矩形的全部前缀格**，不是用户所在的那一格；`<prefix>` 到 `<prefix>\uffff` 的区间写法保证边界格被包含。
</details>

<details>
<summary><b>为什么检索默认没有结果？</b></summary>

业务表初始为空。先录入供方与采购单；若已有数据仍为 0，看空态提示里的主要拒绝原因（产能/月份/半径/认证），点建议可自动放宽。
</details>

<details>
<summary><b>距离是实际运输距离吗？</b></summary>

不是。用的是 haversine 球面直线距离，只用于召回半径与地域分。真实运距、运费与时效需要另接路径规划服务。
</details>

<details>
<summary><b>可以改成手机端使用吗？</b></summary>

可以。窗口小于 860px 时侧栏自动塌成顶部导航，但表格类页面在窄屏体验一般；需要移动优先建议重做信息架构而不是套响应式。
</details>

<details>
<summary><b>数据存在哪里？会上传吗？</b></summary>

只存在本地 `data/agrolane.db`。没有任何外发请求，不接第三方行情或地图 API。
</details>

<details>
<summary><b>支持多用户同时用吗？</b></summary>

SQLite + WAL 支持少量并发读；当前没有鉴权，不适合直接公网多用户。需要多租户请先补鉴权与行级隔离。
</details>

<details>
<summary><b>为什么权重改了结果变化不大？</b></summary>

权重只影响打分，硬过滤先执行。若候选本身只剩一两家，权重对排序的影响会被分数区间压缩。
</details>

<details>
<summary><b>能导入 Excel 台账吗？</b></summary>

当前没有导入入口，可通过 `POST /api/suppliers`、`/api/buyers`、`/api/demands` 批量写入。导入功能在路线图中。
</details>

<details>
<summary><b>为什么品类均价显示"—"？</b></summary>

该品类还没有任何供方报价。系统不做推测填充，录入报价后自动汇总。
</details>

---
