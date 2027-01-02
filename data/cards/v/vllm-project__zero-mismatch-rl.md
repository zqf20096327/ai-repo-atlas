# vllm-project/zero-mismatch-rl

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/vllm-project/zero-mismatch-rl) · 组织维护

**让 RL rollout 与训练端 token 概率逐位一致的方法与代码集**

面向 RL 训练中 rollout 引擎与 trainer 之间的 kernel mismatch 问题，提供三部分内容：agent 可执行的工作流 skill（含机制指南、流程规则与模板）、按模型组织的案例库（recipe、故障与修复、证据），以及按框架和模型分分支的代码（每个分支两次提交：上游快照 + zero-mismatch 改动）。通过 aligned kernels 消除 kernel mismatch 后，仅需 token-level importance sampling 即可校正 weight lag。所有模型 rollout 均使用 vLLM。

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

- agent 可执行 skill 工作流 + 按模型案例库（recipe/证据）
- 每分支两次提交：上游快照与 zero-mismatch 改动分离
- 支持稀疏注意力、线性注意力、LoRA 等多种模型的验证矩阵
- 跨架构前向一致性验证（GB200↔H200、H20-3e↔H200）

## 适用场景

- RL 训练中消除 rollout 与 trainer 的概率不一致
- 为特定模型查找已验证的 zero-mismatch 配方
- 按模型分分支获取带改动的框架代码快照

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: - **The skill** (`skill/`): an agent-executable workflow for making
> L20: REINFORCE Zero shows what zero
> L46: Rollout is vLLM for every model.

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/zero-mismatch-rl 星数(近 12 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 59 --> 83
    line [61, 63, 64, 65, 69, 71, 72, 74, 76, 77, 81, 81]
```

2026-12-16 61 → 2027-01-02 81（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `47b009c52f20` · [字段定义](../../DATASET.md)*
