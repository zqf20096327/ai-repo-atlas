# IstiN/flutter_agent_harness

⭐ 92 · Dart · MIT · 推送 2026-12-04 · [GitHub](https://github.com/IstiN/flutter_agent_harness) · [官网](https://fa1.dev) · 个人维护

**为 Dart/Flutter 开发者提供跨平台 AI agent 框架与终端编码 agent**

面向 Dart 与 Flutter 的跨平台 AI agent harness：提供流式 provider 适配层、带原生工具调用的 agent 循环、JSONL 会话持久化、基于 token 的上下文压缩、审批门与轨迹账本。核心为纯 Dart 实现（无 dart:io），可运行于 VM、Flutter 桌面/移动端与 web。附带 pi 风格的终端编码 agent `fa`（全屏 TUI 与 headless 模式），并提供 fa.dev 的浏览器演示、iOS TestFlight beta、macOS/Windows 应用。README 中大部分基准成绩为自行报告、未提交官方榜单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 Dart 核心：lib/ 无 dart:io 与 Flutter 导入，可编译到 web
- 多 provider 适配：Anthropic、Google、OpenAI 兼容（baseUrl 复用）、Ollama、ChatGPT OAuth 等
- 会话为 append-only JSONL 树，支持分支、标签与 token 阈值自动压缩
- 审批门分级（read/write/exec、yolo/autopilot 等）与危险 bash 拦截器

## 适用场景

- 在 Flutter 应用中接入带工具调用的 agent 循环与会话持久化
- 在终端用 fa 以 TUI 或 headless 方式运行编码 agent
- 通过 A2A 与文件收件箱让多个 agent 实例互相通信

## 场景标签

`Agent 框架` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: Cross-platform AI agent harness for Dart and Flutter — streaming provider
> L117: - **Providers**: openai-completions (covers OpenRouter/DeepSeek/Kimi/Grok/…),
> L152: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "IstiN/flutter_agent_harness 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-27", "2026-12-03", "2026-12-05"]
    y-axis "stars" 83 --> 93
    line [87, 84, 87, 88, 90, 91, 92, 92]
```

2026-11-02 87 → 2026-12-05 92（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `47b3211aa414` · [字段定义](../../DATASET.md)*
