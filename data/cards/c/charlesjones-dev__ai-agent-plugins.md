# charlesjones-dev/ai-agent-plugins

⭐ 37 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/charlesjones-dev/ai-agent-plugins) · [官网](https://charlesjones.dev) · 个人维护

**面向 Claude Code 等编程 agent 的插件集：git 工作流与代码审计**

一套 18 个 Claude Code 插件，覆盖提示词改写、git 工作流（.gitignore 生成、preflight 检查、commit/PR）、代码审计（可访问性、安全、性能、合规、技术债）、发布检查与团队知识库等；其中 12 个同时运行在 Codex 和 Cursor。每个插件以斜杠命令形式提供，可按需单独安装；Claude Code 专属插件依赖 subagents、CLAUDE.md、状态栏等平台特性，部分还依赖对应的 MCP 服务器（如 Azure DevOps、Playwright）。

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

- 18 个插件以斜杠命令提供，按需安装；12 个兼容 Codex 与 Cursor
- 安全审计提供三级深度、多独立遍历与 Markdown/JSON/SARIF 报告
- 审计技能接受参数化设置，支持定时或无人值守运行
- 遵循 Agent Plugins 1.0 格式，其他支持该标准的 agent 可加载

## 适用场景

- 在 Claude Code 里一键完成 commit、push 与 PR 创建前检查
- 对代码库做安全/性能/可访问性/合规审计并生成报告
- 把团队规范沉淀为按文件自动加载的知识库规则
- 用 skills.sh CLI 把技能复制进支持 Agent Skills 格式的 agent

## 场景标签

`编码 Agent` `代码审查` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: Plugins for prompt writing, git and project workflows, code audits and release checks. All 18 run in Claude Code, an
> L36: The Claude Code-only plugins depend on Claude Code subagents, settings files, rules, the status line, CLAUDE.md or 

## 星数曲线

```mermaid
xychart-beta
    title "charlesjones-dev/ai-agent-plugins 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-28 37 → 2026-12-27 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d332a5a3b6be` · [字段定义](../../DATASET.md)*
