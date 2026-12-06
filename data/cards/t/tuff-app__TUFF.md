# tuff-app/TUFF

⭐ 83 · Swift · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/tuff-app/TUFF) · [官网](https://tuff-app.github.io/) · 个人维护

**面向 Mac 的本地 LLM 聊天应用，支持从 SSD 流式加载超内存 MoE 模型**

SwiftUI 桌面应用，自带 Swift/Metal 编写的推理引擎，在 Apple Silicon Mac 上本地运行 Qwen、Gemma、GPT-OSS 等模型；通过将 MoE 专家保留在 SSD 并按 token 按需读取，可运行超出内存的模型（如 111 GB 模型在 16 GB MacBook Air 上约 1.7 tokens/s）。功能含带推理/图片与文件附件的聊天、内置网页与文件夹搜索、模型基准测试与排行榜、OpenAI 兼容本地服务器（Background API）、可选外部 provider，以及 `tuff` 命令行工具。需 macOS 15+，应用未公证。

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

- MoE 专家 SSD 流式加载，可运行超出 Mac 内存的模型
- 内置本地 OpenAI 兼容服务器，按请求加载已安装模型
- 网页/文件夹搜索（DuckDuckGo 或 Brave/Tavily）并引用来源
- 模型基准测试与可分享排行榜，含 tuff 命令行

## 适用场景

- 在无网络环境下于 Mac 本地运行大语言模型对话
- 为 agent 或其他应用提供本地 OpenAI 兼容 API 服务
- 在自己 Mac 上测量各模型的推理速度并分享结果

## 场景标签

`聊天机器人` `推理引擎` `模型评测` · 领域:对话与助手

## 证据(README 行号)

> L15: TUFF runs language models on Apple Silicon Macs. The app is SwiftUI and the
> L51: - **Chat** with reasoning, Markdown, math, and image and file attachments.
> L63: - **External providers.** Optional. Chat with models from OpenAI, Anthropic,

## 星数曲线

```mermaid
xychart-beta
    title "tuff-app/TUFF 星数(近 11 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06"]
    y-axis "stars" 58 --> 85
    line [60, 72, 73, 74, 76, 77, 78, 80, 81, 83, 83]
```

2026-11-06 60 → 2026-12-06 83（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c0e99615fb7e` · [字段定义](../../DATASET.md)*
