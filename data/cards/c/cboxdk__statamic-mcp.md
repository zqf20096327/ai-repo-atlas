# cboxdk/statamic-mcp

⭐ 42 · PHP · MIT · 推送 2026-12-05 · [GitHub](https://github.com/cboxdk/statamic-mcp) · [官网](https://cbox.dk/packages/statamic-mcp) · 个人维护

**让 AI 助手结构化操作 Statamic CMS 内容的 MCP 服务器**

面向 Statamic CMS v6 的 MCP 服务器，通过 11 个领域路由器（蓝图、条目、术语、全局、表单、结构、资产、用户、系统等）以 action 路由方式向 AI 客户端暴露约 140+ 项操作，工具发现机制将 JSON schema 延迟加载以节省上下文窗口。安装后默认启用 Web MCP 端点，支持作用域 API token（21 项权限）、OAuth 2.1、速率限制与审计日志，并在 Statamic CP 内提供 Vue 3 管理面板。依赖 PHP 8.3+、Laravel 12+ 与 Statamic 6.6+，经 Composer 安装。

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

- 11 个领域路由器覆盖蓝图/条目/资产/用户/系统等 CMS 操作
- 工具按需发现，避免每次连接加载全部 schema
- 作用域 token、OAuth 2.1、速率限制与审计日志
- CP 内置管理面板：token 管理、调用审计、端点配置

## 适用场景

- 用自然语言让 AI 助手创建和发布 Statamic 条目
- 让 AI 生成蓝图字段定义的 TypeScript 类型
- 通过 AI 客户端批量审计和校验站点内容

## 场景标签

 · 领域:CMS/AI 工具集成

## 证据(README 行号)

> L3: A comprehensive MCP (Model Context Protocol) server for Statamic CMS v6 that provides AI assistants with structured 
> L53: The MCP server organizes Statamic's capabilities into domain routers with action-based routing:
> L131: - **11 domain routers** instead of 140+ individual tools

## 星数曲线

```mermaid
xychart-beta
    title "cboxdk/statamic-mcp 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-30", "2026-12-04", "2026-12-06"]
    y-axis "stars" 37 --> 43
    line [38, 40, 41, 42, 42]
```

2026-11-06 38 → 2026-12-06 42（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `0cda6d8d573c` · [字段定义](../../DATASET.md)*
