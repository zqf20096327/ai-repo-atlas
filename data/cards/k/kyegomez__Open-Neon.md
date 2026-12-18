# kyegomez/Open-Neon

⭐ 94 · Python · 推送 2026-12-17 · [GitHub](https://github.com/kyegomez/Open-Neon) · [官网](https://kyegomez.com) · 个人维护

**研究用单文件 PyTorch 实现的 Gemini 4 Neon 风格架构**

单文件 PyTorch 实现，组合 Sparse Mixture-of-Experts 骨干、Gemma 4 混合注意力（5:1 局部滑窗/全局交错）、Attention Residuals 与多 token 预测（MTP）drafter；提供前向与训练损失（LM+MoE 辅助损失+MTP）、可选无编码器多模态通路（原始图像块与音频波形直接投影）、聚类 Top-K MTP 推测解码示例，附端到端 example.py。仅依赖 PyTorch。README 同时汇总其对 Gemini 4 Neon 的公开信息与推断，并给出 Gemma 4 技术报告与 Attention Residuals 论文引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件实现：Sparse MoE（128 专家/top-8 激活）+ 共享 GeGLU 专家 + Switch 式负载均衡损失
- 混合注意力：5:1 局部/全局交错，p-RoPE、QK-Norm、K=V 共享、sandwich RMSNorm
- 跨注意力到主模型 KV cache 的 MTP drafter 与聚类 Top-K 推测解码
- 可选无编码器多模态：原始 48×48 图像块与 16 kHz 音频帧直接投影进解码器嵌入空间

## 适用场景

- 研究 MoE、混合注意力、MTP 等架构机制的实现细节
- 在自己的训练流程中运行该架构做前向与损失计算
- 试用无编码器的图像/音频多模态通路
- 对照 README 中对 Gemini 4 Neon 的公开信息做架构分析

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: A single-file PyTorch implementation of an open, research-oriented Gemini 4 Neon-inspired architecture, combining a 
> L52: - **Gemma 4 Hybrid Attention** — Interleaves local sliding-window attention and global full attention at a `5:1` ra

## 星数曲线

```mermaid
xychart-beta
    title "kyegomez/Open-Neon 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 103
    line [4, 94]
```

2026-12-17 4 → 2026-12-18 94（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `575f24e73017` · [字段定义](../../DATASET.md)*
