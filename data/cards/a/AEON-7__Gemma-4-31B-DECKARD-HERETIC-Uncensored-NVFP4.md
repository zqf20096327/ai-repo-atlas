# AEON-7/Gemma-4-31B-DECKARD-HERETIC-Uncensored-NVFP4

⭐ 10 · Python · 推送 2026-12-14 · [GitHub](https://github.com/AEON-7/Gemma-4-31B-DECKARD-HERETIC-Uncensored-NVFP4) · [官网](https://huggingface.co/AEON-7/Gemma-4-31B-it-DECKARD-HERETIC-Uncensored-NVFP4) · 个人维护

**为 DGX Spark 优化的 Gemma 4 31B 无审查 NVFP4 量化模型权重**

该仓库分发 DavidAU/gemma-4-31B-it-The-DECKARD-HERETIC-UNCENSORED-Thinking 的 NVFP4 量化版本，基于 NVIDIA ModelOpt 0.42.0 在 B200 上量化，提供 AWQ_FULL 与 SVDQuant 两种变体（约 20.45/20.94 GB）。针对 DGX Spark（GB10，SM 12.1）与 Blackwell 架构 GPU 部署优化，附带预构建的修补版 vLLM 容器镜像，解决 ModelOpt 量化产物中 FP8 NaN 权重缩放问题，并提供 EAGLE 推测解码所需的三个 vLLM 补丁文件与 Docker Compose 部署示例。模型为 60 层稠密 31B，最大上下文 262,144 tokens，含 27 层 ViT 视觉编码器，支持思考/推理输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两种 NVFP4 量化变体：AWQ_FULL（网格搜索+剪裁优化）与 SVDQuant（SVD 分解+低秩 BF16 残差）
- 预构建 vLLM 容器（含 SM 12.1 编译版与 modelopt.py 修补，自动清除 FP8 NaN）
- 提供 EAGLE 推测解码所需的三个 vLLM 补丁文件
- B200 原生 FP4 硬件指令上进行校准量化

## 适用场景

- 在 DGX Spark 或 Blackwell GPU 上本地运行 31B 无审查思考模型
- 需要 4-bit 量化下保持较高保真度的部署
- 使用 vLLM 部署带视觉编码器与函数调用的 Gemma 4 模型

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L4: NVFP4-quantized version of DavidAU/gemma-4-31B-it-The-DECKARD-HERETIC-UNCENSORED-Thinking — a dense 31B uncensored G
> L6: Optimized for deployment on **NVIDIA DGX Spark** (GB10, SM 12.1) and other Blackwell-architecture GPUs.
> L21: A pre-built vLLM container compiled for NVIDIA DGX Spark (GB10, SM 12.1) is available with all required patches:

## 星数曲线

```mermaid
xychart-beta
    title "AEON-7/Gemma-4-31B-DECKARD-HERETIC-Uncensored-NVFP4 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-20"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-20 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `96043d8adf46` · [字段定义](../../DATASET.md)*
