# microsoft/RetrievalAttention

⭐ 159 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/microsoft/RetrievalAttention) · [官网](https://aka.ms/RetroInfer) · 组织维护

**面向长上下文 LLM 解码的 GPU-CPU 协同推理引擎**

RetroInfer 将 KV cache 视为向量存储，在 GPU-CPU 协同执行下利用注意力稀疏性加速长上下文 LLM 推理：wave index 负责从 KV cache 检索关键 token，wave buffer 协调缓存放置并重叠计算与数据传输。当前 main 分支为 RetroInferV2，包含二阶注意力估计、GPU 端 CLOCK 缓存管理与融合稀疏注意力内核。提供 Python API、RULER/LongBench/推理评测脚本与吞吐复现脚本，通过源码编译安装 CUDA 内核。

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

- wave index 检索关键 token + wave buffer 协调 GPU-CPU 数据传输
- 三区注意力划分（steady/retrieval/estimation）与精度受限估计
- 可集成新稀疏注意力方法的推理框架（cache_hub/attn_hub）
- 提供 RULER、LongBench 与推理基准评测脚本

## 适用场景

- 长上下文 LLM 解码时将 KV cache 卸载到 CPU 内存以扩展容量
- 复现论文中的长上下文精度与吞吐结果
- 在框架中接入自定义的稀疏注意力方法

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: RetroInfer is a novel system that rethinks the KV cache as vector storage within a GPU–CPU co-execution setup to acc
> L154: This repository provides a flexible inference framework that allows users to easily integrate new sparsity-based a

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/RetrievalAttention 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-12-02", "2026-12-06"]
    y-axis "stars" 152 --> 160
    line [153, 154, 153, 158, 159, 159]
```

2026-11-02 153 → 2026-12-06 159（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3fb8d9daef03` · [字段定义](../../DATASET.md)*
