# homeassistant-ai/ha-mcp

⭐ 8,483 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/homeassistant-ai/ha-mcp) · [官网](https://homeassistant-ai.github.io/ha-mcp/) · 组织维护

**让 AI 助手通过 MCP 控制与配置 Home Assistant 的服务器**

提供 86 个工具的 MCP 服务器，使 Claude、ChatGPT 等 MCP 客户端能以自然语言查询实体、控制设备、管理自动化、脚本、仪表盘、日历、蓝图，并监控历史统计与自动化 trace。首选安装方式为 Home Assistant 内置 Marketplace 的 in-process 集成，另提供 app(add-on)、Docker、PyPI/uvx 等独立服务器方式；支持 Secret URL、HA 账号认证或 OIDC 门禁远程接入。要求 Home Assistant 2026.12.1 以上；每实例仅支持运行一个服务器，本地 stdio 方式已标记 deprecated。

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

- 86 个 MCP 工具覆盖搜索、控制、管理、监控四类能力
- 通过 Home Assistant Marketplace 集成 in-process 运行，适配 OS/Supervised/Container/Core
- 支持 Nabu Casa、Webhook Proxy、Cloudflare Tunnel 等远程接入路径
- Setup Wizard 为 15+ 种 MCP 客户端生成配置

## 适用场景

- 用自然语言让 AI 创建和修改家庭自动化
- 让 AI 分析自动化执行 trace 并排查故障
- 把 Home Assistant 接入 Claude Desktop、ChatGPT 等 MCP 客户端

## 场景标签

 · 领域:智能家居/AI 接入

## 证据(README 行号)

> L5:  # HA-MCP — Manage Home Assistant with AI
> L18:  Configure and automate Home Assistant with Claude, ChatGPT, and other AI assistants.
> L24: The recommended way to run ha-mcp is the **HA-MCP integration**. It installs into Home Assistant through the built-

## 星数曲线

```mermaid
xychart-beta
    title "homeassistant-ai/ha-mcp 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 7936 --> 8520
    line [7984, 8000, 8021, 8035, 8070, 8088, 8124, 8136, 8153, 8161, 8185, 8202, 8227, 8253, 8272, 8287, 8311, 8346, 8373, 8386, 8401, 8418, 8432, 8444, 8454, 8472]
```

2026-11-19 7,984 → 2026-12-18 8,472（+488）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d22077cd2dd7` · [字段定义](../../DATASET.md)*
