# rse/ase

⭐ 78 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/rse/ase) · [官网](https://ase.tools) · 个人维护

**面向软件开发者的 Claude Code agentic 技能与工具集**

Agentic Software Engineering (ASE) 是一个开源配套工具包，将 agentic AI coding 与传统软件工程方法结合，主要面向 Anthropic Claude Code，并以减少支持的方式兼容 GitHub Copilot CLI 与 OpenAI Codex CLI（通过 ASE_TOOL 环境变量切换）。它提供 65 个 agent skills、hooks、sub-agents、一个 MCP 服务和带任务存储/任务看板/自治 agent 的 CLI，覆盖计划管理、代码分析、文档处理、变更审查、规格编辑等开发流程环节，强调 Human-in-the-Loop。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 65 个 agent skills、hooks、sub-agents 与 MCP 服务
- 带任务存储、任务看板与自治 agent 的命令行界面（CLI）
- 主支持 Claude Code，次支持 GitHub Copilot CLI 与 OpenAI Codex CLI
- 提供计划/任务驱动的多步操作流程，保留 Human-in-the-Loop 机制

## 适用场景

- 在 Claude Code 会话中使用结构化的计划/任务流程管理开发任务
- 对代码进行词法与逻辑分析、漏洞排查（CVE triage）
- 自动生成变更日志、审查 Git 变更、拆分大型变更集
- 生成与同步 SpecBook 规格文档并导出为 HTML/PDF

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L19: in the software development tool [Anthropic Claude
> L24: **ASE** ships with 65 agent skills, agent hooks, agent sub-agents, an
> L26: (CLI) with a task store, task boards, and autonomous agents, incorporating

## 星数曲线

```mermaid
xychart-beta
    title "rse/ase 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-22", "2026-12-06"]
    y-axis "stars" 59 --> 79
    line [60, 66, 75, 76, 77, 78, 78]
```

2026-11-06 60 → 2026-12-06 78（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `dd532603f778` · [字段定义](../../DATASET.md)*
