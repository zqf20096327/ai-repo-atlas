# scouzi1966/maclocal-api

⭐ 357 · Swift · MIT · 推送 2026-12-21 · [GitHub](https://github.com/scouzi1966/maclocal-api) · 个人维护

**把 Apple Silicon Mac 变成本地 OpenAI 兼容推理服务器的 CLI**

AFM（maclocal-api）是一个 Swift 编写的本地 AI 基础设施工具，将 Mac 上的 MLX 模型与 Apple 设备端 Foundation Models 聚合为单一 OpenAI 兼容 API 端点（127.0.0.1:9999/v1）。支持聊天、流式、工具调用、结构化输出、推理、logprobs、前缀缓存与并发解码；提供 Vision OCR、语音转写、嵌入、文生图等端点及内置 WebUI 与终端 TUI。面向需要私有本地推理、对接现有 OpenAI 兼容客户端的开发者。要求 Apple Silicon Mac 与 macOS 26+、Swift 6.2+；正在迁移到基于 AFMKit 的两层架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地推理，无需云账号或 API key，原生 Swift 可执行文件无 Python 服务运行时
- 统一暴露 Apple Foundation Models、MLX、DwarfStar 与 Gateway（聚合 Ollama/LM Studio 等）四种运行时
- API 覆盖 chat/completions、embeddings、OCR、语音转写/TTS、文生图等端点
- 内置确定性本地模型评测套件与 91 个标注变体

## 适用场景

- 在 Mac 上私有运行本地模型并接入现有 OpenAI 兼容客户端与 SDK
- 为多轮工具调用 agent 提供本地推理后端
- 本地评测 MLX 模型并生成 HTML 报告
- 终端内私密全屏聊天而不启动 HTTP 服务

## 场景标签

`推理引擎` `模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L39: AFM turns an Apple Silicon Mac into a private, OpenAI-compatible AI server. Run Hugging Face MLX models or Apple’s 
> L43: - Chat, streaming, tools, structured output, reasoning, and logprobs
> L179: |**Gateway**|One model list for Ollama, LM Studio, Jan, and other local servers|`afm --gateway`|

## 星数曲线

```mermaid
xychart-beta
    title "scouzi1966/maclocal-api 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 352 --> 358
    line [354, 353, 354, 355, 354, 355, 356, 357, 357]
```

2026-11-23 354 → 2026-12-22 357（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1526c8e9f9f2` · [字段定义](../../DATASET.md)*
