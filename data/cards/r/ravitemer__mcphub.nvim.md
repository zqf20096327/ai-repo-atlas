# ravitemer/mcphub.nvim

⭐ 1,794 · Lua · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ravitemer/mcphub.nvim) · [官网](https://ravitemer.github.io/mcphub.nvim/) · 个人维护

**Neovim 的 MCP 客户端与服务器管理器，接入聊天插件工作流**

为 Neovim 提供 MCP 客户端与服务器管理能力：通过 :MCPHub 交互式 UI 管理服务器、Marketplace 搜索与日志；多个 Neovim 实例共享一个本地 mcp-hub Node.js 守护进程，支持 stdio、streamable-http、sse 传输与 OAuth 2.1+PKCE 认证；内置基于编辑器与 LSP 的原生工具服务器，并支持 Lua 自定义服务器。面向 Neovim ≥0.10 与 Node.js ≥22 用户，需配合聊天插件使用。限制：Roots/Sampling 尚未支持。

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

- 共享本地 mcp-hub 守护进程，多 Neovim 实例实时同步
- 内置 Neovim/LSP 原生工具（编辑器状态、诊断、语义导航、diff 编辑）
- MCP 2025-11-25 传输与认证覆盖（stdio/streamable-http/sse、OAuth 2.1+PKCE）
- 零外部插件依赖，支持 ACP agent 桥接

## 适用场景

- 在 Neovim 中通过聊天插件调用 MCP 服务器的工具与资源
- 让外部编码 agent 获取实时编辑器状态与 LSP 诊断
- 集中管理本机多个 MCP 服务器的生命周期

## 场景标签

 · 领域:开发工具/编辑器插件

## 证据(README 行号)

> L3: **A Model Context Protocol (MCP) client and server manager for Neovim**
> L15: MCP Hub brings Model Context Protocol (MCP) servers into Neovim with a fast interactive UI (`:MCPHub`), a shared lo

## 星数曲线

```mermaid
xychart-beta
    title "ravitemer/mcphub.nvim 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-13", "2026-12-18"]
    y-axis "stars" 1790 --> 1797
    line [1791, 1792, 1791, 1793, 1794, 1795, 1794, 1795, 1796]
```

2026-11-19 1,791 → 2026-12-18 1,796（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3ba663cad3c6` · [字段定义](../../DATASET.md)*
