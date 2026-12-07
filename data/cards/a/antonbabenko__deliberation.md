# antonbabenko/deliberation

⭐ 193 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/antonbabenko/deliberation) · [官网](https://usedeliberation.com/) · 个人维护

**给编码 agent 提供多模型第二意见与仲裁共识的 MCP 服务器**

Deliberation 是一个 MCP 服务器和 Claude Code 插件：将同一计划、diff 或设计发给跨厂商模型（GPT、Gemini、Grok、本地模型及 400+ OpenRouter 模型）独立评审，经仲裁收敛为一份结论，分歧与被否决问题的理由保留在报告中。机制包括盲评首轮、法定人数收敛阈值、分歧矩阵、8 个领域专家角色，以及基于调试日志的每模型延迟/token/一致性分析。通过 npm 包运行，支持 Claude Code、Codex、Cursor、Kiro、Gemini CLI 等 host；需至少配置一个提供方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 盲评机制：host agent 先记录自身结论再看评审团
- 仲裁收敛：至少 2 个外部评审且全部批准才算一轮收敛
- 分歧矩阵与书面否决理由保留在最终报告
- 内置分析器报告每模型延迟、token 与一致性，标记可裁撤模型

## 适用场景

- 发布前让多个厂商模型交叉审查 diff 中的 bug 与安全问题
- 在 Claude Code/Codex/Cursor 等工具中接入多模型评审
- 架构方案的多轮辩论与分歧可视化
- 评估哪些评审模型实际带来了增量价值

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L10: Deliberation is an MCP server and Claude Code plugin. In `/consensus`, your agent records its own verdict before it
> L83: It is not tied to Claude Code. The same MCP server runs on any MCP host, and Codex, Cursor,
> L78: Deliberation handles the wiring for each provider, so you write only the prompt. Eight domain

## 星数曲线

```mermaid
xychart-beta
    title "antonbabenko/deliberation 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 177 --> 194
    line [178, 181, 182, 183, 184, 186, 187, 188, 189, 190, 191, 192, 193]
```

2026-11-07 178 → 2026-12-07 193（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `70c0e537ad5b` · [字段定义](../../DATASET.md)*
