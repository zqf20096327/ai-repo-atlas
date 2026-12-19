# Tencent-Hunyuan/RiRoPE

⭐ 32 · Python · 推送 2026-12-04 · [GitHub](https://github.com/Tencent-Hunyuan/RiRoPE) · 组织维护

**面向稀疏注意力研究者的位置编码重索引训练与评测代码库**

RiRoPE（ReIndexing RoPE）将位置编码与稀疏注意力协同设计：训练与推理时为每个 query 将被选中的 key 按原顺序赋予连续位置，使相对距离受注意力预算约束而非全序列长度约束。仓库提供论文中的 OLMo-3 训练配方（Stage-2 8K / Stage-3 64K 继续预训练）、Hugging Face 独立推理、SM90 稀疏注意力融合内核（focus/）与冻结的 OLMES 评测工具（third_party/olmes/）。使用 Pixi 管理环境，要求 Linux x86_64、NVIDIA SM90 GPU 与 CUDA 12.9。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练与推理原生效的位置重索引机制，相对距离被限制在 [0, B-1]
- 提供 6 种变体训练配方（full/rope/hope/nope/rirope/index_nope）
- 提供 RULER（4K–512K）与 HELMET（8K–256K）评测流水线
- 支持多节点 FSDP2 训练与 DCP-to-HF 检查点转换脚本

## 适用场景

- 复现论文中 OLMo-3-7B 长上下文稀疏注意力实验
- 在自有长文本评测中对比不同位置编码方案
- 基于 OLMo-3 稀疏变体做继续预训练研究

## 场景标签

`模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: **RiRoPE** (ReIndexing RoPE) co-designs positional encoding with sparse attention by making position reindexing **na
> L14: This repository provides the OLMo-3 training recipes, standalone Hugging Face inference, fused SM90 sparse-attentio
> L34: **Requirements:** Linux x86_64, NVIDIA SM90 GPU (tested on H20), CUDA 12.9 toolkit (`nvcc`), and a C++ compiler.

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/RiRoPE 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-19"]
    y-axis "stars" 24 --> 33
    line [25, 27, 28, 31, 32, 32]
```

2026-12-03 25 → 2026-12-19 32（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `43549504a188` · [字段定义](../../DATASET.md)*
