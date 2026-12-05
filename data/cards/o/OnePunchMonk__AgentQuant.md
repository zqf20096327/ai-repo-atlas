# OnePunchMonk/AgentQuant

⭐ 244 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/OnePunchMonk/AgentQuant) · 个人维护

**量化研究 AI agent 的可复现评测框架：验证是否真在改进**

面向量化金融研究场景的 agent 评测 harness：由 AI 提出实验假设，可信代码负责测试、记忆与决策，治理规则置于 agent 之外，包含受限研究循环、记忆层、advisory sidecar 与晋升门控（promotion gate）。支持将模型激活的自然语言叙述存为记忆，sidecar 只返回证据或选项，不可评分策略或触碰密封的 holdout 数据集。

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

- 治理规则位于 agent 外部的 bounded 研究循环设计
- sidecar 层级结构：只提供证据/选项，不做评分与晋升
- 基于模型内部激活（NLA）的记忆存储机制
- self-improvement 的 promotion gate 门控

## 适用场景

- 验证量化研究 agent 是否产生真实改进而非盲目尝试
- 为金融 AI agent 构建带治理约束的实验流程

## 场景标签

`模型评测` `金融量化` · 领域:评测与运维

## 证据(README 行号)

> L3: **A trustworthy way to find out whether an AI research agent is actually improving, or just trying more things.**
> L9: The AI proposes. Trusted code tests, remembers, and decides. Helper tools can advise, and the rules that guard the f

## 星数曲线

```mermaid
xychart-beta
    title "OnePunchMonk/AgentQuant 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-12", "2026-11-14", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05"]
    y-axis "stars" 216 --> 246
    line [218, 220, 221, 222, 224, 228, 237, 243, 244, 244]
```

2026-11-02 218 → 2026-12-05 244（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `cd945e0a42a9` · [字段定义](../../DATASET.md)*
