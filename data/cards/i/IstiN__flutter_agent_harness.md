# IstiN/flutter_agent_harness

⭐ 91 · Dart · MIT · 推送 2026-11-27 · [GitHub](https://github.com/IstiN/flutter_agent_harness) · [官网](https://fa1.dev) · 个人维护

**Dart/Flutter 的跨平台 AI agent harness 与终端编码 agent fa**

为 Dart 与 Flutter 提供的跨平台 AI agent harness：流式 provider 适配器、带原生工具调用的 agent 循环、JSONL 会话持久化、基于 token 的上下文压缩、审批门控、轨迹快照与子 agent 消息机制，架构移植自 pi-mono，核心为纯 Dart，可在 VM、Flutter 桌面/移动端与 web 编译运行。附带 pi 风格终端编码 agent `fa`（TUI 与 headless 模式），并提供 macOS 应用、iOS TestFlight beta 与浏览器内 web demo。安装通过安装脚本或 dart pub global activate。README 中大量篇幅为其自报的 Terminal-Bench 与 ProgramBench 跑分记录。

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

- 纯 Dart 核心，可在 VM/Flutter 桌面与移动端/web 编译
- 支持多家 provider 适配器（Anthropic、Google、Ollama、Codex OAuth、Copilot 设备流等）
- JSONL 会话树持久化，支持分支、导航与 token 触发的自动压缩
- 审批门控（读/写/执行分级、会话模式、危险 bash 拦截）与轨迹快照账本

## 适用场景

- 在 Flutter 应用中接入带工具调用与流式输出的 agent 能力
- 在终端用 fa 进行编码任务并以 headless 模式接入 CI 流程
- 本地通过 Ollama 等运行模型驱动 agent 会话
- 管理多 agent 协作（子 agent 邮箱、A2A 远程端点）

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: Cross-platform AI agent harness for Dart and Flutter — streaming provider
> L110: - **Agent core** (`lib/src/`): the async agent loop, steering + follow-up
> L116: - **Providers**: openai-completions (covers OpenRouter/DeepSeek/Kimi/Grok/…),

## 星数曲线

```mermaid
xychart-beta
    title "IstiN/flutter_agent_harness 星数(近 9 点)"
    x-axis ["2026-10-26", "2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-27", "2026-11-28"]
    y-axis "stars" 83 --> 92
    line [84, 85, 87, 84, 87, 88, 90, 91, 91]
```

2026-10-26 84 → 2026-11-28 91（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `107690caddf5` · [字段定义](../../DATASET.md)*
