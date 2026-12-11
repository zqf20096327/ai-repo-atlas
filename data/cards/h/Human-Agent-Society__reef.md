# Human-Agent-Society/reef

⭐ 7,562 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Human-Agent-Society/reef) · [官网](https://reefinfra.ai) · 组织维护 · 中文 README

**持续自我改进 agent 的推理与训练基础设施**

Reef 把 agent 视为 harness 与模型的组合，提供记录-训练-评估-上线的学习循环：推理层记录每次模型调用及其反馈（测试结果、评分、用户评级），采样层将反馈转为训练样本，训练层生成新模型权重或新 harness（提示词/规则/技能），评估层决定哪个版本对外服务并保留全部版本。面向构建或研究 agent 的开发者；权重训练需 GPU 栈（Slime）或 Tinker，harness 进化仅需模型 API。以 PyPI 包 reef-infra 与源码方式提供，artifacts 依赖 git-lfs。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 闭环学习循环：推理记录→采样→训练→评估→上线，版本可持续管理
- 支持权重训练（Slime/Tinker，sft、tttd 等算法）与 harness 进化（GEPA、ACE 等）
- 兼容 OpenAI Responses API 与 /v1/chat/completions 接口，通过 receipt 机制关联调用与反馈
- 训练期间保持服务在线，流量可跨版本拆分

## 适用场景

- 让 agent 从真实用户使用反馈中持续更新模型权重或 harness
- 无 GPU 条件下仅用模型 API 进化编码 agent 的提示词与技能
- 对开放性科研问题做 test-time training 与可度量目标优化

## 场景标签

`强化学习` `提示工程` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L98: |Ability|Inference engine (vLLM, SGLang, …)|RL training framework (Slime, veRL, AReaL, …)|**Reef**|
> L110: Each learning cycle has four steps:
> L117: |**4&nbsp;·&nbsp;Evaluate**|Decide whether the new version serves, and keep every version.|`evaluation/` — candida

## 星数曲线

```mermaid
xychart-beta
    title "Human-Agent-Society/reef 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 7526 --> 7869
    line [7806, 7816, 7820, 7826, 7832, 7838, 7841, 7709, 7661, 7649, 7643, 7636, 7623, 7618, 7611, 7588, 7577, 7572, 7560, 7559, 7554, 7562, 7562]
```

2026-11-12 7,806 → 2026-12-11 7,562（-244）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5c108a301d07` · [字段定义](../../DATASET.md)*
