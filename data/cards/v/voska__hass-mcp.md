# voska/hass-mcp

⭐ 352 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/voska/hass-mcp) · 个人维护

**让 Claude 等 LLM 通过 MCP 查询和控制 Home Assistant 的服务器**

一个连接 Home Assistant 与 LLM 的 MCP 服务器：通过 WebSocket API 暴露实体查询、设备控制、自动化管理与追踪、历史与统计查询、错误日志读取、模板渲染、Lovelace 仪表盘编辑等工具，并内置敏感值脱敏与工具禁用开关。支持 stdio 与流式 HTTP 两种传输，可经 Docker 或 uvx 运行，配置于 Claude Desktop、Cursor、Claude Code 等 MCP 客户端；HTTP 模式需自行部署认证/网络隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供实体查询、设备控制、自动化配置读取与执行轨迹追踪等 MCP 工具
- 支持 stdio 与 streamable HTTP 传输，可在 Smithery/PaaS 部署
- 工具输出默认脱敏敏感值，可用环境变量禁用指定工具
- 支持读取和编辑 Lovelace 仪表盘，带自动备份与 dry-run 预览

## 适用场景

- 用自然语言查询和控制家中灯光、传感器等设备
- 让 AI 排查自动化为什么没有按预期触发
- 通过对话查询实体历史状态与长期统计数据
- 自建 homelab 中将 Home Assistant 接入多个 MCP 客户端

## 场景标签

 · 领域:智能家居/LLM 工具接入

## 证据(README 行号)

> L5: A Model Context Protocol (MCP) server for Home Assistant integration with Claude and other LLMs.
> L13: Hass-MCP enables AI assistants like Claude to interact directly with your Home Assistant instance, allowing them to
> L35: - **Live Dashboard Editing**: Read and edit Lovelace dashboards (cards and views) over Home Assistant's WebSocket A

## 星数曲线

```mermaid
xychart-beta
    title "voska/hass-mcp 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-24", "2027-01-02"]
    y-axis "stars" 351 --> 354
    line [353, 352, 352]
```

2026-12-04 353 → 2027-01-02 352（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1f1e762b20cb` · [字段定义](../../DATASET.md)*
