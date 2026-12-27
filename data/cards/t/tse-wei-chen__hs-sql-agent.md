# tse-wei-chen/hs-sql-agent

⭐ 13 · C# · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/tse-wei-chen/hs-sql-agent) · [官网](https://sql-agent.net) · 个人维护

**给 AI 应用与 MCP 客户端的安全数据库网关（.NET，6 种数据库）**

开源数据库网关，供 AI 应用与 MCP 客户端接入数据库：连接数据库后按客户端配置可执行操作范围，发布经审核的 SQL 模板为带类型输入的 MCP 工具，DML 提交前生成只读影响预览并走审批流程。SQL 经 fail-closed 编译器校验，访问策略、执行限制与审计记录在 Admin UI 中管理。支持 PostgreSQL、MySQL、SQL Server、Oracle、SQLite、Firebird，可独立服务运行（Docker Compose）或嵌入 ASP.NET Core 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQL 模板发布为带类型输入与修订管理的 MCP 工具
- DML 提交前的影响预览与审批流程（MCP Elicitation 或 webhook）
- fail-closed SQL 编译器与访问策略、执行限制、审计记录
- 支持 PostgreSQL/MySQL/SQL Server/Oracle/SQLite/Firebird 六种数据库

## 适用场景

- 让 Claude Desktop、Cursor 等 MCP 客户端在授权范围内查询数据库
- 把常用 SQL 固化为工具供 agent 调用而非反复生成
- 对 AI 触发的数据修改执行审批与审计

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: hs-sql-agent is an open-source database gateway for AI applications and MCP clients. Connect a database, control whi
> L11: It supports **PostgreSQL, MySQL, SQL Server, Oracle, SQLite, and Firebird**. Run it as a standalone service with an
> L54: In **Workspace → MCP Keys**, issue a key and copy the configuration from the one-time **Save and connect** dialog. 

## 星数曲线

```mermaid
xychart-beta
    title "tse-wei-chen/hs-sql-agent 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-26 13 → 2026-12-27 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ea11d741713d` · [字段定义](../../DATASET.md)*
