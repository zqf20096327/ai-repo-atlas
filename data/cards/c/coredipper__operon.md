# coredipper/operon

⭐ 35 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/coredipper/operon) · [官网](https://pypi.org/project/operon-ai/) · 个人维护

**面向构建可靠 AI agent 系统的 Python 框架**

以 Python 包形式提供的 agent 系统构建框架：核心机制包括可回放证书的 PatternSpec 模式空间、严格/松散实现（Realization）的保障传递与退化量化、双时间轴记忆（BiTemporalMemory）以及五层架构下的组合式运行时（SkillOrganism、Nucleus、VerifierComponent 等）。附带 LangGraph、A2A、DSPy 等框架的证书契约适配层与 ExternalTopology IR。基于 Michael Levin 的结构理论提供应用范畴论形式化，仓库内含 8 篇论文与专论。适用于需要结构化可靠性约束的多 agent 系统开发者。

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

- PatternSpec 类型化接线图 + 可机械回放的 Certificate 义务
- 严格/松散实现的保障传递与退化量化（相关性 ρ、ΔI）
- 双时间轴认知光锥与 append-only 双轴记忆存储
- LangGraph/A2A/AgentFlow/DSPy 证书契约适配与拓扑建议

## 适用场景

- 为多 agent 系统加入结构化验证与证书门控
- 按框架中立的方式在不同 agent 框架间迁移拓扑
- 需要双时间轴记忆重建过去信念状态的系统

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Functorial pattern spaces and verifiable interfaces for reliable AI agent systems**
> L34: |**4. Runtime**|`operon_ai.runtime`|Single composable runtime (`SkillOrganism`, `SkillStage`, `SpecialistSwarm`, `W
> L35: |**5. Adapters**|`operon_ai.adapters`|`ExternalTopology` IR, `CompilerFunctor`, LangGraph & A2A/GasCity/AgentFlow/D

## 星数曲线

```mermaid
xychart-beta
    title "coredipper/operon 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-27 35 → 2026-12-26 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2cbd7224d0a7` · [字段定义](../../DATASET.md)*
