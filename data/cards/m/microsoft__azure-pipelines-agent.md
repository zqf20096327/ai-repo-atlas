# microsoft/azure-pipelines-agent

⭐ 1,927 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/microsoft/azure-pipelines-agent) · 组织维护

**为 Azure Pipelines 提供跨平台构建与发布的运行代理**

微软维护的 Azure Pipelines 与 Team Foundation Server（2015 及以后）的跨平台构建与发布代理，用 C# 基于 .NET Core 编写，支持 Windows、macOS 及多种 Linux 发行版（x64/x86/ARM 架构），可配合 Azure DevOps Services 与 Azure DevOps Server 使用。README 同时公告了 Node.js 任务运行器的移除计划：vsts-agent 移除 Node.js 6/10/16，pipelines-agent 仅捆绑 Node.js 24，并停发 Windows x86 与 Linux ARM32 包，迁移目标时间约为 2027 年 1 月。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Azure DevOps Services 与 Azure DevOps Server 两种部署
- 支持 Windows/macOS/Linux 多平台与多架构（x64/x86/ARM）
- 基于 .NET Core 的 C# 实现
- 替代已弃用的闭源 Windows 构建代理与旧跨平台代理

## 适用场景

- 在自有机器上托管 Azure Pipelines 的构建与发布任务
- 企业内网通过 Azure DevOps Server 运行 CI/CD 代理
- 为旧任务迁移到 Node.js 24 处理程序做评估

## 场景标签

 · 领域:开发者工具/CI-CD

## 证据(README 行号)

> L19: The cross-platform build and release agent for Azure Pipelines and Team Foundation Server 2015 and beyond.
> L23: Written for .NET Core in C#.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/azure-pipelines-agent 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-18", "2026-12-24"]
    y-axis "stars" 1927 --> 1933
    line [1929, 1930, 1931, 1932, 1931, 1930, 1929, 1928, 1928]
```

2026-11-25 1,929 → 2026-12-24 1,928（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0f008fe87ec8` · [字段定义](../../DATASET.md)*
