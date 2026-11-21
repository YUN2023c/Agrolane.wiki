# Data Sources and Risks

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

> [!IMPORTANT]
> 本项目**不内置、不采集、不转售**任何真实交易数据。所有业务数据由使用者录入，随库保存，不向外发送。

| 数据 | 来源 | 可信度 | 风险 |
|---|---|---|---|
| 区域点位（17 条：信丰县及 10 镇、赣州、南昌、深圳、广州、东莞、长沙） | 人工整理的行政中心近似坐标 | 中 | 仅作检索中心，**不可用于地籍、测绘与补贴申报** |
| 品类字典（14 条：名称、大类、基准价、产季、亩产） | 公开农业资料与经验值整理 | 中低 | 基准价仅作定价起点参考，非实时行情 |
| 供方 / 买方 / 采购单 / 撮合 / 检索记录 | 使用者录入 | 取决于录入 | 库内自洽不代表外部真实 |
| 品类均价、可供量、价格分位 | 由库内报价实时聚合 | 取决于录入量 | 样本不足时数值无统计意义 |
| 距离、运距 | haversine 球面距离 | 高（几何） | **非路网距离**，实际运费与时效应另算 |

合规提示：

- 不包含个人信息；手机号为录入字段，请勿录入无关个人隐私。
- 埋点只记录动作、品类、坐标与时间，不含身份标识。
- 对外提供服务前需自行补充登录鉴权、操作审计与数据出境评估。
- 涉及农产品质量认证（绿色食品 / 有机 / 地理标志 / 出口备案）时，资质以发证机构核验为准。

---
