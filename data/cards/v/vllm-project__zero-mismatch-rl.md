# vllm-project/zero-mismatch-rl

⭐ 74 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/vllm-project/zero-mismatch-rl) · 组织维护

**让 vLLM rollout 与训练器 token 概率位级一致的技能与配方库**

vllm-project 下的仓库，包含三部分：可被 agent 执行的 skill 工作流（对齐 rollout 与训练的计算路径、机制指南与模板）、按模型组织的 cases 目录（配方、故障与修复记录、验证证据）、以及按框架与模型分分支的代码（每分支为上游快照加上零失配改动）。技术路线是用对齐内核消除 kernel mismatch，使无裁剪 token 级重要性采样即可修正 weight lag；给出支持矩阵、吞吐开销数据与硬件验证表，覆盖 Megatron-LM/verl/SkyRL 等训练器与多种注意力架构模型。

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

- rollout（vLLM）与训练器 token 概率位级一致（BI），KL=0 验证
- skill/ 目录提供 agent 可执行的工作流、机制指南与模板
- 支持矩阵覆盖稀疏注意力、线性注意力与 MoE，标注吞吐开销
- 硬件验证表含 NVIDIA GB200/GB300/H100/H200/H20、AMD MI355X、华为昇腾 950DT

## 适用场景

- RL 训练中消除 rollout 与 trainer 的概率失配
- 为新模型编写并复现零失配对齐配方
- 查找特定模型在特定硬件上的验证证据与代码分支

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L8: - **The skill** (`skill/`): an agent-executable workflow for making
> L45: Rollout is vLLM for every model.
> L134: |Model|vLLM|Megatron-LM (mLite)|verl|Other|

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/zero-mismatch-rl 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 60 --> 75
    line [61, 63, 64, 65, 69, 71, 72, 74]
```

2026-12-16 61 → 2026-12-25 74（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `46218884c356` · [字段定义](../../DATASET.md)*
