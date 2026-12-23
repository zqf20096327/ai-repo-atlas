# Human-Agent-Society/reef

⭐ 7,617 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Human-Agent-Society/reef) · [官网](https://reefinfra.ai) · 组织维护 · 中文 README

**让 agent 从使用反馈中持续自我改进的推理+训练基础设施**

Reef 将 agent 视为 harness 与模型的组合，记录每次模型调用及其反馈（测试结果、评分、用户评级），再据此训练新的模型权重或演化 harness（提示词、规则、技能），并在 agent 不停机的情况下切换服务版本。学习闭环分四步：推理记录、样本生成、训练、评估上线。权重训练用 Slime/SGLang 或 Tinker（需 GPU），harness 演化只需模型 API 无需 GPU。通过 uv 从源码或 PyPI 安装，训练环节运行于 Docker 容器与 GPU 镜像。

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

- 推理-样本-训练-评估四步闭环，版本不停机切换
- 权重训练（Slime/Tinker）与 harness 演化（GEPA/Meta-Harness）双路径
- 通过 OpenAI 兼容 /v1/chat/completions 端点代理模型调用并记录回执
- 内置 sft/tttd/sdpo/gepa/ace 等 10 种训练算法

## 适用场景

- 让线上 agent 从用户使用中持续改进模型权重
- 用模型 API 无 GPU 演化编码 agent 的规则与技能
- 需要科学发现类任务上的 test-time training 流程
- 为 agent 服务做模型版本管理与流量切分

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L14: An AI agent is a harness and a model. Reef encompasses both. It records each model call and the feedback on it, suc
> L98: |Ability|Inference engine (vLLM, SGLang, …)|RL training framework (Slime, veRL, AReaL, …)|**Reef**|
> L119: ## 📦 Installation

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3ed2e1ab7953` · [字段定义](../../DATASET.md)*
