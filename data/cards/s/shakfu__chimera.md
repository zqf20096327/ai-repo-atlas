# shakfu/chimera

⭐ 15 · C++ · MIT · 推送 2026-12-15 · [GitHub](https://github.com/shakfu/chimera) · 个人维护

**本地多模态推理多合一工具：文本/语音/图像/嵌入/RAG 单进程运行**

将 llama.cpp、whisper.cpp、stable-diffusion.cpp、SQLite 与 sqlite-vec 静态链接为一个 C++ 可执行文件（另产出 libchimera.a 静态库供嵌入）。单进程提供文本生成、交互式聊天（持久 KV 缓存与历史）、语音转录、文生图、嵌入、向量库（KNN 检索）以及 OpenAI 兼容 HTTP 服务器，端点覆盖 chat/completions、embeddings、audio/transcriptions、images/generations，并含 Anthropic 兼容路由。面向需要同时运行多种 ggml 模态的 CLI 用户与 C++ 开发者；无 GUI，通过 make 从源码构建，可选 CUDA/ROCm/SYCL/Vulkan/Metal 后端目标。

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

- 单二进制整合 llama.cpp、whisper.cpp、stable-diffusion.cpp，共享一份 ggml 后端与一个 SQLite 库
- OpenAI 兼容 HTTP 服务器覆盖文本、音频、图像、嵌入与 RAG 路由，可接任意 OpenAI 客户端
- CPU/CUDA/ROCm/SYCL/Vulkan/Metal 各有构建目标，libchimera.a 支持嵌入到其他 C++ 程序
- 聊天历史、嵌入缓存与向量库集合存于同一 SQLite 文件，sqlite-vec 提供 ANN 搜索

## 适用场景

- 在一台无 Python/Node 运行时的机器上跑文本、语音、图像推理
- 用一个进程同时提供多种模态的 OpenAI 兼容 API
- 在本地构建带持久历史的个人 RAG 向量索引
- 从自己的 C++ 进程调用 llama.cpp/whisper.cpp/sd.cpp 引擎

## 场景标签

`图像生成` `RAG` `语音识别` `多模态` · 领域:内容生成

## 证据(README 行号)

> L3: chimera is a statically linked C++ inference multitool for local ggml-backed models.
> L13: - an OpenAI-compatible HTTP server for all of the above
> L64: - `chimera serve` is OpenAI-compatible for every modality. It serves `/v1/chat/completions`, `/v1/embeddings`, `/v1

## 星数曲线

```mermaid
xychart-beta
    title "shakfu/chimera 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-06", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `9c4dc7f1f98b` · [字段定义](../../DATASET.md)*
