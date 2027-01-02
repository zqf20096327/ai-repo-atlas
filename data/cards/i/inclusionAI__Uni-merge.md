# inclusionAI/Uni-merge

⭐ 74 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/inclusionAI/Uni-merge) · [官网](https://www.inclusion-ai.org/Uni-merge/) · 组织维护 · 中文 README

**面向 LLM/MLLM 开发者的免训练模型合并工具包**

Uni-merge 提供统一的 CLI，将多个通用或垂直领域专家模型合并为一个可部署模型，声明零重训、零推理开销。工具包含 19 种合并方法（13 个社区基线加 6 个自研算法如 CADS-Flow、CalibFlow、InvSpec、PythaFold），支持稠密模型与 6 个 Qwen Sparse-MoE 家族，提供零拷贝 Full+LoRA 混合加载与 SparseDelta 流式读取。附带 Auto-Merge Agent 技能（许可证审计、免答案校准数据构建）与 MergeBench-VL 验证数据包，并发布基于 Qwen 系列的合并后 checkpoint 与 GGUF 权重。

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

- 单一 CLI 运行 19 种合并方法，覆盖 PMB/SMB/EMPP 三类范式
- 支持稠密 LLM/MLLM 与 6 个 Qwen Sparse-MoE 家族合并
- 零拷贝 Full+3D MoE LoRA 混合加载，SparseDelta 无损流式读取
- Auto-Merge Agent 技能自动审计许可证并构建免答案校准数据

## 适用场景

- 把多个垂直领域专家模型合并进一个通用模型而不重训
- 为 MoE 模型做稀疏专家合并与路由器共适应
- 按基准表现选择不同规模模型的合并求解器与配方

## 场景标签

 · 领域:LLM 基础设施/模型合并

## 证据(README 行号)

> L23: **Standing on the shoulders of open-source giants**, **Uni-merge** is an open-source, training-free model merging t
> L167: - **19 merging methods** — Run InvSpec (RDR-8), PythaFold (0-GB Gram), CalibFlow (dense & Sparse-MoE), CADS-Flow, 
> L168: - **Dense & Sparse-MoE LLM/MLLM merging** — Supports dense models (`Qwen3.5`, `Gemma-4`, etc.) and **6 Qwen Sparse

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `212a665edca1` · [字段定义](../../DATASET.md)*
