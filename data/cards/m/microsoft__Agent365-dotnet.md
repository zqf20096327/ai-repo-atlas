# microsoft/Agent365-dotnet

⭐ 29 · C# · MIT · 推送 2026-12-09 · [GitHub](https://github.com/microsoft/Agent365-dotnet) · 组织维护

**为企业开发者扩展 Microsoft 365 Agents SDK 构建生产级 agent 的 SDK**

微软 Agent 365 SDK 的 C#/.NET 实现，在 Microsoft 365 Agents SDK 之上提供三块能力：通知服务与模型（覆盖邮件、Word、Excel、PowerPoint 及生命周期事件）、运行时工具（租户上下文、授权、操作结果）、以及 MCP 工具发现与生命周期的开发工具链。MCP 工具可注册为 Agent Framework、Semantic Kernel 插件或 Azure AI Foundry 持久 agent 使用。v3 分支仅支持 .NET 10，已移除 Observability 包（迁移至 Microsoft.OpenTelemetry 发行版），项目处于活跃开发状态，包发布到 NuGet。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六大 NuGet 包：Notifications、Runtime、Tooling 及三个框架扩展
- MCP 服务器发现与工具生命周期管理，支持 Agent Framework/Semantic Kernel/Azure AI Foundry 扩展
- 面向 M365、Teams、Copilot Studio、Webchat 等平台构建 agent
- 仅目标 net10.0，需 .NET 10 运行时

## 适用场景

- 在 M365/Teams/Copilot Studio 上构建带通知能力的生产级 agent
- 在 .NET 10 应用中以插件形式接入 MCP 工具
- 管理多租户 agent 的上下文与授权

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L15: The Microsoft Agent 365 SDK extends the Microsoft 365 Agents SDK with enterprise-grade capabilities for building so
> L41: |Microsoft.Agents.A365.Tooling|MCP server discovery and MCP tool lifetime|

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Agent365-dotnet 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-21 29 → 2026-12-20 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `500134f911a3` · [字段定义](../../DATASET.md)*
