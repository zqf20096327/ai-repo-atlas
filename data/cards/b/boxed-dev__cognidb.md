# boxed-dev/cognidb

⭐ 215 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/boxed-dev/cognidb) · 个人维护

**自然语言查数据库的 Python 库：生成受控 SQL 并只读执行**

面向非技术用户的 Python 库，支持对 PostgreSQL、MySQL、SQLite 用自然语言提问。关键机制：模型不直接写 SQL，而是输出 JSON intent，由库对照真实 schema 校验、以绑定参数渲染、SQL guard 解析（仅允许单条 SELECT、拒绝 DDL/文件读取类函数）、应用权限检查后在只读连接上执行，并写审计日志。支持行级权限控制、few-shot 词汇定制、失败自动修复重试；不支持子查询、窗口函数与自连接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型输出 JSON intent 而非 SQL，经 schema 校验与 SQL guard 解析后执行
- 权限模型只向模型暴露用户可读的表与列
- 只读连接、语句超时、行上限与逐问审计日志
- 支持通过 OpenAI 兼容接口接入本地/自托管模型，generator 可替换

## 适用场景

- 让业务人员用英文直接查询公司数据库
- 为应用提供带权限控制的安全自然语言查询接口
- 在不把数据行发给模型的前提下做 NL2SQL

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Ask your database questions in plain language, safely** — a Python library for PostgreSQL, MySQL and SQLite.
> L14: The model never writes SQL. It describes the query as a small JSON *intent*. CogniDB checks that against your real 

## 星数曲线

```mermaid
xychart-beta
    title "boxed-dev/cognidb 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 214 --> 216
    line [215, 215]
```

2026-12-04 215 → 2027-01-02 215（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `168c133e716a` · [字段定义](../../DATASET.md)*
