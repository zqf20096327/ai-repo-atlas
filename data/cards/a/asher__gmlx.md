# asher/gmlx

⭐ 58 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/asher/gmlx) · [官网](https://asher.github.io/gmlx/) · 个人维护

**macOS 上本地运行与微调 K/IQ GGUF 模型的推理平台**

面向 macOS（Apple Silicon）的本地推理平台：直接加载 K-quant/IQ-quant GGUF 文件，在 MLX Metal 内核上运行，提供终端/浏览器聊天、兼容 OpenAI 与 Anthropic 的 API 服务、语音对话、图像与视频生成，以及基于量化 GGUF 权重的 LoRA 微调与蒸馏。内置本地服务器支持多模型驻留、连续批处理、提示缓存与 Prometheus 指标。要求 Apple Silicon Mac 与 macOS 26.2+，图像/视频生成另有芯片与内存要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需转换直接加载 56 种 GGUF 架构，运行于 MLX Metal 内核
- 单端口提供 OpenAI/Anthropic 兼容 API，含工具调用、视觉与音频
- 支持 12 个编码代理客户端的一键接入与 Apple 容器模式
- 量化权重上直接 LoRA 训练与离线蒸馏

## 适用场景

- 在 Mac 本地跑开源模型并通过 API 接入编码代理
- 为本地 RAG 与语音应用同端口部署嵌入/重排/语音服务
- 对量化 GGUF 模型做 LoRA 微调与蒸馏
- 在 ComfyUI 中本地生成图像与视频

## 场景标签

`推理引擎` `微调` `语音 Agent` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L9: Run, serve and fine-tune GGUF models natively on Apple Silicon.
> L11: gmlx is a local inference platform for macOS. Chat with an open model in
> L81: - One port for OpenAI Chat Completions, OpenAI Responses, Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "asher/gmlx 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 48 --> 59
    line [49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 57, 58, 58]
```

2026-11-20 49 → 2026-12-19 58（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `d2929fdd3e10` · [字段定义](../../DATASET.md)*
