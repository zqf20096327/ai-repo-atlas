# OnePunchMonk/AgentQuant

⭐ 245 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/OnePunchMonk/AgentQuant) · 个人维护

**量化研究 agent 的可信评测治理框架：验证改进是否真实**

面向提出实验、从证据中学习、自我改进的研究型 AI agent 的可复现评测框架，聚焦量化金融场景。核心机制为「AI 提议、可信代码测试与决策」：代理循环有边界约束，辅助工具只返回证据或选项，不评分策略、不晋升策略、不触碰封存的 holdout 数据；最终测试的守护规则置于 agent 之外。支持从模型内部激活的自然语言叙事构建记忆层，并设有自我改进的晋升门（promotion gate）。代码、测试与 CI 校验的结果文件在本仓库，设计文档、基准运行器与仪表盘位于配套仓库 agentquant-artifacts。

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

- AI 提议 + 可信代码测试决策的分层架构，守护规则在 agent 外部
- 封存 holdout 与晋升门机制约束自我改进
- 基于模型激活叙事的记忆层（NLA memory）
- CI 校验结果文件，配套基准运行器与 Streamlit 仪表盘

## 适用场景

- 评估量化研究 agent 的改进是真实能力提升还是仅尝试更多次数
- 为自主实验型 agent 搭建有治理约束的实验循环
- 研究模型内部激活作为 agent 记忆的可行方式

## 场景标签

`Agent 记忆` `模型评测` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A trustworthy way to find out whether an AI research agent is actually improving, or just trying more things.**
> L22: The AI proposes. Trusted code tests, remembers, and decides. Helper tools can advise, and the rules that guard the 
> L34: Helper tools return evidence or options. They never score a strategy, promote one, or touch the sealed holdout.

## 星数曲线

```mermaid
xychart-beta
    title "OnePunchMonk/AgentQuant 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 220 --> 247
    line [222, 224, 228, 237, 243, 244, 243, 244, 243, 244, 245, 245]
```

2026-11-24 222 → 2026-12-23 245（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `72ab07cb4c3e` · [字段定义](../../DATASET.md)*
