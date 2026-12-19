# kochetkov-ma/claude-brewcode

⭐ 43 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/kochetkov-ma/claude-brewcode) · [官网](https://doc-claude.brewcode.app/) · 个人维护

**Claude Code 插件套件：技能/代理/规则生成与代码审查工作流**

面向 Claude Code 的三插件套件（brewcode、brewdoc、brewtools），含 15 个技能与 7 个代理：占位符提示块（++r 审查纪律）、计划模式提效、文件化提醒、skill/agent/hook/mod 创建代理、按项目生成领域子代理团队、文档同步钩子、语义代码搜索（semble MCP）、BrewPage 发布、子代理预算与路由守卫。安装依赖 Claude Code 2.1.301+，mods 的钩子需 Node.js 14.13.1+，经 claude plugin marketplace/install 命令安装。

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

- 用创建代理（skill-creator/agent-creator/hook-creator/mod-creator）生成技能、子代理、钩子与 mods
- /brewcode:teams-setup 按项目读取代码生成六段式领域代理团队，含 intent-guard 审查代理
- docsync 三钩子追踪 .md 编辑与读取并在过期时阻断同步；memory-sync 对齐 CLAUDE.md 等自加载文件
- semble MCP 语义代码搜索；superreview 深度审查流程与压缩后计划重注入钩子

## 适用场景

- 为 Claude Code 项目批量生成与维护 skills、agents、hooks
- 大任务用 ++m 任务图加计划模式推进，合并前跑 superreview
- 让文档随会话中的代码改动保持同步
- 通过 /brewdoc:publish 免账号发布页面并分享链接

## 场景标签

`提示工程` `代码审查` `代码生成` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Claude Code plugin suite.** Keeps big tasks on track: bounded units, a six-field brief per spawn, the plan re-anc
> L22: 1. claude plugin marketplace add https://github.com/kochetkov-ma/claude-brewcode
> L50: ❗ **Update Claude Code first:** mods need Claude Code 2.1.301 or newer (`claude --version`; `claude update`, then r

## 星数曲线

```mermaid
xychart-beta
    title "kochetkov-ma/claude-brewcode 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-30", "2026-12-05", "2026-12-18", "2026-12-19"]
    y-axis "stars" 38 --> 44
    line [39, 40, 41, 42, 43, 43]
```

2026-11-20 39 → 2026-12-19 43（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9ca4567fb881` · [字段定义](../../DATASET.md)*
