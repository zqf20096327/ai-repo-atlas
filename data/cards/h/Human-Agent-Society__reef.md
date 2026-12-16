# Human-Agent-Society/reef

⭐ 7,610 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Human-Agent-Society/reef) · [官网](https://reefinfra.ai) · 组织维护 · 中文 README

**供 agent 开发者持续自我改进模型与 harness 的基础设施**

Reef 将推理服务与持续学习结合为一个基础设施：记录每次模型调用及其反馈（测试结果、评分、用户评价），据此训练新的模型权重或演化 harness（提示、规则、技能），并在 agent 不中断的情况下切换服务版本。学习循环含推理、采样、训练、评估四步；权重训练依赖 Slime/SGLang GPU 栈或 Tinker，harness 演化仅需模型 API 无需 GPU。提供 recipes 体系（sft、tttd、gepa 等算法），支持 OpenAI 兼容 API，从源码或 PyPI 安装。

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

- 记录模型调用与反馈，闭环训练新权重或新 harness
- 服务版本管理与流量切分，更新期间保持在线
- 权重训练支持 Slime/SGLang GPU 栈与 Tinker，harness 演化仅需模型 API
- 内置 sft、tttd、gepa、openclawrl 等训练/演化算法

## 适用场景

- 让部署的 agent 从真实使用反馈中持续改进模型
- 无需 GPU，仅用模型 API 演化 coding agent 的提示与技能
- 科研场景下对开放问题做 test-time training
- 管理多版本模型工件并灰度切换线上流量

## 场景标签

`强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L3:  Infrastructure for continually self‑improving agents
> L14: An AI agent is a harness and a model. Reef encompasses both. It records each model call and the feedback on it, suc
> L98: |Ability|Inference engine (vLLM, SGLang, …)|RL training framework (Slime, veRL, AReaL, …)|**Reef**|

## 星数曲线

```mermaid
xychart-beta
    title "Human-Agent-Society/reef 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 7526 --> 7869
    line [7832, 7838, 7841, 7709, 7661, 7649, 7643, 7636, 7623, 7618, 7611, 7588, 7577, 7572, 7560, 7559, 7554, 7562, 7568, 7567, 7582, 7607]
```

2026-11-17 7,832 → 2026-12-16 7,607（-225）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `23be052be218` · [字段定义](../../DATASET.md)*
