# charlesjones-dev/ai-agent-plugins

⭐ 37 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/charlesjones-dev/ai-agent-plugins) · [官网](https://charlesjones.dev) · 个人维护

**为 Claude Code/Codex/Cursor 提供 17 个开发流程插件：审计与发布检查**

面向 AI 编码 agent 的插件集，覆盖 git 工作流、代码审计与发布检查：含可访问性（WCAG）、开源依赖许可、安全、性能与技术债审计，以及 CLAUDE.md 规则管理、团队知识库、任务模型路由和多 agent 无人值守工作流。全部 17 个插件运行于 Claude Code，其中 10 个兼容 Codex 与 Cursor。以斜杠命令形式调用，部分命令支持 --dry-run/--fix 等参数；仅 Claude Code 专属插件依赖 subagents、settings、CLAUDE.md 或 T3 Code 工具。安装走各 agent 的 marketplace 机制，README 说明审计结果需配合运行时测试与人工复核。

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

- 17 个插件覆盖 git、安全、性能、许可、SEO 等 9+ 类审计与工作流
- 10 个插件跨 Claude Code、Codex、Cursor 三端运行（Agent Plugins 1.0 格式）
- ai-route 依据任务类型基准分数选择模型与 effort 等级
- 支持 skills.sh CLI 安装及 Anthropic/Codex/Cursor marketplace 安装

## 适用场景

- 在提交前对代码库做安全、性能或技术债审计并生成报告
- 为团队在 git 中维护随文件自动加载的知识库规则
- 把分支经多模型评审自动走完合并部署流程
- 审计并清理 AI 生成痕迹明显的文案与界面

## 场景标签

`多智能体` `编码 Agent` `网络安全` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7: Plugins for git and project workflows, code audits and release checks. All 17 run in Claude Code, and 10 of them als
> L35: The Claude Code-only plugins depend on Claude Code subagents, settings files, rules, the status line, CLAUDE.md or 
> L84: The plugins that run in Codex and Cursor follow the Agent Plugins 1.0 format, with a `plugin.json` at the root of e

## 星数曲线

```mermaid
xychart-beta
    title "charlesjones-dev/ai-agent-plugins 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-11 37 → 2026-12-10 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f787099713cd` · [字段定义](../../DATASET.md)*
