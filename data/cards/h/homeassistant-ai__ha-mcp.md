# homeassistant-ai/ha-mcp

⭐ 8,524 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/homeassistant-ai/ha-mcp) · [官网](https://homeassistant-ai.github.io/ha-mcp/) · 组织维护

**让 Claude/ChatGPT 等 AI 助手配置和自动化 Home Assistant 的 MCP 服务器**

面向 Home Assistant 的 MCP 服务器，提供 86 个工具供 AI 客户端调用，覆盖实体搜索、设备控制、自动化/脚本/仪表板管理、历史监控等能力。推荐通过 Home Assistant 内置 Marketplace 安装的 in-process 集成，亦提供 app (add-on)、Docker、PyPI/uvx 等部署方式；支持 webhook 远程访问、本地直连端口、`ha_auth`/OIDC 认证，附 Setup Wizard 生成 15+ 客户端配置。要求 Home Assistant Core 2026.12.1+，仅支持单实例单服务器部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 86 个 MCP 工具，覆盖搜索、控制、管理、监控四类能力
- 支持 Marketplace 集成、app (add-on)、Docker、PyPI/uvx 多种部署方式
- 内置 Setup Wizard 生成 15+ AI 客户端的连接配置
- 支持 secret URL、HA 账户登录、OIDC 三种认证方式

## 适用场景

- 用自然语言让 AI 助手创建和调试家庭自动化
- 通过对话更新 Lovelace 仪表板卡片
- 远程场景下让 ChatGPT/Claude 连接家中的 Home Assistant

## 场景标签

 · 领域:智能家居/AI 工具集成

## 证据(README 行号)

> L5:  # HA-MCP — Manage Home Assistant with AI
> L24: The recommended way to run ha-mcp is the **HA-MCP integration**. It installs into Home Assistant through the built-
> L18:  Configure and automate Home Assistant with Claude, ChatGPT, and other AI assistants.

## 星数曲线

```mermaid
xychart-beta
    title "homeassistant-ai/ha-mcp 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 8025 --> 8569
    line [8070, 8088, 8124, 8136, 8153, 8161, 8185, 8202, 8227, 8253, 8272, 8287, 8311, 8346, 8373, 8386, 8401, 8418, 8432, 8444, 8454, 8472, 8483, 8493, 8504, 8524]
```

2026-11-23 8,070 → 2026-12-22 8,524（+454）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `08749e6fda84` · [字段定义](../../DATASET.md)*
