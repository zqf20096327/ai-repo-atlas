# clyote/clyote

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/clyote/clyote) · [官网](https://clyote.com) · 个人维护

**给开发者用 YAML 声明式 ETL：加载 API/数据库/文件并进行 CDC 与 LLM 富化**

Rust 编写的命令行数据加载工具：从 API、数据库和文件读取数据到自有存储（桶/数仓），支持数据库变更捕获（CDC，实验性），用 SQL transform 生成新表，用模型对行做分类、摘要或转录（enrich，实验性）。整个管道由一个 YAML 文件描述并纳入 Git，单命令一次运行即退出，适配 cron/Kubernetes/Cloud Run 等调度器。内置 MCP 服务器供 AI agent 编写源与管道并查询数据，默认只读，需 --allow-effects 才允许写入与加载。输出为普通 Parquet 文件，交付语义为 at-least-once，去重写模式保留每键一行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制、无自有服务器与数据库，状态存于用户自有存储
- 八个数据源（HTTP API、PostgreSQL、MySQL、SQL Server、BigQuery、DuckDB、文件、Google Sheets），含按名称预置的 API manifest
- MCP 服务器让 AI agent 起草源、写管道、采样并在已加载数据上回答问题
- 失败带错误码，clyote explain 离线解释；OpenTelemetry 输出追踪、指标与日志

## 适用场景

- 把 GitHub/Stripe/Salesforce 等 API 数据定时加载到自己的桶或数仓
- 跟踪数据库的插入、更新、删除并增量同步（CDC）
- 在管道中对行做 SQL 清洗后再用模型分类或摘要
- 通过 MCP 让 AI agent 自然语言代写并运行数据管道

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: Clyote is a command-line tool, written in Rust, that loads data from APIs, databases and files into storage you own
> L29: - **Made for AI agents.** Through its MCP server an agent writes the source, writes the pipeline and answers your q
> L144: Delivery is at-least-once: data and state are committed together, a run that stops resumes from the last commit, a

## 星数曲线

```mermaid
xychart-beta
    title "clyote/clyote 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0eb3c7825979` · [字段定义](../../DATASET.md)*
