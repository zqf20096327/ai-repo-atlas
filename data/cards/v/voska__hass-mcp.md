# voska/hass-mcp

⭐ 353 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/voska/hass-mcp) · 个人维护

**让 Claude 等 LLM 通过 MCP 查询和控制 Home Assistant 的服务器**

一个 Model Context Protocol 服务器，将 Home Assistant 实例暴露给 Claude Desktop、Cursor、Claude Code 等 MCP 客户端，提供约 30 个工具：读取实体状态、控制设备、管理自动化、查看执行 trace 与错误日志、查询历史与统计、实时编辑 Lovelace 仪表盘。支持 stdio 与流式 HTTP 两种传输，Docker 与 uvx 两种运行方式，可通过环境变量禁用部分工具以适配小型本地模型。前提是拥有带长期访问令牌的 Home Assistant 实例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 30 个 MCP 工具：实体查询/控制、自动化管理与 trace 检查、历史与统计查询
- 支持 stdio 与流式 HTTP 传输，无状态模式可水平扩展
- 通过 WebSocket API 实时编辑 Lovelace 仪表盘，改动即时生效并自动备份
- HASS_MCP_DISABLED_TOOLS 可禁用工具以缩减 token 或只读运行

## 适用场景

- 用自然语言让 Claude 查询和控制家中设备
- 让 AI 帮忙排查自动化脚本不触发的原因
- 通过对话查看传感器历史数据和能耗统计
- 在 Claude 里直接编辑 Home Assistant 仪表盘卡片

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: A Model Context Protocol (MCP) server for Home Assistant integration with Claude and other LLMs.
> L13: Hass-MCP enables AI assistants like Claude to interact directly with your Home Assistant instance, allowing them to
> L219: Hass-MCP provides several tools for interacting with Home Assistant:

## 星数曲线

```mermaid
xychart-beta
    title "voska/hass-mcp 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 352 --> 354
    line [353, 353]
```

2026-11-23 353 → 2026-12-22 353（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `dca6931498bd` · [字段定义](../../DATASET.md)*
