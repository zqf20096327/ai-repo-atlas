# aaronsb/google-workspace-mcp

⭐ 201 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/aaronsb/google-workspace-mcp) · 个人维护

**MCP 服务器：让 AI 代理访问 Gmail/日历/Drive 等 Google Workspace**

基于 Model Context Protocol 的服务器，以 Node.js 运行，向 AI 代理（如 Claude Desktop、Claude Code）提供 Google Workspace 的认证访问：12 个工具覆盖 Gmail、Calendar、Drive、Sheets、Docs、Tasks、Meet、Contacts 共 8 项服务，暴露 95 个操作，支持多账号路由、按账号只读权限、批量操作链式调用与文件沙盒。OAuth 凭据由用户自行创建并保存在本地磁盘，无中间服务。面向需要让 AI 代理在对话中代为操作个人/工作 Google 账号的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个工具覆盖 8 项 Google 服务，共 95 个操作
- 多账号管理与按账号只读权限
- bulk_operations 支持批量与链式操作
- 凭据留存本地磁盘，无中间服务

## 适用场景

- 在对话中搜索邮件、查日程、写文档、建任务
- 让 AI 代理把收件箱中的发票自动归档
- 同时管理个人与工作多个 Google 账号

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: **Give your AI agent real access to Google Workspace** — Gmail, Calendar, Drive, Docs, Sheets, Tasks, Meet and Conta
> L86: **12 tools across 8 Google services**, plus multi-account handling, per-account read-only access, bulk execution, c
> L82: **Your credentials never leave your machine.** The server holds an OAuth token per account, on your own disk, and c

## 星数曲线

```mermaid
xychart-beta
    title "aaronsb/google-workspace-mcp 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-22", "2026-12-06", "2026-12-07"]
    y-axis "stars" 191 --> 202
    line [192, 194, 195, 196, 197, 198, 199, 200, 201, 201]
```

2026-11-07 192 → 2026-12-07 201（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7a63ed1dfcec` · [字段定义](../../DATASET.md)*
