# xifanz42/nl2sql_agent

⭐ 17 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/xifanz42/nl2sql_agent) · 个人维护 · 中文 README

**面向 PostgreSQL 的自然语言转 SQL 查询 Agent，自托管使用**

面向 PostgreSQL 的自托管查询工具：用户以中英文提问，系统经 RAG 检索领域文档后生成单条只读 SQL，经 sqlglot 校验后在只读事务中执行，并返回结果表与自然语言分析，支持多轮会话澄清。提供 FastAPI 后端、React/TypeScript Web UI 与命令行入口，支持上传 28 种扩展名文档作为知识库。无登录/多租户/权限系统，需部署在 SSO 或反向代理之后；目前假设单 worker 运行。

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

- 自然语言→RAG 检索→SQL 生成→只读执行→结果分析的完整链路
- 仅允许单条只读查询，sqlglot 校验并设只读事务与超时
- 支持 28 种扩展名文档上传构建 RAG 知识库
- 每请求输出 token 用量与成本预估，会话支持 Redis/SQLite fallback

## 适用场景

- 让业务人员用中文或英文直接查询 PostgreSQL 数据库
- 上传内部文档后让系统结合领域知识生成更准确的 SQL
- 内网自托管环境下做数据问答与分析

## 场景标签

`数据分析` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L12: 面向 PostgreSQL 的自然语言查询 Agent：用中文或英文提问，系统检索领域文档、生成一条只读 SQL、执行并返回结果与分析。提供 FastAPI + React/TypeScript Web UI，以及命令行入口。
> L20: |自然语言查询|中文 / 英文问题 → RAG 检索 → SQL 生成 → 只读执行 → 结果分析|

## 星数曲线

```mermaid
xychart-beta
    title "xifanz42/nl2sql_agent 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-01 17 → 2026-12-30 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `48aa9c4613d6` · [字段定义](../../DATASET.md)*
