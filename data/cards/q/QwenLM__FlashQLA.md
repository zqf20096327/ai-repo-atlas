# QwenLM/FlashQLA

⭐ 787 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/QwenLM/FlashQLA) · 组织维护 · 中文 README

**基于 TileLang 的线性注意力高性能算子库，加速 GDN 训练推理**

FlashQLA 是构建在 TileLang 之上的线性注意力 kernel 库，针对 GDN Chunked Prefill 的前向与反向传播做算子融合与性能优化。关键机制包括门控驱动的单卡内上下文并行、跨卡/卡内两级 Dual CP 序列并行（支持 1M token 上下文、8 卡扩展）、硬件友好的代数重写以及 warp-specialized 融合 kernel。要求 SM90/SM100/SM103/SM120/SM121 GPU、CUDA 12.8+、PyTorch 2.8+。提供高级与低级 Python API、测试与基准脚本，作为 flash-linear-attention GDN 的后端通过 FLA API 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TileLang 融合 warp-specialized kernel，覆盖 GDN Chunked Prefill 前向与反向
- Dual CP 两级上下文并行，支持 8 卡与 1M token 上下文
- 作为 flash-linear-attention GDN 后端，经标准 FLA API 即插即用
- 提供单卡/多卡基准脚本与 profiling 工具

## 适用场景

- 为 GDN 模型训练加速前向/反向计算
- 长上下文（百万 token 级）多 GPU 预训练场景
- 通过 FLA API 无改动替换后端获得加速

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L12: FlashQLA is a high-performance linear attention kernel library built on TileLang. FlashQLA applies **reasonable ope
> L7: - [2026-07] 🚀 Release FlashQLA v0.1.2 — adds forward pass for SM120 (Blackwell, thanks @minatoyukinaa) and now serve

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/FlashQLA 星数(近 20 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 732 --> 792
    line [744, 737, 750, 751, 754, 755, 757, 758, 760, 761, 763, 765, 770, 772, 776, 778, 779, 783, 785, 787]
```

2026-11-02 744 → 2026-12-05 787（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c05576d1eff0` · [字段定义](../../DATASET.md)*
