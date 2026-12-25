# microsoft/RetrievalAttention

⭐ 163 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/microsoft/RetrievalAttention) · [官网](https://aka.ms/RetroInfer) · 组织维护

**给开发者加速长上下文 LLM 解码的稀疏注意力推理引擎**

将 KV cache 视为向量存储系统的长上下文 LLM 推理引擎，主分支为 RetroInferV2（V1 在 checkpoint-v1 分支）。核心机制包括二阶注意力估计、GPU 侧 CLOCK 缓存管理与融合稀疏注意力内核；V1 版本将注意力划分为 steady/retrieval/estimation 三区，通过 wave index 检索关键 token、wave buffer 协调 GPU-CPU 间 KV 放置与计算传输重叠。提供 API、RULER/LongBench/推理基准评测脚本与吞吐复现脚本，并支持集成新的稀疏注意力方法。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以向量索引方式从 KV cache 检索关键 token 的稀疏注意力机制
- GPU-CPU 协同执行，支持 KV offload 与 CUDA Graph
- 提供 RULER、LongBench、AIME/GPQA 推理基准评测脚本
- 框架化设计允许用户在 cache_hub/attn_hub 中接入新稀疏方法

## 适用场景

- 在有限 GPU 显存下运行超长上下文 LLM 推理
- 复现论文中的长上下文准确率与吞吐实验
- 研究并接入新的基于稀疏性的注意力方法

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L21: **[2025/5]** We opensource RetroInfer, a novel system that rethinks the KV cache as vector storage within a GPU–CPU
> L162: This repository provides a flexible inference framework that allows users to easily integrate new sparsity-based a

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/RetrievalAttention 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 157 --> 164
    line [158, 159, 160, 161, 162, 163, 163]
```

2026-11-26 158 → 2026-12-25 163（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `80fb964ca261` · [字段定义](../../DATASET.md)*
