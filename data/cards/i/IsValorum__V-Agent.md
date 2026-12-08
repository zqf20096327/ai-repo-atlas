# IsValorum/V-Agent

⭐ 34 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/IsValorum/V-Agent) · 个人维护

**Windows 本地 AI agent：运行本地 GGUF 模型并赋予工具执行能力**

面向 Windows 10/11 的本地优先 AI agent 桌面应用（Tauri 2 + Python 核心）：通过四个本地引擎（Strata、Strata Rust、llama.cpp、可选 Project Maya）运行 GGUF 模型，或接入 OpenAI/Anthropic/Azure/OpenRouter 等 API。提供 Chat/Light/Standard/Full 四档模式，工具覆盖文件、命令、网页、浏览器与 MCP 服务器，访问范围与审批策略由核心强制执行。更新经 Ed25519 签名验证，无遥测，界面支持 14 种语言。从源码构建需 Python 3.13、Node.js 20+、Rust 与 VS Build Tools。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个本地引擎运行 GGUF 模型，支持自定义预编译引擎
- 内置 7 类 MCP 服务器（网页、文件、浏览器、屏幕、管理员、Hugging Face 等）
- per-action 审批与进程沙箱，服务仅监听 127.0.0.1
- Models 窗口按显存/内存匹配量化下载 Hugging Face 模型

## 适用场景

- 在无网络的本地环境运行模型并让 agent 操作文件与命令
- 以 per-action 审批方式限制 agent 对整机的访问范围
- 导入已有的 GGUF 文件（LM Studio、Hugging Face 缓存等）统一管理

## 场景标签

`推理引擎` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A local-first AI agent for Windows.**
> L68: |**Chat**|Conversation with optional web search and page reading (the globe button). No files, commands or other to
> L74: *Automatic*) are chosen separately and enforced by the core, not only by the interface.

## 星数曲线

```mermaid
xychart-beta
    title "IsValorum/V-Agent 星数(近 16 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5 --> 34
    line [7, 8, 9, 10, 12, 14, 20, 21, 23, 24, 25, 26, 28, 30, 32, 32]
```

2026-11-13 7 → 2026-12-08 32（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `94ff5a4ead43` · [字段定义](../../DATASET.md)*
