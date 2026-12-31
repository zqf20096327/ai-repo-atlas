# Markgatcha/universal-mcp-toolkit

⭐ 16 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Markgatcha/universal-mcp-toolkit) · [官网](https://context-core.dev/umt/) · 个人维护

**给开发者的 MCP 服务器单体仓库：统一注册、配置与运行多个 MCP server**

以 Turborepo 组织的 MCP（Model Context Protocol）服务器集合，内含 GitHub、Notion、Slack、PostgreSQL、Redis 等 27+ 个服务器实现，配套统一 CLI（umt）提供 list/install/config/run/workflow/compose/doctor 等命令，支持 stdio 与 HTTP+SSE 传输，并能为 Claude Desktop、Cursor 等宿主生成配置片段。另提供工具定义锁定与审计（pin/audit/diff）用于检测工具描述漂移。需 Node/pnpm 环境，多数服务器需配置对应平台的环境变量令牌。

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

- 27+ 个内置 MCP 服务器，共享 strict-mode TypeScript 核心
- umt CLI 统一安装、配置、运行与诊断
- 工具定义锁定与投毒静态检查，可作为 CI 门禁
- 支持 stdio 与 HTTP+SSE 传输及 .well-known/mcp-server.json 发现

## 适用场景

- 在一个仓库里集中管理与运行多个 MCP 服务器
- 为 Claude Desktop 或 Cursor 生成 mcpServers 配置片段
- 用 umt workflow 以 JSON 工作流编排多工具调用
- 在 CI 中审计 MCP 工具定义是否被篡改

## 场景标签

 · 领域:AI 开发者工具/MCP 基础设施

## 证据(README 行号)

> L12: The canonical open-source monorepo for production-ready Model Context Protocol servers.
> L24: |**universal-mcp-toolkit**|MCP protocol, server registry, and tool routing|
> L120: |Unified CLI|`universal-mcp-toolkit` with `list`, `config`, `install`, `run`, `tools list`, `workflow`, `compose`,

## 星数曲线

```mermaid
xychart-beta
    title "Markgatcha/universal-mcp-toolkit 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `88caadefff99` · [字段定义](../../DATASET.md)*
