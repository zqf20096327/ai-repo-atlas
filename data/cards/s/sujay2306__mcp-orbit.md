# sujay2306/mcp-orbit

⭐ 17 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/sujay2306/mcp-orbit) · [官网](https://mcp-orbit-docs.vercel.app) · 个人维护

**MCP 网关：把多个 MCP 服务器收敛到一个端点和 3 个工具**

自托管的 MCP 网关与代理，将多个 MCP 服务器统一到一个端点之后。核心机制是 discovery 模式：模型只看到 search_tools/describe_tool/call_tool 三个工具，按需查找并调用，避免全部工具描述占用上下文窗口。附带仪表盘、OAuth 登录、工具分组、可过期令牌（--ttl）与调用活动日志。通过 npm 或 Docker 运行，单 Node 进程加 SQLite 文件，无需额外数据库。README 说明在 Claude Code 近版本已内置工具搜索时上下文节省有限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- discovery 模式下模型仅接触 3 个工具（search_tools/describe_tool/call_tool）
- 支持从 Claude Code、Cursor、Claude Desktop、VS Code、Windsurf 等客户端一键导入服务器配置
- 可过期令牌、工具分组与完整调用活动日志
- 单 Node 进程加 SQLite，无需独立数据库，提供 Docker 镜像

## 适用场景

- 接入大量 MCP 服务器后收敛工具列表、减少上下文占用
- 团队为成员或 CI 任务发放限时且可撤销的 MCP 访问令牌
- 为不同 agent 配置仅可见所需工具的分组
- 通过活动日志查看 AI 实际调用了哪些工具

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Too many MCP tools? Put them all behind 3, so they don't fill your AI's context window. A self-hosted MCP gateway a
> L32: - ⚡ **Discovery mode.** The model gets 3 tiny tools (`search_tools`, `describe_tool`, `call_tool`) and looks up wha
> L30:  AI apps connect to mcp-orbit, which routes to all your MCP servers

## 星数曲线

```mermaid
xychart-beta
    title "sujay2306/mcp-orbit 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5 --> 18
    line [6, 10, 14, 15, 17, 17]
```

2026-12-23 6 → 2026-12-31 17（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c893cf670165` · [字段定义](../../DATASET.md)*
