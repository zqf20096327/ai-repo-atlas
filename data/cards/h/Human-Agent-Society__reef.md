# Human-Agent-Society/reef

⭐ 7,614 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Human-Agent-Society/reef) · [官网](https://reefinfra.ai) · 组织维护 · 中文 README

**让 agent 从使用反馈中持续自我改进的推理与训练基础设施**

Reef 把 agent 视为 harness 与模型的组合，作为基础设施同时覆盖推理与持续学习：推理侧记录每次模型调用及其反馈（测试结果、评分、用户打分），采样环节把报告转化为训练样本，训练环节用 Slime/Tinker 更新权重或用模型 API 进化 harness（提示词、规则、技能），评估环节决定新版本是否上线并保留版本历史，agent 保持在线不中断。面向构建或研究 agent、希望其从使用中改进的开发者。限制：PyPI 发布版不含 recipes 与示例，训练权重需 GPU 栈或 Tinker，2026-11 重构期间部分 recipe 在 main 分支可能失败。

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

- 推理-记录-采样-训练-评估的完整自改进闭环，更新期间服务不中断
- 支持权重训练（Slime/Tinker）与仅用模型 API 的 harness 进化（GEPA 等无 GPU 路径）
- 提供 sft/tttd/gepa/openclawrl 等 10+ 内置算法与 recipe 目录
- 通过 /v1/chat/completions 与 OpenAI Responses API 兼容端点提供推理

## 适用场景

- 让线上 agent 根据用户反馈持续训练改进模型
- 无需 GPU，用模型 API 进化编码 agent 的提示词与技能树
- 对开放性问题做测试时训练（test-time training）式的科学探索
- 为 agent 的模型调用与反馈建立可审计的记录系统

## 场景标签

`强化学习` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Infrastructure for continually self‑improving agents
> L14: An AI agent is a harness and a model. Reef encompasses both. It records each model call and the feedback on it, suc
> L20: **Who it is for:** people who build or study agents and want them to improve from their own use. Train weights on
> L98: |Ability|Inference engine (vLLM, SGLang, …)|RL training framework (Slime, veRL, AReaL, …)|**Reef**|

## 星数曲线

```mermaid
xychart-beta
    title "Human-Agent-Society/reef 星数(近 21 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 7545 --> 7658
    line [7649, 7643, 7636, 7623, 7618, 7611, 7588, 7577, 7572, 7560, 7559, 7554, 7562, 7568, 7567, 7582, 7607, 7610, 7615, 7617, 7614]
```

2026-11-22 7,649 → 2026-12-21 7,614（-35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f3d14a14ed43` · [字段定义](../../DATASET.md)*
