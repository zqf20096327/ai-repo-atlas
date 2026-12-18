# kyegomez/Open-Neon

⭐ 114 · Python · 推送 2026-12-17 · [GitHub](https://github.com/kyegomez/Open-Neon) · [官网](https://kyegomez.com) · 个人维护

**单文件 PyTorch 实现的 Gemini 4 Neon 风格研究架构**

以单文件 PyTorch 包形式提供的研究导向模型实现：Sparse Mixture-of-Experts 主干、局部滑窗/全局注意力 5:1 交错、Attention Residuals、Gemma 4 风格 MTP 草拟器，以及可选的无编码器多模态通路（原始图像块与音频波形直接投影进解码器嵌入空间）。通过 uv pip 从 PyPI 或 GitHub 源码安装，附 example.py 端到端示例；架构设定依据公开披露与推断合成，作者声明非官方复现。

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

- 单文件实现：Sparse MoE 主干 + Gemma 4 混合注意力（5:1 交错）
- Gemma 4 MTP 草拟器，支持 Clustered Top-K 投机解码
- 可选无编码器多模态：原始图像块与 16 kHz 音频帧直接投影
- Attention Residuals 提供 Block/Full 两种实现

## 适用场景

- 研究 Sparse MoE 与混合注意力架构的实现细节
- 实验 MTP 投机解码与 KV cache 交叉注意机制
- 试验无独立编码器的图像/音频多模态输入

## 场景标签

 · 领域:机器学习/模型架构实现

## 证据(README 行号)

> L12: A single-file PyTorch implementation of an open, research-oriented Gemini 4 Neon-inspired architecture, combining a
> L65: - **Gemma 4 Hybrid Attention** — Interleaves local sliding-window attention and global full attention at a `5:1` ra
> L66: - **Sparse Mixture-of-Experts (MoE)** — Top-`k` routed GeGLU experts (default `128` experts, `8` active per token) 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c89e15b8ca50` · [字段定义](../../DATASET.md)*
