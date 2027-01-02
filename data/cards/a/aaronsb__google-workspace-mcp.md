# aaronsb/google-workspace-mcp

⭐ 227 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/aaronsb/google-workspace-mcp) · 个人维护

**让 AI agent 以本人身份访问 Google Workspace 的 MCP 服务器**

一个 Model Context Protocol 服务器，向 Claude Desktop、Claude Code 等 MCP 客户端暴露 Gmail、Calendar、Drive、Docs、Sheets、Tasks、Meet、Contacts 共 8 个 Google 服务、12 个工具。OAuth 凭据保存在用户本机，每个账号持有独立 token，无中间服务，支持多账号并按请求路由；提供逐账号只读权限、批量操作链式调用、文件沙箱与响应中的下一步指引。提供 .mcpb 一键安装、npx 与 npm 全局安装三种方式，Node 22.12+，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个工具覆盖 8 个 Google 服务（Gmail/Calendar/Drive/Docs/Sheets/Tasks/Meet/Contacts）
- OAuth token 存于本机、无中间服务，支持多账号并存与逐账号只读
- bulk_operations 支持单次调用串联多步操作与 Google 原生批量端点
- 响应携带 next-steps 指引，指引 agent 后续可选操作

## 适用场景

- 在对话中以本人身份搜索邮件、查日程、写文档、建任务
- 让 agent 自动完成多步流程（如查找发票、归档并提醒）
- 在个人与工作 Google 账号间并行使用同一服务器

## 场景标签

 · 领域:AI 工具/办公协作集成

## 证据(README 行号)

> L8: **Give your AI agent real access to Google Workspace** — Gmail, Calendar, Drive, Docs, Sheets, Tasks, Meet and Conta
> L26: The Claude Code and npm paths need Node 22.12 or newer. (Node 18 and 20 are both end-of-life.)
> L89: **12 tools across 8 Google services**, plus multi-account handling, per-account read-only access, bulk execution, c

## 星数曲线

```mermaid
xychart-beta
    title "aaronsb/google-workspace-mcp 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 198 --> 229
    line [200, 201, 206, 210, 213, 215, 216, 217, 218, 221, 224, 225, 226, 227, 227]
```

2026-12-04 200 → 2027-01-02 227（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `2281af9907e5` · [字段定义](../../DATASET.md)*
