# isaqib23/rag-explorer

⭐ 3 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/isaqib23/rag-explorer) · 个人维护

**面向学习者的传统与 Agentic RAG 对比可视化实验平台**

作者以个人学习研究为目的构建的交互式 RAG 沙盒：同一问题并排运行传统与 Agentic 两条流水线，展示到达模型的片段、触发二次搜索的条件与引用出处，并导出可复现的执行轨迹。内置知识库导入（PDF/Office/网页/SQLite）、检索参数试验（分块、BM25/hybrid、重排）与评测面板（hit rate、MRR、faithfulness 等）。通过 Docker 单命令启动，默认使用 Qwen 2.5 1.5B 与 all-minilm 本地模型，也提供连接宿主机 Ollama 的设置路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 传统与 Agentic RAG 并排运行，逐步追踪检索与引用
- 12 个标注问题的评测面板（hit rate、MRR、precision、recall、faithfulness）
- 本地化运行：默认 Qwen 2.5 1.5B + all-minilm，无需云 API key
- 支持表格查找、查询拆分与代理升级的第三条流水线

## 适用场景

- 学习并可视化 RAG 检索、分块与重排的内部机制
- 在标注问题上对比不同检索配置的评测指标
- 排查为什么带证据的答案仍然拒绝或引用不全

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L2:  An open-source, interactive playground to understand, visualize and benchmark Traditional and Agentic RAG.
> L11: I built RAG Explorer as a personal learning and research project to understand how retrieval-augmented generation w
> L89: The React interface streams comparison events from FastAPI. PostgreSQL persists documents, vectors and experiments.

## 星数曲线

```mermaid
xychart-beta
    title "isaqib23/rag-explorer 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `32e2ff662145` · [字段定义](../../DATASET.md)*
