# inclusionAI/Uni-merge

⭐ 67 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/inclusionAI/Uni-merge) · [官网](https://www.inclusion-ai.org/Uni-merge/) · 组织维护 · 中文 README

**面向 LLM/MLLM 的免训练模型合并工具包**

Uni-merge 是一个开源、免训练的模型合并工具包，通过 CLI 将多个通用与垂直领域专家模型合并为单一可部署模型，声称零重训、零推理开销。工具箱内置 17 种合并方法（PMB/SMB/EMPP 三类后端），包括自研 CalibFlow、CADS-Flow、ModuleFit，支持 dense 模型与 6 个 Qwen Sparse-MoE 家族、Full+LoRA 混合零拷贝合并及 SparseDelta 无损流式提取。仓库同时发布合并后的检查点（GGUF 格式）、MergeBench-VL 基准与 Auto-Merge Agent 技能。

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

- 17 种合并方法，覆盖 PMB、SMB、EMPP 三类后端，统一 CLI 调用
- 自研 CalibFlow / CADS-Flow / ModuleFit 免训练合并算法
- 支持 6 个 Qwen Sparse-MoE 家族的 MoE 架构合并（207 个单元测试验证）
- 零拷贝 Full+LoRA 混合合并与 SparseDelta 无损流式提取

## 适用场景

- 把多个垂直领域专家模型合并进一个基座模型而不重新训练
- 对 Qwen 系列 dense 或 Sparse-MoE 模型执行参数合并
- 用 Auto-Merge Agent 自动发现专家模型并规划合并流程
- 复现 MergeBench-VL 上的模型合并评测基线

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L25: **Standing on the shoulders of open-source giants**, **Uni-merge** is an open-source, training-free model merging t
> L156: - **17 merging methods** — Run CalibFlow (dense & Sparse-MoE), CADS-Flow, ModuleFit, and 14 baselines across PMB, 

## 星数曲线

```mermaid
xychart-beta
    title "inclusionAI/Uni-merge 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 73
    line [3, 30, 38, 47, 60, 64, 67]
```

2026-12-25 3 → 2027-01-01 67（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `571986ec4b25` · [字段定义](../../DATASET.md)*
