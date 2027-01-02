# rmorison/engineering-standards

⭐ 15 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/rmorison/engineering-standards) · [官网](https://rm.rmdashrf.net/) · 个人维护

**为软件项目提供可配合 Claude Code 采用的工程标准与流程文档**

以文档形式定义软件开发工程标准，覆盖流程规范（文档、特性开发工作流、项目规划、Git 分支、Issue 组织、仓库基线）、语言/技术栈代码规范，以及面向 Claude Code 的六层 AI 架构（规则、技能、Agent、引用、经验沉淀、Hooks）。采用方式为按 QUICKSTART.md 复制 templates/ 下的 .claude/ 目录与 CLAUDE.md 到目标项目，可选安装 agent-team 插件一键启动多 agent 团队。README 声明标准处于 Draft 状态。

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

- 六层 AI 架构：Rules/Skills/Agents/References/Compound/Hooks 的分层组织
- agent-team 插件：一条命令启动由一人指挥多个 AI agent 会话的团队工作流
- 提供 templates/.claude/ 起始模板（skills、agents、hooks、CLAUDE.md）
- CI 文档检查脚本与基于 gitleaks 的 leak gate

## 适用场景

- 新项目引入规范化的文档、规划与 Git 工作流
- 为人机协作开发配置 Claude Code 的规则、技能与 Agent
- 组织一个操作员指挥多个 AI agent 会话的并行开发

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Lightweight development practices and standards for software projects.
> L9: This repository defines engineering standards for building software. The standards are intentionally lightweight to 
> L13: - **process/** - Software process and SDLC standards (workflows, git, planning, documentation)

## 星数曲线

```mermaid
xychart-beta
    title "rmorison/engineering-standards 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-27", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `ee597b58fabc` · [字段定义](../../DATASET.md)*
