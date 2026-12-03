# jgravelle/jdatamunch-mcp

⭐ 85 · Python · NOASSERTION · 推送 2026-11-25 · [GitHub](https://github.com/jgravelle/jdatamunch-mcp) · 个人维护

**面向 AI agent 的表格数据 MCP 服务器，节省上下文 token**

一个 MCP 服务器，供编码 agent 和分析师查询 CSV/Excel/Parquet/JSONL 文件而无需把行数据粘贴进上下文。对文件做一次剖析（列、类型、基数、空值率、分布）并本地存储索引；过滤、聚合、连接在服务端执行，仅返回结果，支持 run_sql 与跨数据集 join，共 39 个工具。全部本地运行，无托管服务；默认唯一网络行为是匿名节省计数器，可用环境变量关闭。Excel/Parquet 需可选 extras。非商业用途免费，商业用途需付费许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 39 个 MCP 工具：describe/get_rows/aggregate/run_sql/join 等
- 索引一次后服务端执行过滤与聚合，返回带误差界的抽样统计
- index_repo 可从 GitHub 仓库按 HEAD SHA 增量索引数据文件
- offloadable 注解以三态标签标记可否交给更便宜的模型，默认关闭

## 适用场景

- 让 Claude Code/Cursor 等 agent 探索百万行 CSV 而不撑爆上下文
- 用自然语言对本地数据做过滤、分组计数和跨表 join
- 检查数据质量问题：空值率、基数异常、schema 漂移

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L1: # jDataMunch MCP: Tabular Data Retrieval for AI Agents
> L3: **jDataMunch is an MCP server for coding agents and analysts that answers questions about CSV, Excel, Parquet, and J
> L49: There is no install step. `jdatamunch-mcp` is a stdio MCP server with no CLI subcommands, so nothing needs to land 

## 星数曲线

```mermaid
xychart-beta
    title "jgravelle/jdatamunch-mcp 星数(近 4 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-11-26", "2026-12-03"]
    y-axis "stars" 81 --> 86
    line [82, 83, 85, 85]
```

2026-10-31 82 → 2026-12-03 85（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3a11ec656766` · [字段定义](../../DATASET.md)*
