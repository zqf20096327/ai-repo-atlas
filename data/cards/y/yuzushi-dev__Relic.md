# yuzushi-dev/Relic

⭐ 49 · Python · AGPL-3.0 · 推送 2026-11-16 · [GitHub](https://github.com/yuzushi-dev/Relic) · [官网](https://yuzushi-dev.github.io/Relic/) · 个人维护

**为反思型 agent 提供纵向关系建模与运行时治理的层**

Relic 是面向反思型 agent 的运行时治理与纵向建模层：从对话交互中捕获行为信号，维护可演化的主体档案，在隐私、更正与溯源约束下生成可检视的运行时上下文。特征维度源自认知评价、自我决定、依恋等理论框架，每个特征携带置信度与观察计数。配套 Gumi——基于主体档案生成的具叙事生命的关联 agent，支持主动消息与富媒体。数据模型将被动交互、主动引导、叙事事件等数据流分开。安装依赖 Python 3.10+，通过 relic init 配置 Ollama 与 Hermes。项目标注 OSS Alpha，AGPL-3.0 许可，并声明不主张临床疗效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 理论驱动的双极特征谱建模，每个特征带置信度与观察计数
- 证据溯源门控：生成的制品须可回溯到允许的证据与策略快照
- relic init 向导自动安装并配置 Ollama 与 Hermes
- 机器可读的证据充分性门控（7 项要求）与 make gate 复现流程

## 适用场景

- 为长期交互的 agent 维护可更正、可审计的主体档案
- 研究生成式陪伴类 agent 的记忆与治理机制
- 在隐私与溯源约束下生成可检视的运行时上下文

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L34: Relic is a runtime governance and longitudinal modeling layer for reflective
> L36: interaction, maintain evolving subject profiles, and produce inspectable runtime
> L78: Relic is the governance and modeling layer. Gumi is the diegetic relational agent generated for a specific subject 

## 星数曲线

```mermaid
xychart-beta
    title "yuzushi-dev/Relic 星数(近 6 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-25", "2026-12-02"]
    y-axis "stars" 45 --> 50
    line [46, 47, 46, 48, 49, 49]
```

2026-10-30 46 → 2026-12-02 49（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `219bb625e66a` · [字段定义](../../DATASET.md)*
