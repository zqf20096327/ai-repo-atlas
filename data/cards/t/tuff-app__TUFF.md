# tuff-app/TUFF

⭐ 89 · Swift · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/tuff-app/TUFF) · [官网](https://tuff-app.github.io/) · 个人维护

**在 Apple Silicon Mac 上本地运行 LLM 的桌面应用**

TUFF 是面向 Apple Silicon Mac 的本地大模型运行与聊天应用，SwiftUI 界面加自研 Swift/Metal 推理引擎，未采用 MLX 或 llama.cpp。核心机制是把 MoE 模型的专家权重保留在 SSD，按 token 读取所需专家，使超出内存的模型可在 16 GB 机型运行。功能含带推理与附件的聊天、网页与文件夹搜索、模型基准测试、本地 OpenAI 兼容后台服务器及 `tuff` 命令行。仅支持 macOS 15 及以上，应用未经公证，通过 Release ZIP 或 Homebrew 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 Swift/Metal 推理引擎，从 SSD 流式读取 MoE 专家
- 111 GB 模型可在 16 GB 内存 MacBook Air 运行（约 1.7 tokens/s）
- 本地 OpenAI 兼容服务器与 `tuff` 命令行工具
- 支持 OpenAI/Anthropic/OpenRouter/Ollama/LM Studio 作为可选外部提供方

## 适用场景

- 在 Mac 上离线运行 Qwen、Gemma、GPT-OSS 等模型进行对话
- 给本机 agent 或其他应用提供 OpenAI 兼容的本地 API
- 对自己 Mac 上的模型跑基准并分享到排行榜
- 在内存有限的 MacBook Air 上运行超出内存的大模型

## 场景标签

`推理引擎` `聊天机器人` `模型评测` · 领域:对话与助手

## 证据(README 行号)

> L15: TUFF runs language models on Apple Silicon Macs. The app is SwiftUI and the
> L60: - **Background API.** A local OpenAI-compatible server for agents and other
> L63: - **External providers.** Optional. Chat with models from OpenAI, Anthropic,

## 星数曲线

```mermaid
xychart-beta
    title "tuff-app/TUFF 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-28"]
    y-axis "stars" 77 --> 90
    line [78, 80, 81, 83, 84, 85, 86, 87, 88, 89, 89]
```

2026-11-29 78 → 2026-12-28 89（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `41c5ee5f80b1` · [字段定义](../../DATASET.md)*
