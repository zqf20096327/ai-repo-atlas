# tteon/seocho

⭐ 59 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/tteon/seocho) · [官网](https://seocho.blog/) · 个人维护

**给多 agent 共享图谱记忆的中间件：核验事实与定义的时效**

SEOCHO 是一个独立的 Python SDK 与运行时，用于 agent 间共享经过核验的图谱记忆：用户定义关系模式、审批人与证据来源，agent 在回答前检查图是否同步到所需版本，可回溯某次修订所支持的答案，审批撤回后答案失效。内置本体模块组合（sosa/qudt）、CLI、离线示例与可复现的索引/查询评估流程。状态为 Alpha，基线运行时为 DozerDB 与 OpenAI Agents SDK，Rust 组件可选。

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

- agent 回答前按修订版本检查图同步状态，过期时拒绝作答
- 本体模块组合与校验 CLI（manufacturing/sosa/qudt 等模块）
- 离线示例无需 API key 或数据库即可运行
- 索引/查询实验的保存对比与仪表盘评估

## 适用场景

- 多个 agent 需要基于同一份经审批的知识图谱一致作答
- 记录被更正后，阻止其他 agent 复用旧答案
- 评估索引或模型变更对图谱问答的影响

## 场景标签

`多智能体` `知识图谱` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L15: SEOCHO is a standalone Python SDK. You define the relationships that matter
> L17: A second agent can check whether its graph has caught up before answering.
> L207: |Embed the engine in an agent|Local Python SDK|Ontology, database, model and workspace|

## 星数曲线

```mermaid
xychart-beta
    title "tteon/seocho 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 58 --> 61
    line [60, 59, 59]
```

2026-11-27 60 → 2026-12-26 59（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `401f5c7c25cd` · [字段定义](../../DATASET.md)*
