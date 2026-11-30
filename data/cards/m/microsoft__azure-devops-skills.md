# microsoft/azure-devops-skills

⭐ 58 · MIT · 推送 2026-10-29 · [GitHub](https://github.com/microsoft/azure-devops-skills) · 组织维护

**Azure DevOps AI 编码助手可复用技能示例集**

微软提供的 Azure DevOps 技能示例仓库：每个技能是一个 SKILL.md 指令包，教 AI 编码助手以一致流程执行 Azure DevOps 任务，当前覆盖 7 个技能（backlog 汇总、我的工作、团队活跃项、工作项摘要、流水线构建排查、安全告警审查、迭代管理）。技能通过 Azure DevOps MCP 服务器调用工具，支持 VS Code + GitHub Copilot 与 Claude Code 插件市场两种使用方式，并提供 template/SKILL.md 起步模板供创建新技能。README 自述项目较新、技能数量有限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 7 个 Azure DevOps 工作项与迭代管理技能
- 通过 Azure DevOps MCP 服务器调用工具
- 同时支持 GitHub Copilot (VS Code) 与 Claude Code 插件市场
- 提供 template/SKILL.md 模板用于创建新技能

## 适用场景

- 在 Copilot 对话中用自然语言查询与汇总 Azure Boards 工作项
- 排查流水线失败步骤并查看日志与关联变更
- 审查依赖漏洞、密钥暴露等 Advanced Security 告警
- 为组织定制一套标准化的 DevOps 工作流技能

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L3: This repository contains examples of reusable "skills" for working with Azure DevOps from AI coding assistants (for 
> L8: - Provide clear, tool-based workflows using the Azure DevOps MCP server
> L40: These skills are intended to be used with GitHub Copilot in VS Code and an Azure DevOps Model Context Protocol (MCP

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/azure-devops-skills 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-23", "2026-11-30"]
    y-axis "stars" 53 --> 59
    line [55, 54, 55, 54, 56, 57, 58, 58]
```

2026-10-27 55 → 2026-11-30 58（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7f4b4c781d3c` · [字段定义](../../DATASET.md)*
