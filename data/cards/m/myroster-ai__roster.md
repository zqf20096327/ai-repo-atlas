# myroster-ai/roster

⭐ 8 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/myroster-ai/roster) · [官网](https://myroster.ai) · 组织维护

**自托管 MCP 服务器：让 AI 助手管理多个应用的多个账号**

Roster 是一个自托管的 MCP 服务器，解决同一应用内多账号（工作/个人邮箱、多个 Linear 等）无法被 AI 助手同时使用的问题。每个账号连接一次并命名，工具调用时须指明账号；令牌经信封加密存入数据库，不向模型展示；所有写操作需人工批准，支持只读账号。支持 Railway 一键部署或 Docker/Compose 本地部署，内置自带 Postgres，可多人共用并按 API token 隔离账号。当前处于 pre-1.0 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个应用可接入多个命名账号，工具调用须指定 account 参数
- 令牌信封加密存储，自动刷新，不写入日志、不暴露给模型
- 所有写操作需用户批准，支持只读账号强制拒绝写入
- 提供 Railway 一键部署与 Docker Compose 本地部署

## 适用场景

- 让 AI 助手同时访问工作和个人 Gmail 并按账号起草回复
- 在多个 Linear 工作区之间按名称切换查询与建单
- 小团队共用一套 Roster，各自管理自己的账号

## 场景标签

 · 领域:LLM 基础设施/MCP 工具

## 证据(README 行号)

> L3:  One MCP server for every account your AI assistant uses.
> L17: Roster sits between your assistant and those apps. You connect each account
> L33: - **You approve every write.** Before anything is created, sent or changed,

## 星数曲线

```mermaid
xychart-beta
    title "myroster-ai/roster 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-22", "2026-12-24"]
    y-axis "stars" 2 --> 9
    line [3, 5, 6, 7, 8, 8]
```

2026-12-03 3 → 2026-12-24 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `6f4efbbf483f` · [字段定义](../../DATASET.md)*
