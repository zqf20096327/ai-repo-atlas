# tteon/seocho

⭐ 59 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/tteon/seocho) · [官网](https://seocho.blog/) · 个人维护

**为 agent 提供基于本体对齐的图记忆中间件（SDK+运行时）**

SEOCHO 是独立的 Python SDK 与运行时，为 agent 提供可共享、可复核的图记忆：用本体命名实体与关系，审阅者可带来源批准某个业务定义，其他 agent 在执行查询前可检查该批准是否仍有效，SQL/Cypher 基于当前数据计算答案。内置离线演示（SQLite 样例数据、三个脚本化 agent 角色）、CLI 项目脚手架、文档索引与 HTTP 运行时部署，当前为 Alpha 状态，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本体定义+审阅批准+证据检查的记忆复核机制
- 批准撤销后下游 agent 的记忆副本失效
- 离线演示无需 API key 或图数据库
- 支持 DozerDB/Neo4j 作为图数据库后端与 HTTP 运行时

## 适用场景

- 多个 agent 共享并复核团队认可的业务指标定义
- 文档事实被更正后让 agent 的旧答案自动失效
- 对文档项目建立可查询的知识图谱并核验答案证据

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: SEOCHO is a standalone Python SDK. An ontology names the entities and
> L141: SEOCHO is **alpha**. DozerDB and the OpenAI Agents SDK are the baseline

## 星数曲线

```mermaid
xychart-beta
    title "tteon/seocho 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-10", "2026-12-20"]
    y-axis "stars" 58 --> 61
    line [60, 59, 59]
```

2026-11-21 60 → 2026-12-20 59（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `b84658c3852f` · [字段定义](../../DATASET.md)*
