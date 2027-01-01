# rse/ase

⭐ 81 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/rse/ase) · [官网](https://ase.tools) · 个人维护

**为 Claude Code 用户提供软件工程全生命周期的 Agentic 技能工具包**

面向软件开发者的开源工具包，将 Agentic AI Coding 与传统软件工程方法结合，主要运行于 Claude Code，也以降低支持度运行于 GitHub Copilot CLI 和 OpenAI Codex CLI。包含 71 个 agent skills、hooks、sub-agents、MCP 服务及带任务存储、任务看板和自主 agent 的 CLI。按需求工程师、软件架构师、软件开发者三种角色组织技能，覆盖规格编写、架构设计决策、实现集成与变更管理等生命周期任务，强调 Human-in-the-Loop 与计划/任务驱动方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 71 个 agent skills 覆盖需求、架构、开发三角色
- 提供 MCP 服务、hooks、sub-agents 与任务看板 CLI
- 计划任务支持压力测试、lint、Best-of-N 竞争实现与验证证明
- 通过环境变量可切换 Copilot CLI / Codex CLI 后端

## 适用场景

- 以计划驱动方式管理跨会话的持久化任务计划并实现
- 对规格书和任务计划做 lint、grill、拆分与工作量估算
- 自动生成 AGENTS.md、CHANGELOG 并做代码漏洞分诊
- 在浏览器看板中实时管理任务的 Kanban 与依赖图

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L19: in the software development tool [Anthropic Claude
> L24: **ASE** ships with 71 agent skills, agent hooks, agent sub-agents, an
> L30: and the implementation and integration work of a *Software Developer*.

## 星数曲线

```mermaid
xychart-beta
    title "rse/ase 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-26", "2026-12-28", "2027-01-01"]
    y-axis "stars" 77 --> 82
    line [78, 79, 80, 81, 81]
```

2026-12-03 78 → 2027-01-01 81（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5a3cf5b09325` · [字段定义](../../DATASET.md)*
