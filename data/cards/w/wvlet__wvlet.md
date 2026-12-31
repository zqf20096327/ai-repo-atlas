# wvlet/wvlet

⭐ 166 · Scala · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/wvlet/wvlet) · [官网](https://wvlet.org/wvlet/) · 组织维护

**编译为 SQL 的流式查询语言，供人类与 AI agent 编写**

Wvlet 是一种流式查询语言，内置列式查询引擎：查询从表开始，按数据流顺序经过 where、group by 等操作符。引擎可在 JVM 进程内、原生二进制、Node.js 或浏览器中运行，同一查询也可编译为 DuckDB、Trino、Snowflake 和 Hive 的 SQL。提供交互式 REPL、编译期类型检查、查询模块化复用；通过 llms.txt 与 Agent Skill 向 AI 编码代理提供语法速查、SQL 映射等文档，CI 对每个示例做编译验证。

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

- 流式语法：按数据处理顺序编写查询，可在中途插入测试/调试操作符
- 同一查询编译为 DuckDB、Trino、Snowflake、Hive 的 SQL
- 内置引擎运行全部 22 条 TPC-H 与 99 条 TPC-DS 查询
- 提供 Agent Skill 与 llms.txt 文档，供 AI 编码代理学习其语法与 CLI

## 适用场景

- 以管道式语法描述数据处理管道
- 一套查询跨多个 SQL 引擎运行
- 让 AI 编码代理通过 Agent Skill 学会编写 Wvlet 查询

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Wvlet, pronounced as weave-let, is a flow-style query language with a columnar query engine built in. Queries start 
> L53: Wvlet ships an Agent Skill that teaches coding agents its syntax, SQL mapping, tests, and CLI. CI compiles every ex

## 星数曲线

```mermaid
xychart-beta
    title "wvlet/wvlet 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-31"]
    y-axis "stars" 161 --> 167
    line [162, 163, 164, 165, 164, 165, 166, 166]
```

2026-12-02 162 → 2026-12-31 166（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `fd180a280b3b` · [字段定义](../../DATASET.md)*
