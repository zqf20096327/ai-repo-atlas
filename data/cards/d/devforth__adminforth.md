# devforth/adminforth

⭐ 391 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/devforth/adminforth) · [官网](https://adminforth.dev) · 组织维护

**供开发者与 AI agent 使用的开源后台管理面板框架**

TypeScript/Vue 3 的后台管理与业务应用框架：声明数据库资源即可生成列表、详情、创建、编辑页面，含过滤、校验与访问控制；同一资源可经 MCP server 插件暴露为工具，供 Claude Code、Codex 等 agent 以用户权限调用，审计日志记录每次变更的人与 agent。数据存于用户自有数据库（Postgres/MySQL/SQLite/MongoDB/ClickHouse），支持 TOTP/Passkey、OAuth SSO 等安全插件。MIT 许可、自托管；框架本身免费，模型用量与托管费用另计。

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

- 声明式生成 CRUD 页面：过滤、校验、访问控制
- MCP server 插件：per-agent 可撤销密钥或 OAuth 2.1，调用以用户权限执行
- 审计日志记录每条变更的人员与 agent 归属
- 生成物自带 AGENTS.md/CLAUDE.md，文档发布 llms.txt

## 适用场景

- 让团队及其 AI agent 在同一权限体系下管理业务数据
- 为现有数据库快速生成后台管理界面
- 自托管搭建客户、订单、库存等业务后台

## 场景标签

 · 领域:开发者工具/后台管理框架

## 证据(README 行号)

> L69: AdminForth is a TypeScript and Vue 3 framework for back-office and business applications. Declare resources over yo
> L72: - **Agents:** the MCP server plugin with OAuth 2.1 sign-in or per-user revocable secrets, every call under the user

## 星数曲线

```mermaid
xychart-beta
    title "devforth/adminforth 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-10", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 386 --> 392
    line [388, 387, 389, 390, 391, 391]
```

2026-11-25 388 → 2026-12-24 391（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a76fc659e21e` · [字段定义](../../DATASET.md)*
