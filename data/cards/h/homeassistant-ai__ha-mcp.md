# homeassistant-ai/ha-mcp

⭐ 8,454 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/homeassistant-ai/ha-mcp) · [官网](https://homeassistant-ai.github.io/ha-mcp/) · 组织维护

**让 AI 助手通过 MCP 配置和自动化 Home Assistant 的服务器**

为 Home Assistant 提供 MCP 服务器的集成项目，提供 87 个工具供 Claude、ChatGPT 等 MCP 客户端调用，覆盖实体搜索、设备控制、自动化/脚本/仪表板管理与历史监控。推荐安装方式为 Home Assistant 内置 Marketplace 的 in-process 集成，另提供 app（add-on）、Docker、PyPI/uvx 等 HTTP 服务器方式，并配有针对 15+ 客户端的 Setup Wizard 与远程访问方案（Nabu Casa、Webhook Proxy、OpenAI Tunnel、OIDC）。要求 Home Assistant Core 2026.12.1+，同一实例仅支持运行一个服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 87 个 MCP 工具覆盖搜索、控制、管理、监控四类能力
- 通过 Marketplace 安装的 in-process 集成，适配 HA OS/Supervised/Container/Core
- 提供 15+ AI 客户端的 Setup Wizard 配置生成
- 支持 Nabu Casa、Webhook Proxy、OpenAI Tunnel 等多种远程访问路径

## 适用场景

- 用自然语言让 Claude 创建和修改 Home Assistant 自动化
- 让 AI 客户端调试不工作的自动化并分析执行轨迹
- 通过仪表板卡片、脚本、助手的对话式批量配置

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  # HA-MCP — Manage Home Assistant with AI
> L18:  Configure and automate Home Assistant with Claude, ChatGPT, and other AI assistants.
> L24: The recommended way to run ha-mcp is the **HA-MCP integration**. It installs into Home Assistant through the built-

## 星数曲线

```mermaid
xychart-beta
    title "homeassistant-ai/ha-mcp 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 7901 --> 8504
    line [7951, 7984, 8000, 8021, 8035, 8070, 8088, 8124, 8136, 8153, 8161, 8185, 8202, 8227, 8253, 8272, 8287, 8311, 8346, 8373, 8386, 8401, 8418, 8432, 8444, 8454]
```

2026-11-18 7,951 → 2026-12-17 8,454（+503）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `07fb5c49e9a7` · [字段定义](../../DATASET.md)*
