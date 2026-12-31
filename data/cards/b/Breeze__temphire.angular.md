# Breeze/temphire.angular

⭐ 31 · TypeScript · 推送 2026-12-29 · [GitHub](https://github.com/Breeze/temphire.angular) · 组织维护

**Angular+Breeze+.NET 业务应用参考实现，内置 MCP AI 助手 Quinn**

数据驱动型招聘/人员管理业务应用的参考实现：Angular 22 客户端 + Breeze 3 数据访问（实体缓存、变更跟踪、校验、保存）+ ASP.NET Core 10 / EF Core 10 服务端。覆盖主从工作区、沙箱编辑（保存/取消）、客户端与服务端共享的校验规则、多租户数据隔离、OAuth 2.1 登录与角色。由 Silverlight/WPF 旧版迁移而来，作为现代化示例。特色是 Quinn 助手：通过同服务端的 MCP server 接本地 Ollama 模型或 Claude，按用户角色提供问答与经确认的数据修改，并支持 Docker 部署。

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

- Quinn AI 助手：MCP server 接入本地 Ollama 或 Claude，变更数据需用户确认（human-in-the-loop）
- 客户端与服务端共用一套模型的校验规则
- 多租户：每条查询与保存限定在公司数据内，Quinn 也只知本公司数据
- 从服务器模型生成 TypeScript 实体类（breeze-gen-entities）

## 适用场景

- 作为 .NET/Angular 业务应用的参考架构起点
- 评估从 Silverlight/WPF/DevForce 迁移到现代 Web 技术栈
- 为业务系统添加受控的 AI 数据问答与修改助手
- 学习 Breeze 3 的实体生成、校验与多租户实践

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: TempHire is a **reference implementation of a data-driven line-of-business application** on a
> L34: an AI assistant in a chat pane who answers questions about the company's staffing data in plain
> L35: language, through an MCP server in the same .NET server, with a local Ollama model or Claude (see

## 星数曲线

```mermaid
xychart-beta
    title "Breeze/temphire.angular 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-12-01 31 → 2026-12-31 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c3abfcf21aa7` · [字段定义](../../DATASET.md)*
