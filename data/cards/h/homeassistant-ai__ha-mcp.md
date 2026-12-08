# homeassistant-ai/ha-mcp

⭐ 8,346 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/homeassistant-ai/ha-mcp) · [官网](https://homeassistant-ai.github.io/ha-mcp/) · 组织维护

**通过 MCP 让 AI 助手配置和自动化 Home Assistant**

HA-MCP 是一个 MCP 服务器，提供 87 个工具，使 Claude、ChatGPT 等 AI 客户端能够通过自然语言配置和自动化 Home Assistant（创建自动化、编辑仪表盘、调试执行轨迹、更新脚本等）。推荐安装方式为 Home Assistant 内置 Marketplace 中的 in-process 集成，支持 OS/Supervised/Container/Core 全部安装类型；另提供 app(add-on)、Docker、PyPI/uvx 等独立服务器方式，并配有面向 15+ 客户端的 Setup Wizard、Webhook 远程访问与 OIDC 认证。本地 stdio 方式已标记为弃用。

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

- 提供 87 个 MCP 工具管理 Home Assistant
- 通过 Marketplace 集成在 Home Assistant 内以 in-process 方式运行
- Setup Wizard 支持 15+ AI 客户端的连接配置
- 支持 Nabu Casa/Webhook Proxy/OpenAI Tunnel 等远程访问方式

## 适用场景

- 用自然语言让 AI 创建和修改家庭自动化
- 让 AI 分析自动化执行轨迹并排查故障
- 向 ChatGPT 等 client 暴露本地 Home Assistant 的远程访问入口

## 场景标签

 · 领域:智能家居/AI 工具接入

## 证据(README 行号)

> L5:  # HA-MCP — Manage Home Assistant with AI
> L18:  Configure and automate Home Assistant with Claude, ChatGPT, and other AI assistants.
> L24: The recommended way to run ha-mcp is the **HA-MCP integration**. It installs into Home Assistant through the built-

## 星数曲线

```mermaid
xychart-beta
    title "homeassistant-ai/ha-mcp 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5225 --> 8591
    line [5505, 6551, 7225, 7675, 7749, 7814, 7868, 7907, 7951, 7984, 8000, 8021, 8035, 8070, 8088, 8124, 8136, 8153, 8161, 8185, 8202, 8227, 8253, 8272, 8287, 8311, 8311]
```

2026-11-08 5,505 → 2026-12-08 8,311（+2,806）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `cc7fee1d37fa` · [字段定义](../../DATASET.md)*
