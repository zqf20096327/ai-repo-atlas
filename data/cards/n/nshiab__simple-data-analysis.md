# nshiab/simple-data-analysis

⭐ 360 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nshiab/simple-data-analysis) · [官网](https://nshiab.github.io/simple-data-analysis/) · 个人维护

**面向数据从业者的 TypeScript 数据分析库，集成 AI 辅助分析**

基于 DuckDB 的 TypeScript 库，在 Node.js 上运行，提供表格分析、地理空间分析、向量相似度搜索、AI 方法（逐行处理、嵌入、RAG、自然语言查询）、Google Sheets 集成与图表绘制。核心包依赖 DuckDB 处理数据加载、过滤、连接与汇总；AI、Google 与图表依赖按需懒加载。AI 能力来自 journalism-ai 库，通过 .env 配置 Gemini API、Vertex AI 或本地 Ollama 模型，LLM 响应与嵌入默认缓存。由 CBC News 计算记者 Nael Shiab 维护。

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

- 基于 DuckDB 的链式 API，操作队列融合以减少数据库往返
- AI 方法支持逐行富集、嵌入、向量相似度、混合搜索与 RAG
- 支持 Gemini API、Vertex AI 与本地 Ollama 三种模型配置
- 内置 Statistics Canada 与 OpenStreetMap 数据源加载并本地缓存

## 适用场景

- 在 JavaScript/TypeScript 中完成数据清洗与统计分析
- 用 LLM 对表格数据做批量分类、抽取与富集
- 对 CSV/GeoJSON 做地理空间连接与制图
- 配置 .env 后用本地 Ollama 模型做嵌入与文本问答

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: SDA is a fast and easy-to-use TypeScript library for tabular, geospatial,
> L33: - **`simple-data-analysis`** (this package) extends the core with additional
> L290: ### AI

## 星数曲线

```mermaid
xychart-beta
    title "nshiab/simple-data-analysis 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-09", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25"]
    y-axis "stars" 358 --> 362
    line [359, 360, 361, 360, 361, 360, 360]
```

2026-11-26 359 → 2026-12-25 360（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `015b0f7b4188` · [字段定义](../../DATASET.md)*
