# nickytonline/clawcut

⭐ 9 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/nickytonline/clawcut) · [官网](https://www.nickyt.co/blog/i-built-an-agentic-video-editor-without-reading-the-code/) · 个人维护

**本地优先的录屏解说视频编辑器，可接入 agent 协助剪辑**

基于 Electron 的桌面视频编辑器，面向软件演示视频：剪切屏幕录制、对齐配音、导出 MP4，支持多轨时间线、预览、撤销与工程管理，运行在 Windows/Linux/macOS 本地。剪辑、预览、导出与本地 MCP 均可不依赖 Docker、OpenShell 或 AI 模型运行；内置 OpenClaw agent 需启动 Docker 与 Ollama 并拉取本地模型（qwen2.5:7b），也可通过 MCP 将 Codex、Claude Code 等客户端接入编辑器，编辑默认处于 Review 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多轨时间线剪辑、配音对齐与 MP4 导出
- 内置 OpenClaw agent，通过本地模型（Ollama）读取时间线并执行编辑
- 通过 MCP 连接外部 agent 客户端（如 Codex、Claude Code）
- 核心剪辑功能无需 Docker/OpenShell/AI 模型即可运行

## 适用场景

- 在本地剪切屏幕录制并配解说导出演示视频
- 用自然语言询问或操作当前时间线工程
- 让外部编码 agent 客户端以只读方式描述工程内容

## 场景标签

 · 领域:桌面工具/视频编辑

## 证据(README 行号)

> L3: **A local-first video editor for narrated software demos on Windows, Linux and macOS.**
> L37: Timeline editing, preview, export and local MCP work without Docker, OpenShell or an AI model.
> L44: To use the built-in **OpenClaw** agent, start Docker and Ollama.

## 星数曲线

```mermaid
xychart-beta
    title "nickytonline/clawcut 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 10
    line [4, 5, 9, 9]
```

2026-12-26 4 → 2026-12-31 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `578e6d4a80f9` · [字段定义](../../DATASET.md)*
