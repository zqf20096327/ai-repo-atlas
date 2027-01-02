# Breeze/temphire.angular

⭐ 31 · TypeScript · 推送 2026-12-29 · [GitHub](https://github.com/Breeze/temphire.angular) · 组织维护

**Angular+Breeze+.NET 业务应用参考实现，带 MCP AI 助手 Quinn**

一个数据驱动的业务应用参考实现：客户端 Angular 22 配合 Breeze 3 做实体缓存、变更跟踪、校验与保存，服务端 ASP.NET Core 10 与 EF Core，共享一份校验模型。功能覆盖主从工作区、隔离沙箱编辑、实体类自动生成、多租户数据隔离、OAuth 2.1 登录与角色。内置 Quinn 助手，通过同一 .NET 服务器中的 MCP 答复公司人员数据问题，经用户确认后可修改数据；可接本地 Ollama 模型或 Claude。支持源码运行与 Docker 部署。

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

- 实体类由服务器模型通过 breeze-gen-entities 自动生成
- 客户端与服务器共享同一份校验规则
- 多租户：每个查询与保存限定在公司数据范围内
- Quinn 助手经 MCP 答问，确认后可改数据（human-in-the-loop）

## 适用场景

- 作为 Angular+Breeze+.NET 业务应用开发的参考样例
- 参考其从 Silverlight/WPF 迁移到现代 Web 技术栈的转换过程
- 参考 MCP 接入业务数据并带人工确认的 AI 助手实现
- 参考多租户与 OAuth 2.1 登录的落地方式

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: TempHire is a **reference implementation of a data-driven line-of-business application** on a
> L33: Multi-tenancy). And it has **Quinn**,
> L34: an AI assistant in a chat pane who answers questions about the company's staffing data in plain

## 星数曲线

```mermaid
xychart-beta
    title "Breeze/temphire.angular 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-12-03 31 → 2027-01-02 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d4625ea1e3b8` · [字段定义](../../DATASET.md)*
