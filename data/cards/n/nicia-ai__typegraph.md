# nicia-ai/typegraph

⭐ 110 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/nicia-ai/typegraph) · [官网](https://typegraph.dev) · 组织维护

**嵌入 SQLite/PostgreSQL 的 TypeScript 知识图谱库**

TypeGraph 是一个 TypeScript 优先的内嵌知识图谱库，在既有 SQLite 或 PostgreSQL 数据库上提供属性图建模与本体支持：用 Zod 定义节点和边，通过类型安全的 fluent API 查询，支持子类/逆关系/互斥等本体语义、递归遍历、pgvector/sqlite-vec/libSQL 向量与全文混合检索，以及双时态历史读取。面向需要图语义但不想引入独立图服务的团队，适用于知识图谱、RAG 上下文建模和可审计的 agent 记忆。作者声明不面向分布式图处理与十亿级规模图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在既有 SQL 数据库内建模属性图，无需独立图服务
- Zod 定义节点/边，编译期类型安全查询与递归遍历
- pgvector、sqlite-vec、libSQL/Turso 向量与全文混合检索
- 双时态（valid-time/recorded-time）历史读取，运行时由 agent 提议的 JSON 扩展 schema

## 适用场景

- 为 RAG 系统建模知识图谱上下文
- 记录可审计的 agent 记忆与决策回放
- 在关系数据库中建模身份/权限等重关系领域
- 从 SQLite 起步后平滑迁移到 PostgreSQL

## 场景标签

`知识图谱` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: TypeScript-first embedded knowledge graph library.
> L37: - Auditable agent memory, decision replay, and bitemporal forensics

## 星数曲线

```mermaid
xychart-beta
    title "nicia-ai/typegraph 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 96 --> 111
    line [97, 98, 101, 102, 104, 105, 107, 108, 110, 110]
```

2026-12-02 97 → 2026-12-31 110（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ae079052dc48` · [字段定义](../../DATASET.md)*
