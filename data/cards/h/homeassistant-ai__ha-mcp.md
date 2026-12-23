# homeassistant-ai/ha-mcp

⭐ 8,536 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/homeassistant-ai/ha-mcp) · [官网](https://homeassistant-ai.github.io/ha-mcp/) · 组织维护

**让 AI 助手通过 MCP 管理与自动化 Home Assistant 的服务器**

为 Home Assistant 提供 MCP 服务器的集成组件：内置 86 个工具，AI 客户端（Claude、ChatGPT、Cursor 等）通过连接 URL 接入后，可用自然语言创建自动化、编辑仪表盘、调试执行轨迹。推荐以 HA-MCP 集成方式经内置 Marketplace 安装，在 Home Assistant 进程内运行；另提供 app（add-on）、Docker、PyPI/uvx 等独立运行方式，支持本地端口与 webhook 远程接入，远程访问可经 Nabu Casa、Webhook Proxy 或 OpenAI Tunnel。要求 Home Assistant Core 2026.12.1+，同一实例仅支持运行一个服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 86 个工具供 AI 客户端调用，覆盖自动化创建、仪表盘编辑与调试
- 通过 Home Assistant 内置 Marketplace 安装，支持 OS/Supervised/Container/Core 全部安装类型
- 多种安装形态：in-process 集成、app（add-on）、Docker、PyPI/uvx
- Setup Wizard 为 15+ 客户端生成配置，支持 OIDC 认证与远程访问（Nabu Casa/Webhook Proxy/OpenAI Tunnel）

## 适用场景

- 用自然语言让 Claude 创建或修改 Home Assistant 自动化
- 让 AI 帮忙排查自动化不触发的执行轨迹问题
- 在无公网 IP 的环境下通过隧道把本地 HA 接入 ChatGPT 连接器

## 场景标签

 · 领域:智能家居/AI 接入基础设施

## 证据(README 行号)

> L5:  # HA-MCP — Manage Home Assistant with AI
> L18:  Configure and automate Home Assistant with Claude, ChatGPT, and other AI assistants.
> L24: The recommended way to run ha-mcp is the **HA-MCP integration**. It installs into Home Assistant through the built-

## 星数曲线

```mermaid
xychart-beta
    title "homeassistant-ai/ha-mcp 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 8024 --> 8582
    line [8070, 8088, 8124, 8136, 8153, 8161, 8185, 8202, 8227, 8253, 8272, 8287, 8311, 8346, 8373, 8386, 8401, 8418, 8432, 8444, 8454, 8472, 8483, 8493, 8504, 8524, 8536]
```

2026-11-24 8,070 → 2026-12-23 8,536（+466）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4fbcfd801e2d` · [字段定义](../../DATASET.md)*
