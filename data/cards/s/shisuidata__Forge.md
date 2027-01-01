# shisuidata/Forge

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/shisuidata/Forge) · 个人维护 · 中文 README

**介于 AI agent 与数据库间的可信数据查询中间层**

Forge 位于上游 agent 与数据库之间，接收 Direct SQL 或受限的 Forge JSON 候选，依次执行 Registry 语义约束、确定性 SQL 编译、只读与范围检查、人工审批、Evidence 与 Audit 流程。提供 Evaluate（非执行评测）、Enforce（Mandate 授权绑定）、Explain API/CLI 与两级 schema 检索器。项目自述处于早期阶段，需人工审批与只读凭证，未达到生产就绪或高可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 受限 Forge JSON 中间表示与确定性 SQL 编译（相同输入产出相同 SQL）
- 只读 SQL、表/列范围、审批哈希、超时与结果行数限制
- 支持 SQLite/PostgreSQL/MySQL 方言的自动兼容性检查
- 可重放基准与回归门禁的 Evaluate API/CLI

## 适用场景

- 为 Text-to-SQL agent 增加查询审批与审计环节
- 在 Registry 语义层统一各团队的指标定义
- 对 AI 生成查询做只读与范围控制后执行

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: Forge sits between an upstream agent and a database. It accepts Direct SQL or constrained Forge JSON candidates, the
> L26: - governed Enforce API/CLI (v2) where an admin-issued, revocable Mandate bounds one agent to a task, datasource, an
> L55: **Forge's core claim**: trustworthy AI data querying requires a constrained, reviewable, auditable middle layer. Be

## 星数曲线

```mermaid
xychart-beta
    title "shisuidata/Forge 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `44139b7831cc` · [字段定义](../../DATASET.md)*
