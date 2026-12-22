# voska/hass-mcp

⭐ 353 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/voska/hass-mcp) · 个人维护

**让 Claude 等 LLM 通过 MCP 查询与控制 Home Assistant**

一个 Model Context Protocol 服务器，将 Home Assistant 实例暴露给 Claude Desktop、Claude Code、Cursor 等 MCP 客户端，提供 20 余个工具：读取实体状态、控制设备、搜索实体、查看自动化配置与执行轨迹、查询历史与统计、读取错误日志、调用任意 HA 服务、重启 HA，以及通过 WebSocket API 实时编辑 Lovelace 仪表盘。支持 stdio 与 streamable HTTP 两种传输方式，可用环境变量禁用指定工具以实现只读模式。运行需要 Home Assistant 长期访问令牌，Docker 或 Python 3.13+ 与 uv。HTTP 模式无内置鉴权，README 要求置于反向代理或 VPN 之后。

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

- 提供实体查询/控制、自动化调试、历史与统计、日志过滤等 20 余个 MCP 工具
- 支持 stdio 与 streamable HTTP 传输，兼容 Docker 与 uvx 部署
- Lovelace 仪表盘实时编辑，保存即推送到已打开的浏览器
- HASS_MCP_DISABLED_TOOLS 可按名禁用工具实现只读或精简上下文

## 适用场景

- 用自然语言查询和控制家里的灯光、传感器等设备
- 让 AI 帮忙排查自动化不触发或集成报错的问题
- 为多个客户端共享部署一个 HTTP 模式的 MCP 服务器
- 以只读模式把家庭状态接入本地小模型

## 场景标签

 · 领域:智能家居/LLM 工具集成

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `fa7d86d259e9` · [字段定义](../../DATASET.md)*
