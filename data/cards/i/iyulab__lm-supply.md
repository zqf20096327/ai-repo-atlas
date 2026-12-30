# iyulab/lm-supply

⭐ 13 · C# · MIT · 推送 2026-12-29 · [GitHub](https://github.com/iyulab/lm-supply) · 组织维护

**.NET 本地模型推理库：按需下载模型并按硬件选 GPU/CPU 运行**

面向 .NET 开发者的本地推理库，通过 NuGet 按功能拆分为 Embedder、Reranker、Generator、Translator、Transcriber、Synthesizer、OCR、Detector 等包。应用本身不捆绑模型：首次调用时从 HuggingFace 下载模型并缓存复用。加载时按平台矩阵自动选择后端（llama.cpp 的 CUDA/Vulkan/Metal/CPU 路径或 ONNX Runtime），并暴露 GGUF 模型能否在本机运行的评估接口。嵌入器与生成器兼容 Microsoft.Extensions.AI 标准接口。Decider 仅处理单步判定，多步推理不在范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13+ 个 NuGet 包覆盖嵌入、重排、生成、翻译、语音识别、语音合成、OCR、目标检测、图像分割、文生图
- 零捆绑模型：首次调用按需下载并缓存，带下载进度报告（速度/ETA）
- 按平台矩阵自动选择后端：Windows NVIDIA/AMD/Intel、macOS Metal、CPU 路径，VRAM/RAM 感知
- 兼容 Microsoft.Extensions.AI 的 IEmbeddingGenerator 与 IChatClient，并管理 llama-server 的独立 API key

## 适用场景

- 在 .NET 应用中嵌入本地文本向量化或语义重排，不依赖外部 API
- 让桌面/服务端应用离线完成 OCR、翻译、语音转写或语音合成
- 按目标机器的 GPU/内存条件自动选择可运行的本地模型
- 在 Microsoft.Extensions.AI 管道中以本地模型替换云端 chat client

## 场景标签

`推理引擎` `语音识别` `语音合成` `OCR` · 领域:内容生成

## 证据(README 行号)

> L3: **Local Model Supply for .NET — on-demand AI inference**
> L53: |LMSupply.Embedder|Text → Vector embeddings (ONNX + GGUF; `Describe` — name, backend and licence of what an id load
> L254: |Windows + NVIDIA|GGUF (llama.cpp CUDA)|Qwen3 via `gguf:auto` (VRAM-aware)|

## 星数曲线

```mermaid
xychart-beta
    title "iyulab/lm-supply 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `37811a09ef0e` · [字段定义](../../DATASET.md)*
