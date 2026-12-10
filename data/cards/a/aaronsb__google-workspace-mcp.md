# aaronsb/google-workspace-mcp

⭐ 210 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/aaronsb/google-workspace-mcp) · 个人维护

**让 AI agent 通过 MCP 访问 Google Workspace 的服务器**

以 MCP 服务器形式向 AI 客户端（Claude Desktop、Claude Code 及其他 MCP 客户端）提供 Google Workspace 的认证访问，覆盖 Gmail、Calendar、Drive、Docs、Sheets、Tasks、Meet、Contacts 八个服务，共 12 个工具、95 个操作。OAuth 凭据保存在本机，每个账户持有独立 token，支持多账户路由、每账户只读模式、bulk_operations 批量/链式调用。每个响应附 next-steps 指引；刻意只暴露 Google 257 个方法中的 79 个。Apache 2.0 单一许可，无付费层。需自行创建 Google OAuth Client ID/Secret。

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

- 12 个工具覆盖 8 个 Google 服务、95 个操作
- 多账户管理与每账户只读权限
- bulk_operations 支持链式引用与 Google 批量接口
- 凭据与 token 全部保存在本机，无中间服务

## 适用场景

- 在对话中让 agent 搜索邮件、安排日程、写文档
- 用一条指令让 agent 串联多个 Google API 调用完成任务
- 个人与工作账户并存，按请求路由到对应账户

## 场景标签

 · 领域:AI 基础设施/MCP 工具服务

## 证据(README 行号)

> L8: **Give your AI agent real access to Google Workspace** — Gmail, Calendar, Drive, Docs, Sheets, Tasks, Meet and Conta
> L85: **Your credentials never leave your machine.** The server holds an OAuth token per account, on your own disk, and c
> L89: **12 tools across 8 Google services**, plus multi-account handling, per-account read-only access, bulk execution, c

## 星数曲线

```mermaid
xychart-beta
    title "aaronsb/google-workspace-mcp 星数(近 9 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-22", "2026-12-06", "2026-12-09", "2026-12-10"]
    y-axis "stars" 194 --> 211
    line [195, 196, 197, 198, 199, 200, 201, 206, 210]
```

2026-11-11 195 → 2026-12-10 210（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `54efad8164d8` · [字段定义](../../DATASET.md)*
