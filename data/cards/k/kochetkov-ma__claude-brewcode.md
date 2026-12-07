# kochetkov-ma/claude-brewcode

⭐ 42 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/kochetkov-ma/claude-brewcode) · [官网](https://doc-claude.brewcode.app/) · 个人维护

**面向 Claude Code 用户的插件套件：技能编写、审查与文档同步**

由 4 个插件、27 个技能、10 个 agent 组成的 Claude Code 插件套件。brewcode 提供 skill/agent/rule 的创建、审查与同步命令、semble 语义代码搜索（MCP）、superreview 深度审查与领域子代理团队生成；brewdoc 提供文档同步钩子、Markdown 转 PDF 与 BrewPage 发布；brewtools 提供文本压缩、密钥扫描、部署、SSH、子代理预算护栏与任务看板。安装依赖 Claude Code 2.1.301 以上，mod 命令钩子需 Node.js 14.13.1 以上。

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

- 4 个插件、27 个技能、10 个 agent，通过 claude plugin marketplace 安装
- ++ 占位符机制向提示注入审查/架构/经理模式等纪律块
- 子代理护栏：时钟预算、报告大小预算与任务路由
- docsync 钩子在文档过期时阻塞并提示同步

## 适用场景

- 为 Claude Code 项目批量生成和管理领域子代理团队
- 在长任务中防止计划漂移并在压缩后恢复任务图
- 扫描 git 仓库中泄露的密钥并走修复流程
- 发布本地文档草稿为可分享的 BrewPage 链接

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Claude Code plugin suite.** Keeps big tasks on track: bounded units, a six-field brief per spawn, the plan re-anc
> L22: 1. claude plugin marketplace add https://github.com/kochetkov-ma/claude-brewcode

## 星数曲线

```mermaid
xychart-beta
    title "kochetkov-ma/claude-brewcode 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-22", "2026-11-30", "2026-12-05", "2026-12-07"]
    y-axis "stars" 37 --> 43
    line [38, 39, 40, 41, 42, 42]
```

2026-11-07 38 → 2026-12-07 42（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `15e62f3c1513` · [字段定义](../../DATASET.md)*
