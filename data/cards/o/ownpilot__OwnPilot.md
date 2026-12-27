# ownpilot/OwnPilot

⭐ 443 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ownpilot/OwnPilot) · [官网](http://ownpilot.dev/) · 个人维护 · 中文 README

**自托管隐私优先个人 AI 助手平台，带自主 agent 与工具编排**

自托管的个人 AI 助手平台：数据本地保存，通过 4 个原生 provider 与 8 个聚合 provider 及任意 OpenAI 兼容端点接入模型，内置 250+ 工具（33 类）与 MCP 客户端/服务端。提供多类 agent 机制——Soul Agent（身份/心跳/crew 多智能体）、Claw 自主运行时（4 种执行模式、子 agent 编排、审计日志）与编码 agent 编排；另有语音管道、Playwright 浏览器自动化、IoT 边缘设备控制及 Telegram/WhatsApp 通道。MIT 许可，基于 Node.js/TypeScript，提供 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider 接入：4 个原生 + 8 个聚合 + 任意 OpenAI 兼容端点，支持成本/速度/回退路由策略
- 250+ 内置工具经 4 个元工具动态发现，MCP 客户端与服务端双向支持
- Claw 自主 agent：4 种执行模式、子 agent 编排、隔离工作区、逐工具调用审计
- 语音管道（Whisper 转写 + OpenAI TTS）与 Playwright 无头浏览器自动化

## 适用场景

- 自托管一个数据不出本地的个人助理，管理笔记/任务/日历/记忆
- 配置定时或事件驱动的自主 agent 执行监控、简报、代码审查等周期任务
- 通过 Telegram/WhatsApp 与助手对话并转写语音消息
- 用统一界面编排 Claude Code、Codex、Gemini CLI 等编码工具

## 场景标签

`AI 助手` `编码 Agent` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: > Privacy-first personal AI assistant platform with Claw autonomous agents, soul agents, crews, AI agent creator, to
> L23: - **Multi-Provider Support** — 4 native providers (OpenAI, Anthropic, Google, Zhipu) + 8 aggregator providers (Toge
> L24: - **Local AI Support** — Ollama, LM Studio, LocalAI, and vLLM auto-discovery on the local network

## 星数曲线

```mermaid
xychart-beta
    title "ownpilot/OwnPilot 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 433 --> 445
    line [434, 437, 438, 439, 440, 441, 442, 443, 444, 443]
```

2026-11-28 434 → 2026-12-27 443（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `79183aedfd2e` · [字段定义](../../DATASET.md)*
