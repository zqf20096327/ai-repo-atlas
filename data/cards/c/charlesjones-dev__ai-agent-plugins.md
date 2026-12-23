# charlesjones-dev/ai-agent-plugins

⭐ 37 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/charlesjones-dev/ai-agent-plugins) · [官网](https://charlesjones.dev) · 个人维护

**为 Claude Code 等 AI 编码代理提供 18 个工作流插件**

一组以命令形式运行的 AI 代理插件，覆盖提示词改写、git 工作流（.gitignore 生成、预检、提交与 PR）、代码审计（安全、性能、可访问性、合规、技术债）与发布检查（Swift/iOS）。全部 18 个在 Claude Code 运行，其中 11 个兼容 Codex 与 Cursor，并遵循 Agent Plugins 1.0 标准格式以便其他代理加载。通过各代理的插件市场或 skills.sh CLI 安装；Claude Code 专属插件依赖其 subagents、设置文件、CLAUDE.md 或 T3 Code 工具。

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

- 18 个插件按需安装，各自添加独立的斜杠命令
- 11 个插件同时兼容 Codex 与 Cursor，遵循 Agent Plugins 1.0 格式
- 审计类插件接受参数，支持计划任务与无人值守运行
- 另以 SKILL.md 形式发布在 skills.sh，可单独复制技能文件

## 适用场景

- 让 AI 代理执行 git 预检并一键提交创建 PR
- 对代码库做安全、性能或开源依赖许可证审计
- 把网站视觉参考转成可复用的设计语言画布
- 在 CI 流程中无人值守地跑审查与发布前检查

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: Plugins for prompt writing, git and project workflows, code audits and release checks. All 18 run in Claude Code, an
> L36: The Claude Code-only plugins depend on Claude Code subagents, settings files, rules, the status line, CLAUDE.md or 
> L92: The plugins that run in Codex and Cursor follow the Agent Plugins 1.0 format, with a `plugin.json` at the root of e

## 星数曲线

```mermaid
xychart-beta
    title "charlesjones-dev/ai-agent-plugins 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-24 37 → 2026-12-23 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `fcb4a2fc0988` · [字段定义](../../DATASET.md)*
