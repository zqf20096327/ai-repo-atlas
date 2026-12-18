# rse/ase

⭐ 79 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/rse/ase) · [官网](https://ase.tools) · 个人维护

**为软件开发者在 Claude Code 中提供工程化 agent 技能工具包**

面向软件开发者与架构师的开源工具包，将 agentic AI 编码与传统软件工程方法结合，主要运行于 Anthropic Claude Code，次要支持 GitHub Copilot CLI 与 OpenAI Codex CLI。包含 65 个 agent skills、hooks、sub-agents、一个 MCP 服务和 CLI（含任务存储、任务看板与自主 agent）。功能覆盖任务规划、代码分析、文档处理、规格管理、变更集拆分与评审等，强调 Human-in-the-Loop，自主 agent 为可选补充。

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

- 65 个 agent skills、hooks、sub-agents 及 MCP 服务
- CLI 提供任务存储、看板与自主 agent
- 覆盖计划、实现、证明、集成的任务全生命周期命令
- 主要面向 Claude Code，可通过环境变量切换到 Copilot CLI / Codex CLI

## 适用场景

- 在 Claude Code 会话中进行结构化的计划驱动的任务实现
- 对代码做词汇与逻辑分析、漏洞排查
- 自动生成 CHANGELOG、AGENTS.md 与规格文档导出
- 拆分、评审与分批提交大型变更集

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L24: **ASE** ships with 65 agent skills, agent hooks, agent sub-agents, an
> L57: > **TOOL SUPPORT FOCUS**: The primary focus of **ASE** is on the Agentic AI Coding tool [*Claude

## 星数曲线

```mermaid
xychart-beta
    title "rse/ase 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-12-18"]
    y-axis "stars" 76 --> 79
    line [77, 78, 78]
```

2026-11-19 77 → 2026-12-18 78（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d63731b86d4d` · [字段定义](../../DATASET.md)*
