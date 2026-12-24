# QwenLM/FlashQLA

⭐ 800 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/QwenLM/FlashQLA) · 组织维护 · 中文 README

**基于 TileLang 的线性注意力 GPU 算子库，加速 GDN 训练与推理**

FlashQLA 是基于 TileLang 构建的线性注意力 kernel 库，针对 GDN Chunked Prefill 的前向与反向传播做算子融合优化，提供单卡内部上下文并行（利用 GDN 门控指数衰减自动启用）、跨卡两级 Dual CP 序列并行、以及融合的 warp-specialized kernel。支持 SM90/SM100/SM120 等 NVIDIA GPU 及 T-Head 玄铁 M890P，可作为 flash-linear-attention 的后端通过 FLA API 即插即用。需 CUDA 12.8+ 与 PyTorch 2.8+，pip 或源码安装。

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

- 单卡前向 1.7-3.1×、反向最高 4.4× 相对 FLA Triton kernel 的加速（H200 实测）
- Dual CP 两级上下文并行，8 卡下支持最长 1M token 上下文
- TileLang 融合 kernel 与 warp 专门化实现，覆盖前向与反向
- 兼容玄铁 M890P（PPU）与 SM90-SM121 GPU

## 适用场景

- 预训练 GDN 线性注意力模型时加速前向/反向计算
- 长上下文（百万 token 级）多卡训练中的序列并行
- 边缘端 agentic 推理场景下的 GDN kernel 加速
- 作为 FLA 后端为现有 flash-linear-attention 工作流加速

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: FlashQLA is a high-performance linear attention kernel library built on TileLang. FlashQLA applies **reasonable ope
> L22: 4. **TileLang fused warp-specialized kernels**. Rather than following the step-by-step decomposition into independe

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/FlashQLA 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 762 --> 801
    line [765, 770, 772, 776, 778, 779, 783, 785, 787, 790, 792, 793, 795, 796, 797, 798, 798]
```

2026-11-25 765 → 2026-12-24 798（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `12c008c7924e` · [字段定义](../../DATASET.md)*
