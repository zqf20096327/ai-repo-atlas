# ravitemer/mcphub.nvim

⭐ 1,793 · Lua · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ravitemer/mcphub.nvim) · [官网](https://ravitemer.github.io/mcphub.nvim/) · 个人维护

**Neovim 的 MCP 客户端与服务器管理器，接入聊天插件**

以 Neovim 插件形式提供的 Model Context Protocol 客户端与服务器管理器：通过交互式 UI（:MCPHub）与共享本地 mcp-hub 后端管理 MCP 服务器，支持 stdio/streamable-http/sse 传输与 OAuth 2.1 认证，内置 Neovim/LSP 原生工具与 Lua 自定义服务器 API，并与 CodeCompanion、Avante、CopilotChat 聊天插件及 ACP 编码 agent 集成。运行需 Neovim >= 0.10 与 Node.js >= 22，Roots/Sampling 功能尚未支持。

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

- 交互式 UI 管理、测试 MCP 服务器与 Marketplace 搜索
- 多 Neovim 实例共享单个本地 mcp-hub 守护进程
- 零依赖 ACP/Neovim 桥接，向外部编码 agent 暴露 LSP 诊断、缓冲区与编辑器状态
- 支持 OAuth 2.1 + PKCE、工具过滤、本地回环鉴权与项目级工作区

## 适用场景

- 在 Neovim 聊天插件中调用 MCP 工具与资源
- 多个 Neovim 实例共享同一组 MCP 服务器
- 为 ACP 编码 agent 提供编辑器实时 LSP 状态与缓冲区访问
- 浏览和安装经过验证的 MCP 服务器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A Model Context Protocol (MCP) client and server manager for Neovim**
> L15: MCP Hub brings Model Context Protocol (MCP) servers into Neovim with a fast interactive UI (`:MCPHub`), a shared lo

## 星数曲线

```mermaid
xychart-beta
    title "ravitemer/mcphub.nvim 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 1790 --> 1797
    line [1791, 1793, 1794, 1795, 1794, 1795, 1796, 1794, 1793, 1793]
```

2026-11-25 1,791 → 2026-12-24 1,793（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d01ce97e7d58` · [字段定义](../../DATASET.md)*
