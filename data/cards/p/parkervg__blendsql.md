# parkervg/blendsql

⭐ 170 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/parkervg/blendsql) · [官网](https://parkervg.github.io/blendsql/) · 个人维护

**在 SQL 查询中混入 LLM 函数的查询语言库**

BlendSQL 是 SQL 的超集，用于问题分解与结构化/非结构化数据的混合问答：在查询中嵌入 LLMQA/LLMMap/LLMJoin 等函数，跨越表格、文本、图像、音频数据源。核心机制为惰性执行——编译回原生 SQL 方言，仅将逻辑必需的数据子集传入模型函数；支持类型约束解码（guidance）、JSON Schema return_type、确定性执行模式与可切换的查询优化项。以 Python 包分发，支持多种 DBMS 与模型提供方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 SQL 查询中嵌入 LLMQA/LLMMap/LLMJoin 函数，混合表格与文本/图像/音频数据
- 基于 guidance 的约束解码与 JSON Schema return_type 类型约束
- 编译到原生 SQL 方言，只拉取逻辑必需数据进入内存
- 支持 SQLite/PostgreSQL/DuckDB/Pandas，异步并行与 LLM 函数磁盘缓存

## 适用场景

- 对数据库中的表格与自由文本文档做混合问答
- 行级分类/信息抽取并以类型约束保证输出格式
- 带图像或音频列的多模态查询
- 需要可复现实验的 LLM 数据任务（确定性执行模式）

## 场景标签

`多模态` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L35: BlendSQL is a *superset of SQL* for problem decomposition and hybrid question-answering with LLMs.
> L66:  - vLLM, OpenAI, Anthropic, Gemini, Ollama

## 星数曲线

```mermaid
xychart-beta
    title "parkervg/blendsql 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-06", "2026-12-23"]
    y-axis "stars" 168 --> 171
    line [169, 170, 170]
```

2026-11-24 169 → 2026-12-23 170（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `134ebf55c783` · [字段定义](../../DATASET.md)*
