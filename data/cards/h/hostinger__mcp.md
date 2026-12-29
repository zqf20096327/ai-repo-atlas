# hostinger/mcp

⭐ 187 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/hostinger/mcp) · [官网](https://developers.hostinger.com) · 组织维护

**给 MCP 客户端接入 Hostinger API 的服务器**

Hostinger 官方发布的 Model Context Protocol 服务器，将 Hostinger API 的 569 个操作接入 MCP 兼容客户端。提供托管远程服务器（OAuth 浏览器登录）与本地 npm 包两种方式；本地版拆分为 17 个二进制，覆盖 hosting、VPS、域名、DNS、计费、WordPress 等产品线。统一暴露 7 个工具：search 检索操作，execute-read/write/destructive 按风险分层执行，multi-execute 支持最多 20 个操作的批量顺序执行。支持 API Token 与 OAuth 2.0 PKCE 两种认证，需 Node.js 24 以上。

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

- 托管远程服务器 https://mcp.hostinger.com，无需本地安装
- 17 个二进制覆盖 569 个操作，按产品域拆分
- 按 read/write/destructive 风险分层执行，批量最多 20 个操作
- API Token 与 OAuth 2.0 PKCE 双认证方式

## 适用场景

- 在 Claude Code、Cursor 等客户端里用自然语言管理 VPS、域名、DNS
- CI 或脚本场景通过 API Token 调用 Hostinger 操作
- 批量执行多步运维流程，步骤间传递结果参数

## 场景标签

 · 领域:云计算/主机管理 API 工具

## 证据(README 行号)

> L3: Model Context Protocol (MCP) server for Hostinger API.
> L205: This server implements the Model Context Protocol (MCP) and can be used with any MCP-compatible consumer.
> L116: Every binary exposes the same seven tools; a scoped binary only searches and executes its own group's operations. 

## 星数曲线

```mermaid
xychart-beta
    title "hostinger/mcp 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-17", "2026-12-21", "2026-12-26", "2026-12-29"]
    y-axis "stars" 181 --> 188
    line [182, 183, 184, 186, 187, 187]
```

2026-12-13 182 → 2026-12-29 187（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1b53d23ab8af` · [字段定义](../../DATASET.md)*
