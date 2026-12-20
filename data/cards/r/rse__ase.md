# rse/ase

⭐ 79 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/rse/ase) · [官网](https://ase.tools) · 个人维护

**面向软件工程师的 Claude Code agentic 工程技能工具包**

Dr. Ralf S. Engelschall 的开源工具包，将 Agentic AI Coding 与传统软件工程方法结合，主要面向 Claude Code，另以环境变量方式支持 GitHub Copilot CLI 与 OpenAI Codex CLI。包含 67 个 agent skills、hooks、sub-agents、一个 MCP 服务和带任务存储/任务看板/自治 agent 的 CLI，覆盖需求规格、架构设计分析、代码实现集成等软件工程生命周期任务，强调 Human-in-the-Loop 与计划/任务驱动流程。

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

- 67 个 agent skills、hooks、sub-agents 与 MCP 服务
- 带任务存储、Kanban 任务看板与自治 agent 的 CLI
- 按需求工程师/架构师/开发者三种角色组织技能与入口
- 以环境变量 ASE_TOOL 切换 Copilot CLI / Codex CLI 支持

## 适用场景

- 以计划/任务驱动方式管理 Claude Code 编码会话
- 对代码做词法/逻辑分析、漏洞分诊与仓库审查
- 将规格文档对齐代码与文档并导出 HTML/PDF
- 用多模型 Quorum 方式研究事实并估算任务工作量

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: **ASE** ships with 67 agent skills, agent hooks, agent sub-agents, an
> L69: > **TOOL SUPPORT FOCUS**: The primary focus of **ASE** is on the Agentic AI Coding tool [*Claude
> L70: > Code*](https://code.claude.com). The secondary focus is on the support

## 星数曲线

```mermaid
xychart-beta
    title "rse/ase 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-19", "2026-12-20"]
    y-axis "stars" 76 --> 80
    line [77, 78, 79, 79]
```

2026-11-21 77 → 2026-12-20 79（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5ca990d98fb3` · [字段定义](../../DATASET.md)*
