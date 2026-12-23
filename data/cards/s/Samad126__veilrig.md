# Samad126/veilrig

⭐ 5 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Samad126/veilrig) · 个人维护

**本地运行的 Rust 计算机操作 agent：看屏听声代你点击输入**

以 Rust 编写的 computer-use agent，读取屏幕内容并根据语音或文本指令执行点击、输入、滚动等操作，任务可随时中断。所有能力均以 API 暴露：Rust 库、REST、SSE、WebSocket、MCP 与 CLI。提供 CLI 与桌面两个产品，覆盖 Windows/macOS/Linux，含原生 X11 覆盖层、AI 光标可视化与内置语音转写模型（moonshine/whisper，ONNX 运行时）。支持接入 Anthropic、OpenAI 兼容端点或 Gemini；Linux 支持最完整，Windows/macOS 后端未经人工端到端验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全部能力以 Rust 库、REST、SSE、WebSocket、MCP 与 CLI 形式提供
- 内置语音转写引擎（sherpa-onnx），可离线运行、音频不出本机
- 工具调用在流式返回时即执行，支持语音/文本中途改向与多重中断机制
- 单次 cargo build，无 Electron/JavaScript/web view

## 适用场景

- 用语音或文字让 agent 代为操作屏幕上的应用
- 通过 REST/MCP API 将计算机操作能力集成到自己的流程
- 在无 API key 环境下用本地模型和本地语音模型运行 agent

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: **An open-source, 100 % Rust alternative to OpenAI's Skydive** — a fast, interruptible computer-use agent
> L15: also an API: Rust library, REST, Server-Sent Events, WebSocket, MCP, and a CLI.

## 星数曲线

```mermaid
xychart-beta
    title "Samad126/veilrig 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-18 4 → 2026-12-23 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9c3a9ff33b56` · [字段定义](../../DATASET.md)*
