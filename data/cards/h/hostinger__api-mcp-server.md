# hostinger/api-mcp-server

⭐ 178 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/hostinger/api-mcp-server) · [官网](https://developers.hostinger.com) · 组织维护

**让 AI 客户端通过 MCP 调用 Hostinger API 的服务器**

Hostinger API 的 Model Context Protocol 服务器，把 Hostinger 各产品线的 API 操作封装为 MCP 工具，供 Claude Code、Codex、Cursor 等 MCP 兼容客户端调用。提供托管远程服务器（mcp.hostinger.com）与本地 npm 包两种接入方式；本地包含统一服务器（424 个操作）及按产品线拆分的 12 个二进制。统一暴露 search/execute/multi-execute 三个工具，支持 API Token 与 OAuth 2.0 + PKCE 两种认证，支持 stdio 与 HTTP 两种传输模式。运行需 Node.js 24 及以上。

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

- 托管远程 MCP 服务器可直接连接，无需本地安装
- 424 个 API 操作统一封装，另有按产品线拆分的 12 个二进制
- 统一暴露 search、execute、multi-execute（最多 20 步串行）三个工具
- 支持 API Token 与 OAuth 2.0 + PKCE 双认证及 stdio/HTTP 传输

## 适用场景

- 在 Claude Code 或 Cursor 里用自然语言管理我的 Hostinger VPS 和域名
- 在 CI 脚本中用 API Token 认证批量执行 Hostinger 运维操作
- 通过 MCP 客户端部署 Agency Plan 的静态站或 PHP 应用

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: Model Context Protocol (MCP) server for Hostinger API.
> L73: - `hostinger-api-mcp` — unified server over every operation (424 total)
> L176: This server implements the Model Context Protocol (MCP) and can be used with any MCP-compatible consumer.

## 星数曲线

```mermaid
xychart-beta
    title "hostinger/api-mcp-server 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-18", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 163 --> 179
    line [168, 164, 171, 172, 173, 174, 176, 177, 178, 178]
```

2026-11-02 168 → 2026-12-05 178（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a1bd66c3b13a` · [字段定义](../../DATASET.md)*
