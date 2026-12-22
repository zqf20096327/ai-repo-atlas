# rse/ase

⭐ 79 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/rse/ase) · [官网](https://ase.tools) · 个人维护

**为 Claude Code 提供 68 个技能的软件工程智能体工具包**

面向软件工程生命周期的智能体编码工具包：提供 68 个 agent skills、hooks、子智能体、MCP 服务及带任务存储、任务看板和自主智能体的 CLI。按需求工程师、软件架构师、软件开发者三种角色组织技能，覆盖规格编辑/审校、方案头脑风暴、代码分析/审计、任务计划实现与验证、变更集成等环节。主要面向 Anthropic Claude Code，GitHub Copilot CLI 与 OpenAI Codex CLI 为降低支持度的替代环境，强调 Human-in-the-Loop。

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

- 68 个 agent skills，覆盖需求、架构、开发三种角色
- 内置任务存储、任务看板（终端/浏览器）与自主智能体
- 附带 MCP 服务与 CLI
- 支持多 LLM 研究并得出 quorum 结论（/ase-meta-quorum）

## 适用场景

- 在 Claude Code 会话中以计划/任务驱动方式组织开发流程
- 对规格文档与任务计划做审讯式澄清与一致性检查
- 从 Git 提交自动生成 CHANGELOG 并生成/同步 AGENTS.md
- 以 CVE 描述做漏洞影响研判与代码逻辑分析

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L24: **ASE** ships with 68 agent skills, agent hooks, agent sub-agents, an
> L69: > **TOOL SUPPORT FOCUS**: The primary focus of **ASE** is on the Agentic AI Coding tool [*Claude

## 星数曲线

```mermaid
xychart-beta
    title "rse/ase 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-19", "2026-12-22"]
    y-axis "stars" 77 --> 80
    line [78, 79, 79]
```

2026-11-23 78 → 2026-12-22 79（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `12c571d8370e` · [字段定义](../../DATASET.md)*
