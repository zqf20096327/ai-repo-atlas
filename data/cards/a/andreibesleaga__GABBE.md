# andreibesleaga/GABBE

⭐ 24 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/andreibesleaga/GABBE) · [官网](https://andreibesleaga.github.io/GABBE/) · 个人维护

**把 AI 编码 agent 组装成有治理的软件工程团队的技能套件**

GABBE 是一套面向软件研发流程的 agentic 工程套件：包含 231 个技能、107 个模板、95 个指南、37 个角色与 66 个 MCP 服务器配置，提供从策略到退役的 S00–S13 生命周期阶段门（其中六个人工审批），工作流为 spec→evals→tests→code。安装器按各工具格式（Cursor .mdc、SKILL.md、AGENTS.md）生成技能文件，可中途切换 agent 并导出/导入项目状态。带 Brain Mode（实验性，本地/远程模型路由）与 Loki Mode（37 角色多 agent 协作）。维护声明为仅安全更新，无新功能计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次编写的技能安装为多种 AI 工具的原生格式（Cursor/Copilot/Claude Code 等）
- S00–S13 生命周期阶段门，其中六个人工审批节点
- Loki Mode：37 个专家角色的多 agent 协作；Brain Mode：实验性元认知编排
- OpenTelemetry GenAI 规范的决策与成本追踪，及审计回放

## 适用场景

- 在现有代码库上让 agent 按规范驱动的流程完成功能开发与 bug 修复
- 团队需要人工审批门与预算/令牌限制来管控 agent 自主操作
- 在多个 AI 编码工具之间切换而保留项目状态
- 按 OWASP LLM Top 10、NIST AI RMF 等框架为 AI 输出配置评估与防护栏

## 场景标签

`编码 Agent` `多智能体` `工作流自动化` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L12: **GABBE turns the AI coding agent you already use into a governed software engineering team.**
> L21:  Skills are written once and installed in each tool's own format (Cursor `.mdc`, Copilot
> L22:  `SKILL.md`, `.claude/skills`, and `.agents/skills/` for agentskills.io tools). Switch agents

## 星数曲线

```mermaid
xychart-beta
    title "andreibesleaga/GABBE 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-20"]
    y-axis "stars" 22 --> 25
    line [23, 24, 23, 24, 24]
```

2026-11-21 23 → 2026-12-20 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ae79608f64bf` · [字段定义](../../DATASET.md)*
