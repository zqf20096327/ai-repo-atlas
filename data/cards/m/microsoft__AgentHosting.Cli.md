# microsoft/AgentHosting.Cli

⭐ 25 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/microsoft/AgentHosting.Cli) · 组织维护

**开发者用 CLI：以代码方式定义和管理 Copilot Studio 代理**

Microsoft.Agents.Hosting.CLI（msagent）将本地开发工作流与 Microsoft Copilot Studio 连接，支持把代理与工作流定义为代码，在本地创建、更新代理并与使用 Copilot Studio UI 的开发者协作，对连接管理、代理测试与评估、部署变更应用 SDLC/ALM 实践。提供认证配置、环境选择、代理创建等命令，可搭配可选的编码助手插件。当前为 Public Preview，功能可能变更；本地测试调用真实 Copilot Studio 运行时并消耗 Copilot Credits。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 代理与工作流定义为代码，支持 SDLC/ALM 管理
- 多认证配置管理（创建/选择/删除 profile，免 token 元数据查看）
- 可选 msagent-assistant 插件为编码助手提供引导式工作流
- 遥测可通过命令或环境变量关闭

## 适用场景

- 把 Copilot Studio 代理开发纳入代码版本管理与 CI 流程
- 团队中代码方式与 UI 方式协作管理同一代理
- 本地创建代理后部署、评估并发布到 Copilot Studio

## 场景标签

 · 领域:开发者工具/Agent 开发管理

## 证据(README 行号)

> L10: The Microsoft.Agents.Hosting.CLI (`msagent`) connects local development workflows with Microsoft Copilot Studio. It
> L21: - .NET 10 SDK to run `dotnet tool install` and `dotnet tool update`. The SDK includes the .NET 10 and ASP.NET Core 

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/AgentHosting.Cli 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-16", "2026-12-22", "2026-12-24"]
    y-axis "stars" 14 --> 26
    line [15, 18, 19, 21, 22, 23, 24, 25]
```

2026-11-25 15 → 2026-12-24 25（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dd692c2ac634` · [字段定义](../../DATASET.md)*
