# ravitemer/mcp-hub

⭐ 531 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ravitemer/mcp-hub) · [官网](https://www.npmjs.com/package/mcp-hub) · 个人维护

**MCP 服务器的本地集中管理与监控协调器**

在本地回环地址运行单个协调进程，管理多个本地（stdio）与远程（streamable-http/sse）MCP 服务器，提供管理 REST/SSE API 与统一的 `/mcp` 端点两条接口；外部客户端通过一次连接即可聚合使用所有服务器的工具/资源/提示能力，避免重复启动服务器进程。支持 JSON/JSON5 配置、多文件合并、工具过滤、OAuth 2.1，默认仅绑定 127.0.0.1 并使用 0600 令牌文件认证。通过 npm 全局安装，要求 Node.js >= 22，另提供 Neovim 插件与 NixOS flake。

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

- 统一 `/mcp` 端点与 `--stdio` 桥接，将多服务器能力聚合为单一带命名空间的连接
- 管理 REST/SSE API：启动/停止/刷新服务器、调用工具、事件与日志流
- 仅绑定回环地址，使用角色分离的 0600 令牌与秘密脱敏
- 通用 `${}`/`${cmd:}` 占位符替换与多配置文件合并

## 适用场景

- 为 Claude Desktop、Cursor、VS Code 等 MCP 客户端集中管理 MCP 服务器，避免重复进程
- 在 Neovim 中通过 mcphub.nvim 查询与调用 MCP 工具
- 远程 VM 上通过 HTTPS 反向代理统一暴露 MCP 服务器

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L14: MCP Hub runs a single local coordinator (`127.0.0.1`) that manages multiple local (`stdio`) and remote (`streamable
> L17: 2. **Unified MCP Server Endpoint (`/mcp` & `--stdio` bridge)** — Aggregates capabilities from all connected servers

## 星数曲线

```mermaid
xychart-beta
    title "ravitemer/mcp-hub 星数(近 2 点)"
    x-axis ["2026-10-18", "2026-12-18"]
    y-axis "stars" 520 --> 532
    line [521, 531]
```

2026-10-18 521 → 2026-12-18 531（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e4fa93fa40b1` · [字段定义](../../DATASET.md)*
