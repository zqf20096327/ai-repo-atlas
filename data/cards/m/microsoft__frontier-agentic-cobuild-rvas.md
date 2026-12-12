# microsoft/frontier-agentic-cobuild-rvas

⭐ 10 · HTML · MIT · 推送 2026-11-30 · [GitHub](https://github.com/microsoft/frontier-agentic-cobuild-rvas) · [官网](https://microsoft.github.io/frontier-agentic-cobuild-rvas) · 组织维护

**微软的 Agentic 协同构建插件：从想法到 Azure 审核过的构建**

Microsoft 维护的插件型仓库，作为 GitHub Copilot CLI 与 VS Code Copilot 的插件分发一组技能，用于应用协同构建流程：团队先通过图表与原型对齐要构建的内容，再由 agent 生成架构文档（drawio/Mermaid/五个架构文件）并产出可点击原型。面向自带用例、准备在自有仓库与 Azure 上构建的团队。提供 npx skills add 的手动安装路径，并要求配合 Microsoft Learn MCP 服务器；架构需人工审批后才进入实现阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个技能：Azure Solution Architect、Idea Forge、Cloud Architecture Diagram
- 生成 drawio/Mermaid 架构文档与带 mock 数据的原型
- 支持 GitHub Copilot CLI 与 VS Code Copilot 两种宿主
- 提供 npx skills add 手动安装路径

## 适用场景

- 团队在编码前先通过架构图表与原型达成一致
- 把 agent 构建的代码留在自有仓库并部署到 Azure
- 在没有用例时按工作示例学习协同构建流程

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: without AI, from idea to a reviewed build on Azure, in your own repository:
> L6: your team agrees on what to build with diagrams and a prototype, agents build
> L44: |Skill|When to use it|

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/frontier-agentic-cobuild-rvas 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `d0ba21ce73d7` · [字段定义](../../DATASET.md)*
