# taylorwilsdon/google_workspace_mcp

⭐ 3,601 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/taylorwilsdon/google_workspace_mcp) · [官网](https://workspacemcp.com) · 个人维护

**连接 AI 助手与 Google Workspace 十二项服务的 MCP 服务器与 CLI**

实现 Google Workspace MCP 服务器，将 Gmail、Drive、Calendar、Docs、Sheets、Slides、Forms、Tasks、Contacts、Chat、Custom Search、Apps Script 共 120+ 工具暴露给 MCP 客户端。支持 OAuth 2.1 多用户认证、PKCE、三级工具分层（core/extended/complete）、只读模式、无状态容器部署、外部认证服务器与网关透传认证；提供 CLI（workspace-cli）供脚本调用，本地 stdio 或远程 streamable HTTP 两种传输方式。需自备 Google Cloud OAuth 客户端凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 12 项 Google Workspace 服务，单服务器提供 120+ 工具
- OAuth 2.1 多用户认证与 PKCE，支持无状态容器部署
- 三级工具分层与只读模式控制上下文大小
- 附带 workspace-cli 命令行工具与磁盘加密令牌缓存

## 适用场景

- 让 Claude Desktop/ChatGPT 等 MCP 客户端读写 Gmail、日历与文档
- 企业自托管多用户 Workspace 访问，凭据留在自有环境
- 通过 CLI 脚本化调用 Workspace 工具
- 容器化部署并接入自有反向代理与认证网关

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: *Full natural language control over Google Calendar, Drive, Gmail, Docs, Sheets, Slides, Forms, Tasks, Contacts, an
> L35: Workspace MCP connects AI assistants to all twelve major Google Workspace services - 120+ tools behind a single MCP

## 星数曲线

```mermaid
xychart-beta
    title "taylorwilsdon/google_workspace_mcp 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 3388 --> 3620
    line [3430, 3437, 3444, 3451, 3456, 3407, 3485, 3502, 3506, 3508, 3513, 3518, 3523, 3530, 3538, 3544, 3549, 3556, 3560, 3564, 3573, 3585, 3594, 3597, 3598, 3601, 3601]
```

2026-10-29 3,430 → 2026-12-01 3,601（+171）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `8c509ec7ff8a` · [字段定义](../../DATASET.md)*
