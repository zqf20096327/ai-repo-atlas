# tuff-app/TUFF

⭐ 89 · Swift · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/tuff-app/TUFF) · [官网](https://tuff-app.github.io/) · 个人维护

**在 Apple Silicon Mac 上本地运行大模型的桌面聊天应用**

面向 Mac 的本地 LLM 应用，SwiftUI 界面 + 自研 Swift/Metal 推理引擎，通过把 MoE 专家权重留在 SSD 并按 token 读取，运行超过内存容量的模型。功能含聊天（推理/Markdown/图片文件附件）、网页与文件夹搜索、模型基准测试与排行榜、本地 OpenAI 兼容 API 服务器，以及可选接入外部服务商。仅支持 macOS 15+ 的 Apple Silicon Mac；应用未经公证，源码构建需 Xcode。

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

- MoE 专家权重从 SSD 流式读取，111 GB 模型可在 16 GB 内存 Mac 上运行
- 本地 OpenAI 兼容后台 API 服务器，供 agent 等应用调用
- 支持网页搜索（DuckDuckGo/Brave/Tavily）与本地文件夹检索并给出引用
- 内置基准测试与 tuff 命令行（prompt/bench/serve）

## 适用场景

- 在 Mac 上离线与本地模型对话，数据不出本机
- 为本地 agent 提供按需加载模型的 OpenAI 兼容接口
- 测试各模型在自己 Mac 上的运行速度并分享结果

## 场景标签

`聊天机器人` `推理引擎` `模型评测` · 领域:对话与助手

## 证据(README 行号)

> L15: TUFF runs language models on Apple Silicon Macs. The app is SwiftUI and the
> L63: - **External providers.** Optional. Chat with models from OpenAI, Anthropic,

## 星数曲线

```mermaid
xychart-beta
    title "tuff-app/TUFF 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22"]
    y-axis "stars" 77 --> 90
    line [78, 80, 81, 83, 84, 85, 86, 87, 88, 89]
```

2026-11-23 78 → 2026-12-22 89（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a4f628c95ebf` · [字段定义](../../DATASET.md)*
