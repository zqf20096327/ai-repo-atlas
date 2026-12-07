# xorbitsai/xllamacpp

⭐ 3 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/xorbitsai/xllamacpp) · [官网](https://pypi.org/project/xllamacpp/) · 组织维护 · 中文 README

**llama.cpp 的 Python 绑定：本地 GGUF 推理与内嵌 OpenAI 兼容服务**

基于 Cython 的 llama.cpp Python 绑定，将 llama.cpp 原生 server 与参数 API 直接暴露给 Python：本地运行 GGUF 模型，支持 OpenAI 兼容的 chat/text completions、embeddings、reranking、Responses API、连续批处理、LoRA、多模态输入与 JSON Schema 约束输出。提供 CPU、Metal、CUDA、ROCm、Vulkan 预编译 wheel，Linux/macOS/Windows 免自行编译；源码构建可用于自定义硬件调优。该项目由 cyllama 派生，是 Xinference 使用的 llama.cpp 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内嵌 llama.cpp C++ server：连续批处理、并行解码、prompt 缓存、线程安全推理
- OpenAI 兼容 API：chat completions、embeddings、reranking、Responses API，可经 Python 或 HTTP 调用
- CPU/Metal/CUDA/ROCm/Vulkan 五类预编译 wheel，覆盖 Linux/macOS/Windows
- 支持多模态推理、LoRA 适配器、speculative decoding 与 LLGuidance 结构化输出

## 适用场景

- 在 Python 应用中嵌入本地 GGUF 推理，无需另起 llama-server 进程
- 为本地模型提供 OpenAI 兼容的 HTTP 接口供现有客户端调用
- 在 NVIDIA/AMD GPU 或 Vulkan 平台上部署本地 LLM 推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **xllamacpp** is a fast, Cython-based Python binding for
> L15: models locally and exposes llama.cpp's native server and parameter APIs directly
> L26: - **Production server engine:** llama.cpp's native C++ server provides continuous batching, parallel decoding, prom
> L54: llama.cpp backend used by Xinference.

## 星数曲线

```mermaid
xychart-beta
    title "xorbitsai/xllamacpp 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8698a1577e5d` · [字段定义](../../DATASET.md)*
