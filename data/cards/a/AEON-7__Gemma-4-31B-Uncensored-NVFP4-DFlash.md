# AEON-7/Gemma-4-31B-Uncensored-NVFP4-DFlash

⭐ 34 · Python · Apache-2.0 · 推送 2026-11-13 · [GitHub](https://github.com/AEON-7/Gemma-4-31B-Uncensored-NVFP4-DFlash) · [官网](https://huggingface.co/AEON-7/Gemma-4-31B-it-DECKARD-HERETIC-Uncensored-NVFP4) · 个人维护

**DGX Spark/GB10 上运行 Gemma 4 31B 无审查 NVFP4 模型的 vLLM 容器镜像**

将 AEON-7/Gemma-4-31B-it-DECKARD-HERETIC-Uncensored-NVFP4 模型与 z-lab DFlash 起草模型打包为经验证的 vLLM 容器，面向 NVIDIA DGX Spark/GB10（128 GB 统一内存）。容器内置 DFlash 投机解码、Gemma 4 推理/工具调用解析器、多模态请求路径与 FlashInfer CUTLASS NVFP4 GEMM 路径，暴露 OpenAI 兼容的 chat completions 端点。模型权重不打入镜像，以只读卷挂载；首次启动需数分钟编译图与自动调优。验证数据仅针对 GB10。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- vLLM 容器内置 DFlash 投机解码（k=15）与官方 z-lab 起草模型支持
- OpenAI 兼容端点，支持推理、工具调用、视觉/视频输入与结构化输出
- 提供平衡/短上下文/长上下文/共享服务四组运行时配置档
- 附完整基准数据与 JSON 导出文件

## 适用场景

- 在 DGX Spark 上部署 31B 本地模型服务
- 为 agent 网关提供长上下文聊天与子 agent 并发服务
- 与 ASR、TTS、ComfyUI 等共享同一台 Spark 的推理资源

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: This repository packages a validated vLLM container for
> L13: `z-lab/gemma-4-31B-it-DFlash` drafter. It is built for NVIDIA DGX Spark / GB10
> L171: - DFlash support for Gemma 4 using the vLLM PR #41703 lineage.

## 星数曲线

```mermaid
xychart-beta
    title "AEON-7/Gemma-4-31B-Uncensored-NVFP4-DFlash 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-21"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-16 34 → 2026-12-21 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9e8ee8ef9d00` · [字段定义](../../DATASET.md)*
