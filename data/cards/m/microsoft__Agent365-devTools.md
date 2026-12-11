# microsoft/Agent365-devTools

⭐ 61 · C# · MIT · 推送 2026-12-09 · [GitHub](https://github.com/microsoft/Agent365-devTools) · 组织维护

**面向开发者的 Microsoft Agent 365 应用开发、部署与管理 CLI**

微软官方的命令行工具，用于简化 Microsoft Agent 365 应用的开发流程：注册 agent blueprint、在 Microsoft Entra ID 中配置权限、集成与管理 MCP 服务器（含外部 MCP 注册与工具 schema 质量评估）、打包 manifest 并上传至 Microsoft 365 Admin Center，另提供 Entra 信息查询与资源清理命令。agent 代码的部署与托管由开发者另行负责。CLI 通过 NuGet 以 .NET tool 形式分发，登录依赖租户内的客户端应用注册，v3 需 .NET 10 SDK，当前处于活跃开发阶段。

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

- 注册 agent blueprint 并在 Entra ID 配置权限
- 管理 Dataverse 环境中的 MCP 服务器并评估工具 schema 质量
- 打包 agent manifest 并上传至 Microsoft 365 Admin Center
- 导出脱敏诊断日志、查询 Entra agent 信息与清理 Azure 资源

## 适用场景

- 为企业内 Microsoft 365 的 agent 完成注册与上线路径配置
- 集中管理 agent 开发所需的 MCP 工具服务器
- 上线前批量清理租户内的 blueprint 与 Azure 资源

## 场景标签

 · 领域:开发者工具/Agent 开发基础设施

## 证据(README 行号)

> L13: The **Microsoft Agent 365 DevTools CLI** helps you register agent blueprints, configure permissions, integrate MCP 
> L17: The Microsoft Agent 365 DevTools CLI can be used through the developer journey of an Agent 365 developer. The CLI p
> L60: The CLI is published to NuGet as the `Microsoft.Agents.A365.DevTools.Cli` .NET tool.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Agent365-devTools 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 60 --> 62
    line [61, 61]
```

2026-11-12 61 → 2026-12-11 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a0f3e77e5faf` · [字段定义](../../DATASET.md)*
