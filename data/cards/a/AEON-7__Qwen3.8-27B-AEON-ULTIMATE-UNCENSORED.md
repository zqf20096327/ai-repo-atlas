# AEON-7/Qwen3.8-27B-AEON-ULTIMATE-UNCENSORED

⭐ 22 · Python · NOASSERTION · 推送 2026-11-13 · [GitHub](https://github.com/AEON-7/Qwen3.8-27B-AEON-ULTIMATE-UNCENSORED) · [官网](https://huggingface.co/AEON-7/Qwen3.8-27B-AEON-ULTIMATE-UNCENSORED-NVFP4-MIXED) · 个人维护

**去审查 Qwen3.8-27B 模型权重及配套 DGX Spark/RTX 部署配方**

基于 Qwen/Qwen3.8-27B 的去审查（abliterated）模型发布仓库，提供 BF16 主权重（约 54G，托管于 Hugging Face）与 NVFP4-MIXED 部署量化版（约 23.8G）。README 给出四种部署座位的推理服务配方：单台 DGX Spark（Dynamic DFlash 推测解码）、双 Spark TP=2（DFlash2 n=7）、RTX 5090 / RTX PRO 6000（MTP n=3），通过两个专用 vLLM 容器镜像服务，量化采用 NVFP4 主体 + last-8 层 FP8 MLP 的混合方案，视觉与 MTP 模块保持 BF16。提供 Apache 2.0 许可与用户责任条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BF16 主权重与 NVFP4-MIXED 部署量化双版本，权重托管于 Hugging Face
- 按硬件座位提供推测解码配置：DFlash lattice / DFlash2 n=7 / MTP n=3
- 提供 ghcr.io 两个 vLLM 容器镜像（Spark 与 RTX 版本，不可混用）
- 混合量化格栏：NVFP4 主体 + FP8 last-8 MLP + BF16 视觉/MTP 头

## 适用场景

- 在 DGX Spark 或 RTX 5090 / PRO 6000 上本地部署 27B 去审查模型
- 需要未对齐权重的下游微调或蒸馏（BF16 主权重）
- 按给定 docker 配方搭建长上下文推理服务（最高 262k）

## 场景标签

 · 领域:LLM 模型发布/本地部署

## 证据(README 行号)

> L15: This is the public recipe card for **Qwen3.8-27B AEON Ultimate Uncensored** - a willfully compliant 27B that answer
> L150: - **Base:** Qwen/Qwen3.8-27B

## 星数曲线

```mermaid
xychart-beta
    title "AEON-7/Qwen3.8-27B-AEON-ULTIMATE-UNCENSORED 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-24"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-12-16 21 → 2026-12-24 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4dab4ae4720d` · [字段定义](../../DATASET.md)*
