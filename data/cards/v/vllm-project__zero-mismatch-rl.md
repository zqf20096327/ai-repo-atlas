# vllm-project/zero-mismatch-rl

⭐ 64 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/vllm-project/zero-mismatch-rl) · 组织维护

**让 RL rollout 与训练 token 概率逐位一致的方法与案例集**

面向 RL 训练场景的仓库，包含三部分：一份 agent 可执行的工作流技能（含机制指南、流程规则与模板）、按模型组织的案例目录（配方、故障与修复记录、验证证据），以及按框架/模型分支存放的代码（每个分支两个提交：上游快照 + 零失配修改）。核心机制是用对齐内核消除 rollout（vLLM）与训练器间的内核失配，使逐位一致的 token 概率下非裁剪 token 级重要性采样足以校正权重滞后。覆盖五个模型，运行需 GB200/GB300/H100 或 AMD MI355X 等大规模 GPU 集群。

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

- 对齐内核实现 rollout 与训练 token 概率逐位一致（KL=0 的验证证据）
- 按模型组织案例：recipe、故障修复记录与 BI 证据
- 每个代码分支仅含上游快照与零失配修改两个提交
- 支持 vLLM rollout + Megatron-LM/verl/SkyRL 等训练器组合

## 适用场景

- RL 训练中消除 rollout 与训练器的概率失配
- 为特定模型复现零失配的 RL 训练配置
- 查阅大模型 RL 训练内核对齐的故障与修复案例

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L14: - **Code**, one branch per framework and model (see below). Each code branch
> L45: Rollout is vLLM for every model.
> L122: Clone only the branch you need; code branches contain full framework trees:

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/zero-mismatch-rl 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 60 --> 65
    line [61, 63, 64]
```

2026-12-16 61 → 2026-12-18 64（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `3e71b2e4b62d` · [字段定义](../../DATASET.md)*
