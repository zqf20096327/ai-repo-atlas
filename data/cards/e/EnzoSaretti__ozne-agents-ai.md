# EnzoSaretti/ozne-agents-ai

⭐ 3 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/EnzoSaretti/ozne-agents-ai) · 个人维护

**给开发者的 agent 架构设计技能：在 Claude Code 中生成架构建议与评审**

以 Claude Code 技能（SKILL.md）形式交付的 agent 架构方法论：把业务需求转化为含需求、安全控制、评估标准与上线就绪检查的架构建议，并提供 Review Mode 对既有设计按五级架构决策阶梯逐项审计、按严重度输出发现与结论。核心原则是先用满足需求的最简架构。评估含结构测试、行为评测与基准对比（需 Claude 用量）。限制：仅产出建议，不使系统达产；运行时仅经 Claude Code 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五级架构决策阶梯：从确定性自动化到多 agent 系统
- Review Mode 结构化审计现有 agent 设计并按严重度报告
- 评估体系：结构测试、20 例行为评测、有无技能对比基准
- 内容覆盖 MCP/A2A 协议、安全（提示注入、最小权限）与部署拓扑

## 适用场景

- 为新需求判断该用脚本、单次模型调用还是多 agent 系统
- 审查团队已有的 agent 架构是否存在过度工程或安全隐患
- 为 RAG 助手或客服工单分类场景编写评估计划

## 场景标签

 · 领域:AI 工程方法/agent 架构设计

## 证据(README 行号)

> L3: Production-oriented AI agent architecture, from a skill for Claude Code. It helps developers and AI engineers design
> L51: - Tool design and integrations with APIs, databases, MCP servers and knowledge sources.
> L68: Start a new Claude Code session and ask, for example: *"Design an agent architecture for triaging our support ticke

## 星数曲线

```mermaid
xychart-beta
    title "EnzoSaretti/ozne-agents-ai 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dcdf9ec7c001` · [字段定义](../../DATASET.md)*
