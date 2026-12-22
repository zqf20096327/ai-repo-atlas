# pepe-agent/pepe

⭐ 77 · Elixir · MIT · 推送 2026-12-16 · [GitHub](https://github.com/pepe-agent/pepe) · [官网](https://pepe-agent.com) · 个人维护

**给开发者的自托管 AI agent 运行时：定义 agent、接任意模型、跑工具调用循环**

Elixir/OTP 编写的 AI agent 运行时，核心机制为每会话一个轻量进程与监督树崩溃隔离。定义 agent 后通过 OpenAI Chat Completions 协议接入任意兼容模型，运行工具调用循环，支持目标驱动模式（由独立 reviewer 模型调用判定完成标准）。对外暴露多种接口：Phoenix LiveView 仪表盘、OpenAI 兼容 HTTP、WebSocket 流式、Telegram/WhatsApp/Slack 等渠道、CLI 与编辑器 ACP。提供自包含二进制、Docker 镜像与源码运行三种方式，部分 provider 未经验证需社区确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每会话一个轻量进程，监督机制隔离单会话崩溃
- 统一走 OpenAI Chat Completions 协议，兼容端点零代码接入
- 目标驱动执行：独立 reviewer 模型按成功标准判定，带尝试上限
- 多种接入面：仪表盘、OpenAI 兼容 HTTP、WebSocket、Telegram/WhatsApp、CLI、编辑器 ACP

## 适用场景

- 自托管一个可接本地或云端模型的 agent 服务
- 把 ERP/数据库接到能回答团队问题的 agent 上
- 在 WhatsApp 上搭建客服 agent 并按项目计量计费
- 用目标加成功标准让 agent 自动迭代直到完成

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
    x-axis ["2026-11-23", "2026-11-25", "2026-12-07", "2026-12-20", "2026-12-22"]
    y-axis "stars" 73 --> 78
    line [74, 75, 76, 77, 77]
```

2026-11-23 74 → 2026-12-22 77（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bdaab01c65a9` · [字段定义](../../DATASET.md)*
