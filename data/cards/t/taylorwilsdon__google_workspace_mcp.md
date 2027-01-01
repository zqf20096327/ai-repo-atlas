# taylorwilsdon/google_workspace_mcp

⭐ 3,715 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/taylorwilsdon/google_workspace_mcp) · [官网](https://workspacemcp.com) · 个人维护

**连接 AI 客户端操控 Google Workspace 十二项服务的 MCP 服务器**

以 MCP 服务器与 CLI 形式提供的 Google Workspace 接入层：单个服务器封装 120+ 工具，覆盖 Gmail、Drive、Calendar、Docs、Sheets、Slides、Forms、Tasks、Contacts、Chat、Custom Search、Apps Script 十二项服务。支持 OAuth 2.1 多用户认证、PKCE 模式、三级渐进工具分层、只读模式与逐服务权限控制；可经 stdio 本地运行或 streamable HTTP 远程部署，提供无状态容器模式与 Redis/Valkey 凭据后端。需自建 Google Cloud OAuth 客户端，另有付费托管云实例。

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

- 单一 MCP 服务器封装 12 项服务、120+ 工具
- OAuth 2.1 多用户认证与 PKCE 免密客户端接入
- core/extended/complete 三级工具分层与只读模式
- 无状态容器部署与 Docker 构建

## 适用场景

- 让 Claude Desktop / Claude Code / ChatGPT 等客户端读写 Gmail、日历与文档
- 公司自托管、多用户共享的 Workspace AI 访问通道
- 通过 CLI 脚本化调用 Workspace 工具

## 场景标签

 · 领域:AI 基础设施/MCP 工具服务

## 证据(README 行号)

> L10: *Full natural language control over Google Calendar, Drive, Gmail, Docs, Sheets, Slides, Forms, Tasks, Contacts, an
> L35: Workspace MCP connects AI assistants to all twelve major Google Workspace services - 120+ tools behind a single MCP

## 星数曲线

```mermaid
xychart-beta
    title "taylorwilsdon/google_workspace_mcp 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3604 --> 3725
    line [3614, 3622, 3631, 3632, 3636, 3642, 3649, 3650, 3655, 3656, 3659, 3665, 3668, 3673, 3674, 3679, 3685, 3687, 3688, 3690, 3691, 3698, 3699, 3702, 3711, 3712, 3715]
```

2026-12-03 3,614 → 2027-01-01 3,715（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `513a7fb9c8fc` · [字段定义](../../DATASET.md)*
