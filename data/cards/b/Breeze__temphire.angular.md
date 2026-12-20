# Breeze/temphire.angular

⭐ 31 · TypeScript · 推送 2026-12-19 · [GitHub](https://github.com/Breeze/temphire.angular) · 组织维护

**基于 Angular+Breeze+.NET 的业务应用参考实现，含 MCP AI 助手**

一个数据驱动型人力资源业务应用的参考实现：Angular 22 客户端 + Breeze 3 数据访问（实体缓存、变更跟踪、校验、保存）+ ASP.NET Core 10 与 EF Core 服务端。覆盖主从工作区、沙箱化编辑、客户端/服务端共享校验模型、多租户、OAuth 2.1 登录与基于角色控制。附带由 .NET 服务端内 MCP server 驱动的 AI 助手 Quinn，可用本地 Ollama 模型或 Claude 回答公司人员数据问题并在用户确认后修改数据。支持 Docker 部署，原为 Silverlight/WPF 应用的现代化移植示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Quinn AI 助手经 MCP server 回答数据问题，确认后可修改数据，按角色控制可问范围
- 实体类由服务端模型自动生成（breeze-gen-entities），校验规则客户端与服务端共用一份
- 多租户：每条查询与保存限定在用户所属公司数据内
- 提供 React 19 版本（temphire.react）与服务端共享的对照迁移

## 适用场景

- 作为 Angular+Breeze+.NET 技术栈的业务应用开发起点参考
- 参考 Silverlight/WPF 到现代 Web 技术栈的迁移路径
- 演示 MCP 在企业应用内接入 AI 助手并控制数据修改权限

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: TempHire is a **reference implementation of a data-driven line-of-business application** on a
> L33: Multi-tenancy). And it has **Quinn**,
> L35: language, through an MCP server in the same .NET server, with a local Ollama model or Claude (see

## 星数曲线

```mermaid
xychart-beta
    title "Breeze/temphire.angular 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-21 31 → 2026-12-20 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6c4d26d90e94` · [字段定义](../../DATASET.md)*
