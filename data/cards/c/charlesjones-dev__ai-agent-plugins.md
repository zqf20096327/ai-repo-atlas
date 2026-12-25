# charlesjones-dev/ai-agent-plugins

⭐ 37 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/charlesjones-dev/ai-agent-plugins) · [官网](https://charlesjones.dev) · 个人维护

**面向开发者的 Claude Code 插件集：git 工作流与代码审计**

一组运行于 Claude Code 的插件，覆盖提示词撰写、git 与项目工作流、代码审计与发布检查，包含无障碍审计、合规/许可证检查、性能瓶颈分析、安全审计、SEO 检查、技术债审计等 18 个插件，每个插件以斜杠命令形式提供。其中 11 个插件还可在 Codex 与 Cursor 中运行，遵循 Agent Plugins 1.0 格式；Claude Code 专属插件依赖其 subagents、规则文件、状态栏等机制。通过插件市场命令、Codex CLI、Cursor 团队市场或 skills.sh CLI 安装。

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

- 18 个插件均可在 Claude Code 运行，11 个兼容 Codex 与 Cursor
- 审计类插件覆盖安全、性能、合规、无障碍、技术债等类别，支持参数化无人值守运行
- 遵循 Agent Plugins 1.0 格式，可被其他支持该标准的 agent 加载
- 提供 marketplace 安装与 skills.sh CLI 两种安装途径

## 适用场景

- 在开发流程中执行代码安全与性能审计
- 生成并规范化 .gitignore、提交、推送与 PR 创建
- 对网站做 SEO/AEO/GEO 检查并生成结构化数据
- 管理团队知识库与 CLAUDE.md 规则文件

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: Plugins for prompt writing, git and project workflows, code audits and release checks. All 18 run in Claude Code, an
> L11: ## Plugins
> L92: The plugins that run in Codex and Cursor follow the Agent Plugins 1.0 format, with a `plugin.json` at the root of e

## 星数曲线

```mermaid
xychart-beta
    title "charlesjones-dev/ai-agent-plugins 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-26 37 → 2026-12-25 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c436c61a6f2d` · [字段定义](../../DATASET.md)*
