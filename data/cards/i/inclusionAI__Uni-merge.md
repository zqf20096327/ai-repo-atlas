# inclusionAI/Uni-merge

⭐ 74 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/inclusionAI/Uni-merge) · [官网](https://www.inclusion-ai.org/Uni-merge/) · 组织维护 · 中文 README

**面向开发者的免训练 LLM/MLLM 模型合并工具包**

Uni-merge 是一个开源、免训练的模型合并工具包，通过单一 CLI 将多个通用与垂直领域专家模型合并为一个可部署模型，宣称零重训、零推理开销。工具箱提供 19 种合并方法（13 个社区基线 + 6 个自研算法如 CADS-Flow、CalibFlow、InvSpec、PythaFold），支持稠密模型与 6 个 Qwen Sparse-MoE 家族，支持 BF16 全量权重、PEFT/3D MoE LoRA 与 SparseDelta 的零拷贝混合加载，并附带 Auto-Merge Agent 与 Pre-Merge 审计技能。同时发布多个已合并检查点与 MergeBench-VL 基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 CLI 提供 19 种合并方法（含自研 CADS-Flow、CalibFlow、InvSpec、PythaFold）
- 支持稠密模型与 6 个 Qwen Sparse-MoE 家族的合并
- 零拷贝混合加载全量 BF16 权重、LoRA 与 SparseDelta 流式输入
- 提供 Auto-Merge Agent 与 6-Gate 预合并审计技能

## 适用场景

- 把多个垂直领域专家模型合并进一个通用基座模型
- 在稀疏 MoE 模型上执行免训练合并
- 用 MergeBench-VL 校准/验证集评估合并效果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L23: **Standing on the shoulders of open-source giants**, **Uni-merge** is an open-source, training-free model merging t
> L208: - **19 merging methods** — Run InvSpec (RDR-8), PythaFold (0-GB Gram), CalibFlow (dense & Sparse-MoE), CADS-Flow, 

## 星数曲线

```mermaid
xychart-beta
    title "inclusionAI/Uni-merge 星数(近 8 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 73
    line [3, 30, 38, 47, 60, 64, 67, 67]
```

2026-12-25 3 → 2027-01-02 67（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `31703de81ec7` · [字段定义](../../DATASET.md)*
