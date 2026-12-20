# Tencent-Hunyuan/FlashTopK

⭐ 71 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Tencent-Hunyuan/FlashTopK) · [官网](https://arxiv.org/abs/2610.32057) · 组织维护 · 中文 README

**面向学习型稀疏注意力的快速精确融合 top-k 选择 CUDA 内核库**

Tencent Hy 与爱丁堡大学 HyScale 团队发布的 PyTorch/CUDA 内核库，为学习型稀疏注意力的训练与推理提供精确、确定性的融合 top-k 选择：通过自适应键剪枝（按分数界决定是否跳过键）与漏选行重打分实现精确 top-k，平局时保留最小键索引，阈值来自自身窗口的跨步采样以兼容上下文并行（CP）。README 称在已训练 indexer 的完整 prefill 上较 dense scoring + FlashInfer top-k 提速 1.7-3.3x。需 Python 3.10+、PyTorch 2.6+、Triton 3.3+、CuTe DSL 4.5+。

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

- 精确确定性 top-k：漏选行在 GPU 上重打分，k-th 平局保留最小键索引
- 自适应键剪枝按分数界逐次决定是否跳过键，覆盖已训练与未训练 indexer
- 阈值取自各行自身窗口的跨步采样，上下文并行无需跨 rank 选择
- 提供 select 函数、可预编译的 Selector 类与 torch.compile 自定义算子

## 适用场景

- 为 DeepSeek 式稀疏注意力（lightning indexer）训练加速 top-k 选择
- 长上下文 LLM 推理中的稀疏注意力键筛选
- 上下文并行场景下替代跨 rank 的 top-k 选择流程

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L8: FlashTopK is a fast, exact and deterministic fused top-k selection kernel for learned sparse attention, in both trai
> L30: FlashTopK needs Python 3.10+, PyTorch 2.6+, Triton 3.3+ and CuTe DSL (`nvidia-cutlass-dsl`) 4.5+. SM100 GPUs also n

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/FlashTopK 星数(近 14 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-19", "2026-12-20"]
    y-axis "stars" 56 --> 72
    line [57, 58, 60, 61, 62, 63, 64, 65, 66, 68, 69, 70, 71, 71]
```

2026-11-21 57 → 2026-12-20 71（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `33efa310702c` · [字段定义](../../DATASET.md)*
