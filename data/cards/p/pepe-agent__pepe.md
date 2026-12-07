# pepe-agent/pepe

⭐ 76 · Elixir · MIT · 推送 2026-12-05 · [GitHub](https://github.com/pepe-agent/pepe) · [官网](https://pepe-agent.com) · 个人维护

**Elixir/OTP AI agent 运行时：定义 agent、接入模型并运行工具调用循环**

以 Elixir/OTP 实现的 agent 运行时：每段会话一个轻量进程并带监督隔离，通过 OpenAI Chat Completions 协议接入任意兼容端点，运行工具调用循环，并提供目标驱动模式（由独立 reviewer 模型判定完成标准）。对外暴露 Web dashboard、OpenAI 兼容 HTTP、WebSocket、Telegram、WhatsApp、CLI 与编辑器 ACP 等多种入口，支持语音转写与语音回复、计用量 API、技能/插件市场。提供自包含二进制、Docker 镜像与源码运行三种方式；多数 provider 接入尚待社区验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每会话一进程 + OTP 监督隔离崩溃
- OpenAI Chat Completions 协议兼容多端点，零代码切换
- 目标驱动模式：独立 reviewer 模型判定完成标准
- 多种入口：dashboard、HTTP/WebSocket、Telegram、WhatsApp、CLI、ACP

## 适用场景

- 把 ERP 和数据库接到 agent 供团队提问
- 在 WhatsApp 上跑客服 agent 并按用量向客户计费
- 通过 Telegram 语音指令驱动 agent 执行任务
- 用目标+验收标准让 agent 反复尝试直至达成

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An Elixir/OTP AI agent runtime. Define agents, connect to any model, and run a tool-calling loop.
> L51: Everything talks to providers over the **OpenAI Chat Completions** protocol, so
> L43: |**OpenAI-compatible HTTP**|`POST /v1/chat/completions`, `GET /v1/models`|Point any OpenAI SDK / LangChain / `curl`

## 星数曲线

```mermaid
xychart-beta
    title "pepe-agent/pepe 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-14", "2026-11-25", "2026-12-07"]
    y-axis "stars" 68 --> 77
    line [69, 73, 74, 75, 76]
```

2026-11-07 69 → 2026-12-07 76（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b53301069e4f` · [字段定义](../../DATASET.md)*
