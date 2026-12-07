# microsoft/Agent365-devTools

⭐ 61 · C# · MIT · 推送 2026-12-03 · [GitHub](https://github.com/microsoft/Agent365-devTools) · 组织维护

**面向开发者的 Agent 365 应用开发部署管理 CLI**

微软 Agent 365 DevTools CLI 是一个命令行工具，用于 Microsoft Agent 365 应用的开发、部署与管理流程，提供配置管理、Azure 资源创建、MCP 服务器集成与 agent 部署工作流等命令，包括环境 setup、manifest 打包 publish、诊断日志导出、Entra ID 查询与资源清理。使用前需在租户中创建带委派权限的 Entra ID 应用注册，运行需要 .NET 10.0 及以上运行时，通过 NuGet 以 dotnet global tool 形式安装。README 说明该项目处于活跃开发阶段。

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

- 提供 develop、setup、publish、logs、query-entra、cleanup 等 CLI 命令
- 支持 Azure 资源创建与 agent blueprint 注册
- 支持 Dataverse 环境中的 MCP 服务器管理
- 导出脱敏诊断日志供支持共享

## 适用场景

- 初始化 Agent 365 开发环境并创建 Azure 资源
- 打包 agent manifest 并上传到 Microsoft 365 Admin Center
- 查询 agent 的 Entra ID 权限与同意状态
- 清理开发过程中创建的全部资源

## 场景标签

 · 领域:开发者工具/Agent 基础设施

## 证据(README 行号)

> L13: The **Microsoft Agent 365 DevTools CLI** is a command-line interface tool designed to streamline the development, d
> L19: - **develop**: Manage MCP tool servers for agent development

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Agent365-devTools 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-07"]
    y-axis "stars" 60 --> 62
    line [61, 61]
```

2026-11-06 61 → 2026-12-07 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2c07233b9654` · [字段定义](../../DATASET.md)*
