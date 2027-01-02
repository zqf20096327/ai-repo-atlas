# wvlet/wvlet

⭐ 166 · Scala · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/wvlet/wvlet) · [官网](https://wvlet.org/wvlet/) · 组织维护

**面向 DuckDB/Trino/Snowflake/Hive 的流式查询语言**

Wvlet 是一种 flow 风格的查询语言，查询从表出发按数据流顺序依次通过 where、group by、select 等操作符，弥补 SQL 语法顺序与数据处理语义顺序不一致的问题。同一查询可由 Wvlet 引擎在 JVM、原生二进制、Node.js 或浏览器内进程运行，也可编译为 DuckDB、Trino、Snowflake、Hive 的 SQL。提供交互式 REPL、编译期 schema 校验和模块化查询；附带教 coding agents 语法的 Agent Skill，并通过 llms.txt 提供纯文本文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式语法按数据处理自然顺序书写查询
- 同一查询编译为 DuckDB/Trino/Snowflake/Hive 的 SQL
- 内置列式查询引擎，运行 TPC-H/TPC-DS 查询
- 附带 Agent Skill 与 llms.txt 文档供 AI coding agents 使用

## 适用场景

- 用流式语法编写跨 DuckDB/Trino/Snowflake/Hive 的查询
- 以编译期类型检查在运行前捕获查询错误
- 让 AI coding agents 学习并生成 Wvlet 查询

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Wvlet, pronounced as weave-let, is a flow-style query language with a columnar query engine built in. Queries start 
> L8: - Wvlet for AI Agents: syntax cheat sheet, SQL-to-Wvlet mapping, and common mistakes

## 星数曲线

```mermaid
xychart-beta
    title "wvlet/wvlet 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-22", "2026-12-23", "2026-12-24", "2027-01-02"]
    y-axis "stars" 163 --> 167
    line [164, 165, 164, 165, 166, 166]
```

2026-12-04 164 → 2027-01-02 166（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `10e3439ce61e` · [字段定义](../../DATASET.md)*
