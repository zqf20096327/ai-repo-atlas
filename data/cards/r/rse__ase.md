# rse/ase

⭐ 79 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/rse/ase) · [官网](https://ase.tools) · 个人维护

**给软件开发者的 Claude Code 智能体工程技能工具包**

面向软件工程生命周期的智能体编码工具集：以 Claude Code 为主要宿主工具（Copilot CLI/Codex CLI 可选），提供 65 个 agent skills、hooks、子代理、一个 MCP 服务及带任务存储、任务看板与自治代理的 CLI。按需求工程师、软件架构师、软件开发者三种角色组织技能，覆盖规格编辑与 lint、任务计划管理、代码分析、文档精炼、变更集成等环节，强调 Human-in-the-Loop 与计划/任务驱动方式，自治代理为可选部分。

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

- 65 个 agent skills、hooks、子代理及 MCP 服务
- 按需求工程师/架构师/开发者三种角色组织的技能与入口
- 带任务存储、Kanban 任务看板与自治代理的 CLI
- 以 Claude Code 为主，Copilot CLI 与 Codex CLI 通过环境变量切换支持

## 适用场景

- 在 Claude Code 会话中以计划/任务驱动方式做规格、实现与集成
- 对任务计划进行质询、拆分、估算与实施验证
- 生成与同步 AGENTS.md、CHANGELOG，做代码分析与漏洞 triage

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L24: **ASE** ships with 65 agent skills, agent hooks, agent sub-agents, an
> L69: > **TOOL SUPPORT FOCUS**: The primary focus of **ASE** is on the Agentic AI Coding tool [*Claude
> L77: > allow it.

## 星数曲线

```mermaid
xychart-beta
    title "rse/ase 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-12-19"]
    y-axis "stars" 76 --> 80
    line [77, 78, 79]
```

2026-11-20 77 → 2026-12-19 79（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8deb710af323` · [字段定义](../../DATASET.md)*
