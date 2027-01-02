# devforth/adminforth

⭐ 392 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/devforth/adminforth) · [官网](https://adminforth.dev) · 组织维护

**让 AI agent 通过 MCP 以团队权限操作业务后台数据的开源管理面板框架**

AdminForth 是 TypeScript + Vue 3 的后台管理框架：基于数据库声明资源后生成列表、详情、创建、编辑界面，带过滤、校验、角色访问控制，并通过 MCP server 插件把同一资源暴露为 agent 工具；agent 的每次调用使用其所属用户权限并记入审计日志。支持 Postgres、MySQL、SQLite、MongoDB、ClickHouse 等数据源。提供 CLI 初始化命令连接现有或新建数据库；Node.js 22.14+/24/26 可运行，Node 20/21 不受支持。MIT 许可，自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP server 插件让 agent 以用户权限读写数据并记录审计日志
- 每个 agent 独立可撤销密钥，人员支持 TOTP/passkey/OAuth SSO
- CLI 一条命令基于现有数据库生成管理应用
- 生成应用附带 AGENTS.md/CLAUDE.md/skills，文档发布 llms.txt

## 适用场景

- 为自己数据库里的订单、客户、发票搭建管理后台
- 让 Claude Code/Codex 等 agent 通过 MCP 查询和更新业务数据
- 需要按角色控制人与 agent 各自可见数据范围的团队

## 场景标签

 · 领域:企业应用/后台管理

## 证据(README 行号)

> L69: AdminForth is a TypeScript and Vue 3 framework for back-office and business applications. Declare resources over yo
> L72: - **Agents:** the MCP server plugin with OAuth 2.1 sign-in or per-user revocable secrets, every call under the user

## 星数曲线

```mermaid
xychart-beta
    title "devforth/adminforth 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-18", "2026-12-23", "2026-12-25", "2027-01-02"]
    y-axis "stars" 386 --> 393
    line [387, 389, 390, 391, 392, 392]
```

2026-12-03 387 → 2027-01-02 392（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `be37f993637f` · [字段定义](../../DATASET.md)*
