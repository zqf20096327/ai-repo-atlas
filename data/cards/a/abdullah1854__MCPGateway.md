# abdullah1854/MCPGateway

⭐ 19 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/abdullah1854/MCPGateway) · 个人维护

**MCP 网关：一次配置即可让多个 AI 客户端共享工具**

TypeScript 编写的 MCP 服务器，将多个 MCP server 聚合到一个 Model Context Protocol 端点，每个 server 只需配置一次，工具可在编辑器与编码助手间共享。提供渐进式工具发现、跨 50+ 工具的智能路由与 token 优化，可在脚本中一次性执行多步操作。附带 Web 仪表盘用于管理连接、查看工具描述、启用/禁用单个工具，内置连接诊断命令，默认面向单用户可信环境，共享前需自行配置认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合多个 MCP server 到单一端点，配置一次跨客户端共享工具
- 渐进式工具发现、智能路由与 token 优化（50+ 工具）
- Web 仪表盘管理连接、检查工具描述、启用/禁用单个工具
- 连接诊断命令排查缺失工具问题

## 适用场景

- 让 Claude Code、Cursor、VS Code 等多个客户端共享同一套 MCP 工具
- 通过脚本一次性执行多步工具调用并只返回关键结果
- 集中管理大量 MCP server 连接与工具开关

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Connect your AI clients to **one Model Context Protocol (MCP) endpoint**. Configure each server once and share its t
> L35: Claude Code · Claude Desktop · Codex · Cursor · VS Code

## 星数曲线

```mermaid
xychart-beta
    title "abdullah1854/MCPGateway 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-22 18 → 2026-12-21 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `517ed3342528` · [字段定义](../../DATASET.md)*
