# fluxmailai/fluxmail

⭐ 11 · TypeScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/fluxmailai/fluxmail) · [官网](https://fluxmail.ai) · 组织维护

**自托管邮件 MCP 服务器：让 AI agent 收发管理邮件**

Fluxmail 以 MCP server、REST API 与 CLI 三种形态提供邮箱操作：连接 Gmail、Google Workspace、Microsoft 365、Outlook.com 及 IMAP/SMTP 邮箱后，agent 可通过 MCP 工具列出、搜索、读取、起草、回复、转发、发送、定时与整理邮件；应用走版本化 REST API，运维者用 CLI 连接邮箱与管理权限。支持 Docker 或本地运行，数据与加密凭据存于自有基础设施；通过权限配置限定各客户端可访问的邮箱与操作。需 Node.js 22.22+，采用 Elastic License 2.0 源码可用许可，付费计划按许可证密钥解锁团队功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 工具覆盖邮件搜索、读取、起草、回复、转发、发送、定时与整理
- 同一邮箱操作提供版本化 REST API 与 CLI
- 权限配置与自定义策略限定各客户端可用邮箱及操作
- 本地或 Docker 运行，数据库与加密凭据留在自有基础设施

## 适用场景

- 让 AI agent 通过 MCP 收发、搜索和整理邮箱邮件
- 为后端应用提供统一的邮件操作 REST API
- 自托管环境下集中管理多个 Gmail/Outlook/IMAP 邮箱

## 场景标签

 · 领域:开发者工具/邮件 API

## 证据(README 行号)

> L5: Fluxmail is a self-hosted email MCP server with a versioned REST API and CLI, supporting Gmail, Google Workspace, Mi
> L10: - 🤖 Give agents MCP tools to list, search, read, draft, reply, forward, send, schedule, and organize email.

## 星数曲线

```mermaid
xychart-beta
    title "fluxmailai/fluxmail 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-11-30 10 → 2026-12-04 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `19efa20869f8` · [字段定义](../../DATASET.md)*
