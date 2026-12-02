# nshiab/simple-data-analysis

⭐ 360 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/nshiab/simple-data-analysis) · [官网](https://nshiab.github.io/simple-data-analysis/) · 个人维护

**基于 DuckDB 的 TypeScript 数据分析库，含 AI 与地理空间功能**

SDA 是一个运行在 Node.js 上的 TypeScript 库，基于 DuckDB 提供表格分析、地理空间分析、向量相似性搜索与图表/地图生成。拆分为 core 包（数据加载、过滤、连接、汇总）和含 AI 方法、Google Cloud Storage/Sheets 集成与 dataviz 的完整包，AI 功能由 journalism-ai、journalism-google、journalism-dataviz 库支撑。AI 部分支持 Gemini API、Vertex AI 与本地 Ollama 三种配置，提供逐行 LLM 处理、嵌入、RAG 与自然语言查询，LLM 响应和嵌入默认缓存以避免重复调用。作者为 CBC News 计算记者，配套免费的 Code Like a Journalist 课程与项目脚手架工具。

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
- AI 方法：逐行 LLM 处理、嵌入生成、向量相似性、RAG、自然语言查询
- 支持 Gemini API、Vertex AI 与本地 Ollama 三种模型配置
- 提供地理空间操作、终端图表及 Observable Plot 图表/地图输出

## 适用场景

- 在 JavaScript/TypeScript 中完成数据清洗、汇总与地理空间分析
- 用 LLM 对表格数据批量分类、抽取和富化
- 对表格内容生成嵌入并做语义搜索与可视化
- 从 Statistics Canada、OpenStreetMap 等公共数据源直接加载数据

## 场景标签

`数据分析` `语义搜索` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L7: SDA is a fast and easy-to-use TypeScript library for tabular, geospatial,
> L33: - **`simple-data-analysis`** (this package) extends the core with additional
> L34:  features: AI methods (row-by-row processing, embeddings, vector similarity,

## 星数曲线

```mermaid
xychart-beta
    title "nshiab/simple-data-analysis 星数(近 8 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-21", "2026-11-28", "2026-12-02"]
    y-axis "stars" 355 --> 361
    line [356, 357, 356, 358, 360, 359, 360, 360]
```

2026-10-30 356 → 2026-12-02 360（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `9cee150dda91` · [字段定义](../../DATASET.md)*
