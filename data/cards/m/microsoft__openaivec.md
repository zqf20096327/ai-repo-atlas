# microsoft/openaivec

⭐ 26 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/microsoft/openaivec) · [官网](https://microsoft.github.io/openaivec/) · 组织维护

**让 pandas/Spark 等 DataFrame 逐行调用 LLM 的批处理库**

openaivec 是一个 Python 库，把 OpenAI Responses API 调用应用到 DataFrame 的多行数据上：提供 pandas/Polars 的 `.ai`/`.aio` 访问器、Spark UDF 构建器、DuckDB UDF 与 Microsoft Fabric 集成，内置自动批处理、并发、输入去重与缓存（BatchCache），支持 Pydantic 结构化输出、嵌入向量 UDF、token 计数和 few-shot 提示工具（FewShotPromptBuilder/improve）。面向数据工程师与分析师做批量文本处理与 ETL。要求 Python 3.11+，需自备 OpenAI/Azure OpenAI 凭据，不包含模型本身。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pandas/Polars 的 .ai/.aio 访问器，自动批处理、去重与缓存
- Spark UDF 与 DuckDB UDF，支持结构化输出与嵌入向量
- 支持 Pydantic response_format 结构化输出与 reasoning 模型参数
- 提供 openaivec-skill Agent Skill 供 Copilot/Claude Code 等调用批量数据处理

## 适用场景

- 对 DataFrame 大批量文本做分类、抽取或总结
- 在 Spark/DuckDB 生产 ETL 管道中批量调用 LLM
- 为表格数据生成嵌入向量并计算相似度
- 让编码助手按 skill 规范对大文件集做批量处理

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: AI text processing for pandas and Spark. Apply one prompt to many rows with automatic batching and caching.
> L58: Vectorized OpenAI batch processing so you handle many inputs per call instead of one-by-one. Batching proxies dedup
> L124: ### pandas integration (recommended)

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/openaivec 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-25 26 → 2026-12-26 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `70c6d7b5a0a9` · [字段定义](../../DATASET.md)*
