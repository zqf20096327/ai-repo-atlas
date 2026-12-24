# Human-Agent-Society/reef

⭐ 7,623 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Human-Agent-Society/reef) · [官网](https://reefinfra.ai) · 组织维护 · 中文 README

**面向 agent 开发者的持续自我改进推理与训练基础设施**

Reef 将 agent 拆为模型与 harness（提示词、规则、技能）两部分，提供推理服务与持续学习的闭环：记录每次模型调用及其反馈（测试结果、评分、用户反馈），将反馈转为训练样本，训练新权重或新 harness，经评估后切换服务版本且服务不中断。学习路径覆盖模型权重训练（需 GPU 栈或 Tinker）、harness 优化（仅需模型 API）与测试时训练。以 PyPI 包与源码形式提供，recipe 在 Docker 容器中分轮运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 推理、采样、训练、评估四步闭环，服务在线时切换版本
- 记录每次模型调用并通过 receipt 关联反馈报告
- 支持 Slime/SGLang GPU 训练栈与 Tinker 训练组件
- harness 优化路径无需 GPU，仅用模型 API 与 Docker

## 适用场景

- 让业务 agent 从用户使用反馈中持续改进
- 在不动权重的情况下迭代优化 coding agent 的规则与技能
- 维护权重与 harness 的版本历史并按需回滚或分流

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3:  Infrastructure for continually self‑improving agents
> L14: An AI agent is a harness and a model. Reef encompasses both. It records each model call and the feedback on it, suc
> L107: |Ability|Inference engine (vLLM, SGLang, …)|RL training framework (Slime, veRL, AReaL, …)|**Reef**|

## 星数曲线

```mermaid
xychart-beta
    title "Human-Agent-Society/reef 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7546 --> 7644
    line [7636, 7623, 7618, 7611, 7588, 7577, 7572, 7560, 7559, 7554, 7562, 7568, 7567, 7582, 7607, 7610, 7615, 7617, 7614, 7615, 7617, 7623]
```

2026-11-25 7,636 → 2026-12-24 7,623（-13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `a88a8f165881` · [字段定义](../../DATASET.md)*
