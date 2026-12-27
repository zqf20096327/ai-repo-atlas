# lamenting-hawthorn/SkillLoop

⭐ 10 · Python · Apache-2.0 · 推送 2026-07-15 · [GitHub](https://github.com/lamenting-hawthorn/SkillLoop) · [官网](https://github.com/lamenting-hawthorn/skillloop) · 个人维护

**把 agent 执行轨迹治理为记忆、技能与训练数据的本地工具**

SkillLoop 是面向 AI agent 的本地学习治理层，以 sidecar 形式运行在 agent 运行时旁：读取已完成的执行轨迹（JSONL 或 Hermes state.db），规范化为统一 AgentTrace 模式，做确定性启发式评估，产出记忆与技能提案并经人工审批状态机把关，导出 SFT/DPO 数据集及 TRL/Unsloth/Axolotl 训练配置（不执行训练）。零运行时依赖，需 Python 3.11+，状态全部存于本地 .skillloop/，支持 launchd/systemd 服务安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性本地评估：无需 LLM judge，评分附证据、标签与溯源
- 审查门控提案状态机：pending→approved/rejected→applied，无自动应用
- 导出带分数门控的 SFT/DPO JSONL 与 OKF 开放知识格式包
- 生成 TRL/Unsloth/Axolotl 训练配置，含密钥与 PII 脱敏

## 适用场景

- 为 Hermes 等 agent 运行时沉淀可复用技能与记忆
- 从 agent 轨迹构建有证据来源的微调数据集
- 在不改动全局状态的前提下审计 agent 的执行结果

## 场景标签

`Agent 记忆` `模型评测` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L2:  A governed learning layer for AI agents.
> L24: It runs as a **local sidecar** beside an agent runtime, ingests completed traces, normalizes them, evaluates them, 
> L53: SkillLoop       = evaluates traces and governs learning

## 星数曲线

```mermaid
xychart-beta
    title "lamenting-hawthorn/SkillLoop 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2026-12-27 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b351e20960de` · [字段定义](../../DATASET.md)*
