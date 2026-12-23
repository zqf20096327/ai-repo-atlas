# scouzi1966/maclocal-api

⭐ 357 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/scouzi1966/maclocal-api) · 个人维护

**把 Apple Silicon Mac 变成 OpenAI 兼容本地 AI 服务器的 CLI**

AFM 是一个 Swift 编写的 macOS 本地推理服务工具：将 Hugging Face MLX 模型与 Apple Foundation Models（含 .fmadapter LoRA）通过统一的 OpenAI 兼容 API 暴露在 127.0.0.1:9999，另提供 Gateway 模式聚合 Ollama、LM Studio、Jan 等本地服务器。API 覆盖 chat/completions（流式、工具调用、结构化输出、logprobs）、embeddings、OCR、语音转写/合成、文生图。支持 Homebrew 与 pip 安装，要求 Apple Silicon 与 macOS 26+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容 API：chat/completions、embeddings、OCR、语音、文生图等端点
- 多运行时：MLX、Apple Foundation Models、DwarfStar、Gateway 聚合本地服务器
- 工具调用：原生格式自动检测、repair/raw 模式、流式 tool-call 增量
- 内置 WebUI、TUI 终端聊天与确定性本地评测套件

## 适用场景

- 在 Mac 本地跑 MLX 模型并接入已有的 OpenAI 兼容客户端
- 通过单一端点为 agent 提供本地工具调用与结构化输出
- 用内置评测套件对比不同 MLX 模型的确定性表现
- 为 RAG 应用生成本地 embeddings 与 OCR 服务

## 场景标签

`推理引擎` `模型评测` `图像生成` `语音识别` · 领域:评测与运维

## 证据(README 行号)

> L39: AFM turns an Apple Silicon Mac into a private, OpenAI-compatible AI server. Run Hugging Face MLX models or Apple’s 
> L177: |**Apple Foundation Models**|Zero-download system model and `.fmadapter` LoRA adapters|`afm`|

## 星数曲线

```mermaid
xychart-beta
    title "scouzi1966/maclocal-api 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 352 --> 358
    line [354, 353, 354, 355, 354, 355, 356, 357, 357]
```

2026-11-24 354 → 2026-12-23 357（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7b212ecf59c8` · [字段定义](../../DATASET.md)*
