# Lourdle/cosyvoice.cpp

⭐ 71 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Lourdle/cosyvoice.cpp) · 个人维护

**CosyVoice3 TTS 的 C++/GGML 推理移植，支持多后端与流式输出**

将 Python CosyVoice 推理管线移植为 C++/GGML 实现，当前聚焦 CosyVoice3，支持 zero-shot、instruct、cross-lingual 三种 TTS 模式与流式输出。提供核心推理库、CLI 工具、兼容 OpenAI Speech API 的服务器（内置 WebUI）、GGUF 量化工具与 imatrix 工具。支持 CPU/CUDA/Metal/Vulkan/SYCL/OpenCL 后端、模型量化（Q2_K–F16）、DiT KV cache 与 prompt speech 复用。预编译二进制需配合 llama.cpp 的 GGML 库使用，也可从源码构建；项目为社区维护的非官方移植。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 C++ 推理库、CLI、OpenAI Speech 兼容服务器与 WebUI
- 支持 CPU/CUDA/Metal/Vulkan/SYCL/OpenCL 多后端
- GGUF 量化（Q2_K–F16）与 KV cache 量化
- 流式 TTS 与 prompt speech 跨会话复用

## 适用场景

- 在本地 CPU/GPU 上离线运行 CosyVoice3 语音合成
- 通过 OpenAI 兼容 API 向应用提供 TTS 服务
- 对模型做 GGUF 量化以降低内存占用
- 长文本流式合成低延迟语音

## 场景标签

`语音合成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L14: C++/GGML port of the Python CosyVoice inference pipeline, currently focused on **CosyVoice3**.
> L19: - A core C/C++ inference library (`cosyvoice`)
> L21: - An OpenAI Speech-compatible API server with embedded WebUI (`cosyvoice-server`)

## 星数曲线

```mermaid
xychart-beta
    title "Lourdle/cosyvoice.cpp 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 63 --> 72
    line [64, 65, 66, 67, 66, 68, 69, 70, 71, 71]
```

2026-12-02 64 → 2026-12-31 71（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7c486a01b40e` · [字段定义](../../DATASET.md)*
