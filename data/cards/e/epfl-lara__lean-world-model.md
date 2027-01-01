# epfl-lara/lean-world-model

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/epfl-lara/lean-world-model) · [官网](https://huggingface.co/collections/EPFL-LARA/formal-theorem-proving-with-lean-world-models) · 组织维护

**预测证明状态并修复失败证明的 Lean 4 神经证明器**

论文 Formal Theorem Proving with Lean World Models（ICLR 2027）的配套代码：基于 Qwen3 微调的 Lean 4 证明器，在输出每步 tactic 的同时预测 Lean 的目标状态与错误信息，并在同一响应内修复失败的证明尝试。仓库提供 CPT/SFT/GRPO 训练脚本、Lean+Mathlib 环境安装、采样与 Lean 验证评估流程，模型与数据集发布在 Hugging Face。面向形式化定理证明研究者；运行需 Python 3.12 与 CUDA 12。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在同一响应中生成 tactic、预测目标状态与错误信息并修复失败证明
- 提供 CPT/SFT/GRPO 全流程训练脚本与反馈奖励实现
- 模型与数据集（CPT/SFT/reasoning/GRPO）发布于 Hugging Face 集合
- 评估含 Lean 验证、feedback 准确率与修复统计脚本

## 适用场景

- 在 Lean 4 上对 minif2f 等基准批量采样并验证证明
- 训练带状态预测与修复反馈的定理证明模型
- 为 GRPO 构建与过滤 Lean 形式化训练问题

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: Code for *Formal Theorem Proving with Lean World Models* (ICLR 2027): Lean 4 provers that predict Lean's goal states
> L7: Available in the Hugging Face collection EPFL-LARA/formal-theorem-proving-with-lean-world-models. Model IDs follow t

## 星数曲线

```mermaid
xychart-beta
    title "epfl-lara/lean-world-model 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-25 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5c15a624337e` · [字段定义](../../DATASET.md)*
