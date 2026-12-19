# kiyeonjeon21/noetaxis

⭐ 27 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/kiyeonjeon21/noetaxis) · [官网](https://noetaxis.dev) · 个人维护

**本地优先的 AI 数据工作区：先理解数据再回答业务问题**

仓库当前包含两条线：Rust 核心（noetaxis）已合并 Phase 1、PR #31 提供连接与执行，支持对 SQLite/DuckDB/CSV/Parquet/JSON/PostgreSQL 的只读查询与路由预览，但尚无智能层与 agent；功能完整的是其前身 QueryPad 的 TypeScript CLI（原名保留至 Rust 版替换）。QueryPad 对数据文件夹或在线 Postgres/MySQL/SQLite 做画像、外键推断与语义模型构建，写入 .datactx/ 产物；ask 命令以 Anthropic 为主的 agentic 循环执行只读工具并自我纠错、验证结果；mcp 命令将同一组只读工具经 stdio MCP 暴露给编码 agent。全程本地处理，源数据只读。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- inspect 画像文件并推断带置信度的外键关系，产出 schema/relationships/semantic-model 等 .datactx 产物
- ask 以 agentic 循环执行只读工具（list_tables/run_sql 等），带 resolve_terms 词法映射与 query_metric 确定性 SQL 编译
- 查询前验证与自我纠错，拒绝写指令；join 仅限 many-to-one 以防 fan-out
- 内置 eval 套件：确定性引擎评测（无需 API key）与带陷阱数据的 A/B 评测

## 适用场景

- 拿到一批 CSV/Parquet 文件后让 AI 先搞清表结构与关联再提问
- 通过 MCP 让 Claude Code/Cursor 直接以只读方式分析生产数据库
- 对 AI 数据问答系统做带陷阱数据集的回归评测

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L49: QueryPad points an AI at a folder of CSV/Parquet/JSON files (or a live Postgres, MySQL or SQLite database), profile
> L133: `ask` runs an **agentic loop**: grounded in the inferred relationships and the semantic

## 星数曲线

```mermaid
xychart-beta
    title "kiyeonjeon21/noetaxis 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-16 27 → 2026-12-19 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `68bf35baa760` · [字段定义](../../DATASET.md)*
