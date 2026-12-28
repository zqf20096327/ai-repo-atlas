# tteon/seocho

⭐ 59 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/tteon/seocho) · [官网](https://seocho.blog/) · 个人维护

**为多智能体提供可验证图谱记忆的 Python 中间件**

SEOCHO 是一个独立的 Python SDK 与运行时，用于让多个 agent 共享经过审核的图谱事实与定义：开发者定义关系模式、审批人与证据来源，另一个 agent 在回答前检查图谱是否已同步到所需修订版本，并可重建早期修订支持的答案。提供库内示例（内存态、无需 API key）、CLI、本体模块组合与可复现的索引/查询评测流程；alpha 阶段以 DozerDB 和 OpenAI Agents SDK 为基线运行时，实时运行需配置 provider 与专用图数据库。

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

- 回答前校验图谱同步状态，滞后时暂扣答案
- 可重建某历史修订版本所支持的答案
- 本体模块组合与校验 CLI（manufacturing/sosa/qudt 等）
- 支持已审核 SQL 报告的复用与批准撤销

## 适用场景

- 多个 agent 需要基于同一份已审核事实一致作答
- 知识图谱更新后防止 agent 使用过期信息
- 对比不同索引或模型选择的评测实验

## 场景标签

`多智能体` `知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Graph memory for agents that share verified facts and definitions.**
> L15: SEOCHO is a standalone Python SDK. You define the relationships that matter
> L213: |Embed the engine in an agent|Local Python SDK|Ontology, database, model and workspace|

## 星数曲线

```mermaid
xychart-beta
    title "tteon/seocho 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-10", "2026-12-28"]
    y-axis "stars" 58 --> 61
    line [60, 59, 59]
```

2026-11-29 60 → 2026-12-28 59（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d5b072a6410e` · [字段定义](../../DATASET.md)*
