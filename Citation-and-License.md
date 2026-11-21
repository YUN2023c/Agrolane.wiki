![brand](https://img.shields.io/badge/brand-Agrolane-276B56) ![node](https://img.shields.io/badge/node-Node%20%3E%3D22.5-43853D) ![storage](https://img.shields.io/badge/storage-SQLite-003B57) ![recall](https://img.shields.io/badge/recall-Geo%20%2B%20RRF-4E9C80) ![rank](https://img.shields.io/badge/rank-Explainable-276B56) ![deps](https://img.shields.io/badge/deps-1%20runtime%20dep-brightgreen) ![license](https://img.shields.io/badge/license-MIT-276B56)

> **Citation and License** · 引用与协议 · [← Home](Home)

---

学术或文章引用请使用 [Citation-and-License](Citation-and-License)（GitHub 会显示 "Cite this repository"）：

```bibtex
@software{agrolane_2026,
  title        = {Agrolane: A Location-Based Retrieval Workbench for County Agricultural Matching},
  author       = {{Yunchuan}},
  year         = {2026},
  version      = {1.0.0},
  url          = {https://github.com/YUN2023c/Agrolane},
  note         = {Geo retrieval with geohash prefix indexing, RRF multi-channel recall and explainable ranking}
}
```

引用算法部分时请一并引用[算法设计](Retrieval-Method)中列出的公开资料。

---

代码以 **MIT License** 发布，见 [Citation-and-License](Citation-and-License)。

第三方组件（Express 及其传递依赖、Node.js 运行时、SQLite）的许可证与版权声明见 [Citation-and-License](Citation-and-License)。

用于商业项目时请保留版权与许可声明；本项目不提供任何形式的担保。

---

- [Express](https://expressjs.com/) — Web 框架
- [SQLite](https://sqlite.org/) — 嵌入式数据库（Public Domain）
- [Node.js](https://nodejs.org/) — 运行时与内置 `node:sqlite`
- 空间索引与两段式检索思路参考：System Design Sandbox《Geospatial Indexing》、Yelp Nearby Search 系统设计、Real-Time Location-Based Recommendation System 等，出处见[算法设计](Retrieval-Method)第 5 节

---

<p align="center">
  <sub>Agrolane 农道 · 农业撮合检索 · MIT · 数据本地存储，不采集不上传</sub>
</p>


---

← [Contributing](Contributing) · [Home](Home) · [Repository Metadata](Repository-Metadata) →
