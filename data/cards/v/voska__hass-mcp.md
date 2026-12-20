# voska/hass-mcp

⭐ 353 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/voska/hass-mcp) · 个人维护

**让 Claude 等 LLM 通过 MCP 查询与控制 Home Assistant 的服务器**

一个连接 Home Assistant 的 MCP 服务器：将设备查询、实体控制、自动化排查、历史统计读取、Lovelace 仪表盘实时编辑等能力以 MCP 工具形式暴露给 Claude Desktop、Cursor、Claude Code 等 MCP 客户端。支持 stdio 与 streamable HTTP 两种传输方式，HTTP 模式以无状态运行并可部署于 Smithery 等 PaaS。安装途径为 Docker 镜像或 uv/uvx 运行；需 Home Assistant 长期访问令牌，仪表盘写入需管理员令牌且仅支持 storage 模式仪表盘。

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

- 提供 30+ 个 MCP 工具：实体查询/控制、自动化追踪、历史与统计读取、错误日志检索
- 通过 WebSocket API 实时编辑 Lovelace 仪表盘，含自动备份与 dry-run 预览
- 支持 stdio 与 streamable HTTP 传输，HTTP 模式无状态可水平扩展
- 自定义 CA 证书验证（truststore 或 SSL_CERT_FILE），不支持关闭 TLS 校验

## 适用场景

- 用自然语言查询和控制家里的设备与传感器
- 让 AI 协助排查不工作的自动化并查看执行轨迹
- 通过对话查看实体历史状态与长期能耗统计
- 让 AI 直接编辑 Home Assistant 仪表盘卡片与视图

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: A Model Context Protocol (MCP) server for Home Assistant integration with Claude and other LLMs.
> L13: Hass-MCP enables AI assistants like Claude to interact directly with your Home Assistant instance, allowing them to
> L139: For deployments that can't use stdio — running behind an MCP gateway, hosting on Smithery, sharing one server acro

## 星数曲线

```mermaid
xychart-beta
    title "voska/hass-mcp 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 352 --> 354
    line [353, 353]
```

2026-11-21 353 → 2026-12-20 353（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ead9e32877b0` · [字段定义](../../DATASET.md)*
