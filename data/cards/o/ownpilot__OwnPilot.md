# ownpilot/OwnPilot

⭐ 444 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ownpilot/OwnPilot) · [官网](http://ownpilot.dev/) · 个人维护

**自托管的隐私优先个人 AI 助理平台，带自主 Agent 与工具编排**

以 Node.js/TypeScript 实现的自托管个人 AI 助理平台：内置 250+ 工具（33 类）、soul/claw 两类自主 Agent（心跳周期、crew 多 Agent 协作、子 Agent 编排、审批与预算限制）、MCP 客户端/服务端、语音管线（Whisper 转写与 TTS）、Playwright 浏览器自动化、MQTT IoT 设备控制，以及 Telegram/WhatsApp 接入。数据由用户自行托管。个人数据模块（笔记/任务/日历/记忆等）与扩展、技能体系共同构成助理的知识与自动化底座。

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

- 4 个原生 + 8 个聚合 provider 及任意 OpenAI 兼容端点，多策略路由
- 250+ 内置工具通过 4 个元工具动态发现，含 MCP 双向集成
- Claw 自主 Agent：4 种执行模式、工作区隔离、人工审批升级流
- 5 级自主度控制与风险评分、审批工作流

## 适用场景

- 自托管一个连接 Telegram/WhatsApp 的个人助理
- 运行定时心跳的自主 Agent 处理监控与简报任务
- 通过 Web UI 编排 Claude Code/Codex/Gemini CLI 编码会话
- 用自然语言创建和管理多 Agent crew

## 场景标签

`AI 助手` `多智能体` `浏览器自动化` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: > Privacy-first personal AI assistant platform with Claw autonomous agents, soul agents, crews, AI agent creator, to
> L23: - **Multi-Provider Support** — 4 native providers (OpenAI, Anthropic, Google, Zhipu) + 8 aggregator providers (Toge
> L85: - **Unified Autonomous Runtime** — Each Claw agent combines LLM reasoning, isolated workspace, 250+ tools, CLI acce

## 星数曲线

```mermaid
xychart-beta
    title "ownpilot/OwnPilot 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-23", "2026-12-26"]
    y-axis "stars" 433 --> 445
    line [434, 437, 438, 439, 440, 441, 442, 443, 444]
```

2026-11-27 434 → 2026-12-26 444（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `1323d7c0661d` · [字段定义](../../DATASET.md)*
