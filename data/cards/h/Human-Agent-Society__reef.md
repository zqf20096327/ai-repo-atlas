# Human-Agent-Society/reef

⭐ 7,617 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Human-Agent-Society/reef) · [官网](https://reefinfra.ai) · 组织维护 · 中文 README

**让 agent 从使用反馈中持续自我改进的推理与训练基础设施**

Reef 把 agent 视为 harness 与模型的组合，以服务形式运行在模型之前：记录每次模型调用及其反馈（测试结果、评分、用户报告），据此训练新的模型权重或演进 harness（提示、规则、技能），并在 agent 持续运行时切换所服务的版本。学习循环含推理、采样、训练、评估四步。权重训练需要 GPU 栈（Slime/SGLang）或 Tinker，harness 演进仅需模型 API。提供 PyPI 包 reef-infra 与源码安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记录模型调用与反馈的 receipt 机制，并将反馈转为训练样本
- 同时支持权重训练（Slime/Tinker）与无 GPU 的 harness 演进
- 版本管理与评估：新版本经评估后上线，保留全部版本历史
- 内置 sft、tttd、gepa、ace 等多种训练/演进算法

## 适用场景

- 让生产环境中的 agent 从用户反馈里持续改进模型或提示
- 在无 GPU 条件下用模型 API 演进编码 agent 的技能与规则
- 搭建从推理到训练再到评估的在线学习闭环

## 场景标签

`强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L14: An AI agent is a harness and a model. Reef encompasses both. It records each model call and the feedback on it, suc
> L98: |Ability|Inference engine (vLLM, SGLang, …)|RL training framework (Slime, veRL, AReaL, …)|**Reef**|

## 星数曲线

```mermaid
xychart-beta
    title "Human-Agent-Society/reef 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 7546 --> 7651
    line [7643, 7636, 7623, 7618, 7611, 7588, 7577, 7572, 7560, 7559, 7554, 7562, 7568, 7567, 7582, 7607, 7610, 7615, 7617, 7614, 7615, 7617]
```

2026-11-24 7,643 → 2026-12-23 7,617（-26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cbdc09e1f22f` · [字段定义](../../DATASET.md)*
