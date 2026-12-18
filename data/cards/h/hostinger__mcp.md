# hostinger/mcp

⭐ 184 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/hostinger/mcp) · [官网](https://developers.hostinger.com) · 组织维护

**Hostinger API 的 MCP 服务器：让 AI 客户端操作域名/主机/VPS 等**

Hostinger 官方发布的 Model Context Protocol 服务器，封装 545 个 API 操作，可接入 Claude Code、Codex、Gemini CLI、Cursor、VS Code 等 MCP 兼容客户端。提供托管远程服务器（OAuth 登录，无需本地安装）与 npm 本地包两种方式；支持 stdio 与 Streamable HTTP 两种传输，API Token 或 OAuth 2.0 with PKCE 两种认证。统一服务器外还提供按产品拆分的 17 个二进制（VPS、域名、DNS、WordPress 等）。所有服务器暴露 search/execute/multi-execute 七个工具，按 read<write<destructive 风险分层执行。需 Node.js 24 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托管远程 MCP 服务器，OAuth 浏览器登录即可使用
- 545 个 API 操作，另提供 17 个按产品拆分的范围化二进制
- 七个工具含风险分层执行（read/write/destructive）与最多 20 步的顺序批处理
- 支持 API Token 与 OAuth 2.0 PKCE 双认证方式

## 适用场景

- 在 Claude Code 或 Cursor 中用自然语言管理 Hostinger 域名、VPS 与主机
- 在 CI 或脚本中用 API Token 自动化 Hostinger 资源操作
- 批量部署 node-static 或 PHP 网站到 Agency 托管计划

## 场景标签

 · 领域:基础设施管理/MCP 工具

## 证据(README 行号)

> L3: Model Context Protocol (MCP) server for Hostinger API.
> L98: - `hostinger-api-mcp` — unified server over every operation (545 total)
> L205: This server implements the Model Context Protocol (MCP) and can be used with any MCP-compatible consumer.

## 星数曲线

```mermaid
xychart-beta
    title "hostinger/mcp 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 181 --> 185
    line [182, 183, 184, 184]
```

2026-12-13 182 → 2026-12-18 184（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b092a4695c94` · [字段定义](../../DATASET.md)*
