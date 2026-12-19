# Breeze/temphire.angular

⭐ 31 · TypeScript · 推送 2026-12-17 · [GitHub](https://github.com/Breeze/temphire.angular) · 组织维护

**Angular+Breeze+.NET 业务应用参考实现，内置 MCP AI 助手 Quinn**

数据驱动型招聘资源管理参考应用，演示 Angular 22 客户端、Breeze 3 数据访问（实体缓存、变更跟踪、校验、保存）与 .NET 10 + EF Core 服务端。覆盖主从工作区、沙箱化编辑与撤销、客户端/服务端共享校验、多租户隔离与 OAuth 2.1 登录。AI 部分为 Quinn：经 MCP 服务器以自然语言回答公司人员数据问题，编辑角色可确认后修改数据；后端可用本地 Ollama 模型或 Claude。另作为 Silverlight/WPF 遗留应用的现代化改造示例，并附 React 版本。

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

- 客户端/服务端共享同一模型生成的校验规则
- 从服务端元数据自动生成 TypeScript 实体类
- 多租户隔离：查询与保存限定在用户所属公司
- Quinn 助手通过 MCP 服务器查询并在确认后修改数据

## 适用场景

- 作为 Angular+Breeze+.NET 业务应用的参考实现
- 参考 Silverlight/WPF 应用向现代 Web 栈迁移的路径
- 在企业管理系统中接入经用户确认的 MCP AI 助手
- 学习多租户与共享校验的组织方式

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: TempHire is a **reference implementation of a data-driven line-of-business application** on a
> L33: Multi-tenancy). And it has **Quinn**,
> L34: an AI assistant in a chat pane who answers questions about the company's staffing data in plain
> L35: language, through an MCP server in the same .NET server, with a local Ollama model or Claude (see

## 星数曲线

```mermaid
xychart-beta
    title "Breeze/temphire.angular 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-20 31 → 2026-12-19 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c9b3d5a9b2b5` · [字段定义](../../DATASET.md)*
