# vllm-project/zero-mismatch-rl

⭐ 76 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/vllm-project/zero-mismatch-rl) · 组织维护

**让 RL 训练与 vLLM rollout 逐位一致 token 概率的配方与代码库**

仓库包含三部分：可被 agent 执行的技能工作流（对齐 rollout 与训练的 kernel，使 token 概率逐位相同）、按模型组织的案例与证据、按框架和模型分支存放的代码补丁。支持 6 个模型家族，训练器覆盖 Megatron-LM、verl、SkyRL，rollout 统一使用 vLLM。附各模型的硬件验证矩阵与吞吐开销测量。面向大模型 RL 训练的开发者与科研人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- REINFORCE Zero 方法：消除 kernel mismatch 后无裁剪 token 级 IS 即可稳定训练
- 每个代码分支仅两个提交：上游快照 + 零失配改动
- 技能工作流含机制指南、流程规则与模板
- 支持矩阵给出每个模型的逐位一致证据与 rollout 开销百分比

## 适用场景

- 做大模型 RL 训练时消除 rollout 与训练端的概率失配
- 在 GB200/H100 等硬件上复现逐位一致的训练流程
- 参考各模型 recipe 排查稀疏注意力或线性注意力的对齐问题

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: Bitwise-identical token probabilities between the RL rollout engine (vLLM) and
> L46: Rollout is vLLM for every model.
> L8: - **The skill** (`skill/`): an agent-executable workflow for making

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/zero-mismatch-rl 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 60 --> 77
    line [61, 63, 64, 65, 69, 71, 72, 74, 76]
```

2026-12-16 61 → 2026-12-26 76（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c98318174e50` · [字段定义](../../DATASET.md)*
