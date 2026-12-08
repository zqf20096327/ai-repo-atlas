# duliunet/neuron-looper-harness

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/duliunet/neuron-looper-harness) · 个人维护 · 中文 README

**面向 AI 辅助开发的术语门控 agent 技能套件**

由 12 个通用 agent 技能组成的技能族，把一个请求走完规格、测试、实现、评审、提交、回写的开发循环，仅在预设门点要求人确认。核心机制是术语唤醒系统：候选术语由用户收/改/拒/延后决定，收录后成为冻结的 genome 行，规格逐字引用、代码与提交以 Txx 编号指向，term-gate.py（Python 3 标准库）在多个门点校验。项目实例由 initialize 技能生成，通用规则不绑定具体产品或公司。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 术语生命周期：候选→用户裁决→genome 冻结行→规格/代码/提交引用
- term-gate.py 在讨论、构建与评审门点校验术语引用，重定义即失败
- 12 个通用技能覆盖路由、决策、记忆、工程循环、测试经济、多 agent 调度
- initialize 技能在用户仓库内生成不超过 60 行的薄实例，可选用 OpenCode 插件

## 适用场景

- 让 AI 辅助开发全程与人类保持同一套术语口径
- 在规格、代码与提交之间建立可回读的门点检查
- 多 agent 协作时按需派发、交叉校验或辩论
- 通过 GitLab issue 作为任务源驱动开发循环

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: A family of agent skills for a self-driving development loop: turn one request into a landed commit, with grounding
> L21: This repository ships **12 generic skills**. They are not tied to any one product or company. From v71 on, shared r
> L23: neuron-looper-harness is prompt-driven: the skills and checklists are the framework. It ships one checker script (`

## 星数曲线

```mermaid
xychart-beta
    title "duliunet/neuron-looper-harness 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `d4be7aced440` · [字段定义](../../DATASET.md)*
