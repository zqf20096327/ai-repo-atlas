# taylorwilsdon/google_workspace_mcp

⭐ 3,636 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/taylorwilsdon/google_workspace_mcp) · [官网](https://workspacemcp.com) · 个人维护

**让 AI 助手经 MCP 全面操作 Google Workspace 十二项服务**

面向 AI 客户端的 Google Workspace MCP 服务器：将 Gmail、Drive、Calendar、Docs、Sheets、Slides、Forms、Tasks、Contacts、Chat、Custom Search、Apps Script 封装为 120+ 工具，支持 OAuth 2.1 多用户认证、三级工具分层、只读模式、无状态容器部署，本地 stdio 与远程 HTTP 两种运行方式，另附 CLI 用于脚本化调用工具。需自备 Google Cloud OAuth 凭据，服务器本身不产出模型输出，是连接 AI 客户端与 Google 服务的中间层。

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

- 十二项 Google Workspace 服务、120+ 工具经单一 MCP 服务器暴露
- OAuth 2.1 多用户认证与 PKCE 模式，支持自托管
- core/extended/complete 三级工具分层与只读模式控制上下文
- 附 workspace-cli 命令行工具与无状态 Docker 部署

## 适用场景

- 让 Claude Desktop 或 ChatGPT 读写 Gmail、日程与文档
- 公司自托管多用户 Workspace 接入并控制权限范围
- 用 CLI 脚本化调用 Workspace 工具做自动化

## 场景标签

 · 领域:AI 基础设施/MCP 工具服务

## 证据(README 行号)

> L10: *Full natural language control over Google Calendar, Drive, Gmail, Docs, Sheets, Slides, Forms, Tasks, Contacts, an
> L35: Workspace MCP connects AI assistants to all twelve major Google Workspace services - 120+ tools behind a single MCP

## 星数曲线

```mermaid
xychart-beta
    title "taylorwilsdon/google_workspace_mcp 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3385 --> 3658
    line [3407, 3485, 3502, 3506, 3508, 3513, 3518, 3523, 3530, 3538, 3544, 3549, 3556, 3560, 3564, 3573, 3585, 3594, 3597, 3598, 3601, 3605, 3614, 3622, 3631, 3632, 3636]
```

2026-11-07 3,407 → 2026-12-07 3,636（+229）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a4d61046f5e3` · [字段定义](../../DATASET.md)*
