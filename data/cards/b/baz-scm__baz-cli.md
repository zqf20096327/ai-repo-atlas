# baz-scm/baz-cli

⭐ 49 · TypeScript · AGPL-3.0 · 推送 2026-11-05 · [GitHub](https://github.com/baz-scm/baz-cli) · [官网](https://docs.baz.co) · 组织维护

**终端里的 AI 辅助人工代码审查 CLI：引导开发者审 PR**

在终端运行的交互式代码审查工具，针对 AI 加速编码后人工审查成为瓶颈的场景：提供 PR 概览与分步审查流程（walkthrough）、摘要/diff/评论查看，并可在 CLI 内创建评论、批准与合并 PR。AI 机制包括 AI 引导的上下文感知导航、实时 AI 聊天问答，以及将实现与工单规格比对的 spec review。支持两种模式：Standalone（自带 GitHub PAT 与 Anthropic token）与 Baz 集成模式（需注册账号，14 天试用）。要求 Node.js 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 引导的 PR walkthrough 与上下文感知审查导航
- CLI 内直接创建评论、批准与合并 PR
- AI spec review 将实现与 Jira/Linear/YouTrack 工单比对
- 支持 baz review --local 审查本地分支/未提交变更

## 适用场景

- 在终端里让 AI 引导我逐条审查 PR 并抓重点
- 审查时对照 Jira/Linear 工单核实实现是否符合需求
- 不离开终端完成评论、批准、合并等审查动作

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: _Let AI guide you through the review_
> L20: **Let AI guide you through reviews**, helping you focus on what matters while skimming through the rest. Get intell
> L78: - **🤖 AI-Guided PR Walkthrough** – Let AI guide you through pull requests with intelligent, context-aware navigatio

## 星数曲线

```mermaid
xychart-beta
    title "baz-scm/baz-cli 星数(近 2 点)"
    x-axis ["2026-10-29", "2026-12-01"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2026-10-29 49 → 2026-12-01 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `65f7c334ccfa` · [字段定义](../../DATASET.md)*
