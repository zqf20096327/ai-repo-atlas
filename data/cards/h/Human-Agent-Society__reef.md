# Human-Agent-Society/reef

⭐ 7,621 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Human-Agent-Society/reef) · [官网](https://reefinfra.ai) · 组织维护 · 中文 README

**让 agent 从使用反馈中持续自我改进的训练与服务基础设施**

Reef 将 agent 视为 harness 与模型的组合，提供一条学习闭环：推理时记录每次模型调用及其反馈（测试结果、评分、用户评价），sample 将报告转为训练样本，train 产出新的模型权重或新的 harness（提示词、规则、技能），evaluate 决定新版本是否上线，agent 运行中可切换版本。权重训练需 GPU 栈（Slime+SGLang）或 Tinker；harness 进化只需模型 API、Docker，无 GPU。以 PyPI 包 reef-infra 与源码两种方式分发，recipe 默认在 Docker 容器中按轮次运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 推理-采样-训练-评估四步闭环，记录调用与反馈并训练新版本
- 支持权重训练（Slime/SGLang/Tinker）与仅用模型 API 的 harness 进化（如 GEPA）
- 版本管理与快照：agent 持续运行中切换已评估版本
- 通过 /v1/chat/completions 与 /v1/responses 端点服务请求并返回调用回执

## 适用场景

- 让自家 agent 从真实用户使用反馈中持续改进模型
- 不训练权重、仅靠模型 API 进化 coding agent 的规则与技能
- 搭建测试时训练（test-time training）的科学发现实验

## 场景标签

`提示工程` `编码 Agent` `强化学习` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L14: An AI agent is a harness and a model. Reef encompasses both. It records each model call and the feedback on it, suc
> L20: **Who it is for:** people who build or study agents and want them to improve from their own use. Train weights on
> L107: |Ability|Inference engine (vLLM, SGLang, …)|RL training framework (Slime, veRL, AReaL, …)|**Reef**|

## 星数曲线

```mermaid
xychart-beta
    title "Human-Agent-Society/reef 星数(近 21 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 7548 --> 7629
    line [7611, 7588, 7577, 7572, 7560, 7559, 7554, 7562, 7568, 7567, 7582, 7607, 7610, 7615, 7617, 7614, 7615, 7617, 7623, 7621, 7621]
```

2026-11-28 7,611 → 2026-12-27 7,621（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `ac0ef9d1154f` · [字段定义](../../DATASET.md)*
