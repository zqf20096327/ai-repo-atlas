# asher/gmlx

⭐ 58 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/asher/gmlx) · [官网](https://asher.github.io/gmlx/) · 个人维护

**Apple Silicon 上运行 K/IQ 量化 GGUF 模型的本地推理平台**

gmlx 是面向 Apple Silicon Mac 的本地推理平台：在终端或浏览器与开放模型对话，通过 OpenAI 与 Anthropic 兼容 API 提供服务，支持接入编码 agent、语音对话与 LoRA 微调。基于 MLX 的 Metal 内核运行社区发布的 K-quant 与 IQ-quant GGUF 文件，支持从磁盘流式加载超出内存的 MoE 模型。需 Apple Silicon Mac 且 macOS 26.2+，提供 Homebrew、uv、pip 安装途径与 Python API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一服务器提供 OpenAI/Anthropic 兼容 API，含工具、结构化输出与视觉
- 支持图像生成、视频生成、嵌入、重排、语音转写与合成，可组成本地 RAG/语音栈
- 量化模型上的 LoRA 训练与从大模型蒸馏
- gmlx pull 按内存推荐并下载模型，gmlx validate 预检文件可否加载

## 适用场景

- 在 Mac 本地终端或浏览器与 GGUF 模型对话
- 本地起服务接入编码 agent 与聊天应用
- 搭建本地 RAG 与语音助手技术栈
- 对量化模型做 LoRA 微调

## 场景标签

`推理引擎` `微调` `RAG` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L11: gmlx is a local inference platform. Chat with an open model in the terminal
> L12: or your browser, serve it over OpenAI and Anthropic compatible APIs, connect
> L81: - One server for OpenAI Chat Completions, OpenAI Responses and Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "asher/gmlx 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 48 --> 59
    line [49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 57, 58, 58]
```

2026-11-19 49 → 2026-12-18 58（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `6af6db7c528d` · [字段定义](../../DATASET.md)*
