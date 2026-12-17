# nshiab/simple-data-analysis

⭐ 361 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/nshiab/simple-data-analysis) · [官网](https://nshiab.github.io/simple-data-analysis/) · 个人维护

**基于 DuckDB 的 TypeScript 数据分析库，含 AI 数据增强**

运行于 Node.js 的 TypeScript 数据分析库，底层通过 DuckDB 执行 SQL，支持表格、地理空间、网络图分析与可视化。全量包在核心之上扩展 AI 方法（逐行 LLM 处理、embeddings、向量相似检索、混合搜索、RAG、自然语言查询）、Google Sheets/Cloud Storage 集成与图表功能，AI 依赖按需懒加载。API 语法借鉴 Pandas 与 Tidyverse，转换操作链式排队并合并为单条 DuckDB 语句。面向数据记者与 JS/TS 数据分析用户，另提供面向 AI agent 的项目脚手架与 skill。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DuckDB 底层的表格、地理空间、网络图分析与向量相似检索
- AI 方法：逐行 LLM 处理、embeddings、混合搜索、RAG、自然语言查询
- 支持 Gemini API、Vertex AI 与本地 Ollama 三种模型配置
- 提供 setup-data-project 脚手架与面向 coding agent 的 skill

## 适用场景

- 在 JavaScript/TypeScript 中完成数据清洗、汇总与统计
- 加载 CSV/GeoJSON/StatCan/OpenStreetMap 数据并生成图表和地图
- 用 LLM 批量分类、抽取和 enrich 表格数据
- 对表格文本做 embeddings 语义搜索与 RAG 问答

## 场景标签

`数据分析` `RAG` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L7: SDA is a fast and easy-to-use TypeScript library for tabular, geospatial,
> L33: - **`simple-data-analysis`** (this package) extends the core with additional
> L290: ### AI

## 星数曲线

```mermaid
xychart-beta
    title "nshiab/simple-data-analysis 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-28", "2026-12-09", "2026-12-17"]
    y-axis "stars" 358 --> 362
    line [360, 359, 360, 361, 361]
```

2026-11-18 360 → 2026-12-17 361（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ae3c55395a1e` · [字段定义](../../DATASET.md)*
