# IstiN/flutter_agent_harness

⭐ 97 · Dart · MIT · 推送 2026-12-30 · [GitHub](https://github.com/IstiN/flutter_agent_harness) · [官网](https://fa1.dev) · 个人维护

**Dart/Flutter 跨平台 AI agent 框架，附终端编码 CLI**

面向 Dart/Flutter 开发者的 AI agent harness 库：提供流式 provider 适配器、带原生工具调用的 agent 循环、JSONL 会话持久化与基于 token 的上下文压缩。核心为纯 Dart 实现（无 dart:io / Flutter 依赖），可运行于 VM、桌面/移动端与 web；同时附带 pi 风格终端编码 agent `fa`（TUI 与 headless 模式）、审批分级、子代理与 MCP/A2A 支持，另有 iOS TestFlight 与 macOS/Windows 桌面应用分发。架构移植自 pi-mono。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Dart 核心，VM/Flutter 桌面移动/web 三端可编译
- 原生工具调用适配（OpenAI tools / Anthropic tool_use / Google functionCalling）
- append-only JSONL 会话树（分支、标签）与 token 阈值自动压缩
- 审批分级门（read/write/exec 与 yolo/autopilot 等会话模式）

## 适用场景

- 在 Flutter 应用中接入流式 agent 与工具调用循环
- 用终端 CLI `fa` 做编码助手并持久化会话
- 通过 fa serve --a2a 将 agent 挂载为远程端点
- 多 provider 环境（OpenRouter/Anthropic/Ollama 等）统一会话管理

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: Cross-platform AI agent harness for Dart and Flutter — streaming provider
> L117: - **Providers**: openai-completions (covers OpenRouter/DeepSeek/Kimi/Grok/…),
> L156: dart pub global activate flutter_agent_harness  # fa + fah on your PATH

## 星数曲线

```mermaid
xychart-beta
    title "IstiN/flutter_agent_harness 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-22", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 90 --> 98
    line [91, 92, 94, 95, 96, 97, 97]
```

2026-12-02 91 → 2026-12-31 97（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c76710bc2dcc` · [字段定义](../../DATASET.md)*
