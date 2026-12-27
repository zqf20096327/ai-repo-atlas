# polterguy/magic

⭐ 1,266 · C# · MIT · 推送 2026-12-27 · [GitHub](https://github.com/polterguy/magic) · [官网](https://hyperlambda.dev) · 个人维护

**低代码平台：从自然语言生成全栈应用与 AI agent**

基于 .NET 与 Hyperlambda 的开源低代码平台，用户用英文描述即可生成数据库、REST API、业务逻辑与前端。内置仪表盘提供 Hyper IDE、SQL Studio、Endpoint Generator、Web Designer 与 Chat Ops。安全机制包括 Hyperlambda 沙箱执行与 RBAC 函数白名单；MCP 插件可将所有端点暴露给 MCP 客户端。代码生成基于自研微调模型，生成 AST 而非文本以拒绝不存在的函数调用。Docker 一键启动，MIT 许可。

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

- 自然语言生成全栈应用：数据库、安全 API 与前端
- MCP 服务器将每个端点转为 agent 可调用的工具
- Hyperlambda 沙箱执行与 RBAC 函数级白名单
- 自研模型生成 AST，拒绝不存在的函数调用

## 适用场景

- 用英文描述快速搭建 CRM、管理后台等业务系统
- 为既有 MySQL/PostgreSQL 数据库生成 CRUD API
- 爬取网站内容生成可嵌入的专属聊天机器人
- 把第三方 OpenAPI 接口包装为 agent 工具

## 场景标签

`代码生成` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L3: Turn plain English into a working full-stack app — database, secure API, business logic, and frontend — running on *
> L36: * **Database-driven AI agents** — agents that query and update *your* database and invoke *your* endpoints, behind 
> L86: The sidebar is the whole platform: **Hyper IDE** for editing, running and *replaying* any file on the server, **Pla

## 星数曲线

```mermaid
xychart-beta
    title "polterguy/magic 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-27"]
    y-axis "stars" 1253 --> 1267
    line [1254, 1255, 1254, 1256, 1257, 1258, 1259, 1261, 1262, 1263, 1265, 1266, 1266]
```

2026-11-28 1,254 → 2026-12-27 1,266（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `657a45f55c94` · [字段定义](../../DATASET.md)*
