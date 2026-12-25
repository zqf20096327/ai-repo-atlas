# voska/hass-mcp

⭐ 352 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/voska/hass-mcp) · 个人维护

**让 Claude 等 LLM 经 MCP 查询和控制 Home Assistant 的服务器**

实现 Model Context Protocol 的服务器，把 Home Assistant 实例暴露给 Claude Desktop、Claude Code、Cursor 等 MCP 客户端，提供 20 余个工具：读取实体状态、控制设备、搜索实体、管理与排障自动化（含 trace 检查与敏感值脱敏）、查询历史与统计、读取错误日志、编辑 Lovelace 仪表盘。支持 stdio 与可流式 HTTP 两种传输，可用环境变量禁用部分工具以适配本地小模型或只读场景。安装依赖 Docker 或 Python 3.13+ 与 uv，并需 Home Assistant 长期访问令牌。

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

- 提供 20 余个 MCP 工具：实体查询/控制、自动化 trace 排障、历史与统计、日志检索
- Lovelace 仪表盘读取与编辑，带自动备份与 dry-run 预览
- 支持 stdio 与 streamable HTTP 传输，适配 Smithery/PaaS 部署
- 通过 HASS_MCP_DISABLED_TOOLS 环境变量按名禁用工具，敏感值默认脱敏

## 适用场景

- 在 Claude Desktop 里用自然语言查询和控制家里的灯光、传感器
- 让 AI 帮忙排查自动化不触发的原因并读取错误日志
- 通过对话创建或调整 Home Assistant 自动化

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A Model Context Protocol (MCP) server for Home Assistant integration with Claude and other LLMs.
> L13: Hass-MCP enables AI assistants like Claude to interact directly with your Home Assistant instance, allowing them to
> L219: Hass-MCP provides several tools for interacting with Home Assistant:

## 星数曲线

```mermaid
xychart-beta
    title "voska/hass-mcp 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-24", "2026-12-25"]
    y-axis "stars" 351 --> 354
    line [353, 352, 352]
```

2026-11-26 353 → 2026-12-25 352（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6827bbc24cf3` · [字段定义](../../DATASET.md)*
