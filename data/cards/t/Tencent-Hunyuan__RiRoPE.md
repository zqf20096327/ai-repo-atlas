# Tencent-Hunyuan/RiRoPE

⭐ 34 · Python · 推送 2026-12-04 · [GitHub](https://github.com/Tencent-Hunyuan/RiRoPE) · 组织维护

**面向科研的稀疏注意力位置编码重索引训练与推理代码库**

RiRoPE（ReIndexing RoPE）将位置重索引同时内建于训练与推理：为每个 query 的被选 key 按原顺序分配连续位置，跳过未选 token 的间隙，使相对位置距离受注意力预算约束而非全序列长度约束。仓库提供 OLMo-3 的 Stage-2/3 继续预训练配方、Hugging Face 独立推理、SM90 稀疏注意力融合内核（focus/）与冻结的 OLMES 评测框架。通过 Pixi 环境管理依赖，支持多节点 FSDP2 训练与 RULER/HELMET 长上下文评测。限制：需要 Linux x86_64 与 NVIDIA SM90 GPU，稀疏推理要求 batch size 1 和非填充输入。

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

- 训练与推理原生的位置重索引机制，相对距离受注意力预算约束
- 提供六种模型变体训练配方（full/rope/hope/nope/rirope/index_nope）
- 64K 训练长度下支持 128K–512K 评测，无需进一步训练或位置重调
- 提供 SM90 融合稀疏注意力内核与推理时切换脚本 switch_to_rirope.py

## 适用场景

- 复现论文中的 OLMo-3 64K 继续预训练实验
- 在 SM90 GPU 上运行稀疏注意力的长上下文推理
- 用 RULER/HELMET 框架评测 4K–512K 长上下文性能
- 研究不同位置编码方案在稀疏注意力下的对比实验

## 场景标签

`模型评测` `科研工具` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L6: **RiRoPE** (ReIndexing RoPE) co-designs positional encoding with sparse attention by making position reindexing **na
> L14: This repository provides the OLMo-3 training recipes, standalone Hugging Face inference, fused SM90 sparse-attentio
> L40: **Requirements:** Linux x86_64, NVIDIA SM90 GPU (tested on H20), CUDA 12.9 toolkit (`nvcc`), and a C++ compiler.

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/RiRoPE 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-25", "2026-12-28", "2027-01-02"]
    y-axis "stars" 24 --> 35
    line [25, 27, 28, 31, 32, 33, 34, 34]
```

2026-12-03 25 → 2027-01-02 34（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b12700762f66` · [字段定义](../../DATASET.md)*
