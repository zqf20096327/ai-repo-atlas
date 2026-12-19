# tteon/seocho

⭐ 59 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/tteon/seocho) · [官网](https://seocho.blog/) · 个人维护

**给 AI agent 提供可检视本体的图谱记忆中间件**

SEOCHO 为 AI agent 提供图谱记忆：用本体（schema.yaml）定义可存储的事实结构，写入 Neo4j/DozerDB 图数据库，并提供证据查询工具，让 agent 在复用记忆前核对答案的支持状态（supported/stale）。提供 Python SDK、HTTP runtime、CLI 与可复现的索引/查询评估流程，支持记忆共享与插件扩展。当前为 alpha 状态，基线运行时依赖 DozerDB 与 OpenAI Agents SDK，Rust 组件可选。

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

- 本体驱动的图谱记忆 schema，关系方向与修订可检视
- 证据查询输出 supported/stale 等支持状态并记录来源
- CLI（seocho new/run）与本地离线示例，无需 API key 即可验证
- 保存运行对比用于评估索引或模型变更

## 适用场景

- 为多 agent 系统提供跨 agent 共享的知识图谱记忆
- 在 agent 复用记忆前核对答案的来源与修订状态
- 索引文档/记录并保持稳定的实体 ID 与关系方向
- 对比不同索引或模型配置下的索引与查询结果

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Graph memory for AI agents, with an ontology you can inspect.**
> L17: SEOCHO gives you a schema for the facts an agent can store, a graph to
> L104: SEOCHO is **alpha**. DozerDB and the OpenAI Agents SDK are the baseline

## 星数曲线

```mermaid
xychart-beta
    title "tteon/seocho 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-10", "2026-12-19"]
    y-axis "stars" 58 --> 61
    line [60, 59, 59]
```

2026-11-20 60 → 2026-12-19 59（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `488e9fdf44fa` · [字段定义](../../DATASET.md)*
