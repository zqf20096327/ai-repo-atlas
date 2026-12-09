# charlesjones-dev/ai-agent-plugins

⭐ 37 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/charlesjones-dev/ai-agent-plugins) · [官网](https://charlesjones.dev) · 个人维护

**面向 Claude Code 等编码代理的 17 个工作流插件集**

为 Claude Code、Codex、Cursor 等编码代理提供的一组插件，覆盖 git 工作流、代码审计与发布检查等场景，每个插件以斜杠命令形式提供（如 /git-init、/security-audit），按需单独安装。其中 10 个插件跨 Claude Code、Codex、Cursor 三个平台运行，其余依赖 Claude Code 特有的 subagents、CLAUDE.md、状态栏等机制。支持通过 marketplace 命令、Codex CLI、Cursor 团队市场、本地复制或 skills.sh CLI 多种方式安装。仓库由 claude-code-plugins-dev 更名而来，v3.0.0 起旧安装迁移有专门指引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个插件，10 个跨 Claude Code/Codex/Cursor 运行
- 审计类技能支持参数化配置，可无人值守定时运行
- 遵循 Agent Plugins 1.0 标准，兼容支持该标准的其他代理
- 提供 skills.sh 的 npx skills add 单技能安装路径

## 适用场景

- 在 Claude Code 中给项目生成 .gitignore 并跑提交前检查
- 对代码库做安全、性能、可访问性等专项审计
- 把团队知识库以规则形式挂进 Claude 会话
- 将分支经多个代理审查后合并部署

## 场景标签

`工作流自动化` `网络安全` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L7: Plugins for git and project workflows, code audits and release checks. All 17 run in Claude Code, and 10 of them als
> L13: Most skills are commands you run by name, such as `/git-init` in Claude Code and Cursor. Interactive skills ask for
> L84: The plugins that run in Codex and Cursor follow the Agent Plugins 1.0 format, with a `plugin.json` at the root of e

## 星数曲线

```mermaid
xychart-beta
    title "charlesjones-dev/ai-agent-plugins 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-10 37 → 2026-12-09 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3b601b7d4fef` · [字段定义](../../DATASET.md)*
